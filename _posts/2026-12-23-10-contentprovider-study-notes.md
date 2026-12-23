---
title: "ContentProvider：从发布到跨进程访问"
date: 2026-12-23 08:11:00 +0800
layout: post
toc: true
description: "attachApplication → AMS.publishContentProviders → ProviderMap · ContentResolver.acquirePro…"
categories: [Framework]
tags: [Knowledge, Android, Framework]
permalink: /kb/framework/10-contentprovider-study-notes/
---
{% raw %}

# ContentProvider：从发布到跨进程访问

attachApplication → AMS.publishContentProviders → ProviderMap　·　ContentResolver.acquireProvider → getContentProviderImpl → query → CursorWindow　·　基于 AOSP `main` 分支（2026-11 快照），代码有删减、行号以实际源码为准

相对旧版本 AOSP 的主要变化（2026-11 main 分支） ① AMS 里的 Provider 逻辑被整体拆到 `ContentProviderHelper`（`AMS.mCpHelper`），`getContentProviderImpl()`、`publishContentProviders()`、`checkContentProviderPermission()` 都在其中——网上旧文章直接在 AMS 里 grep 会扑空。
② 客户端等待发布的机制更细了：`ActivityThread.ProviderKey`（auth+userId 维度）持有 `mHolder/mLock`，AMS 发布完成后通过 `IApplicationThread.notifyContentProviderPublishStatus()` 回填并 `notifyAll()`。
③ 冷启动统计增强：`FrameworkStatsLog.PROVIDER_ACQUISITION_EVENT_REPORTED` 区分 COLD/WARM 启动、package stopped 状态。
④ 进程冻结协同：命中已有进程时 `OomAdjuster.unfreezeTemporarily(proc, UNFREEZE_REASON_GET_PROVIDER)` 先解冻宿主。
⑤ `CursorWindow` 支持 Ravenwood（host 侧测试）重定向，窗口大小改为读取系统配置 `config_cursorWindowSizeSize`。

## 00 全链路鸟瞰

一句话总纲 ContentProvider 是四大组件中**唯一由"使用方"驱动宿主进程生死**的组件：客户端 `acquireProvider` 时，AMS（实际在 ContentProviderHelper）发现宿主进程不在，就替它 fork 出进程，并让客户端挂起等待 `onCreate()` 完成后 `publishContentProviders()`——之后数据访问走 IContentProvider Binder，行数据走 CursorWindow（ashmem 共享内存，Binder 只传句柄）。

ContentProvider 全链路鸟瞰客户端进程system_server (AMS)宿主进程（Provider）ContentResolver.
<div class="dg-card dg-seq">
<div class="dg-head">query()acquireProvider(authority)</div>
<ol class="dg-steps">
<li><span class="dg-num">01</span><div class="dg-text">getContentProvider()getContentProviderImpl()ContentProviderHelper权限检查 + ProviderMap 查询进程活着 &amp; 已发布直接返回 IContentProvider宿主进程不存在startProcessLocked()HostingRecord: CONTENT_PROVIDER</div></li>
<li><span class="dg-num">02</span><div class="dg-text">fork 进程ActivityThreadinstallProvider → 反射实例化attachInfo → onCreate() 主线程</div></li>
<li><span class="dg-num">03</span><div class="dg-text">publishContentProvidersProviderMap 记录移除 10s 发布超时消息notifyAll 唤醒等待者</div></li>
<li><span class="dg-num">04</span><div class="dg-text">返回 IContentProvider binderquery() 走 Binder</div></li>
<li><span class="dg-num">05</span><div class="dg-text">行数据经 CursorWindowashmem 共享内存，只传句柄</div></li>
<li><span class="dg-num">06</span><div class="dg-text">数据不复制两份：共享内存读写两条超时：宿主 10s 内未 publish → 被杀（REASON_INITIALIZATION_FAILURE）；客户端最多等 20s → Failed to find provider infoContentResolver.CONTENT_PROVIDER_PUBLISH_TIMEOUT_MILLIS = 10s　·　CONTENT_PROVIDER_READY_TIMEOUT_MILLIS = 20s</div></li>
</ol></div>

图 0　全链路鸟瞰：发布（②③）与访问（①④⑤⑥）两条主线交汇于 system_server 的 ProviderMap

#### 角色表

| 角色                                         | 所在进程          | 职责                                                                                                     |
|--------------------------------------------|---------------|--------------------------------------------------------------------------------------------------------|
| `ContentResolver`                          | 客户端           | 门面 API；`acquireProvider()` 拿 `IContentProvider`，`query()` 发起跨进程调用                                      |
| `ActivityThread.acquireProvider()`         | 客户端           | 本地缓存（`mProviderMap`）未命中时向 AMS 索要；用 `ProviderKey.mLock` 等待发布                                            |
| `AMS + ContentProviderHelper`              | system_server | 权限检查、进程存活判定、`startProcessLocked` 拉起宿主、管理等待/超时                                                          |
| `ProviderMap / ContentProviderRecord`      | system_server | 以 authority / ComponentName 为 key 记录已发布 Provider；`ContentProviderRecord` 持有 `IContentProvider` 代理与连接计数 |
| `ActivityThread.installContentProviders()` | 宿主            | 反射实例化 Provider、`attachInfo → onCreate()`，然后回调 `publishContentProviders()`                              |
| `IContentProvider`                         | Binder 接口     | query/insert/update/delete/call 的跨进程通道                                                                 |
| `CursorWindow`                             | 两端            | ashmem 匿名共享内存中的行数据窗口，Parcel 只传 `mStartPos` + 内存句柄                                                      |

## 01 发布线：宿主进程启动与 Provider 发布

### 1.1 attachApplication 时一次性"配发"

宿主进程 fork 出来后第一件事就是 `attachApplication`。AMS 侧 `attachApplicationLocked` 会按 `processName + uid` 去 PMS 查询该进程声明的全部 Provider，随 `bindApplication` 一起下发——这就是"配发"，不依赖任何人来请求：

services/core/java/com/android/server/am/ContentProviderHelper.java — generateApplicationProvidersLocked()

```java
List<ProviderInfo> generateApplicationProvidersLocked(ProcessRecord app) {
    final List<ProviderInfo> providers;
    try {
        providers = AppGlobals.getPackageManager(
)
                .queryContentProviders(app.processName, app.uid,
                        // 带 GET_URI_PERMISSION_PATTERNS：连 path 权限 pattern 一起拿
                        ActivityManagerService.STOCK_PM_FLAGS

                            | PackageManager.GET_URI_PERMISSION_PATTERNS
                            | PackageManager.MATCH_DIRECT_BOOT_AUTO,

                        /*metaDataKey=*/ null).getList();
    } catch (RemoteException ex) { return null; }
    // 注意：这里只是把 ProviderInfo 发过去，Provider 对象本身由宿主进程自己 new
}

```

客户端进程侧收到 `bindApplication` 后，在 `handleBindApplication` 里紧接着 Application 创建之后安装这些 Provider（Provider 的 onCreate 可以依赖 Application？实际上安装先于 `Application.onCreate()` 的 instrumentation 部分，Provider.onCreate 更早被调用）：

core/java/android/app/ActivityThread.java — handleBindApplication()

```java
// don't bring up providers in restricted mode; they may depend on the
// app's custom Application class
if (!data.restrictedBackupMode) {
    if (!ArrayUtils.isEmpty(data.providers)) {
        installContentProviders(app, data.providers);
    }
}

// Do this after providers, since instrumentation tests generally start their
// test thread at this point, and we don't want that racing.
```

### 1.2 installContentProviders：实例化 + 发布

core/java/android/app/ActivityThread.java — installContentProviders()

```java
private void installContentProviders(Context context, List<ProviderInfo> providers) {
    final ArrayList<ContentProviderHolder> results = new ArrayList<>();
    for (ProviderInfo cpi : providers) {
        ContentProviderHolder cph = installProvider(context, null, cpi,
                false /*noisy*/, true /*noReleaseNeeded*/, true /*stable*/);
        if (cph != null) { cph.noReleaseNeeded = true; results.add(cph); }
    }

    try {
        ActivityManager.getService().publishContentProviders(
                getApplicationThread(), results);
    } catch (RemoteException ex) { throw ex.rethrowFromSystemServer(); }
}
```

`installProvider` 的核心：用 AppFactory 反射创建 Provider 对象，拿到它的 `IContentProvider` Binder 本地端，再 `attachInfo`：

core/java/android/app/ActivityThread.java — installProvider()（节选）

```java
final ClassLoader cl = c.getClassLoader();
LoadedApk packageInfo = peekPackageInfo(ai.packageName, true);
if (packageInfo == null) {
    packageInfo = getSystemContext().mPackageInfo;  // 系统启动场景
}
localProvider = packageInfo.getAppFactory().instantiateProvider(cl, info.name);
provider = localProvider.getIContentProvider();
// ...
localProvider.attachInfo(c, info);  // ← 在当前调用线程同步触发 onCreate()

```

onCreate() 跑在哪个线程？ `installContentProviders` 在 `handleBindApplication`（主线程消息 `BIND_APPLICATION`）或 `handleInstallProvider`（主线程消息）里被调用，所以 **ContentProvider.onCreate() 永远运行在宿主进程主线程**。它慢，就直接拖慢冷启动（AMS 还在等 publish），拖过 10 秒进程直接被杀。

core/java/android/content/ContentProvider.java — attachInfo()

```java
private void attachInfo(Context context, ProviderInfo info, boolean testing) {
    mNoPerms = testing;
    mCallingAttributionSource = new ThreadLocal<>();
    /* Only allow it to be set once, so after the content servi
ce gives */
    synchronized (this) { if (mContext != null) return; ... }
    mContext = context;
    if (info != null) {
        setReadPermission(info.readPermission);      // 全局读权限
        setWritePermission(info.writePermission);    // 全局写权限
        setPathPermissions(info.pathPermissions);    // 按 path pattern 的细粒度权限
        mExported = info.exported;
        mSingleUser = (info.flags & ProviderInfo.FLAG_SINGLE_USER) != 0;
        ...
    }
    ContentProvider.this.onCreate();   // 生命周期起点，主线程同步调用
}
```

### 1.3 publishContentProviders：AMS 侧登记 + 解除等待

services/core/java/com/android/server/am/ContentProviderHelper.java — publishContentProviders()（节选）

```java
synchronized (mService) {
    final ProcessRecord r = mService.getRecordForAppLOSP(caller);
    for (ContentProviderHolder src : providers) {
        ContentProviderRecord dst = r.mProviders.getProvider(src.info.name);
        // 按 authority（可分号分隔多个）与 ComponentName 双 key 登记
        mProviderMap.putProviderByClass(comp, dst);
        String[] names = dst.info.authority.split(";");
        for (int j = 0; j < names.length; j++)
            mProviderMap.putProviderByName(names[j], dst);
        // 从"启动中"集合摘除，并撤销两条超时消息

        mLaunchingProviders.remove(j);
        mService.mHandler.removeMessages(
                ActivityManagerService.WAIT_FOR_CONTENT_PROVIDER_TIMEOUT_MSG, dst);
        mService.mHandler.removeMessages(
                ActivityManagerService.CONTENT_PROVIDER_PUBLISH_TIMEOUT_MSG, r);
        // 置上 provider 引用并唤醒所有等在这条记录上的线程
        synchronized (dst) {
            dst.provider = src.provider;
            dst.setProcess(r);
            dst.notifyAll();
            dst.onProviderPublishStatusLocked(true); // → 通知各客户端进程
        }
    }
}

```

pending 的客户端是怎么被释放的？ 有两条唤醒通路：① system_server 内部同步等待者（如 shell 通过 `getContentProviderExternal`）等在 `cpr.wait()` 上，被 `dst.notifyAll()` 直接唤醒；② 各客户端进程里 `ActivityThread.acquireProvider` 等在 `ProviderKey.mLock` 上，由 `onProviderPublishStatusLocked → IApplicationThread.notifyContentProviderPublishStatus()` 这个 Binder 回调跨进程唤醒。

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">时序图①　发布线：attachApplication</div>
<div class="dg-down">↓</div>
<div class="dg-node">install</div>
<div class="dg-down">↓</div>
<div class="dg-node">publishsystem_server (AMS)Zygote宿主进程等待的客户端attachApplication(appThread)generateApplicationProvidersLocked()PMS.queryContentProviders(processName, uid)bindApplication(providers 列表)handleBindApplication</div>
<div class="dg-down">↓</div>
<div class="dg-node">installContentProvidersinstallProvider：反射实例化 ProviderattachInfo</div>
<div class="dg-down">↓</div>
<div class="dg-node">onCreate()（主线程，同步）publishContentProviders(holders)ProviderMap.putProviderByName/ByClassmLaunchingProviders 移除removeMessages（10s 发布超时 / 20s 等待超时）dst.notifyAll()（唤醒 system_server 内同步等待者）notifyContentProviderPublishStatus(holder, authorities, userId)key.mHolder = holderkey.mLock.notifyAll()（ActivityThread 侧）wait 返回，客户端拿到 IContentProvider 并缓存到本地 mProviderMap异常分支：宿主 10s 内未 publishCONTENT_PROVIDER_PUBLISH_TIMEOUT_MSG</div>
<div class="dg-down">↓</div>
<div class="dg-node">processContentProviderPublishTimedOutLocked()</div>
<div class="dg-down">↓</div>
<div class="dg-node">removeProcessLocked(REASON_INITIALIZATION_FAILURE, "timeout publishing content providers")备注：暖启动场景（进程活着但 Provider 未装）走 scheduleInstallProvider</div>
<div class="dg-down">↓</div>
<div class="dg-node">handleInstallProvider，同样汇入 installContentProviders</div>
</div>
</div>


图 1　发布时序：attachApplication 配发 → 主线程 onCreate → publish 登记 → 双通路唤醒等待者

## 02 访问线：acquireProvider 与冷启动等待

### 2.1 客户端入口：ContentResolver → ActivityThread

`ContentResolver.acquireProvider(uri)` 经 authority 找到 `ActivityThread.acquireProvider`：先查本进程缓存 `mProviderMap`（ProviderClientRecord），未命中才走 Binder 去 AMS。这里有一个用 `ProviderKey` 做的**同 authority 并发去重**：

core/java/android/app/ActivityThread.java — acquireProvider()（节选）

```java
public final IContentProvider acquireProvider(
        Context c, String auth, int userId, boolean stable) {
    final IContentProvider provider = acquireExistingProvider(c, auth, userId, stable);
    if (provider != null) return provider;   // 本进程缓存命中

    // There is a possible race here. Another thread may try to acquire
    // the same provider at the same time... we want the first one wins.
    ContentProviderHolder holder;
    final ProviderKey key = getGetProviderKey(auth, userId);

    try {
        synchronized (key) {
            holder = ActivityManager.getService().getContentProvider(
                    getApplicationThread(), c.getOpPackageName(), auth, userId, stable);
            // If the returned holder is non-null but its provider is null and
            // it's not local, we'll need to wait for the publishing.
            if (holder != null && holder.provider == null && !holder.mLocal) {
                synchronized (key.mLock) {
                    if (key.mHolder == null) {
                        key.mLock.wait(ContentResolver
                                .CONTENT_PROVIDER_READY_TIMEOUT_MILLIS); // 20s
                    }
                    holder = key.mHolder;
                }
                if (holder != null && holder.provider == null) {
                    holder = null;   // probably timed out
                }
            }
        }
    } ...
    if (holder == null) {
        Slog.e(TAG, "Failed to find provider info for " + auth);
    }
    ...
}

```

为什么要 ProviderKey + mHolder？ 线程 A 发起 getContentProvider 时 AMS 可能返回 `provider == null` 的 holder（宿主还在启动）。此时 A 在 `key.mLock` 上等待；若线程 B 同时请求同一 authority，会复用同一个 key，B 发起的调用若先拿到结果，就把 holder 放进 `key.mHolder` 再 notifyAll，A 直接取走——保证"第一个成功者成果共享"，避免重复请求和重复 wait。

### 2.2 AMS 侧决策：活着 / 暖 / 冷

services/core/java/com/android/server/am/ContentProviderHelper.java — getContentProviderImpl()（节选）

```java
synchronized (mService) {
    // ① 已发布：ProviderMap 命中且 cpr.provider != null → 直接 newHolder 返回
    // ② 启动中：记录存在但 provider == null

 // ③ 全新：resolveContentProvider 拿 ProviderInfo，新建 ContentProviderRecord
    ...
    // 进程记录判断
    ProcessRecord proc = mService.getProcessRecordLocked(cpi.processName, cpr.appInfo.uid);
    IApplicationThread thread;
    if (proc != null && (thread = proc.getThread()) != null && !proc.isKilled()) {
        // 暖启动：进程活着 → 临时解冻并让它补装 Provider
        mService.mOomAdjuster.unfreezeTemporarily(proc,
                CachedAppOptimizer.UNFREEZE_REASON_GET_PROVIDER);
        thread.scheduleInstallProvider(cpi);
    } else {

        // 冷启动：宿主进程不存在 → 用 Zygote fork 一个新进程
        proc = mService.startProcessLocked(cpi.processName, cpr.appInfo, false, 0,
                new HostingRecord(HostingRecord.HOSTING_TYPE_CONTENT_PROVIDER,
                        new ComponentName(cpi.applicationInfo.packageName, cpi.name)),
                Process.ZYGOTE_POLICY_FLAG_EMPTY, false, false);
        if (proc == null) { ... return null; }
    }

    cpr.launchingApp = proc;
    mLaunchingProviders.add(cpr);
    ...
    if (caller != null) {
        // The client will be waiting, and we'll notify it when the provider is ready.
        synchronized (cpr) {
            if (cpr.provider == null) {
                if (conn != null) conn.waiting = true;
                Message msg = mService.mHandler.obtainMessage(
                        ActivityManagerService.WAIT_FOR_CONTENT_PROVIDER_TIMEOUT_MSG);
                msg.obj = cpr;
                mService.mHandler.sendMessageDelayed(msg,
                        ContentResolver.CONTENT_PROVIDER_READY_TIMEOUT_MILLIS);
            }
        }
        // Return a holder instance even if we are waiting for the publishing...
        return cpr.newHolder(conn, false);  // provider 字段为 null！
    }
}

```

AMS 不阻塞 App 调用者 注意 `caller != null` 分支：AMS 对普通 App 调用者**立即返回 provider=null 的 holder**，把等待转移到客户端进程的 `key.mLock.wait()`——这样 binder 线程不被占死。只有 shell 等外部调用者（`getContentProviderExternal`）才在 system_server 里同步 `cpr.wait()`（代码中注释："Because of the provider's external client (i.e., SHELL), we'll have to wait right here."）。

### 2.3 两条超时，两种结局

core/java/android/content/ContentResolver.java（常量定义）

```java
public static final int CONTENT_PROVIDER_PUBLISH_TIMEOUT_MILLIS =
        10 * 1000 * Build.HW_TIMEOUT_MULTIPLIER;
/* How long we wait for a provider to be published. Should be longer than
 * CONTENT_PROVIDER_PUBLISH_TIMEOUT_MILLIS. */
public static final int CONTENT_PROVIDER_READY_TIMEOUT_MILLIS =
        CONTENT_PROVIDER_PUBLISH_TIMEOUT_MILLIS + 10 * 1000 * Build.HW_TIMEOUT_MULTIPLIER;
```

- **10s 发布超时（对宿主）**：`CONTENT_PROVIDER_PUBLISH_TIMEOUT_MSG` → `processContentProviderPublishTimedOutLocked()` → `removeProcessLocked(..., REASON_INITIALIZATION_FAILURE, "timeout publishing content providers")`，宿主进程直接被杀（不是 ANR，是初始化失败处决）。
- **20s 等待超时（对客户端）**：AMS 的 `WAIT_FOR_CONTENT_PROVIDER_TIMEOUT_MSG` 与客户端 `key.mLock.wait(20s)` 双保险；超时后 `holder = null`，打印 `Failed to find provider info for <auth>`，上层拿到 null / 抛异常。

ContentProviderHelper.java — 发布超时处决

```java
void processContentProviderPublishTimedOutLocked(ProcessRecord app) {
    cleanupAppInLaunchingProvidersLocked(app, true);
    mService.mProcessList.removeProcessLocked(app, false, true,
            ApplicationExitInfo.REASON_INITIALIZATION_FAILURE,
            ApplicationExitInfo.SUBREASON_UNKNOWN,
            "timeout publishing content providers");   // 杀进程，非 ANR
}

```

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">时序图②　访问线：冷启动、挂起等待与超时分支客户端进程system_server (AMS)宿主进程（未启动）getContentProvider(thread, pkg, auth, userId, stable)getContentProviderImpl()checkContentProviderPermission（不过</div>
<div class="dg-down">↓</div>
<div class="dg-node">SecurityException）ProviderMap 未命中 / cpr.provider == nullstartProcessLocked（HostingRecord: CONTENT_PROVIDER）mLaunchingProviders.add(cpr)conn.waiting = true延时消息 WAIT_FOR_CONTENT_PROVIDER_TIMEOUT（20s）并已为宿主挂 10s CONTENT_PROVIDER_PUBLISH_TIMEOUT_MSGreturn holder（provider = null）—— binder 线程不被阻塞key.mLock.wait(20s)ActivityThread.acquireProvider 内Zygote fork</div>
<div class="dg-down">↓</div>
<div class="dg-node">ActivityThread.mainattachApplication</div>
<div class="dg-down">↓</div>
<div class="dg-node">bindApplicationinstallProvider</div>
<div class="dg-down">↓</div>
<div class="dg-node">onCreate()（主线程）publishContentProviders(holders)ProviderMap 登记 · removeMessages(两条超时)cpr.provider = src.providernotifyContentProviderPublishStatus(holder, ...)wait 返回</div>
<div class="dg-down">↓</div>
<div class="dg-node">缓存 provideracquireProvider 返回 IContentProvider超时分支：宿主 10s 未 publish</div>
<div class="dg-down">↓</div>
<div class="dg-node">进程被杀（非 ANR）；客户端 20s 未等到</div>
<div class="dg-down">↓</div>
<div class="dg-node">holder=nulllog: "Failed to find provider info for &lt;authority&gt;"；上层通常表现为 NullPointerException 或 IllegalArgumentException真 ANR 在另一条路：宿主 provider 方法卡死主线程</div>
<div class="dg-down">↓</div>
<div class="dg-node">appNotRespondingViaProvider</div>
<div class="dg-down">↓</div>
<div class="dg-node">TimeoutRecord.forContentProvider</div>
</div>
</div>


图 2　冷启动访问时序：AMS 立即返回空 holder，等待被转移到客户端进程，发布后 Binder 回调唤醒

## 03 query 深入：Binder 只传句柄，数据走 CursorWindow

### 3.1 ContentResolver.query 的骨架

core/java/android/content/ContentResolver.java — query()（节选）

```java
public final Cursor query(Uri uri, String[] projection,
        Bundle queryArgs, CancellationSignal cancellationSignal) {
    ...
    IContentProvider unstableProvider = acquireUnstableProvider(uri);
    if (unstableProvider == null) return null;
    try {
        try {
            qCursor = unstableProvider.query(mContext.getAttributionSource(),
                    uri, projection, queryArgs, remoteCancellationSignal);
        } catch (DeadObjectException e) {
            // The remote process has died... but we only hold an unstable
            // reference though, so we might recover!!! Let's try!!!!1!!1!!!!
            unstableProviderDied(unstableProvider);
            stableProvider = acquireProvider(uri);     // stable 引用重新拿
            qCursor = stableProvider.query(...);
        }

        ...
        qCursor.getCount();   // 强制执行查询：此刻才真正跑 SQL 并填充窗口
        // Wrap the cursor object into CursorWrapperInner object.
        final IContentProvider provider =
                (stableProvider != null) ? stableProvider : acquireProvider(uri);
        return new CursorWrapperInner(qCursor, provider);
    } ...
}
```

query() 是懒执行，但 getCount() 是强制点 跨进程 `query()` 调用返回的只是 Cursor 对象引用；真正执行 SQL、把首批行装进 CursorWindow 发生在 `getCount()`（填充第一块窗口）。这也是"query 返回了但数据是空的/崩了"这类问题要盯 `getCount()` 时刻的原因。

### 3.2 CursorWindow：ashmem 共享内存

Provider 端执行 SQLite 查询时，把行数据写入一块 ashmem 匿名共享内存（默认大小由 `config_cursorWindowSizeSize` 决定，常见为 2MB）。跨进程传递时，Binder 只写窗口元数据并传递共享内存的文件描述符（fd 在内核中 dup 给对端），客户端 `nativeCreateFromParcel` mmap 同一块物理内存——**行数据零拷贝**：

core/java/android/database/CursorWindow.java

```java
public CursorWindow(String name, @BytesLong long windowSizeBytes) {
    ...
    mStartPos = 0;
    mName = name != null && name.length() != 0 ? name : "<unnamed>";
    mWindowPtr = nativeCreate(mName, (int) windowSizeBytes); // ashmem 分配
    if (mWindowPtr == 0) throw new AssertionError();
}

// 客户端侧：从 Parcel 还原，指向同一块共享内存
private CursorWindow(Parcel source) {
    mStartPos = source.readInt();
    mWindowPtr = nativeCreateFromParcel(source); // mmap 对端传来的 ashmem fd
    mName = nativeGetName(mWindowPtr);
}

@Override
public void writeToParcel(Parcel dest, int flags) {
    acquireReference();
    try {
        dest.writeInt(mStartPos);            // 元数据很小
        nativeWriteToParcel(mWindowPtr, dest); // 只写 ashmem fd，不拷贝行数据
    } finally { releaseReference(); }
    ...
}

```

### 3.3 窗口满了会怎样？

- **结果集大、单行小**：一次只装得下窗口容量的若干行。客户端 `moveToNext` 滑出当前窗口（`mStartPos` 之后）时，`BulkCursorToCursorAdaptor.onMove` 通过 `IBulkCursor` 向服务端请求"以当前行为起点"的下一块窗口，再次经 ashmem 传递——即**按窗口分页**，上层无感。
- **单行就放不下**：一行（特别是大 BLOB）超过整窗容量时，填窗失败，抛出 `SQLiteBlobTooBigException: Row too big to fit into CursorWindow`。对策：减小行（投影列、子查询分片）、调大窗口尺寸、或改用流式方案（文件 + Uri，或 `blobFileDescriptor`）。

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">时序图③　query 与 CursorWindow 数据流客户端进程Binder 驱动宿主进程（Provider）IContentProvider.query(attributionSource, uri, ...)执行 SQLite 查询fillWindow：行数据写入 CursorWindow（ashmem ≈2MB）Parcel：writeInt(mStartPos) + nativeWriteToParcel（只传 ashmem fd）nativeCreateFromParcelmmap 同一块共享内存零拷贝读取行数据moveToNext 滑动读取getCount() 触发首窗填充滑出窗口</div>
<div class="dg-down">↓</div>
<div class="dg-node">IBulkCursor.getWindow(startPos) 请求下一块窗口（按窗分页）异常分支：单行 &gt; 窗口容量</div>
<div class="dg-down">↓</div>
<div class="dg-node">SQLiteBlobTooBigException("Row too big to fit into CursorWindow")对策：精简投影 / 拆分大字段 / 调大 config_cursorWindowSizeSize / 大对象走文件描述符另注：ContentResolver 同时持有 stable / unstable 两种引用计数，unstable 宿主死亡可自动重建，stable 则会保活宿主进程</div>
</div>
</div>

图 3　query 数据流：SQL 在宿主执行，行数据经 ashmem 共享，Binder 只传 fd 与起点偏移

## 04 权限模型与"单例"辨析

### 4.1 权限检查链

权限检查发生在**两个层面**。第一层在获取阶段：AMS（ContentProviderHelper）在返回 holder 前做整体检查，不过直接 `SecurityException`：

ContentProviderHelper.java — getContentProviderImpl 内

```java
checkTime(startTime, "getContentProviderImpl: before checkContentProviderPermission");
if ((msg = checkContentProviderPermission(
            cpi, Binder.getCallingPid(), Binder.getCallingUid(), userId, checkUser,
            callingApp != null ? callingApp.toString() : null))
        != null) {
    throw new SecurityException(msg);
}

```

第二层在访问阶段：Provider 自身 `query/insert/...` 入口会做 `enforceReadPermission`，按 **readPermission（全局）→ pathPermissions（按 path pattern）→ URI 临时授权** 的顺序裁决；`grantUriPermission` 授予的临时授权记录在 system_server 的 GUR（GrantUri）中，Provider 侧通过 `checkUriPermission` 走 Binder 回 AMS 验证：

ContentProviderHelper.java — checkContentProviderUriPermission（节选）

```java
int checkContentProviderUriPermission(Uri uri, int userId, int callingUid, int modeFlags) {
    ...
    holder = getContentProviderExternalUnchecked(name, null, callingUid,
            "*checkContentProviderUriPermission*", userId);
    if (holder != null) {
        ...
        final AttributionSource attributionSource = new AttributionSource(
                callingUid, androidPackage.getPackageName(), null);
        return holder.provider.checkUriPermission(attributionSource, uri,
                callingUid, modeFlags);   // 转给 Provider 进程最终裁决
    }
    ...
}

```

| 机制                                 | 声明位置                                          | 粒度                   | 生效点                                            |
|------------------------------------|-----------------------------------------------|----------------------|------------------------------------------------|
| `readPermission / writePermission` | `<provider>` 属性                               | 整个 Provider          | AMS 获取阶段 + Provider 方法入口 enforce               |
| `pathPermissions`                  | `<path-permission path=>`                     | path 前缀 / 正则 pattern | Provider 侧 `readPathPermission` 逐 Uri 匹配       |
| `grantUriPermission`               | 运行时 / intent `FLAG_GRANT_READ_URI_PERMISSION` | 单个 Uri，带有效期          | system_server GUR 记录 + `checkUriPermission` 验证 |
| `exported`                         | `<provider>` 属性                               | 组件级                  | 非 exported 且无授权 → 直接拒绝                         |

### 4.2 "多进程单例"？—— 进程内单实例，跨进程共享一份

services/core/java/com/android/server/am/ContentProviderRecord.java

```java
final class ContentProviderRecord implements ComponentName.WithComponentName {
    static final int MAX_RETRY_COUNT = 3;
    public final ProviderInfo info;
    ...
    final boolean singleton;          // 按 uid 判定：同 uid 多用户共享还是各自实例
    public IContentProvider provider; // 发布后指向宿主进程内的 Binder 存根
    final ArrayList<ContentProviderConnection> connections;
    ...
    public boolean canRunHere(ProcessRecord app) {
        return (info.multiprocess || info.processName.equals(app.processName))
                        && uid == app.info.uid;
    }
}

```

- **默认**：Provider 在宿主进程内**只有一个实例**（ProviderMap 以 authority/ComponentName 缓存 ContentProviderRecord，所有客户端拿到的都是同一个 `IContentProvider` Binder 端），天然实现跨进程数据共享。
- **`multiprocess=true`** ：允许（且仅允许同 uid 的）客户端进程**各自实例化一份本地副本**（`canRunHere` 命中则不走 Binder，直接在客户端进程内 new）——此时不再是"全局单例"，只适合无状态只读数据。
- **`FLAG_SINGLE_USER`** ：多用户设备上所有用户共享同一个实例（配合 `singleton` 字段）。
- **客户端进程内**：`ActivityThread.mProviderMap` 缓存 ProviderClientRecord，同 authority 重复 acquire 不会重复创建/重复请求 AMS。

## 05 对照组：SharedPreferencesImpl（非 Provider 的本地存储）

同样是"存数据"，SharedPreferences 是**进程私有的文件 + 内存缓存**，完全不经 system_server 调度，与 Provider 形成鲜明对照：

core/java/android/app/SharedPreferencesImpl.java（节选）

```java
// Ordering of locking: 为避免死锁，两把锁有严格顺序
//  - acquire SharedPreferencesImpl.mLock before EditorImpl.mLock
//  - acquire mWritingToDiskLock before EditorImpl.mLock
private final Object mLock = new Object();          // 数据/加载状态锁
// EditorImpl 内还有 mEditingLock 与 mWritingToDiskLock（写盘互斥）

private void startLoadFromDisk() {
    synchronized (mLock) { mLoaded = false; }
    sLoadExecutor.execute(() -> loadFromDisk());   // 后台线程异步加载
}
// getXxx 若未加载完 → awaitLoadedLocked()：mLock.wait() 阻塞等磁盘 IO
// apply()  → 内存立改 + enqueueDiskWrite 异步落盘（commit() 才同步）

```

| 维度   | SharedPreferences              | ContentProvider                        |
|------|--------------------------------|----------------------------------------|
| 跨进程  | 否（MODE_MULTI_PROCESS 已废弃且不可靠）  | 是，Binder + ashmem，AMS 全程调度             |
| 并发模型 | 进程内锁（mLock 顺序严格）+ 内存缓存 + 单线程写盘 | Binder 线程池串行化由 Provider 自己决定；AMS 管连接计数 |
| 进程拉起 | 不拉起（进程死了就没了）                   | 可由访问方触发 `startProcessLocked` 冷启动       |
| 数据时效 | 缓存快照，apply 异步落盘可能丢（crash 时）    | 单实例权威数据，实时一致                           |

设计启示 需要"跨进程 + 权限控制 + 生命周期由系统托管"时用 Provider；进程内小体量键值对用 SharedPreferences（且注意 `apply()` 的 `awaitLoaded` 首读阻塞问题）。两者混用的典型错误：多进程读写同一份 SharedPreferences 文件导致缓存不一致。

## 06 关键问答（面试高频）

Q1：为什么 ContentProvider 是四大组件里唯一"可能拉起进程"的？

Activity/Service 由应用自己 start，组件即意图本身；Broadcast 若进程不在，静态接收者最多触发进程拉起的场景也是"有人发广播"，但 Manifest 声明的 Provider 是**被动的、按需访问的**：任何人 `acquireProvider` 一个未运行进程的 authority 时，AMS 在 `getContentProviderImpl` 里发现既无已发布记录也无活进程，就 `startProcessLocked(HostingRecord.HOSTING_TYPE_CONTENT_PROVIDER)` 替宿主把进程 fork 出来。访问者成了宿主进程的"启动者"，启动原因是"有人要用我的数据"。

Q2：ContentProvider.onCreate() 运行在什么线程？对启动速度有什么影响？

主线程。`handleBindApplication`（或暖启动的 `handleInstallProvider`）→ `installContentProviders` → `installProvider` → `attachInfo` → `onCreate()`，全程主线程同步。若 onCreate 慢（如预建数据库、大量初始化），冷启动被拖长；AMS 给宿主的时间是 `CONTENT_PROVIDER_PUBLISH_TIMEOUT_MILLIS = 10s`，超时直接 `removeProcessLocked(..., "timeout publishing content providers")` 杀进程。所以 onCreate 只做轻量初始化，重活延后或异步。

Q3：Provider 是"多进程单例"吗？multiprocess 属性是什么意思？

准确说是**宿主进程内单实例、跨进程共享**：system_server 的 ProviderMap 以 authority/ComponentName 缓存唯一 `ContentProviderRecord`，所有客户端共享同一个 `IContentProvider` Binder 端。声明 `android:multiprocess="true"` 后，同 uid 的客户端进程可经 `canRunHere()` 判定（`multiprocess || 同进程名` 且 uid 相同）在**自己进程内实例化本地副本**，省去 Binder 开销——但各副本独立，适合无状态/只读数据。另外 `FLAG_SINGLE_USER` 可让多用户共享同一实例。

Q4：grantUriPermission 与 readPermission/readPathPermission 的检查链是怎样的？

两层：**①获取层**——AMS `getContentProviderImpl` 调 `checkContentProviderPermission`，检查 exported、全局 readPermission/writePermission、跨 user 等，不过抛 SecurityException；**②访问层**——Provider 方法入口 `enforceReadPermission`：先看全局权限，再逐个匹配 `pathPermissions`（pathPrefix/pathPattern），最后查 URI 临时授权（`grantUriPermission` 或 intent FLAG_GRANT 写入 system_server 的 GUR，Provider 通过 `checkUriPermission` Binder 回 AMS 验证）。临时授权随接收组件销毁/revoke 失效。

Q5：CursorWindow 满了会怎样？

分两种情况：①结果集多行、单行小——窗口（默认约 2MB，取自 `config_cursorWindowSizeSize`）只装部分行，客户端 `moveToNext` 滑出窗口后经 `IBulkCursor.getWindow(startPos)` 向宿主请求下一块窗口，按窗分页、上层无感；②单行超过窗口容量——填窗失败抛 `SQLiteBlobTooBigException: Row too big to fit into CursorWindow`。本质：CursorWindow 是 ashmem 共享内存，Binder 只传 fd 和 mStartPos，行数据零拷贝。

Q6：Provider 等待超时是 ANR 吗？

不是 ANR，是两种独立的超时机制：宿主 10s 未 publish → `removeProcessLocked(REASON_INITIALIZATION_FAILURE)` 初始化失败被杀；客户端 20s（READY_TIMEOUT = 10s + 10s）未等到 → acquireProvider 返回 null 并打 "Failed to find provider info"。真正的 ANR 在另一条路：客户端拿到 provider 后调用其方法，若宿主**主线程**处理卡住，客户端可通过 `appNotRespondingViaProvider`（unstable 连接）触发 `TimeoutRecord.forContentProvider` 的 ANR，杀的是**宿主**进程。

Q7：stable 与 unstable 引用有什么区别？

`acquireProvider`（stable）：AMS 建立的 `ContentProviderConnection` 会提升宿主进程优先级（不让其轻易被杀），客户端要显式 release；`acquireUnstableProvider`（unstable）：不保活宿主，宿主可能随时被杀——因此 `ContentResolver.query` 用 unstable 引用并在 `DeadObjectException` 时走 `unstableProviderDied + acquireProvider` 恢复重试。设计意图：尽量不因"有人查了下数据"而强制保活一个后台进程。

Q8：客户端进程里 acquireProvider 有并发问题吗？

有专门设计：同 authority+userId 的请求共享一个 `ProviderKey`，多个线程同时未命中时都走 `getContentProvider`（AMS 侧保证第一个 winner），返回 provider=null 的线程在 `key.mLock.wait(20s)`；任何先拿到真实 holder 的线程把结果放进 `key.mHolder` 并 `notifyAll`，等待者取走共享成果——"first one wins + 成果共享"，避免重复冷启动宿主与重复等待。注意拿锁顺序：不能持 AMS 锁去等客户端锁，B binder 线程也不被长期占用。

## 07 调试与源码索引

#### 调试命令

| 命令                                                        | 用途                                                                               |
|-----------------------------------------------------------|----------------------------------------------------------------------------------|
| `adb shell dumpsys activity providers`                    | 查看所有已发布 Provider、发布它们的进程、各连接计数（stable/unstable/waiting）                          |
| `adb shell dumpsys activity providers \| grep -i <auth>`   | 定位某个 authority 的 ContentProviderRecord 与连接状态                                     |
| `adb shell content query --uri content://<auth>/path`     | shell 侧直接查询（走 getContentProviderExternal，同步等待路径）；还有 `content insert/update/call` |
| `adb logcat -s ActivityThread`                            | 客户端侧 "Pub <auth>" 安装日志、"Failed to find provider info" 超时线索                 |
| `adb logcat \| grep -E "checkTime\|getContentProviderImpl"` | 各阶段耗时打点（getProviderByName / start process / done 等）                              |
| `adb shell am kill / am crash ...`                        | 复现宿主死亡场景，观察 unstable 引用的 DeadObjectException 恢复路径                                |

#### 源码索引（AOSP main 分支路径）

| 文件                                                                     | 关注点                                                                                                                                                                                    |
|------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `core/java/android/app/ActivityThread.java`                            | `acquireProvider()`（ProviderKey 等待）、`installContentProviders()`、`installProvider()`、`handleBindApplication()` 中 providers 配发、`notifyContentProviderPublishStatus()`                    |
| `services/core/java/com/android/server/am/ActivityManagerService.java` | `getContentProvider()` / `publishContentProviders()` 入口（实际逻辑在 `mCpHelper`）、超时消息定义                                                                                                      |
| `services/core/java/com/android/server/am/ContentProviderHelper.java`  | `getContentProviderImpl()`（核心决策）、`publishContentProviders()`、`checkContentProviderPermission()`、`processContentProviderPublishTimedOutLocked()`、`generateApplicationProvidersLocked()` |
| `services/core/java/com/android/server/am/ContentProviderRecord.java`  | `singleton`、`canRunHere()`、`newHolder()`、连接列表                                                                                                                                          |
| `services/core/java/com/android/server/am/ProviderMap.java`            | byName/byClass 双注册表、dump（TransferPipe 2s 短超时）                                                                                                                                          |
| `core/java/android/content/ContentResolver.java`                       | `acquireProvider()/acquireUnstableProvider()`、`query()`（DeadObject 恢复、getCount 强制执行）、两个超时常量                                                                                            |
| `core/java/android/database/CursorWindow.java`                         | `nativeCreate / nativeCreateFromParcel / nativeWriteToParcel`（ashmem 共享内存）                                                                                                             |
| `core/java/android/database/sqlite/SQLiteDatabase.java`                | SQLite 查询执行与 fillWindow 数据源头                                                                                                                                                           |
| `core/java/android/content/ContentProvider.java`                       | `attachInfo()`（权限注入 + onCreate 主线程调用）                                                                                                                                                  |
| `core/java/android/app/SharedPreferencesImpl.java`                     | 对照组：锁顺序、异步加载、apply/commit 写盘                                                                                                                                                           |

## 08 一页速查

| 问题          | 答案要点                                                                                                                                                              |
|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 发布入口        | attachApplication → generateApplicationProvidersLocked → bindApplication 携带 providers → handleBindApplication → installContentProviders → publishContentProviders |
| 访问入口        | ContentResolver.acquireProvider → ActivityThread.acquireProvider（本地缓存 → AMS.getContentProvider → getContentProviderImpl）                                          |
| 三种宿主状态      | 已发布（直接返回 binder）/ 暖（进程活，scheduleInstallProvider）/ 冷（startProcessLocked，HostingRecord=CONTENT_PROVIDER）                                                            |
| 等待机制        | App 调用者：AMS 立即回空 holder，客户端 `key.mLock.wait(20s)`，由 `notifyContentProviderPublishStatus` 回调唤醒；shell：system_server 内 `cpr.wait()`                                  |
| 两条超时        | 宿主 publish 10s → 杀进程（REASON_INITIALIZATION_FAILURE）；客户端 ready 20s → "Failed to find provider info"                                                                |
| onCreate 线程 | 宿主主线程（attachInfo 同步调用），慢则拖冷启动、10s 被杀                                                                                                                              |
| 单例语义        | 宿主进程内单实例（ProviderMap 唯一记录）；multiprocess=true 时同 uid 客户端可实例化本地副本；FLAG_SINGLE_USER 跨用户共享                                                                            |
| 权限三层        | exported → read/writePermission（全局）→ pathPermissions（按路径）→ grantUriPermission 临时授权（GUR + checkUriPermission）                                                      |
| 数据通道        | query 等 SQL 操作走 IContentProvider Binder；行数据走 CursorWindow（ashmem ≈2MB），Parcel 只传 startPos + fd；滑出窗口按窗分页，单行超窗抛 SQLiteBlobTooBigException                           |
| 引用计数        | stable 保活宿主需 release；unstable 不保活，宿主死亡 DeadObjectException 自动恢复重试                                                                                                 |

走读结论 Provider 的本质是**"把一次跨进程数据访问，升级成一次带超时、带权限、带进程生命周期的调度事件"**：system_server 是唯一的调度中枢（ProviderMap 是事实上的注册表），宿主进程的生死由使用方的需求驱动，数据面则被刻意从 Binder 通道剥离到 ashmem（CursorWindow），使"控制面小消息、数据面零拷贝"。理解了"空 holder + 两端 wait/notify + 两条超时"这套异步握手，Provider 的一切表象（拉起进程、ANR 争议、publish 超时被杀）都有据可查。对照 SharedPreferencesImpl 可见：没有系统调度参与的存储，永远只是进程的私产。

<div class="dg-card dg-pano"><div class="dg-pano-body">参考源码：aosp-mirror/platform_frameworks_base `main` 分支（2026-11 快照）· ActivityThread.java / ActivityManagerService.java / ContentProviderHelper.java / ContentProviderRecord.java / ProviderMap.java / ContentResolver.java / CursorWindow.java / SQLiteDatabase.java / ContentProvider.java / SharedPreferencesImpl.java</div></div>
{% endraw %}
