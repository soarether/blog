---
title: "App 进程启动全链路源码走读"
date: 2026-12-23 08:05:00 +0800
layout: post
toc: true
description: "ProcessList.startProcessLocked → Process.start → ZygoteProcess.start → Zygote forkAndSpeci…"
categories: [Framework]
tags: [Knowledge, Android, Framework]
permalink: /kb/framework/03-app-process-startup-study-notes/
---
{% raw %}

# App 进程启动全链路源码走读

ProcessList.startProcessLocked() → Process.start() → ZygoteProcess.start() → Zygote forkAndSpecialize → ActivityThread.main() → AMS.attachApplication() → handleBindApplication()　·　基于 AOSP `main` 分支（2026-11 快照），代码有删减、行号以实际源码为准

相对经典（Android 9/10）认识的几个变化（2026-11 main 分支） ① `ZygoteProcess` 已从 `android.internal.os` 移到 **`android.os`** 包（`core/java/android/os/ZygoteProcess.java`），`Process.start()` 直接持有单例 `ZYGOTE_PROCESS`。

② 请求下发不再是 `ProcessList.startProcessLocked()` 一把梭：拆成 **记账（startProcessLocked）→ handleProcessStart → startProcess（真正走 zygote）→ handleProcessStartedLocked（拿 pid 回填）**，超时重试逻辑独立。
③ **启动超时拆成两级**：`PROC_START_TIMEOUT`（10s，进程没 attach）与新增的 `BIND_APPLICATION_TIMEOUT`（15s，attach 了但 bindApplication 没完成，且分 soft/hard 两个阶段，hard 直接走 `appNotResponding` 记 *App Start ANR*）。
④ zygote 侧常规 App 分支默认走 **`Zygote.forkSimpleApps()`** （连续 fork 多条命令 + USAP 补池），老的 `forkAndSpecialize()` 保留给 invoke-with、子 zygote、非 system uid 请求等场景。
⑤ `attachApplication` 拆出 **`finishAttachApplicationInner()`** ：activity/service/broadcast 的"补投递"挪到 bindApplication 完成之后统一调度。

## 00 全链路鸟瞰

一句话总览 App 进程不是 `exec` 出来的，而是 system_server 通过本地 socket 向 zygote 发一条文本命令，zygote **fork 自己**并在子进程里"特化"（改 uid/gid、挂 seccomp、关继承 fd），子进程从 `android.app.ActivityThread.main()` 继续跑，再反向 Binder `attachApplication` 回 system_server 完成"户口登记"，最后 AMS 把积压的 activity / service / broadcast 一次性投递给新进程。

<div class="dg-card dg-seq">
<div class="dg-head">AMSsystem_serverZygoteProcesssystem_server 内zygoteZygoteServerApp 子进程fork 出来的新进程ActivityThread子进程主线程</div>
<ol class="dg-steps">
<li><span class="dg-num">01</span><div class="dg-text">请求</div></li>
<li><span class="dg-num">02</span><div class="dg-text">fork 与特化</div></li>
<li><span class="dg-num">03</span><div class="dg-text">绑定与调度startProcessLocked() → startProcess()写 /dev/socket/zygote：argc + 参数文本runSelectLoop() poll 唤醒 → processCommand()fork()：一次调用，父子各返回一次entryPoint = android.app.ActivityThread特化：setuid/gid · seccomp · 关 zygote fd特化 + prepareMainLooper()attach(false) → attachApplication(mAppThread, startSeq)thread.bindApplication(processName, appInfo, providers, …)handleBindApplication()finishAttach：scheduleLaunchActivity() 拉起首个 Activityzygote 本身只回写 pid 给 system_server，此后不再参与该进程的生命周期</div></li>
</ol></div>

图 0 · App 进程启动全链路：请求（蓝）→ fork 与特化（绿/橙）→ 反向 Binder 绑定（红）→ 组件调度

### 四个阶段

| 阶段        | 发生位置                | 关键函数                                                                                        | 一句话职责                                                    |
|-----------|---------------------|---------------------------------------------------------------------------------------------|----------------------------------------------------------|
| ① 请求      | system_server       | `ProcessList.startProcessLocked` → `Process.start` → `ZygoteProcess.start`                  | 定稿 uid/gids/进程名，组装参数写 zygote socket，阻塞等 pid              |
| ② fork 特化 | zygote → 子进程        | `ZygoteServer.runSelectLoop` → `processCommand` → `forkAndSpecialize`/`forkSimpleApps`      | fork 自身，子进程改 uid/gid、selinux 上下文、seccomp、关继承 fd          |
| ③ 入口绑定    | 子进程 ↔ system_server | `ActivityThread.main` → `attach(false)` → `AMS.attachApplicationLocked` → `bindApplication` | 建 Looper、反向 Binder 登记户口、创建 LoadedApk/Context/Application |
| ④ 组件调度    | system_server → 子进程 | `finishAttachApplicationInner` → `scheduleLaunchActivity` 等                                 | 把启动该进程期间积压的 activity/service/broadcast/backup 投递进来       |

## 01 请求侧：AMS → ZygoteProcess

一切从 `startProcessLocked()` 开始。AMS 侧先做"记账"：确定 uid、gids、进程名，并写死本次 fork 的入口类：

services/core/java/com/android/server/am/ProcessList.java · startProcessLocked()

```java
// ProcessRecord 的信息全部定稿后，决定"新进程里第一个跑哪个类的哪个 main"
final String entryPoint = "android.app.ActivityThread";
return startProcessLocked(hostingRecord, entryPoint, app, uid, gids,
        runtimeFlags, mountExternal, seInfo, requiredAbi, instructionSet, invokeWith, startTime);
```

注意 `entryPoint` 是一个**字符串**而不是 Class 引用——因为真正使用它的是 zygote 子进程里的 `RuntimeInit` 反射逻辑，system_server 与子进程之间只通过 socket 文本传参。

几层重载之后来到真正的 `startProcess()`（私有版），它决定走哪种 zygote：

services/core/java/com/android/server/am/ProcessList.java · startProcess()（片段）

```java
final Process.ProcessStartResult startResult;
boolean regularZygote = false;
if (hostingRecord.usesWebviewZygote()) {
    // WebView 渲染进程：走 webview zygote（已预加载 WebView 库）
    startResult = startWebView(entryPoint, app.processName, uid, uid, gids, ...);
} else if (hostingRecord.usesAppZygote()) {

    // App Zygote：为同一 (uid, processName) 常驻的二级 zygote
    final AppZygote appZygote = createAppZygoteForProcessIfNeeded(app);
    startResult = appZygote.getProcess().start(entryPoint, app.processName, uid, uid, gids, ...);
} else {
    regularZygote = true;
    startResult = Process.start(entryPoint,
            app.processName, uid, uid, gids, runtimeFlags, mountExternal,
            app.info.targetSdkVersion, seInfo, requiredAbi, instructionSet,
            app.info.dataDir, invokeWith, app.info.packageName, zygotePolicyFlags,
            isTopApp, app.getDisabledCompatChanges(), pkgDataInfoMap,
            allowlistedAppDataInfoMap, bindMountAppsData, bindMountAppStorageDirs,
            bindOverrideSysprops,
            new String[]{PROC_START_SEQ_IDENT + app.getStartSeq()});
}
```

三个分支对应三种"孵化器"：普通 App 走主 zygote；WebView 走 webview_zygote；**App Zygote**（`android:useAppZygote`，主要用于 isolated 服务批量孵化）走常驻二级 zygote。尾部附加的 `seq=xxx` 参数是 startSeq，新进程会在 `ActivityThread.main()` 里原样读出来，attach 时带回去对账。

core/java/android/os/Process.java · start()

```java
public static ProcessStartResult start(@NonNull final String processClass,
                                       @Nullable final String niceName,
                                       int uid, int gid, @Nullable int[] gids,
                                       int runtimeFlags, int mountExternal,
                                       int targetSdkVersion, @Nullable String seInfo,
                                       @NonNull String abi, @Nullable String instructionSet,
                                       @Nullable String appDataDir, @Nullable String invokeWith,
                                       @Nullable String packageName, int zygotePolicyFlags,
                                       boolean isTopApp, @Nullable long[] disabledCompatChanges,

                                       ...) {
    return ZYGOTE_PROCESS.start(processClass, niceName, uid, gid, gids,
                runtimeFlags, mountExternal, targetSdkVersion, seInfo,
                abi, instructionSet, appDataDir, invokeWith, packageName,
                zygotePolicyFlags, isTopApp, disabledCompatChanges,
                pkgDataInfoMap, whitelistedDataInfoMap, bindMountAppsData,
                bindMountAppStorageDirs, bindMountSystemOverrides, zygoteArgs);
}
```

`Process.start()` 只是转手给单例 `ZYGOTE_PROCESS`（即 `android.os.ZygoteProcess`，注意不是老的 `android.internal.os` 包）。后者负责 socket 协议：

core/java/android/os/ZygoteProcess.java · start()（片段）

```java
public final Process.ProcessStartResult start(@NonNull final String processClass, ...) {
    // 低频地（最小间隔重读）同步 USAP 池开关给 zygote
    if (fetchUsapPoolEnabledPropWithMinInterval()) {
        informZygotesOfUsapPoolStatus();
    }

    try {
        return startViaZygote(processClass, niceName, uid, gid, gids,
                runtimeFlags, mountExternal, targetSdkVersion, seInfo,
                abi, instructionSet, appDataDir, invokeWith, /*startChildZygote=*/ false,
                packageName, zygotePolicyFlags, isTopApp, disabledCompatChanges,
                pkgDataInfoMap, allowlistedDataInfoList, bindMountAppsData,
                bindMountAppStorageDirs, bindOverrideSysprops, zygoteArgs);
    } catch (ZygoteStartFailedEx ex) {
        throw new RuntimeException("Starting VM process through Zygote failed", ex);
    }
}

```

`startViaZygote()` 把所有参数拼成 `--runtime-flags=…`、`--setuid=…` 这样的命令行数组，然后交给协议收发函数：

core/java/android/os/ZygoteProcess.java · zygoteSendArgsAndGetResult()（片段）

```java
private Process.ProcessStartResult zygoteSendArgsAndGetResult(
        ZygoteState zygoteState, int zygotePolicyFlags, @NonNull ArrayList<String> args) {
    // 先校验参数合法性（不允许换行/回车/\\0，避免注入破坏文本协议）
    for (String arg : args) {
        if (arg.indexOf('\\n') >= 0) { throw new ZygoteStartFailedEx("Embedded newlines not allowed"); }
        ...
    }

    // 线格式：先参数个数，再逐行参数
    String msgStr = args.size() + "\\n" + String.join("\\n", args) + "\\n";

    if (shouldAttemptUsapLaunch(zygotePolicyFlags, args)) {
        try {
            return attemptUsapSendArgsAndGetResult(zygoteState, msgStr);
        } catch (IOException ex) {
            // USAP 通道 IO 异常则降级走普通 zygote fork
        }
    }
    return attemptZygoteSendArgsAndGetResult(zygoteState, msgStr);
}

```

普通通道 `attemptZygoteSendArgsAndGetResult()` 把整条消息写进 socket 后**阻塞在 `readInt()`** 等子进程 pid：

core/java/android/os/ZygoteProcess.java · attemptZygoteSendArgsAndGetResult()（片段）

```java
zygoteWriter.write(msgStr);
zygoteWriter.flush();
Process.ProcessStartResult result = new Process.ProcessStartResult();
result.pid = zygoteInputStream.readInt();          // zygote 回写：子 pid，失败 -1
result.usingWrapper = zygoteInputStream.readBoolean();
if (result.pid < 0) { throw new ZygoteStartFailedEx("fork() failed"); }

```

为什么是 fork + specialize，而不是 fork + exec（或直接 exec）？ ① **启动速度**：zygote 在开机时已经 preload 了 framework 绝大部分类、资源和 ART 运行时数据结构，fork 出的子进程通过写时复制（COW）**直接继承这些"热"状态**，不需要重新解析 dex、初始化 ART、加载系统资源——冷启动一个 app 进程可以快一个数量级。
② **内存共享**：所有 App 进程与 zygote 共享同一份 framework 类/资源的物理页（dirty pages 也是共享的），fork 后立刻 exec 会把这些页全部变成私有、白白多耗几十 MB/进程。
③ **安全模型依旧成立**："特化"（specialize）是在 fork 之后、进入应用代码之前，由 zygote（root）一次性完成 setuid/setgid、selinux 上下文切换（seInfo）、seccomp 过滤器安装、关闭继承 fd 等降权动作，之后子进程再执行 `ActivityThread.main()`，应用代码跑起来时已经是受限 uid，**不存在"以 root 跑过应用代码"的窗口**。
所以 `specialize` 的本质是：**fork 复制"热"进程映像 + exec 式的降权重置，但换来的地址空间不换**。

### 时序图①：从 AMS 到子进程入口

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">AMSZygoteProcesszygoteApp 子进程Process.start(entryPoint, uid, gids, …)startViaZygote()：组装 --setuid/--setgid/… 参数写 socket："argc\\n--setuid=10xxx\\n…"；阻塞读 pidrunSelectLoop() poll 返回</div>
<div class="dg-down">↓</div>
<div class="dg-node">processCommand()常规路径：Zygote.forkSimpleApps()（连续 fork）兜底路径：Zygote.forkAndSpecialize()fork() 返回两次：父拿 pid，子 pid==0native 特化：setuid · seInfo · seccomp · 关 fd子进程特化closeSocket() · 双端 zygote fd 已被 dup2 成 /dev/nullhandleChildProc()：清尾zygoteInit()</div>
<div class="dg-down">↓</div>
<div class="dg-node">RuntimeInit 反射 findStaticMain()（父进程）回写子 pid</div>
<div class="dg-down">↓</div>
<div class="dg-node">readInt() 解除阻塞ProcessStartResult{pid}</div>
<div class="dg-down">↓</div>
<div class="dg-node">handleProcessStartedLocked 回填 ProcessRecord返回 Runnable</div>
<div class="dg-down">↓</div>
<div class="dg-node">caller.run()沿调用栈返回到 ZygoteInit.main() 后才执行</div>
<div class="dg-down">↓</div>
<div class="dg-node">ActivityThread.main()</div>
</div>
</div>

图 1 · 请求侧完整链路：注意"Runnable 一路 return 到 ZygoteInit.main 再 run()"的设计——子进程不会在 fork 现场执行应用代码

## 02 Zygote 侧：select 循环与特化 fork

zygote 在 `ZygoteInit.main()` 完成 preload 后进入死循环，核心是 `ZygoteServer.runSelectLoop()`：用 `poll()` 同时盯着 **zygote 命令 socket**、**USAP 事件 fd 与 USAP 管道**：

core/java/com/android/internal/os/ZygoteServer.java · runSelectLoop()（片段）

```java
Runnable runSelectLoop(String abiList) {
    ArrayList<FileDescriptor> socketFDs = new ArrayList<>();
    ArrayList<ZygoteConnection> peers = new ArrayList<>();
    socketFDs.add(mZygoteSocket.getFileDescriptor());   // index 0：命令 socket
    peers.add(null);

    while (true) {
      // 为 USAP 池额外分配 poll 槽位：事件 fd + 每个未占用 USAP 的管道读端
      if (mUsapPoolEnabled) {
          usapPipeFDs = Zygote.getUsapPipeFDs();
          pollFDs = new StructPollfd[socketFDs.size() + 1 + usapPipeFDs.length];
      } else { ... }

      // 注释原文：USAP 池管道/事件 fd 必须先于 session、server socket 处理，
      // 以保证处理 denylist 之类的请求时池计数是准确的
      int pollReturnValue = Os.poll(pollFDs, pollTimeoutMs);
      ... // 有 POLLIN → newPeer 接连命令、或 USAP 管道可读 → 取回已特化 pid 补记账
    }
}

```

命令 socket 有数据时，创建 `ZygoteConnection` 并调用 `processCommand()`：

core/java/com/android/internal/os/ZygoteConnection.java · processCommand()（片段）

```java
Runnable processCommand(ZygoteServer zygoteServer, boolean multipleOK) {
    try (ZygoteCommandBuffer argBuffer = new ZygoteCommandBuffer(mSocket)) {
      while (true) {
        parsedArgs = ZygoteArguments.getInstance(argBuffer);   // 解析 --setuid 等
        ...
        // 原注释：为避免 fd 泄漏给子进程，native 代码必须在子进程从 zygote-root
        // 降权到应用 uid 之前，关掉两个 zygote socket fd —— 实现是 dup2(/dev/null)

        int[] fdsToClose = { -1, -1 };
        fd = mSocket.getFileDescriptor();          // fd[0]：本连接 session socket
        zygoteFd = zygoteServer.getZygoteSocketFileDescriptor();  // fd[1]：监听 socket
        ...
        if (parsedArgs.mInvokeWith != null || parsedArgs.mStartChildZygote

                || !multipleOK || peer.getUid() != Process.SYSTEM_UID) {

            // 兜底路径：invoke-with、起子 zygote、非 system uid 请求……
            pid = Zygote.forkAndSpecialize(parsedArgs.mUid, parsedArgs.mGid,
                    parsedArgs.mGids, parsedArgs.mRuntimeFlags, rlimits,
                    parsedArgs.mMountExternal, parsedArgs.mSeInfo, parsedArgs.mNiceName,
                    fdsToClose, fdsToIgnore, parsedArgs.mStartChildZygote, ...);

            if (pid == 0) {                       // —— 子进程
                zygoteServer.setForkChild();
                zygoteServer.closeServerSocket();  // Java 层再关一次 LocalSocket 对象
                return handleChildProc(parsedArgs, childPipeFd, parsedArgs.mStartChildZygote);
            } else {                              // —— 父进程（zygote）
                handleParentProc(pid, serverPipeFd);  // 把 pid 写回 socket
                return null;                      // zygote 继续循环
            }
        } else {

            // 常规路径：system uid + 可连续处理 → 一次 native 调用 fork 多条命令
            Runnable result = Zygote.forkSimpleApps(argBuffer,
                    zygoteServer.getZygoteSocketFileDescriptor(),
                    peer.getUid(), Zygote.minChildUid(peer), parsedArgs.mNiceName);
            ...
        }
      }
    }
}

```

fork 后父子分岔：父进程（zygote）把 pid 写回 socket 后返回 `null`，继续 select 循环；子进程返回的 `Runnable` 一路 return 到 `ZygoteInit.main()` 才执行——这样**子进程不会带着半个 processCommand 栈帧去跑应用代码**：

core/java/com/android/internal/os/ZygoteInit.java · main() 尾部 / ZygoteConnection · handleChildProc()

```java
// ZygoteInit.main()
caller = zygoteServer.runSelectLoop(abiList);   // 子进程在这里"提前返回"
...
if (caller != null) {
    caller.run();                               // → ActivityThread.main(String[] args)
}

// handleChildProc()：native 层已把两个 zygote fd dup2 成 /dev/null
closeSocket();
Zygote.setAppProcessName(parsedArgs, TAG);
...
return ZygoteInit.zygoteInit(parsedArgs.mTargetSdkVersion,
        parsedArgs.mDisabledCompatChanges,
        parsedArgs.mRemainingArgs, null /* classLoader */);
        // zygoteInit → RuntimeInit.applicationInit → findStaticMain("android.app.ActivityThread")

```

forkAndSpecialize（App）与 forkSystemServer 的关键区别 ① **降权目标不同**：App 侧 specialize 把进程切到 apk 的 uid/gid + 补充组，并按 `seInfo` 切换 selinux 上下文（`platform_app`/`untrusted_app` 等）；system_server 固定 uid 1000 且保留较完整 capabilities（main 分支上 capabilities 改为运行时 `capget()` 计算）。
② **seccomp**：App 子进程在 specialize 阶段安装 **app seccomp 过滤器**（按 targetSdk 选策略），system_server 走的是 init 阶段按 `system_server` 类型的策略，不在 forkSystemServer 里装 app 级过滤器。
③ **mount namespace**：App 侧按 `mountExternal` 建独立 mount ns，做外部存储 emulated 视图与 App 数据目录 bind-mount 隔离（`pkgDataInfoMap` 等）；system_server 与 zygote 共享根视图，不需要这些。
④ **继承 fd 的处理**：App fork 前显式收集 `fdsToClose`（session socket + 监听 socket），native specialize 里在降权前 **dup2 成 /dev/null**，保证新 App 进程拿不到 zygote 通信通道；forkSystemServer 场景里子进程反而要接管系统的核心 Binder 等通道。
⑤ main 分支上 forkSystemServer 还有额外的 MTE 内存标签、GWP-ASan 抽签、profiling 支持，而这些对 App fork 由 `runtimeFlags` 里逐项 bit 控制。

### USAP：非特化 App 进程池

`USAP`（Unspecialized App Process）是 zygote **提前 fork 出来、尚未特化的"半成品"进程池**。收到启动请求时若命中策略，system_server 不再让 zygote 现场fork，而是通过 USAP 的 session socket 把参数塞给池里某个现成进程，省掉 fork 的耗时：

core/java/android/os/ZygoteProcess.java · shouldAttemptUsapLaunch()

```java
private static boolean policySpecifiesUsapPoolLaunch(int zygotePolicyFlags) {
    /* 原注释：只有"延迟敏感且非系统进程"才走 USAP；
       系统进程同等重要，不应通过池化路径区分优先级 */
    return (zygotePolicyFlags
            & (ZYGOTE_POLICY_FLAG_SYSTEM_PROCESS | ZYGOTE_POLICY_FLAG_LATENCY_SENSITIVE))
            == ZYGOTE_POLICY_FLAG_LATENCY_SENSITIVE;
}

// USAP 通道：从 ZygoteState 取一条独立 session socket 与池中进程通信
try (LocalSocket usapSessionSocket = zygoteState.getUsapSessionSocket()) {
    usapWriter.write(msgStr);
    usapWriter.flush();
    Process.ProcessStartResult result = new Process.ProcessStartResult();
    result.pid = usapReader.readInt();       // 该 USAP 特化完成后回写自己的 pid
    result.usingWrapper = false;              // USAP 不支持 wrapper 进程
}

```

细节要点：USAP 池**默认关闭**（`mUsapPoolEnabled = false`，由 `persist.device_config.runtime_native.usap_pool_enabled` 等 prop 控制）；池耗尽时由 `runSelectLoop` 里的 `pollTimeoutMs` 触发延迟补池；wrapper 进程、非延迟敏感请求自动降级走普通 zygote fork。近年版本上 USAP 逐渐被"fork 本身已足够快 + forkSimpleApps 连续 fork"的策略边缘化。

## 03 子进程侧：main → attach → bindApplication

子进程执行的第一个"应用框架代码"是入口类的 `main`：

core/java/android/app/ActivityThread.java · main()（片段）

```java
public static void main(String[] args) {
    Trace.traceBegin(Trace.TRACE_TAG_ACTIVITY_MANAGER, "ActivityThreadMain");
    AndroidOs.install();                        // 安装 selective syscall 拦截
    Environment.initForCurrentUser();
    initializeMainlineModules();                 // mainline 模块每进程初始化
    Looper.prepareMainLooper();                  // 主线程 Looper 就位

    Process.setArgV0("<pre-initialized>");      // 进程名先占位

    // 从 argv 尾部找回 ProcessList 附带的 "seq=xxx"（startSeq 对账用）
    long startSeq = 0;
    if (args != null) {
        for (int i = args.length - 1; i >= 0; --i) {
            if (args[i] != null && args[i].startsWith(PROC_START_SEQ_IDENT)) {
                startSeq = Long.parseLong(args[i].substring(PROC_START_SEQ_IDENT.length()));
            }
        }
    }

    ActivityThread thread = new ActivityThread();
    thread.attach(false, startSeq);              // false = 非 system_server
    ...
    Looper.loop();                               // 消息循环：此后所有组件调度都从这里派发
    throw new RuntimeException("Main thread loop unexpectedly exited");
}

```

core/java/android/app/ActivityThread.java · attach(false, startSeq)（片段）

```java
private void attach(boolean system, long startSeq) {
    ...
    if (!system) {
        RuntimeInit.setApplicationObject(mAppThread.asBinder());
        final IActivityManager mgr = ActivityManager.getService();
        try {
            mgr.attachApplication(mAppThread, startSeq);   // 反向 Binder：把 ApplicationThread 交给 AMS
        } catch (RemoteException ex) {
            throw ex.rethrowFromSystemServer();
        }
        // 注册堆水位监听：占用超过 3/4 上限时请 AMS 释放 activity
        BinderInternal.addGcWatcher(...);
    } else { ... // system_server 分支走 initializeSystemThread
    }
}

```

AMS 侧收到 Binder 调用后进入 `attachApplicationLocked()`：先用 `pid + uid + startSeq` 三元组对账，找到（或补建）`ProcessRecord`，然后立刻挂上 bind 超时定时器并发起 `bindApplication`：

services/core/java/com/android/server/am/ActivityManagerService.java · attachApplicationLocked()（片段）

```java
// 1) 对账：pid 找 ProcessRecord，uid/startSeq 不匹配则拒绝（ SafetyNet 打点）
synchronized (mPidsSelfLocked) { app = mPidsSelfLocked.get(pid); }
if (app != null && (app.getStartUid() != callingUid || app.getStartSeq() != startSeq)) { ... }

// 2) 进程比 AMS 内部状态更新得快：从 mPendingStarts 补建记录
if (app == null && startSeq > 0) {
    final ProcessRecord pending = mProcessList.mPendingStarts.get(startSeq);
    if (pending != null && pending.getStartUid() == callingUid
            && pending.getStartSeq() == startSeq
            && mProcessList.handleProcessStartedLocked(pending, pid, ...)) {
        app = pending;
    }
}
...

// 3) 挂 15s bind 超时（soft → hard，见第 4 章）
Message msg = mHandler.obtainMessage(BIND_APPLICATION_TIMEOUT_SOFT_MSG, app);
msg.arg1 = BIND_APPLICATION_TIMEOUT;
mHandler.sendMessageDelayed(msg, msg.arg1);
...
// 4) Binder 反向调用回子进程：传递进程名 / ApplicationInfo / providers / instrumentation / 配置
thread.bindApplication(processName, appInfo, ..., providerList, instrumentationName,
        profilerInfo, instrumentationArgs, ..., testMode, ...,
        isRestrictedBackupMode || !normalMode, app.isPersistent(), preBindInfo.configuration, ...);

```

`bindApplication` 是一次 Binder 调用（`IApplicationThread`），它在子进程**主线程**上直接执行 `handleBindApplication()`——这是 App 代码接管前的最后一次框架初始化：

core/java/android/app/ActivityThread.java · handleBindApplication()（前半）

```java
private void handleBindApplication(AppBindData data) {
    VMRuntime.registerSensitiveThread();            // 主线程标记为 sensitive
    Process.setStartTimes(...);                      // 记录进程启动时刻（App Start Info）
    AppCompatCallbacks.install(data.disabledCompatChanges, ...);  // 兼容性开关

    mBoundApplication = data;

   mConfigurationController.setConfiguration(data.config);

    // 进程改名：ps 里看到的进程名在此真正变成 app 进程名
    Process.setArgV0(data.processName);
    ...
    // 数据目录交给 ART（JIT 缓存等依赖它，必须先于任何应用代码）
    VMRuntime.setProcessDataDirectory(data.appInfo.dataDir);
    ...
    TimeZone.setDefault(null);                        // fork 自 zygote，时区/语言要重置
    LocaleList.setDefault(data.config.getLocales());
    synchronized (mResourcesManager) {
        mResourcesManager.applyConfigurationToResources(data.config, data.compatInfo);
    }

    ...
    // LoadedApk：本进程对"已安装 apk"的运行时封装（ClassLoader、资源、四大组件缓存）
    data.info = getPackageInfo(data.appInfo, mCompatibilityInfo, ...);
    ...
```

core/java/android/app/ActivityThread.java · handleBindApplication()（后半）

```java
    // Application Context：注意先于 Application 对象创建
    final ContextImpl appContext = ContextImpl.createAppContext(this, data.info);
    ...
    // Instrumentation：默认 new Instrumentation()，测试场景为 AmInstrumentation
    mInstrumentation = new Instrumentation();
    mInstrumentation.basicInit(this);
    ...
    try {
        // 创建 Application（此时还没走 onCreate）
        app = data.info.makeApplicationInner(data.restrictedBackupMode, null);
        ...
        mInitialApplication = app;

        // 先装 ContentProvider：provider 可能在 Application.onCreate 之前就被外部使用
        if (!data.restrictedBackupMode) {
            if (!ArrayUtils.isEmpty(data.providers)) {
                installContentProviders(app, data.providers);
            }
        }

        mInstrumentation.onCreate(data.instrumentationArgs);
        try {
            // 应用代码真正开始执行的地方
            mInstrumentation.callApplicationOnCreate(app);
        } catch (Exception e) {
            throw new RuntimeException("Unable to create application " + ..., e);
        }
    } finally { ... }

```

`bindApplication` 返回后，AMS 侧进入 `finishAttachApplicationInner()`：把启动该进程期间积压的组件一次性调度起来：

services/core/java/com/android/server/am/ActivityManagerService.java · finishAttachApplicationInner()（片段）

```java
// 移除 soft/hard bind 超时定时器（对账通过才有资格走到这）
mHandler.removeMessages(BIND_APPLICATION_TIMEOUT_SOFT_MSG, app);
mHandler.removeMessages(BIND_APPLICATION_TIMEOUT_HARD_MSG, app);

...
boolean badApp = false;
boolean didSomething = false;

// 1) 首个 / pending 的 Activity → 交给 ATMS（内部即 scheduleLaunchActivity）
didSomething = mAtmInternal.attachApplication(app.getWindowProcessController());

// 2) 需要本进程承载的 Service → scheduleCreateService / scheduleBindService
didSomething |= mServices.attachApplicationLocked(app, processName);

// 3) 排队等这个进程的广播
didSomething |= mBroadcastQueue.onApplicationAttachedLocked(app);

// 4) backup agent 若正等着这个进程
if (!badApp && backupTarget != null && backupTarget.app == app) { ... }

if (badApp) {
    // 任一环节抛异常：整个进程按"初始化失败"处死
    app.killLocked("error during init", ApplicationExitInfo.REASON_INITIALIZATION_FAILURE, true);
    handleAppDiedLocked(app, pid, false, true, false);
    return;
}

```

### 时序图②：attach 与 bindApplication

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">ActivityThread 主线程AMSH（主线程 Handler）Looper.prepareMainLooper()</div>
<div class="dg-down">↓</div>
<div class="dg-node">attach(false, startSeq)attachApplication(mAppThread, startSeq)attachApplicationLocked()：pid/uid/startSeq 对账 + 记账挂 BIND_APPLICATION_TIMEOUT soft(15s)</div>
<div class="dg-down">↓</div>
<div class="dg-node">hard 定时器thread.bindApplication(processName, appInfo, providers, …)handleBindApplication()：setArgV0 · LoadedApk · ConfigurationContextImpl.createAppContext() · makeApplication()installContentProviders()</div>
<div class="dg-down">↓</div>
<div class="dg-node">publishContentProviders()Instrumentation.callApplicationOnCreate(app)bind 返回后：finishAttachApplicationInner()（AMS 侧）scheduleLaunchActivity() / scheduleCreateService()H 收到 LAUNCH_ACTIVITY 等消息handleLaunchActivity()</div>
<div class="dg-down">↓</div>
<div class="dg-node">首个 Activity 开始生命周期全程运行在 App 主线程：bindApplication 是同步 Binder，任何一步卡死都会吃掉 15s 超时预算</div>
</div>
</div>

图 2 · attach → bindApplication → 组件调度：红线反向注册，蓝线 AMS 下发数据，绿线启动后组件投递

## 04 启动超时与失败处理

进程启动链路横跨两个进程、多段 Binder 与一条 socket，任何一段卡住都不能无限等。AMS 定义了两级预算：

services/core/java/com/android/server/am/ActivityManagerService.java · 常量

```java
static final int PROC_START_TIMEOUT = 10 * 1000 * Build.HW_TIMEOUT_MULTIPLIER;   // fork 后 10s 内必须 attach
static final int BIND_APPLICATION_TIMEOUT = 15 * 1000 * Build.HW_TIMEOUT_MULTIPLIER; // attach 后 15s 内必须完成 bind
static final int PROC_START_TIMEOUT_WITH_WRAPPER = 1200*1000;  // invoke-with wrapper 场景放宽到 20 分钟

static final int PROC_START_TIMEOUT_MSG = 20;
static final int BIND_APPLICATION_TIMEOUT_SOFT_MSG = 82;
static final int BIND_APPLICATION_TIMEOUT_HARD_MSG = 83;
```

### ① PROC_START_TIMEOUT：10s 内没 attach

ActivityManagerService.java · handleProcessStartOrKillTimeoutLocked()（片段）

```java
void handleProcessStartOrKillTimeoutLocked(ProcessRecord app, boolean isKillTimeout) {
    final int pid = app.getPid();
    ...
    final String msg = "Process " + app + " failed to attach";
    EventLogTags.writeAmProcessStartTimeout(app.userId, pid, app.uid, app.processName);
    ...
    synchronized (mProcLock) {
        // 从 mProcessNames 摘掉记录，清 provider/service 等待者，避免调用方无限等
        mProcessList.removeProcessNameLocked(app.processName, app.uid);
        mCpHelper.cleanupAppInLaunchingProvidersLocked(app, true);
        ... // 之后进程组被 kill，startProcessLocked 可安全重试
    }
}

```

### ② BIND_APPLICATION_TIMEOUT：15s soft → hard

这是近年新增的一级保护：进程 attach 了，但 `bindApplication`（含 `Application.onCreate`、provider 安装）迟迟不返回。soft 超时先按"进程 runnable 但没排到 CPU"的时长**宽限一次**，hard 超时直接上报 **App Start ANR**：

ActivityManagerService.java · handleBindApplicationTimeoutSoft / Hard

```java
private void handleBindApplicationTimeoutSoft(ProcessRecord app, int softTimeoutMillis) {
    // 仿广播投递超时：把进程"等待 CPU"的时间补回 hard 预算，仅宽限一次
    final long cpuDelayTime = app.getCpuDelayTime() - app.mProfile.mLastCpuDelayTime.get();
    final long hardTimeoutMillis = MathUtils.constrain(cpuDelayTime, 0, softTimeoutMillis);

    if (hardTimeoutMillis == 0) {
        handleBindApplicationTimeoutHard(app);
        return;
    }
    Slog.i(TAG, "Extending process start timeout by " + hardTimeoutMillis + "ms for " + app);
    ...
}

private void handleBindApplicationTimeoutHard(ProcessRecord app) {
    final String anrMessage;
    synchronized (app) {
        anrMessage = "Process " + app + " failed to complete startup";
    }
    mAnrHelper.appNotResponding(app, TimeoutRecord.forAppStart(anrMessage));  // App Start ANR
}
```

### ③ badProcess：bind 后调度组件时抛异常

`finishAttachApplicationInner()` 里 activity/service/broadcast 任一环节抛异常，`badApp = true`，进程被 `killLocked("error during init", REASON_INITIALIZATION_FAILURE)`。对账号不匹配、`mPendingStarts` 里找不到记录的"无主进程"，AMS 的处理更直接：`killProcessQuiet(pid)`。

怎么区分这三类失败 ① **10s 没 attach** → EventLog `am_process_start_timeout`，进程被清理后可重试启动（常见于 fork 后系统负载极高、USAP 特化失败等）。
② **15s bind 没完成** → traces.txt 里能看到 `"failed to complete startup"` 的 App Start ANR，主线程栈顶通常卡在 `Application.onCreate` 或 provider `onCreate` 的同步 IO。
③ **调度组件抛异常** → `ApplicationExitInfo` 的 `REASON_INITIALIZATION_FAILURE`，可用 `dumpsys activity exit-info` 查历史。

## 05 关键问答（面试高频）

Q1 · 为什么 App 进程由 zygote fork 出来，而不是独立 exec？

fork 复制 zygote 已 preload 的 ART 运行时、framework 类与系统资源（COW 共享），免去重复初始化，启动快且所有 App 与 zygote 共享这些内存页，整体省内存。exec 会让这些共享全部失效。安全性由 specialize 阶段的降权保证：切 uid/gid、selinux 上下文、装 seccomp、关继承 fd 都发生在应用代码执行之前。

Q2 · forkAndSpecialize 里"特化"具体做了什么？和 forkSystemServer 差在哪？

特化 = setuid/setgid/补充组 + selinux 上下文（seInfo）+ 安装 app seccomp 过滤器 + 按 mountExternal 建独立 mount namespace（外部存储/App 数据隔离）+ 把 zygote 两个 socket fd dup2 成 /dev/null。forkSystemServer 不装 app 级 seccomp、不做存储 mount 隔离、保留 capabilities，并额外有 MTE/GWP-ASan 抽签；两者的参数解析、安全策略各自独立。

Q3 · startSeq 是干什么的？

system_server 侧 `startProcessLocked` 会为每次启动生成全局递增的 startSeq，作为参数 `seq=xxx` 附到 zygote 命令尾部；新进程在 `ActivityThread.main()` 解析出来，attach 时原样带回。AMS 用 `pid + uid + startSeq` 三元组对账，防止 pid 复用、旧进程迟到 attach、或 `mPidsSelfLocked` 尚未记账等竞态把进程绑到错误的 ProcessRecord 上。

Q4 · USAP 是什么？为什么默认关？

USAP（Unspecialized App Process）是 zygote 预先 fork 的未特化进程池：请求到来时直接对池内进程做 specialize，省掉 fork 耗时。启用条件苛刻（`mUsapPoolSupported && mUsapPoolEnabled` + 仅延迟敏感、非系统进程、参数不被 INVALID_USAP_FLAGS 排除），且池有补池、记账、事件 fd 等额外复杂度；main 分支上 `forkSimpleApps` 连续 fork 已把 fork 成本摊得很薄，USAP 默认关闭。

Q5 · bindApplication 到底做了哪些事？顺序为什么重要？

注册 sensitive 线程、重置时区/语言、`setArgV0` 改进程名、向 ART 提供数据目录（JIT 缓存依赖）、应用 Configuration、创建 LoadedApk（ClassLoader/资源）、创建 App Context、创建 Application 对象、**先**安装 ContentProvider、最后 `Application.onCreate()`。Provider 先于 onCreate：外部可能在其完成前就通过 AMS 拿到 provider 使用；数据目录先于一切应用代码：缓存的写入依赖它。

Q6 · 进程启动期间AMS 挂了 / zygote 挂了会怎样？

zygote 崩溃 → init 重启 zygote，并级联重启 system_server（软重启）。system_server 侧若在等待 socket 回包时发现连接异常，`ZygoteStartFailedEx` 转成 RuntimeException，进程启动失败，调用方（如 ActivityStarter）按启动失败处理并可能重试。反过来 App 在 bind 前死掉，binder 死亡通知 / `PROC_START_TIMEOUT` 兜底清理 ProcessRecord。

Q7 · 为什么 zygote 的协议是"参数个数 + 换行分隔的文本"，还要逐个参数查换行？

socket 两端（system_server 与 zygote）需要一套无需序列化框架、fork 前即可流式解析的协议（main 分支用 `ZygoteCommandBuffer` 支持在 fork 现场继续读下一条命令）。文本协议的注入风险由发送端兜底：`zygoteSendArgsAndGetResult` 拒绝含 `\n` / `\r` / `\0` 的参数，保证"一行一个参数"的解析永不被伪造。

Q8 · ActivityThread.main() 里 prepareMainLooper 之后、Looper.loop() 之前发生了什么？

`setArgV0("<pre-initialized>")` 占位进程名 → 解析 startSeq → new ActivityThread → `attach(false)`（同步 Binder 调 `attachApplication`，其中 `bindApplication` 也在这一调用的执行过程中回到主线程执行）→ 设置 `sMainThreadHandler` → 进入 `Looper.loop()`。也就是说 **Application.onCreate 在 loop() 之前就已完成**，loop 之后只有组件调度消息。

## 06 调试与源码索引

| 文件（AOSP main）                                                          | 关键符号                                                                                                                                 | 看点                                               |
|------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------|
| `services/core/java/com/android/server/am/ProcessList.java`            | `startProcessLocked` / `handleProcessStart` / `startProcess` / `handleProcessStartedLocked` / `mAppZygotes`                          | uid/gids 定稿、entryPoint、App Zygote 分支、startSeq 记账 |
| `services/core/java/com/android/server/am/ActivityManagerService.java` | `attachApplication` / `attachApplicationLocked` / `finishAttachApplicationInner` / `PROC_START_TIMEOUT` / `BIND_APPLICATION_TIMEOUT` | 对账、bindApplication 下发、超时与 badApp 清理              |
| `core/java/android/os/Process.java`                                    | `start()`（`entryPoint="android.app.ActivityThread"` 的传递起点）                                                                           | 参数透传给 ZygoteProcess 单例                           |
| `core/java/android/os/ZygoteProcess.java`                              | `start` / `startViaZygote` / `zygoteSendArgsAndGetResult` / `attemptUsapSendArgsAndGetResult` / `openZygoteSocketIfNeeded`           | socket 文本协议、USAP 策略、primary/secondary zygote 切换  |
| `core/java/com/android/internal/os/ZygoteInit.java`                    | `main` / `zygoteInit` / `runSelectLoop` 的调用点（`caller.run()`）                                                                         | 子进程 Runnable 的最终执行点                              |
| `core/java/com/android/internal/os/ZygoteServer.java`                  | `runSelectLoop` / `acceptCommandPeer`                                                                                                | poll 结构、USAP 管道与补池时机                             |
| `core/java/com/android/internal/os/ZygoteConnection.java`              | `processCommand` / `handleChildProc` / `handleParentProc`                                                                            | fork 分岔、fdsToClose 注释、pid 回写                     |
| `core/java/android/app/ActivityThread.java`                            | `main` / `attach` / `handleBindApplication` / `installContentProviders`                                                              | 主线程骨架、LoadedApk/Context/Application 装配           |

| adb 命令                                               | 用途                                            |
|------------------------------------------------------|-----------------------------------------------|
| `am start -n pkg/.MainActivity`                      | 触发一次冷启动（配合 `am start -W` 看 TotalTime）         |
| `ps -A \| grep zygote` / `ps -A \| grep <pkg>`         | 确认 zygote32/64 与目标 App 进程、其父进程应为 zygote       |
| `dumpsys activity processes`                         | 查看所有 ProcessRecord、`mPendingStarts`、进程状态与 adj |
| `dumpsys activity exit-info <pkg>`                   | 查 `REASON_INITIALIZATION_FAILURE` 等退出原因历史     |
| `am monitor` / `watch logcat AmProcessStartTimeout`  | 捕获 10s 未 attach 超时事件                          |
| Perfetto（`am_start` / `app_launch` / zygote trace 点） | fork→attach→bindApplication→onCreate 全程打点归因   |

## 07 一页速查

| 问题                                  | 答案                                                                                                                       |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| App 进程的创建方式                         | system_server 请求 zygote **fork + specialize**，不是 exec                                                                    |
| 入口类是谁定的                             | `ProcessList.startProcessLocked`：硬编码 `entryPoint = "android.app.ActivityThread"`，以文本参数传给 zygote                          |
| zygote 怎么收到请求                       | `ZygoteProcess` 往 `/dev/socket/zygote` 写"参数个数 + 逐行参数"，zygote `runSelectLoop` poll 到后 `processCommand`                    |
| 常规 App fork 的两条路径                   | 默认 `Zygote.forkSimpleApps()`（连续 fork）；invoke-with / 子 zygote / 非 system uid 走 `forkAndSpecialize()`                      |
| 子进程从哪开始跑应用框架                        | `handleChildProc → zygoteInit → findStaticMain` 返回 Runnable，`ZygoteInit.main` 里 `caller.run()` → `ActivityThread.main()` |
| 进程何时改名                              | `handleBindApplication` 里 `Process.setArgV0(processName)`（此前是 `<pre-initialized>`）                                       |
| AMS 怎么确认是"自己要的进程"                   | `pid + uid + startSeq` 三元组对账，`mPidsSelfLocked` / `mPendingStarts` 双表兜底                                                   |
| 两道超时                                | fork→attach：`PROC_START_TIMEOUT` 10s；attach→bind 完成：`BIND_APPLICATION_TIMEOUT` 15s（soft 补偿 CPU 等待，hard 记 App Start ANR）  |
| Application.onCreate 与 Provider 的顺序 | 先 `installContentProviders`，后 `callApplicationOnCreate`                                                                  |
| 积压组件何时投递                            | bind 完成后 `finishAttachApplicationInner`：ATM(activities) → services → broadcasts → backup                                 |
| USAP 默认状态                           | 关闭；且仅延迟敏感、非系统进程可用；wrapper 进程不适用                                                                                          |

走读结论 App 进程启动是"一次 socket 文本请求 + 一次带特化的 fork + 一次反向 Binder 绑定"的三段式协作：system_server 用 `startSeq` 把整个流程串成可对账、可超时的状态机；zygote 用 fork 复用启动热状态、用 specialize 在应用代码执行前完成全部降权；子进程从 `ActivityThread.main()` 接管，先建 Looper 再主动 attach，随后在 `handleBindApplication` 里完成从"zygote 的复制品"到"某个 App"的身份转换。理解这条链的关键锚点：**entryPoint 是字符串、bind 是反向 Binder、积压组件在 bind 之后才投递**——面试与排障大多绕着这三点展开。
{% endraw %}
