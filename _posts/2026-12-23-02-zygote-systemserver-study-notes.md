---
title: "Zygote 启动链路源码走读"
date: 2026-12-23 08:04:00 +0800
layout: post
toc: true
description: "ZygoteInit.main → forkSystemServer → SystemServer.run · 基于 AOSP main 分支（2026-11 快照，Android…"
categories: [Framework]
tags: [Knowledge, Android, Framework]
permalink: /kb/framework/02-zygote-systemserver-study-notes/
---
{% raw %}

# Zygote 启动链路源码走读

ZygoteInit.main() → forkSystemServer() → SystemServer.run()　·　基于 AOSP `main` 分支（2026-11 快照，Android 16 QPR+），代码有删减、行号以实际源码为准

相对 Android 12 的主要变化（2026-11 main 分支） ① `ZygoteInit.main()` 顺序大调整：**preload 和 GC 提前到创建 ZygoteServer 之前**，中间插入 `Zygote.initNativeState()`；入口处新增 `startZygoteNoThreadCreation()` + `setpgid(0,0)`（自成一个进程组）。
② `preload()` 内容扩充：`cacheNonBootClasspathClassLoaders`、AppProcess HAL、图形驱动、`HttpEngine.preload()`、`WebViewFactory.prepareWebViewInZygote()`、JCA Provider 预热。
③ `forkSystemServer()` 改用 `ZygoteCommandBuffer` 解析参数，capabilities 改为运行时 `capget()` 计算（容器场景裁剪），并新增 MTE 内存标签、GWP-ASan 抽签、system_server profiling 支持。
④ `MethodAndArgsCaller` 改为**普通返回值**沿调用链层层 return（不再借"抛异常"清栈；AOSP 源码里那段注释已经过时）。
⑤ `SystemServer.run()` 从三阶段变**四阶段**：新增 `startApexServices()`（启动 mainline 模块内声明的系统服务并 `sealStartedServices()`）；Bootstrap 阶段最先启动 `Watchdog`；新增 `system_server_dumper`、`ApplicationSharedMemory`、early SystemConfig 等。

## 00 全链路鸟瞰

一句话概括这条链路：**init 进程 fork+exec 出 Zygote（Java 世界的第一个进程），Zygote 预加载完资源后 fork 出 system_server（framework 服务的宿主），父进程继续监听 socket 为后续 App 进程服务，子进程则一路走到 SystemServer.run() 把 100 多个系统服务全部拉起来。**

init 进程解析 init.rcZygoteapp_process → ZygoteInitsystem_serverfork 出来，一去不回App 进程 ×N后续每次启动都 forkforkSystemServersocket 请求 → fork

图 0 · 三个关键角色的关系：Zygote 是母体，system_server 与普通 App 都是它的孩子

| 进程              | 谁拉起来的                                                   | 职责                                                            |
|-----------------|---------------------------------------------------------|---------------------------------------------------------------|
| `zygote`        | `init`（解析 `init.zygote64_32.rc` → exec `app_process64`） | Java 世界的"母体"：预加载类/资源，监听 socket，按请求 fork App 进程与 system_server |
| `system_server` | `zygote`（`forkSystemServer`）                            | 跑 `SystemServer.run()`，启动 AMS / PMS / WMS 等 100+ 服务           |
| `普通 App`        | `zygote`（AMS 发起 `Process.start` 请求）                     | 继承预加载资源，入口 `ActivityThread.main()`                            |

## 01 背景：Zygote 为什么存在

设计动机Android 上每启动一个 Java 进程都要：装载几千个系统类、解析几 MB 的资源、初始化 JNI 与 ART。如果每个 App 都从头来一遍，启动会又慢又耗内存。Zygote 的解法是 **"先富起来一个，然后拼命复制"**：

- **预加载（preload）**：Zygote 启动时把常用类（`preload-classes`，约几千个）、常用资源（drawable/color/string）、共享库（`libandroid.so` 等）一次性加载进自己的进程。
- **fork + COW（写时复制）**：子进程直接继承 Zygote 的堆和已加载页面，物理内存共享一份，省时省内存。
- **统一的进程间堆布局**：所有进程从同一模子刻出来，ART 的 heap 行为一致。

⚠️ fork 的两个铁律（后面代码里会反复体现） ① fork 只保留**调用线程**，其他线程全部消失 → 所以 fork 前必须保证单线程（否则子进程里被复制一半的锁、丢失的线程会造成死锁）；
② fork 会复制 socket fd → 所以子进程必须把用不到的 zygote socket 关掉，避免误连。

## 02 ZygoteInit.main() —— Java 世界的入口

frameworks/base/core/java/com/android/internal/os/ZygoteInit.java

Native 侧 `app_main.cpp` 里的 `AppRuntime` 完成 `startVm()` + `startReg()`（注册 JNI）后，通过 `AndroidRuntime.start("com.android.internal.os.ZygoteInit", ...)` 反射进入这里的 `main`。**这是所有 Java 进程共同的起点。
**

```java
public static void main(String[] argv) {
    ZygoteServer zygoteServer = null;
    // ⓪ 标记 zygote 开跑：禁止建线程；自成一个进程组（setpgid(0,0)）
    ZygoteHooks.startZygoteNoThreadCreation();
    Os.setpgid(0, 0);
    try {
        // 解析启动参数：--start-system-server / --socket-name=zygote / --enable-lazy-preload / --abi-list
        ...
        final boolean isPrimaryZygote = zygoteSocketName.equals(Zygote.PRIMARY_SOCKET_NAME);

        // ① 预加载：几千个类 + 资源 + 共享库 + HttpEngine/WebView（fork 之前做完，子进程白嫖）
        //    注意：preload 现在排在创建 ZygoteServer 之前（Android 12 是先建 server 再 preload）
        if (!enableLazyPreload) {
            preload(bootTimingsTraceLog);
        }

        // ② fork 前 GC 一次：把垃圾收掉，COW 才能真正省内存
        gcAndFinalize();

        Zygote.initNativeState(isPrimaryZygote);      // 初始化 native 侧（seccomp/USAP 状态等）
        ZygoteHooks.stopZygoteNoThreadCreation();

        // ③ 创建 ZygoteServer：注册 /dev/socket/zygote，等待 AMS 连接
        zygoteServer = new ZygoteServer(isPrimaryZygote);

        // ④ 核心：fork 出 system_server
        if (startSystemServer) {
            Runnable r = forkSystemServer(abiList, zygoteSocketName, zygoteServer);
            // r 非 null 说明当前是"子进程视角"，带出去执行（见第 3 节）
            if (r != null) {
                r.run();        // ← system_server 从这里"一去不回"
                return;
            }
        }

        Log.i(TAG, "Accepting command socket connections");
        // ⑤ 父进程（zygote 本体）：无限循环监听 socket，为 App 启动服务
        caller = zygoteServer.runSelectLoop(abiList);
    } catch (Throwable ex) {
        Log.e(TAG, "System zygote died with fatal exception", ex);
        throw ex;
    } finally {
        if (zygoteServer != null) { zygoteServer.closeServerSocket(); }
    }
    caller.run();
}

```

### main() 里的关键动作

| 步骤 | 调用                                                    | 做了什么                                                                                                                                                                                                                                                   | 为什么重要                                                                  |
|----|-------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|
| ⓪  | `startZygoteNoThreadCreation()` + `setpgid(0,0)`      | 禁止新建线程（fork 单线程铁律的保险丝）；zygote 自成一个进程组                                                                                                                                                                                                                  | 保证 fork 时单线程；进程组方便统一管理信号与 OOM                                          |
| ①  | `preload(bootTimingsTraceLog)`                        | `preloadClasses()`（读 `system/etc/preloaded-classes`）→ `cacheNonBootClasspathClassLoaders()` → `preloadResources()` → AppProcess HAL / 图形驱动 → `preloadSharedLibraries()` → `HttpEngine.preload()` → `prepareWebViewInZygote()` → `warmUpJcaProviders()` | 所有子进程共享这些预加载体，App 冷启动显著加速；支持 `--enable-lazy-preload` 推迟到首次 fork 前      |
| ②  | `gcAndFinalize()`                                     | fork 前触发 GC + finalize，把垃圾对象清掉                                                                                                                                                                                                                         | fork 是 COW：垃圾越少，父子进程共享的干净页面越多                                          |
| ③  | `Zygote.initNativeState()` + `new ZygoteServer(true)` | native 状态初始化后创建本地 ServerSocket，绑定 `/dev/socket/zygote`；可选初始化 USAP（未特化应用进程池）                                                                                                                                                                            | Zygote 对外服务的唯一入口，AMS 就是连这个 socket 请求 fork 的；main 分支上它排在 preload **之后** |
| ④  | `forkSystemServer(...)`                               | fork 出 system_server，子进程返回一个 `Runnable` 给 main 执行                                                                                                                                                                                                      | 本笔记主线，见第 3 节                                                           |

💡 preload 为什么必须在 fork 之前做？ 如果在 fork 之后做，每个子进程都要各自做一遍，预加载就没意义了；在 fork 之前做，父进程加载一次，之后所有 fork 出来的进程直接以**只读共享页**的方式复用，写入时才真正复制。

### 时序图① · Zygote 启动与 forkSystemServer 入口

<div class="dg-card dg-seq">
<div class="dg-head">initapp_processAndroidRuntimeZygoteInitZygoteServer</div>
<ol class="dg-steps">
<li><span class="dg-num">01</span><div class="dg-text">fork+exec app_process64native: startVm() + startReg() 注册 JNI</div></li>
<li><span class="dg-num">02</span><div class="dg-text">AndroidRuntime.start("ZygoteInit", ...)反射调用，Java 世界由此开始</div></li>
<li><span class="dg-num">03</span><div class="dg-text">ZygoteInit.main(argv)</div></li>
<li><span class="dg-num">04</span><div class="dg-text">startZygoteNoThreadCreation()setpgid(0,0)：fork 前禁新线程 + 自成进程组</div></li>
<li><span class="dg-num">05</span><div class="dg-text">preload()（先于建 ZygoteServer！）preloadClasses / Resources / SharedLibs /AppProcessHALs / HttpEngine / WebView</div></li>
<li><span class="dg-num">06</span><div class="dg-text">gcAndFinalize()fork 前清理内存，COW 更省</div></li>
<li><span class="dg-num">07</span><div class="dg-text">initNativeState + new ZygoteServer(true)注册 /dev/socket/zygote (+USAP 池)</div></li>
<li><span class="dg-num">08</span><div class="dg-text">forkSystemServer(...)→ 详见时序图②</div></li>
<li><span class="dg-num">09</span><div class="dg-text">runSelectLoop() 无限循环父进程：select 等 AMS 的 fork 请求fork 返回两次：子进程拿走 Runnable 一去不回；父进程继续 runSelectLoop() 守护 App 启动(zygote 死了，system_server 会陪着自杀 —— init.rc 里的 onrestart 联动)</div></li>
</ol></div>

图 1 · 从 init 到 ZygoteInit.main，再到 fork 出 system_server 的入口时序

## 03 forkSystemServer() —— fork 出 system_server

frameworks/base/core/java/com/android/internal/os/ZygoteInit.java

```java
private static Runnable forkSystemServer(String abiList, String socketName, ZygoteServer zygoteServer) {
    // ① capabilities 改为运行时计算：先列出需要的，再用 capget() 与容器实际可用求交
    long capabilities = (1L << CAP_IPC_LOCK) | (1L << CAP_KILL) | (1L << CAP_NET_ADMIN)

            | (1L << CAP_NET_BIND_SERVICE) | ... | (1L << CAP_BLOCK_SUSPEND);

    data = Os.capget(header);          // 容器场景会缺 capability，直接写死会启动失败
    capabilities &= (data[0].effective | data[1].effective << 32);

    // ② 硬编码 system_server 的启动参数（uid=1000 即 system 用户；gids 较 12 新增 3005、3012）

    String[] args = {
            "--setuid=1000",
            "--setgid=1000",
            "--setgroups=1001,1002,...,1024,1032,1065,3001,...,3005,3006,3007,3009,3010,3011,3012",
            "--capabilities=" + capabilities + "," + capabilities,
            "--nice-name=system_server",
            "--runtime-args",
            "--target-sdk-version=" + VMRuntime.SDK_VERSION_CUR_DEVELOPMENT,
            "com.android.server.SystemServer",      // ← system_server 的 main 在这里指定
    };

    int pid;
    try {
        // ③ 用 ZygoteCommandBuffer 解析参数（与 App fork 请求共用同一套解析器）
        ZygoteCommandBuffer commandBuffer = new ZygoteCommandBuffer(args);
        parsedArgs = ZygoteArguments.getInstance(commandBuffer);
        commandBuffer.close();
        Zygote.applyDebuggerSystemProperty(parsedArgs);
        Zygote.applyInvokeWithSystemProperty(parsedArgs);

        // ④ MTE 内存标签 / 指针标签 / GWP-ASan / profiling：按设备能力给 system_server 配置
        if (Zygote.nativeSupportsMemoryTagging()) {
            String mode = GetProperty("persist.arm64.memtag.system_server",
                                      默认 "async");   // system_server 默认 ASYNC MTE
            parsedArgs.mRuntimeFlags |= mode.equals("async") ? MEMORY_TAG_LEVEL_ASYNC : ...;
        } else if (Zygote.nativeSupportsTaggedPointers()) {
            parsedArgs.mRuntimeFlags |= Zygote.MEMORY_TAG_LEVEL_TBI;
        }
        parsedArgs.mRuntimeFlags |= Zygote.GWP_ASAN_LEVEL_LOTTERY;   // 抽签启用 GWP-Asan
        if (shouldProfileSystemServer()) parsedArgs.mRuntimeFlags |= Zygote.PROFILE_SYSTEM_SERVER;

        // ⑤ 调用 native 方法真正 fork
        pid = Zygote.forkSystemServer(          // → nativeForkSystemServer()
                parsedArgs.mUid, parsedArgs.mGid, parsedArgs.mGids,
                parsedArgs.mRuntimeFlags, null,
                parsedArgs.mPermittedCapabilities, parsedArgs.mEffectiveCapabilities);

    } catch (IllegalArgumentException ex) {
        throw new RuntimeException(ex);
    }

    // ⑥ pid == 0 表示当前处于 fork 出来的子进程
    if (pid == 0) {
        if (hasSecondZygote(abiList)) {
            waitForSecondaryZygote(socketName);   // 等 32 位 zygote 起来再走（改名自 waitForSecondaryServer）
        }
        closeServerSocket();        // 铁律②：子进程关掉继承来的 zygote socket
        return handleSystemServerProcess(parsedArgs);   // 一去不回
    }
    return null;    // 父进程返回 null，main() 继续跑 runSelectLoop
}

```

### handleSystemServerProcess() → RuntimeInit.zygoteInit()

子进程接下来做两件事：把运行环境收拾干净，然后把控制权交给 `RuntimeInit` 去反射调用 `SystemServer.main()`。

```java
private static Runnable handleSystemServerProcess(ZygoteArguments parsedArgs) {
    Os.umask(S_IRWXG | S_IRWXO);            // 0077：新文件默认仅属主可见
    if (parsedArgs.mNiceName != null) Process.setArgV0(parsedArgs.mNiceName);  // 进程名改成 system_server

    final String systemServerClasspath = Os.getenv("SYSTEMSERVERCLASSPATH");
    if (systemServerClasspath != null && shouldProfileSystemServer()) {
        prepareSystemServerProfile(...);      // userdebug/eng 上为 services.jar 采启动 profile
    }

    if (parsedArgs.mInvokeWith != null) { ... WrapperInit.execApplication(...); }  // wrapper 调试场景
    else {
        ClassLoader cl = getOrCreateSystemServerClassLoader();  // 为 services.jar 建独立 ClassLoader
        // 交给 ZygoteInit.zygoteInit：注意签名多了 disabledCompatChanges 和 classLoader
        return ZygoteInit.zygoteInit(parsedArgs.mTargetSdkVersion,
                parsedArgs.mDisabledCompatChanges, parsedArgs.mRemainingArgs, cl);
    }
}

```

```java
// ZygoteInit.java（main 分支）
public static Runnable zygoteInit(int targetSdkVersion, long[] disabledCompatChanges,
        String[] argv, ClassLoader classLoader) {
    RuntimeInit.redirectLogStreams();     // System.out/err → logcat
    RuntimeInit.commonInit();
    nativeZygoteInit();                    // ← 启动 Binder 线程池，system_server 能跑 Binder 全靠它
    return RuntimeInit.applicationInit(targetSdkVersion, disabledCompatChanges, argv, classLoader);
}

// RuntimeInit.java（main 分支）
protected static Runnable applicationInit(...) {
    nativeSetExitWithoutCleanup(true);
    VMRuntime.getRuntime().setTargetSdkVersion(targetSdkVersion);
    VMRuntime.getRuntime().setDisabledCompatChanges(disabledCompatChanges);
    final Arguments args = new Arguments(argv);
    return findStaticMain(args.startClass, args.startArgs, classLoader);
}

protected static Runnable findStaticMain(String className, String[] argv, ClassLoader classLoader) {
    Class<?> cl = Class.forName(className, true, classLoader);  // "com.android.server.SystemServer"
    Method m = cl.getMethod("main", String[].class);           // 取 public static main(String[])
    return new MethodAndArgsCaller(m, argv);   // 注意：是 return，不是 throw（见下方说明）
}

static class MethodAndArgsCaller implements Runnable {
    public void run() {
        mMethod.invoke(null, new Object[] { mArgs });   // 真正执行 SystemServer.main(args)
    }
}
```

💡 MethodAndArgsCaller：历史上借"抛异常"清栈，如今只是普通返回值 早期 AOSP 里 `findStaticMain` 是 `throw new MethodAndArgsCaller(...)`（它曾是 RuntimeException 子类），借 `ZygoteInit.main()` 的 catch 接住来完成**栈展开**，让 `SystemServer.main()` 成为子进程调用栈的最底层帧，crash 堆栈干净可读。现在的实现已经改成**普通 `return`** ：Runnable 沿 handleSystemServerProcess → forkSystemServer 一路返回到 `ZygoteInit.main()`，由 `r.run()` 在 main() 的栈底执行——效果一样（Zygote 侧帧自然弹出），还省了异常开销。注意 AOSP 源码 `findStaticMain` 上方那段 "This throw gets caught in ZygoteInit.main()" 的注释是**历史遗留、已过时**，别被它带偏。

### 时序图② · forkSystemServer 完整调用链

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">ZygoteInitZygote (native)RuntimeInitSystemServer拼装启动参数uid=1000, gid=1000, capabilities,niceName="system_server", 类名 SystemServer② Zygote.forkSystemServer(args)</div>
<div class="dg-down">↓</div>
<div class="dg-node">nativeForkSystemServer()③ native 层ZygoteHooks.preFork(检查单线程)</div>
<div class="dg-down">↓</div>
<div class="dg-node">ForkAndSpecializeCommon(fork)</div>
<div class="dg-down">↓</div>
<div class="dg-node">postForkCommon④ 返回 pid子进程分支 pid == 0⑤ handleSystemServerProcess()umask 0077 / setArgV0("system_server") /closeServerSocket()（关掉继承的 zygote socket）⑥ RuntimeInit.zygoteInit(targetSdk, argv, null)⑦ nativeZygoteInit()启动 Binder 线程池⑧ applicationInit</div>
<div class="dg-down">↓</div>
<div class="dg-node">findStaticMainClass.forName("com.android.server.SystemServer")getMethod("main")⑨ return MethodAndArgsCaller（沿返回值层层 return，回到 main() 的栈底执行）⑩ caller.run()</div>
<div class="dg-down">↓</div>
<div class="dg-node">反射执行 SystemServer.main(null)⑪ new SystemServer().run()</div>
<div class="dg-down">↓</div>
<div class="dg-node">见时序图③</div>
</div>
</div>

图 2 · forkSystemServer 的完整调用链：native fork → 环境收拾 → Binder 线程池 → 反射进 SystemServer.main

## 04 SystemServer.run() —— 系统服务的总装车间

frameworks/base/services/java/com/android/server/SystemServer.java

```java
public static void main(String[] args) {
    new SystemServer().run();
}

public SystemServer() {                 // 构造器先记快照：软重启次数、起始时间
    mStartCount = SystemProperties.getInt(SYSPROP_START_COUNT, 0) + 1;
    mRuntimeRestart = mStartCount > 1;   // >1 说明是 runtime restart（软重启）
}

private void run() {
    TimingsTraceAndSlog t = new TimingsTraceAndSlog();
    try {
        // ① 把启动信息写进 sys.system_server.start_* 属性 + EventLog；初始化时区
        SystemTimeZone.initializeTimeZoneSettingsIfRequired();

        // ② Binder / SQLite / Parcel 全局策略：禁阻塞调用、defuse Bundle、提高 Binder 线程上限
        Binder.setWarnOnBlocking(true);
        BinderInternal.disableBackgroundScheduling(true);
        BinderInternal.setMaxThreads(sMaxBinderThreads);

        // ③ 主线程：前台优先级 + 消息队列（带慢消息/慢投递阈值日志）
        Process.setThreadPriority(Process.THREAD_PRIORITY_FOREGROUND);
        Looper.prepareMainLooper();
        Looper.getMainLooper().setSlowLogThresholdMs(SLOW_DISPATCH_THRESHOLD_MS, SLOW_DELIVERY_THRESHOLD_MS);

        // ④ 初始化任务线程池 + dumper（新增 system_server_dumper 服务）
        SystemServerInitThreadPool tp = SystemServerInitThreadPool.start();
        if (android.server.Flags.earlySystemConfigInit()) {
            startSystemConfigInit(t);      // SystemConfig 解析提前并行做
        }

        // ⑤ 加载 JNI：framework 服务相关的 native 能力全在这个 so 里
        System.loadLibrary("android_servers");

        performPendingShutdown();          // 上次没关干净就直接重启

        // ⑥ 创建 system_server 专属的 Context（ActivityThread.systemMain()）+ mainline 模块初始化
        createSystemContext();
        ActivityThread.initializeMainlineModules();
        ServiceManager.addService("system_server_dumper", mDumper);

        // ⑦ 服务管理器：统一管理所有 SystemService 的生命周期
        mSystemServiceManager = new SystemServiceManager(mSystemContext);
        mSystemServiceManager.setStartInfo(mRuntimeRestart, ...);
        LocalServices.addService(SystemServiceManager.class, mSystemServiceManager);

        // ⑧ 四大阶段，依次拉起全部服务（main 分支新增 startApexServices）
        t.traceBegin("StartBootstrapServices");
        startBootstrapServices(t);      // Watchdog → Installer → AMS → PMS ...
        t.traceBegin("StartCoreServices");
        startCoreServices(t);           // BatteryService / UsageStatsService / WebViewUpdate
        t.traceBegin("StartOtherServices");
        startOtherServices(t);          // WMS、IMS、蓝牙、网络…… 100+ 个
        t.traceBegin("StartApexServices");
        startApexServices(t);           // mainline 模块声明的系统服务，之后 sealStartedServices()

        updateWatchdogTimeout(t);
        ...
        // ⑨ 进入消息循环：main 线程永不返回
        Looper.loop();
        throw new RuntimeException("Main thread loop unexpectedly exited");
    } catch (Throwable ex) {
        Slog.e(TAG, "Failure starting system services", ex);
        throw ex;                       // 直接上抛 → 进程崩溃 → zygote/init 联动整机重启
    }
}

```

### 四大启动阶段

| 阶段                           | 典型服务（按启动顺序）                                                                                                                                                                                                         | 要点                                                                                        |
|------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| `startBootstrapServices` 最关键 | `Watchdog`（最先启动，尽早发现死锁）→ `PlatformCompat` → `Installer` → `ActivityManagerService`（通过 `Lifecycle` 由 SSM 启动）→ `PowerManagerService` → `DisplayManagerService` → `PackageManagerService` → `UserManagerService` → ... | 互相依赖的"地基"服务。AMS 在这里被创建并 `setSystemProcess()`；PMS 扫描所有 apk；每个服务走 `SystemService.onStart()` |
| `startCoreServices`          | `BatteryService` → `UsageStatsService` → `WebViewUpdateService`                                                                                                                                                     | 不依赖前序服务、但被广泛使用的核心服务                                                                       |
| `startOtherServices`         | `InputManagerService` → `WindowManagerService` → `BluetoothService` → `NetworkManagementService` → `AudioService` → ...（100+）                                                                                       | 主体服务；结尾 `AMS.systemReady()` 后逐个回调各服务的 `systemReady()`                                     |
| `startApexServices` main 新增  | 从 `ApexManager.getApexSystemServices()` 读出 mainline 模块（APEX）清单里声明的系统服务，逐个 `startService / startServiceFromJar`                                                                                                      | 模块化改造的落点：APEX 里的服务与平台服务同一套生命周期管理；启动完调用 `sealStartedServices()`，之后不允许再起服务                  |

💡 服务的统一生命周期 所有服务大多包装成 `SystemService` 子类，经 `mSystemServiceManager.startService(XxxService.Lifecycle.class)` 创建：构造 → `onStart()` → 全部就绪后 `onBootPhase(PHASE_xxx)` → `systemReady()`。Binder 实体最后通过 `ServiceManager.addService(name, binder)` 注册，客户端才能 `getSystemService` 拿到。

### 时序图③ · SystemServer.run() 内部时序

<div class="dg-card dg-seq">
<div class="dg-head">SystemServer.runActivityThreadSystemServiceManagerServiceManager</div>
<ol class="dg-steps">
<li><span class="dg-num">01</span><div class="dg-text">启动前准备时钟校验 / VM 调优(堆利用率 0.8)主线程优先级 FOREGROUND</div></li>
<li><span class="dg-num">02</span><div class="dg-text">Looper.prepareMainLooper()</div></li>
<li><span class="dg-num">03</span><div class="dg-text">System.loadLibrary("android_servers")</div></li>
<li><span class="dg-num">04</span><div class="dg-text">ActivityThread.systemMain()mSystemContext / mSystemUiContext</div></li>
<li><span class="dg-num">05</span><div class="dg-text">new SystemServiceManager(ctx)+ LocalServices 注册startBootstrapServices</div></li>
<li><span class="dg-num">06</span><div class="dg-text">startService(Lifecycle)：AMS、PowerMS、PMS…</div></li>
<li><span class="dg-num">07</span><div class="dg-text">addService(name, binder)服务注册进 Binder 大总管startCoreServicesstartOtherServices（100+）+ startApexServices</div></li>
<li><span class="dg-num">08</span><div class="dg-text">AMS.systemReady() → 逐个回调service.systemReady()（boot phase 收尾）</div></li>
<li><span class="dg-num">09</span><div class="dg-text">Looper.loop()主线程进入消息循环，永不返回任何阶段抛异常 → run() 直接上抛 → system_server 崩溃 → zygote 检测到后自杀 → init 重启 zygote → 整机软重启这就是为什么 framework 层的服务 crash 常常表现为"手机重启"</div></li>
</ol></div>

图 3 · SystemServer.run() 内部时序：准备环境 → 创建 Context → 三阶段拉起服务 → Looper.loop() 常驻

## 05 关键问答（面试高频）

Q1：为什么 system_server 要由 zygote fork，而不是 init 直接拉起？

A：① fork 自带预加载体：system_server 能直接继承 Zygote 已加载的类与资源，启动更快、内存更省；② 体系一致性——AMS 之后要 fork 所有 App 进程，父子"同源"（同为 zygote 的孩子）才能保证 Art heap 布局与 IPC 行为一致；③ 生命周期联动方便：zygote 挂了可以连带重启 system_server，实现软重启。

Q2：`MethodAndArgsCaller` 那套"Runnable 一路 return"是怎么回事？以前不是说抛异常清栈吗？

A：老实现（~Android 10 及更早）确实用 `throw new MethodAndArgsCaller(...)` 借异常栈展开丢弃 Zygote 侧的调用栈帧，让 `SystemServer.main()` 成为栈底、crash 堆栈干净。现在的实现改成**普通返回值**：Runnable 沿 `handleSystemServerProcess → forkSystemServer → ZygoteInit.main` 层层 return，最后在 main() 里 `r.run()` ——此时 main() 本来就是栈底，效果相同还省了异常开销。注意 `findStaticMain` 上方那段 "This throw gets caught in ZygoteInit.main()" 注释已经过时，源码实际是 `return`。

Q3：为什么 fork 前要求单线程？子进程为什么要 closeServerSocket？

A：fork 只保留调用者线程，其他线程直接"蒸发"——若 fork 前有多线程，子进程里可能持有永远无法释放的锁（持锁线程消失了），直接死锁，所以 native 层 `ZygoteHooks.preFork` 会等待线程收束。子进程继承的 zygote socket fd 如果不关，system_server 会误以为自己是 zygote、也可能干扰 socket 的生命周期管理，必须立刻关掉。

Q4：preload 到底预加载了什么？为什么 fork 前 `gcAndFinalize()`？

A：`preloadClasses`（`/system/etc/preloaded-classes`，约几千个类）、`cacheNonBootClasspathClassLoaders`、`preloadResources`（framework drawable/color/layout 等）、AppProcess HAL 与图形驱动预载、`preloadSharedLibraries`（`libandroid.so` 等）、字体与 ICU 数据，新版本还加了 `HttpEngine.preload()`、`WebViewFactory.prepareWebViewInZygote()` 和 `warmUpJcaProviders()`。fork 前把垃圾对象 GC 掉并 finalize，是为了让 COW 共享的页面尽量"干净"——垃圾留着会被子进程复制或污染共享页，白白浪费内存。

Q5：Binder 线程池是什么时候起来的？

A：就在 `RuntimeInit.zygoteInit() → nativeZygoteInit()`，native 层 `onZygoteInit()` 会 `sp<>(new ProcessState())->self()->startThreadPool()`。所以 system_server 一出生就具备 Binder 通信能力，AMS 等服务可以直接注册到 ServiceManager。

Q6：system_server 起完后线程在干嘛？它退出了会怎样？

A：`Looper.loop()` 常驻主线程处理消息。一旦 run() 抛异常走 `System.exit(1)`：init 监测到 `system_server` 退出 → 触发 `onrestart` 重启 zygote → 整个 Java 世界重建，即"软重启"（锁屏回到开机动画）。

## 06 调试与延伸

### 自己走一遍的姿势

- **源码入口**：

  - `frameworks/base/core/java/com/android/internal/os/ZygoteInit.java`
  - `frameworks/base/core/java/com/android/internal/os/RuntimeInit.java`
  - `frameworks/base/core/java/com/android/internal/os/ZygoteServer.java`
  - `frameworks/base/core/java/com/android/internal/os/Zygote.java`（native 桥）
  - `frameworks/base/core/jni/com_android_internal_os_Zygote.cpp`（fork 的真身）
  - `frameworks/base/services/java/com/android/server/SystemServer.java`
  - `frameworks/base/core/java/com/android/server/SystemServiceManager.java`
- **真机验证**：`adb shell ps -A | grep -E "zygote|system_server"`，可以看到 `zygote64 / zygote / system_server`，且 system_server 的 ppid 就是 zygote。
- **看启动耗时**：`adb shell dumpsys system | grep -A5 "SystemServer timing"`，配合 `perfetto` 抓 `binder` 与 `SystemServer timing` trace。
- **模拟 system_server 崩溃**：`adb shell am crash system_server`（或 `kill` 对应 pid），观察整机软重启流程。

### 延伸阅读方向

- `runSelectLoop`：zygote 如何处理 AMS 的 `Process.start` 请求、USAP 进程池如何优化启动速度；
- `nativeForkAndSpecialize`：普通 App fork 时 uid/gid/seccomp/mount namespace 的特化流程；
- `SystemServiceManager` 与 boot phase（`PHASE_WAIT_FOR_DEFAULT_DISPLAY → PHASE_BOOT_COMPLETED`）的状态机；
- 64/32 位双 zygote（`zygote64_32`）的协作与 `waitForSecondaryZygote`。

📌 一图流总结（背下来） init fork+exec app_process → AppRuntime 启动 ART → 反射进 **ZygoteInit.main** → 禁新线程 + setpgid → **preload**（先于建 socket！）→ gcAndFinalize → initNativeState → **new ZygoteServer** → **forkSystemServer**（capget 算 capabilities，native fork，子进程关 socket）→ handleSystemServerProcess（setArgV0 + 建 ClassLoader）→ **zygoteInit**（起 Binder 线程池 + 反射找 main）→ MethodAndArgsCaller.run → **SystemServer.run**（prepareLooper → load android_servers → 建 Context → Bootstrap/Core/Other/**Apex** 四阶段拉服务 → Looper.loop 常驻）。父进程则一直 **runSelectLoop**，继续当所有 App 的"生母"。
{% endraw %}
