---
title: "Launcher 进程启动过程源码走读"
date: 2026-12-23 08:12:00 +0800
layout: post
toc: true
description: "基于 cs.android.com（AOSP main 分支，2026-11 取证）跟踪 system_server 拉起桌面全链路"
categories: [Framework]
tags: [Knowledge, Android, Framework]
permalink: /kb/framework/11-launcher-startup-study-notes/
---
{% raw %}

# Launcher 进程启动过程源码走读

基于 cs.android.com（AOSP main 分支，2026-11 取证）跟踪 system_server 拉起桌面全链路
frameworks/basepackages/apps/Launcher3时序图 ×3

## 00 总览：Launcher 到底是谁

**Launcher（桌面）本质是一个普通应用进程里的一个 Activity**，只是它的 `AndroidManifest.xml` 里声明了：

```xml
<activity android:name="Launcher"
    android:launchMode="singleTask"
    android:clearTaskOnLaunch="true" ...>
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.HOME" />   <!-- 身份证：CATEGORY_HOME -->
        <category android:name="android.intent.category.DEFAULT" />
    </intent-filter>
</activity>

```

系统开机完成后，**system_server** 会构造一个带 `CATEGORY_HOME` 的 Intent，通过 PackageManager 解析出桌面组件（AOSP 上是 `com.android.launcher3/.Launcher`），然后走一条 **「启动 Activity → 发现进程不存在 → 请 Zygote fork 进程 → bindApplication → 下发 Activity 事务 → onCreate」** 的完整链路 —— 这也是所有 Android 应用冷启动的通用路径，Launcher 只是没有"调用者"，由系统自己触发而已。

init解析 init.rcZygotepreload + socketsystem_serverforkSystemServerSystemServer.runstartOtherServicesAMS.systemReady启动总开关startHomeOnAllDisplaysATMS / RootWindowContainerActivityStarter.execute解析 Intent · 建 TaskZygote forkProcess.startActivityThreadmain() 主线程onCreate桌面渲染

图 1 · 全景链路：前半段（init → system_server）见前两篇笔记，本篇从 AMS.systemReady 开始

阅读前提 本篇假定你已读过《init 进程启动》与《Zygote → SystemServer》两篇：Zygote 已就绪并在 `runSelectLoop()` 中监听 socket，system_server 已跑起 `startOtherServices()`。

## 01 阶段一 · systemReady —— 启动桌面的总开关

frameworks/base/services/java/com/android/server/SystemServer.java

system_server 起完所有核心服务后，在 `startOtherServices()` 尾部调用 `systemReady()`：

```java
// SystemServer.startOtherServices()
mActivityManagerService.systemReady(() -> {
    ...  // goingCallback：Phase480/500 相关、Watchdog.start() 等
}, t);
```

frameworks/base/services/core/java/com/android/server/am/ActivityManagerService.java

`systemReady()` 是一个巨大的状态推进函数，其中与本文相关的关键一行 —— **通过 LocalServices 拿到 ATMS 的本地接口，要求在所有屏幕上拉起 Home**：

```java
// ActivityManagerService.systemReady(goingCallback, t)  （节选）
if (bootingSystemUser) {
    t.traceBegin("startHomeOnAllDisplays");
    mAtmInternal.startHomeOnAllDisplays(currentUserId, "systemReady");   // ← Launcher 启动的起点
    t.traceEnd();
}
```

为什么经 mAtmInternal 而不直接调 ATMS？ `mAtmInternal` 的类型是 `ActivityTaskManagerInternal`（抽象类，实现在 ATMS 的内部类 `LocalService`）。AMS 与 ATMS 是两个独立服务，通过 `LocalServices.getService()` 这张"进程内接口表"解耦，避免两大核心服务互相持有引用造成循环依赖。AMS 管进程/广播/服务，ATMS 管 Activity/Task/窗口 —— 桌面启动属于后者。

另外两个 main 分支上值得注意的守护逻辑（防止桌面迟迟起不来）：

- `HOME_LAUNCH_TIMEOUT_MS = 15000`：AMS 侧有 Home 启动超时监控，在 `PHASE_THIRD_PARTY_APPS_CAN_START` 阶段调用 `mService.scheduleHomeTimeout()` 挂上定时器；
- 新增的 `shouldDelayHomeLaunch(userId)`：支持"主题桌面延迟启动"（ThemeHomeDelay），条件满足时 `startHomeOnTaskDisplayArea` 会直接返回 false 先不启动。

### ATMS 侧的入口

frameworks/base/services/core/java/com/android/server/wm/ActivityTaskManagerService.java

```java
// ActivityTaskManagerService.LocalService
@Override
public boolean startHomeOnAllDisplays(int userId, String reason) {
    synchronized (mGlobalLock) {
        return mRootWindowContainer.startHomeOnAllDisplays(userId, reason);
    }
}

// ATMS 还持有 Home Intent 的模板
Intent getHomeIntent() {
    Intent intent = new Intent(mTopAction, mTopData);   // ACTION_MAIN
    intent.addCategory(Intent.CATEGORY_HOME);            // 关键：CATEGORY_HOME
    intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK

            | Intent.FLAG_ACTIVITY_RESET_TASK_IF_NEEDED);

    if (mFactoryTest != FactoryTest.FACTORY_TEST_LOW_LEVEL) {
        intent.addCategory(Intent.CATEGORY_HOME_DEFAULT);
    }
    return intent;
}

```

`RootWindowContainer` 是窗口容器树的根（Android 10 多屏之后 Activity 栈全部挂在 `DisplayContent → TaskDisplayArea → Task` 层级下），所以"在所有屏幕启动桌面"自然由它来分发。

## 02 阶段二 · RootWindowContainer —— 找到 Home Activity

frameworks/base/services/core/java/com/android/server/wm/RootWindowContainer.java

调用链：`startHomeOnAllDisplays → startHomeOnDisplay → startHomeOnTaskDisplayArea`，逐个遍历每个 `TaskDisplayArea`（主屏一个 + 副屏各一个）：

```java
boolean startHomeOnAllDisplays(int userId, String reason) {
    boolean homeStarted = false;
    for (int i = getChildCount() - 1; i >= 0; i--) {
        final int displayId = getChildAt(i).mDisplayId;
        homeStarted |= startHomeOnDisplay(userId, reason, displayId);
    }
    return homeStarted;
}

boolean startHomeOnTaskDisplayArea(int userId, String reason,
        TaskDisplayArea taskDisplayArea, boolean allowInstrumenting, boolean fromHomeKey) {
    ...
    Intent homeIntent = null;
    ActivityInfo aInfo = null;
    if (taskDisplayArea == getDefaultTaskDisplayArea()

            || mWmService.shouldPlacePrimaryHomeOnDisplay(...)) {

        homeIntent = mService.getHomeIntent();          // 主屏：CATEGORY_HOME
        aInfo = resolveHomeActivity(userId, homeIntent); // PMS 解析出 launcher3
    } else if (shouldPlaceSecondaryHomeOnDisplayArea(taskDisplayArea)) {
        Pair<ActivityInfo, Intent> info = resolveSecondaryHomeActivity(userId, taskDisplayArea);
        aInfo = info.first;                              // 副屏：secondary home
        homeIntent = info.second;
    }
    if (aInfo == null || homeIntent == null) return false;
    if (!canStartHomeOnDisplayArea(aInfo, taskDisplayArea, allowInstrumenting)) return false;
    ...

    // 把 Intent 的 component 收敛为解析出的具体组件，补 flag 与 reason
    homeIntent.setComponent(new ComponentName(
            aInfo.applicationInfo.packageName, aInfo.name));
    homeIntent.setFlags(homeIntent.getFlags() | FLAG_ACTIVITY_NEW_TASK);
    homeIntent.putExtra(WindowManagerPolicy.EXTRA_START_REASON, reason);

    // reason 拼上 userId/displayId，供 ANR 调试核对"到底是哪个 Home 被启动"
    final String myReason = reason + ":" + userId + ":"
            + UserHandle.getUserId(aInfo.applicationInfo.uid) + ":"
            + taskDisplayArea.getDisplayId();
    mService.getActivityStartController().startHomeActivity(homeIntent, aInfo, myReason,
            taskDisplayArea);
    return true;
}
```

`resolveHomeActivity()` 内部经 `mTaskSupervisor.resolveIntent()` 走 PMS 的 `queryIntentActivities`，按 `CATEGORY_HOME` 做最优匹配 —— 这就是"哪个 App 是桌面"的仲裁现场。若找不到 Home（例如用户把所有桌面都卸了），会 `Slogf.wtf` 并返回 null，系统只剩 Recents/无桌面状态。

## 03 阶段三 · ActivityStartController / ActivityStarter —— 建 Task、造 ActivityRecord

frameworks/base/services/core/java/com/android/server/wm/ActivityStartController.java

```java
void startHomeActivity(Intent intent, ActivityInfo aInfo, String reason,
        TaskDisplayArea taskDisplayArea) {
    final ActivityOptions options = ActivityOptions.makeBasic();
    options.setLaunchWindowingMode(WINDOWING_MODE_FULLSCREEN);
    if (!ActivityRecord.isResolverActivity(aInfo.name)) {
        options.setLaunchActivityType(ACTIVITY_TYPE_HOME);  // 标记 home 类型 root task
    }
    ...
    mSupervisor.beginDeferResume();
    final Task rootHomeTask;
    try {
        rootHomeTask = taskDisplayArea.getOrCreateRootHomeTask(ON_TOP);  // 确保 home 根任务存在
    } finally {
        mSupervisor.endDeferResume();
    }

    mLastHomeActivityStartResult = obtainStarter(intent, "startHomeActivity: " + reason)
            .setOutActivity(tmpOutRecord)
            .setCallingUid(0)          // uid 0：以 root/系统身份启动，绕过 BAL 限制
            .setActivityInfo(aInfo)
            .setActivityOptions(options.toBundle(), ...)
            .execute();
    ...
}

```

frameworks/base/services/core/java/com/android/server/wm/ActivityStarter.java

`ActivityStarter` 是单次启动请求的"执行器"（用完即回收），main 分支上的主干调用链：

```java
execute()                          // Request 已带 homeIntent + aInfo
 └─ executeRequest(mRequest)
      ├─ BackgroundActivityStartController.checkBackgroundActivityStart(...)   // BAL 检查
      ├─ new ActivityRecord.Builder(mService).setCaller(...).build()        // 造 ActivityRecord
      └─ startActivityUnchecked(...)
           └─ startActivityInner(...)

 ├─ computeLaunchingTaskFlags() / getOrCreateTask()   // NEW_TASK → 落入 root home task
                ├─ mTargetRootTask.startActivityLocked(mStartActivity, ...)
                └─ if (mDoResume)
                     mRootWindowContainer.resumeFocusedTasksTopActivities(
                             mTargetRootTask, mStartActivity, mOptions, mTransientLaunch);
```

此时的状态 ActivityRecord 已创建并挂在 root home task 的栈顶，**但整个 `com.android.launcher3` 进程还不存在**。`ActivityStarter` 从头到尾没有接触过"进程"概念 —— 进程的事，交给下一棒的 resume 流程。

## 04 阶段四 · Resume 流程 —— 发现进程不存在

frameworks/base/services/core/java/com/android/server/wm/RootWindowContainer.java → Task.java → ActivityTaskSupervisor.java

```java
// RootWindowContainer：对焦点 root task 逐个 resume
boolean resumeFocusedTasksTopActivities(Task targetRootTask, ActivityRecord target,
        ActivityOptions targetOptions, boolean deferPause) {
    ...
    if (targetRootTask != null
            && (targetRootTask.isTopRootTaskInDisplayArea()

                || getTopDisplayFocusedRootTask() == targetRootTask)) {

        result = targetRootTask.resumeTopActivityUncheckedLocked(target, targetOptions, deferPause);
    }
    ...
}

```

`Task.resumeTopActivityUncheckedLocked → resumeTopActivityInnerLocked` 发现栈顶 `Launcher` 的 `ActivityRecord` 没有附着进程（`r.attachedToProcess() == false`），于是进入 `ActivityTaskSupervisor.startSpecificActivity()`：

```java
// ActivityTaskSupervisor（main 分支原文）
void startSpecificActivity(ActivityRecord r, boolean andResume, boolean checkConfig) {
    // Is this activity's application already running?
    final WindowProcessController wpc =
            mService.getProcessController(r.processName, r.info.applicationInfo.uid);
    boolean knownToBeDead = false;
    if (wpc != null && wpc.hasThread()) {
        try {
            realStartActivityLocked(r, wpc, andResume, checkConfig);  // 进程活着 → 直接下发事务
            return;
        } catch (RemoteException e) { ... knownToBeDead = true; ... }
    }

    ...
    final boolean isTop = andResume && r.isTopRunningActivity();
    mService.startProcessAsync(r, knownToBeDead, isTop,
            isTop ? HostingRecord.HOSTING_TYPE_TOP_ACTIVITY
                  : HostingRecord.HOSTING_TYPE_ACTIVITY);   // 进程不存在 → 异步拉进程
}
```

HOSTING_TYPE_TOP_ACTIVITY 的意义 `HostingRecord` 记录"进程为什么被拉起"。Launcher 进程的 hostingType 是 `top-activity`，它影响 Zygote fork 时的调度提示（`isTopApp` → 预置 has-foreground-activities），也影响后续 oom_adj 权重判定。这也是为什么开机后用 `dumpsys activity processes` 能看到 launcher 进程的 hosting 记录。

`mService.startProcessAsync()`（ATMS）并不在调用线程上直接 fork，而是 `mH.sendMessage(START_PROCESS_MSG)` 扔给 ATMS 自己的 handler，再经 `ActivityManagerInternal.startProcess()` 回到 AMS 的 `startProcessLocked()` —— 把"启动 Activity 的锁上下文"与"启动进程的耗时操作"隔离。

## 05 阶段五 · ProcessList —— 请 Zygote fork 出 Launcher 进程

frameworks/base/services/core/java/com/android/server/am/ProcessList.java

```java
// ProcessList.startProcessLocked(...) （节选）
// Start the process. It will either succeed and return a result containing
// the PID of the new process, or else throw a RuntimeException.
final String entryPoint = "android.app.ActivityThread";   // 新进程的入口类
return startProcessLocked(hostingRecord, entryPoint, app, uid, gids, runtimeFlags, ...);

// 异步启动（FLAG_PROCESS_START_ASYNC 默认开）：
if (mService.mConstants.FLAG_PROCESS_START_ASYNC) {
    mService.mProcStartHandler.post(() -> handleProcessStart(app, entryPoint, gids, ...));
}
// handleProcessStart → 真正发起 fork 请求：
startResult = Process.start(entryPoint, app.processName, uid, uid, gids, runtimeFlags,
        mountExternal, app.info.targetSdkVersion, seInfo, requiredAbi, instructionSet,
        app.info.dataDir, invokeWith, app.info.packageName, zygotePolicyFlags, isTopApp,
        app.getDisabledCompatChanges(), pkgDataInfoMap, allowlistedAppDataInfoMap,
        bindMountAppsData, bindMountAppStorageDirs, bindOverrideSysprops,
        new String[]{PROC_START_SEQ_IDENT + app.getStartSeq()});
// fork 完成后持 AMS 锁登记 pid / WindowProcessController：
synchronized (mService) {
    handleProcessStartedLocked(app, startResult, startSeq);
}

```

- `Process.start()`（`android.os.Process`）最终委托 `ZygoteProcess` 单例：`start → startViaZygote → zygoteSendArgsAndGetResult`，把整包启动参数（uid/gids/seInfo/entryPoint/startSeq…）写入 `/dev/socket/zygote`。若开了 USAP（未特化应用池），优先尝试 `attemptUsapSend()` 从预 fork 池里领一个。
- Zygote 侧 `ZygoteConnection.processCommand()` → `forkAndSpecialize()`：fork + 特化（setuid/gid、selinux 上下文、资源去 preload 化）。fork 返回两次，**子进程**走 `handleChildProc → RuntimeInit.zygoteInit`，native 侧 `startVm/startReg` 早已随 Zygote 完成且 COW 共享，然后**反射调用 entryPoint —— `ActivityThread.main()`** 。

- `PROC_START_SEQ_IDENT + startSeq` 是这轮启动的全局自增序号：AMS 侧 `mPendingStarts` 以它为 key 存 ProcessRecord，进程回来 `attachApplication(mAppThread, startSeq)` 时靠它对号入座。
- 超时保护：`PROC_START_TIMEOUT = 10s`（fork 没回音）与 `BIND_APPLICATION_TIMEOUT = 15s`（绑应用没回音），超时走 `handleProcessStartOrKillTimeoutLocked`。

fork 细节回顾 这一段与《Zygote → SystemServer》笔记同源：Zygote 父进程继续 `runSelectLoop()` 等下一个请求；子进程关掉继承的 server socket、`Zygote.callNativeForkAndSpecialize` 后通过抛出的 `Runnable` 一去不回地进入 `ActivityThread.main()`。此时 **Launcher 进程 = Zygote 的轻量克隆**：已加载的类、资源、JNI 表全部共享物理页。

## 06 阶段六 · ActivityThread.main —— 新进程的第一次心跳

frameworks/base/core/java/android/app/ActivityThread.java

```java
public static void main(String[] args) {
    Trace.traceBegin(Trace.TRACE_TAG_ACTIVITY_MANAGER, "ActivityThreadMain");
    ...
    Environment.initForCurrentUser();
    ...
    // 占位进程名，attach 后由 bindApplication 改成 com.android.launcher3
    Process.setArgV0("<pre-initialized>");

    Looper.prepareMainLooper();            // 主线程消息循环

    ActivityThread thread = new ActivityThread();
    thread.attach(false, startSeq);         // false = 非 system 进程；startSeq 对号入座

    if (sMainThreadHandler == null) {
        sMainThreadHandler = thread.getHandler();   // 内部类 H
    }
    ...
    Looper.loop();                        // 消息循环：此后一切生命周期都走 H 的消息
    throw new RuntimeException("Main thread loop unexpectedly exited");
}

private void attach(boolean system, long startSeq) {
    ...
    if (!system) {
        ...
        final IActivityManager mgr = ActivityManager.getService();
        try {
            mgr.attachApplication(mAppThread, startSeq);   // Binder 调 system_server
        } catch (RemoteException ex) {
            throw ex.rethrowFromSystemServer();
        }
    }
    ...
}

```

`mAppThread` 是 `ApplicationThread`（`ActivityThread` 的内部 Binder stub）—— 从此刻起，system_server 拿着它就能对这个新进程"下指令"（bindApplication、scheduleTransaction、scheduleCrash…）。

### AMS.attachApplicationLocked —— 双向握手

frameworks/base/services/core/java/com/android/server/am/ActivityManagerService.java

```java
// AMS.attachApplication → attachApplicationLocked(app /*IApplicationThread*/, pid)
if (appPid > 0 && app != null) {          // 用 startSeq 从 mPendingStarts 找回 ProcessRecord
    handleProcessStartedLocked(app, ...);   // 登记 pid、WindowProcessController.makeActive
}
...
thread.bindApplication(processName, appInfo, providers, ...);   // → 进程初始化指令
...
if (mAtmInternal.attachApplication(startSeq)) {   // → ATMS：栈顶 Activity 等进程就绪了
    didSomething = true;
}

```

两路下发，**一先一后**：

1. `bindApplication()`：告诉新进程"你是谁"（进程名、ApplicationInfo、**要安装的 ContentProvider 列表**、Configuration、compat 信息…），客户端转成 `H.BIND_APPLICATION` 消息异步执行 `handleBindApplication()`；
2. `mAtmInternal.attachApplication(startSeq)`：ATMS 用 `WindowProcessControllerMap` 按 startSeq 找到 `WindowProcessController`，交给 `ActivityTaskSupervisor.attachApplication(app)` 遍历 root task，对栈顶待启动的 Activity 调 `realStartActivityLocked()`。

客户端 `handleBindApplication()` 依次完成：改进程名 `Process.setArgV0(data.processName)` → 建LoadedApk/Context → `installContentProviders()`（Launcher3 没有 provider 也会走流程）→ 创建 `Application` 并回调 `onCreate()`。main 分支还在 AMS 侧加了 `BIND_APPLICATION_TIMEOUT`（15s 软/硬超时消息 82/83）盯这一步。

## 07 阶段七 · realStartActivityLocked —— 把 onCreate 下发到新进程

frameworks/base/services/core/java/com/android/server/wm/ActivityTaskSupervisor.java

```java
final boolean realStartActivityLocked(ActivityRecord r, WindowProcessController proc,
        boolean andResume, boolean checkConfig) {
    final Task task = r.getTask();
    ...
    r.startLaunchTickingLocked();       // 启动耗时打点（ANR 排查用）
    r.setProcess(proc);
    ...
    // ① 创建 activity 启动事务（main 分支已不再用 ClientTransaction.obtain() 拼包）
    final LaunchActivityItem launchActivityItem = new LaunchActivityItem(r.token, r.intent,
            System.identityHashCode(r), r.info, procConfig, overrideConfig, deviceId,
            r.getFilteredReferrer(...), task.voiceInteractor, proc.getReportedProcState(),
            r.getSavedState(), ..., results, newIntents, ..., fragmentToken, ...);

    // ② 期望的最终生命周期状态
    final ActivityLifecycleItem lifecycleItem;
    if (andResume) {
        lifecycleItem = new ResumeActivityItem(r.token, isTransitionForward, ...);
    } else if (r.isVisibleRequested()) { ... }

    // ③ 经 ClientTransactionListener 走 Binder 下发到 Launcher 进程的 IApplicationThread
    mService.getLifecycleManager().scheduleTransactionItems(
            proc.getThread(),
            true /* shouldDispatchImmediately */,
            launchActivityItem,
            lifecycleItem);
    ...
    catch (RemoteException e) {
        if (r.launchFailed) {          // 第二次失败：放弃，标记 2nd-crash
            proc.appDied("2nd-crash");
            r.finishIfPossible("2nd-crash", false /* oomAdj */);
            return false;
        }
        r.launchFailed = true;        // 第一次失败：杀进程重来
        throw e;
    }
}

```

### 客户端执行事务

Launcher 进程的 Binder 线程收到事务后 `sendMessage(EXECUTE_TRANSACTION)`，主线程 `H` 里由 `TransactionExecutor` 处理 —— **回调与生命周期状态两段式**：

```java
// TransactionExecutor.execute(transaction)
executeCallbacks(transaction);
// → LaunchActivityItem.execute()
//   → client.handleLaunchActivity(r, ...)
//     → performLaunchActivity():
//        java.lang.ClassLoader cl = appContext.getClassLoader();
//        activity = mInstrumentation.newActivity(cl, component.getClassName(), r.intent);
//        activity.attach(appContext, this, r.token, ...,);   // Window/FragmentManager 装配
//        mInstrumentation.callActivityOnCreate(activity, r.state);  → Launcher.onCreate()
executeLifecycleState(transaction);
// → 生命周期事务推进到 ResumeActivityItem 目标态 RESUMED → handleResumeActivity → onResume()
```

### Launcher3.onCreate —— 真正的桌面

packages/apps/Launcher3/src/com/android/launcher3/Launcher.java（以 LineageOS lineage-24.0 跟踪，与 AOSP main 同构）

```java
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    LauncherAppState app = LauncherAppState.getInstance(this);
    mModel = app.getModel();            // 旧版为 app.setLauncher(this)
    ...
    setupViews();                       // inflate R.layout.launcher，装配 Workspace/Hotseat 等
    setContentView(getRootView());
    ...
    if (useModelRepositoryBinding()) {
        mModel.activate();
    } else {
        mModel.addCallbacksAndLoad(modelCallbacks);  // 注册回调并触发 LoaderTask 异步加载
    }
}
```

`LauncherModel.addCallbacksAndLoad()` 起一个后台 `LoaderTask`：读 LauncherProvider / Workspace 数据库，把桌面图标、文件夹、小部件绑定回 UI（`bindWorkspace... / finishBindingItems`）。此后 `ResumeActivityItem` 推进到 `onResume`，首帧渲染完成，**用户看到桌面 —— Launcher 进程启动闭环**。

## 08 完整时序图

<div class="dg-card dg-seq">
<div class="dg-head">SystemServermain 线程system_serverAMS · ATMS · WMS · ProcessListZygoterunSelectLoopLauncher 进程com.android.launcher3A. 系统触发：建 Task（进程尚不存在）B. fork 进程C. 进程初始化 + 下发 Activity 事务</div>
<ol class="dg-steps">
<li><span class="dg-num">01</span><div class="dg-text">mActivityManagerService.systemReady(goingCallback)</div></li>
<li><span class="dg-num">02</span><div class="dg-text">mAtmInternal.startHomeOnAllDisplays(uid, "systemReady")AMS 经 LocalServices 调 ATMS 本地接口，进入 WM 侧</div></li>
<li><span class="dg-num">03</span><div class="dg-text">RootWindowContainer.startHomeOnTaskDisplayArea()getHomeIntent() [CATEGORY_HOME] → resolveHomeActivity() [PMS 解析 launcher3]</div></li>
<li><span class="dg-num">04</span><div class="dg-text">ActivityStartController.startHomeActivity()getOrCreateRootHomeTask() → obtainStarter(intent, "startHomeActivity").execute()</div></li>
<li><span class="dg-num">05</span><div class="dg-text">ActivityStarter: executeRequest → startActivityInnernew ActivityRecord → 落入 root home task（ACTIVITY_TYPE_HOME）</div></li>
<li><span class="dg-num">06</span><div class="dg-text">resumeFocusedTasksTopActivities → Task.resumeTopActivityUncheckedLockedstartSpecificActivity(): r.attachedToProcess()==false → mService.startProcessAsync()</div></li>
<li><span class="dg-num">07</span><div class="dg-text">ATMS.startProcessAsync [H 消息] → AMS.startProcessLockedProcessList: entryPoint="android.app.ActivityThread"，mPendingStarts[startSeq]=app</div></li>
<li><span class="dg-num">08</span><div class="dg-text">Process.start(...) → 写 /dev/socket/zygote（USAP 优先）</div></li>
<li><span class="dg-num">09</span><div class="dg-text">ZygoteConnection: forkAndSpecialize()fork 返回两次；父进程继续 runSelectLoop()</div></li>
<li><span class="dg-num">10</span><div class="dg-text">子进程: RuntimeInit.zygoteInit → 反射 ActivityThread.main()Looper.prepareMainLooper → Looper.loop()</div></li>
<li><span class="dg-num">11</span><div class="dg-text">attachApplication(mAppThread, startSeq) [Binder → system_server]</div></li>
<li><span class="dg-num">12</span><div class="dg-text">attachApplicationLocked: mPendingStarts[startSeq] 找回 ProcessRecord → makeActive</div></li>
<li><span class="dg-num">13</span><div class="dg-text">thread.bindApplication(processName, appInfo, providers, ...) → H.BIND_APPLICATION客户端 handleBindApplication: setArgV0("com.android.launcher3") → 装 provider → Application.onCreate</div></li>
<li><span class="dg-num">14</span><div class="dg-text">mAtmInternal.attachApplication(startSeq) → Supervisor.attachApplication</div></li>
<li><span class="dg-num">15</span><div class="dg-text">realStartActivityLocked(): 构造 LaunchActivityItem + ResumeActivityItem</div></li>
<li><span class="dg-num">16</span><div class="dg-text">scheduleTransactionItems(IApplicationThread, [Launch, Resume]) [Binder]</div></li>
<li><span class="dg-num">17</span><div class="dg-text">TransactionExecutor.executeLaunchActivityItem → performLaunchActivity → Launcher.onCreate()ResumeActivityItem → handleResumeActivity → onResume()</div></li>
<li><span class="dg-num">18</span><div class="dg-text">事务完成：Activity 进入 RESUMED，首帧渲染（桌面可见）关键认知：Launcher 与普通 App 的冷启动路径完全一致 —— 唯一的区别是"调用者"为 systemReady，Intent 带 CATEGORY_HOME⑧⑨ 之间若 10s 无回音触发 PROC_START_TIMEOUT；⑬ 若 15s 无回音触发 BIND_APPLICATION_TIMEOUT（main 分支新增软/硬双超时）</div></li>
</ol></div>


图 2 · Launcher 进程启动完整时序（A 系统触发 → B fork → C 初始化与事务下发）

### 事务的客户端视角

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">system_server · ClientTransactionListenerscheduleTransactionItems(thread, LaunchActivityItem, ResumeActivityItem)Binder 跨进程</div>
<div class="dg-down">↓</div>
<div class="dg-node">IApplicationThread.scheduleTransactionLauncher 主线程 · H.EXECUTE_TRANSACTIONTransactionExecutor.execute(transaction)先执行再推进executeCallbacks()LaunchActivityItem.execute()</div>
<div class="dg-down">↓</div>
<div class="dg-node">handleLaunchActivity</div>
<div class="dg-down">↓</div>
<div class="dg-node">performLaunchActivity</div>
<div class="dg-down">↓</div>
<div class="dg-node">Launcher.onCreate()executeLifecycleState()目标状态 RESUMED</div>
<div class="dg-down">↓</div>
<div class="dg-node">ResumeActivityItem.execute()</div>
<div class="dg-down">↓</div>
<div class="dg-node">handleResumeActivity</div>
<div class="dg-down">↓</div>
<div class="dg-node">Launcher.onResume() + 首帧事务保证顺序：必然先 onCreate 后 onResume；Binder 失败时 system_server 侧按 launchFailed 标记杀进程重试，第二次仍失败</div>
<div class="dg-down">↓</div>
<div class="dg-node">proc.appDied("2nd-crash")，Activity finish</div>
</div>
</div>

图 3 · ClientTransaction 两段式执行：回调（创建 Activity）+ 生命周期状态（推进到 RESUMED）

## 09 关键类速查表

| 类 / 方法                                                          | 所属进程                   | 职责                                                                                           |
|-----------------------------------------------------------------|------------------------|----------------------------------------------------------------------------------------------|
| `ActivityManagerService.systemReady`                            | system_server          | 启动桌面总开关：`mAtmInternal.startHomeOnAllDisplays(uid, "systemReady")`                            |
| `ActivityTaskManagerService.LocalService`                       | system_server          | ATMS 暴露给 AMS 的进程内接口；持有 `getHomeIntent()` 模板                                                  |
| `RootWindowContainer.startHomeOnTaskDisplayArea`                | system_server          | 逐 TaskDisplayArea 解析 Home 组件、拼装 Intent、交给 StartController                                    |
| `ActivityStartController.startHomeActivity`                     | system_server          | 确保 root home task 存在，`obtainStarter().execute()`                                             |
| `ActivityStarter`                                               | system_server          | execute → executeRequest → startActivityInner：造 ActivityRecord、入 Task、触发 resume              |
| `ActivityTaskSupervisor`                                        | system_server          | `startSpecificActivity`（分叉点）与 `realStartActivityLocked`（下发事务）                                |
| `ProcessList.startProcess`                                      | system_server          | 三分支（WebView/AppZygote/普通 Zygote）调 `Process.start`；entryPoint 固定 `android.app.ActivityThread` |
| `ZygoteProcess / ZygoteConnection`                              | system_server / zygote | socket 参数下发与 `forkAndSpecialize`；USAP 池优化                                                    |
| `ActivityThread`                                                | Launcher 进程            | main → attach → attachApplication；H 消息循环处理 bindApplication 与事务                               |
| `TransactionExecutor / LaunchActivityItem / ResumeActivityItem` | Launcher 进程            | 两段式执行：创建 Activity + 推进到 RESUMED                                                              |
| `Launcher / LauncherModel`                                      | Launcher 进程            | onCreate 装配视图；Model 后台 LoaderTask 绑定工作区数据                                                    |

## 10 思考题

Q1 · 按 Home 键回到桌面和开机首次启动桌面，走的路径一样吗？

不一样。按 Home 键是 Launcher 进程已存在的场景：startActivity 解析后 `startSpecificActivity` 里 `wpc.hasThread()` 为 true，直接 `realStartActivityLocked` 下发事务，**不再 fork**。开机首次启动则必须先走 `startProcessAsync → Process.start → fork`。两者汇合点在 resume 流程。

Q2 · 为什么 bindApplication 和启动 Activity 是两条独立指令，而不是合并成一个事务？

进程初始化（装 provider、建 ClassLoader、Application.onCreate）是**进程级**的一次性动作；Activity 启动是**组件级**、可反复发生。ATMS 也不知道 bindApplication 何时完成，把两者解耦后，Activity 事务只要进程"活"了就能下发与重试（launchFailed 机制），职责边界更干净。

Q3 · startSeq 是干什么的？

异步启动进程后，AMS 不能靠 pid 找回 ProcessRecord（fork 时刻 pid 还没定），于是 `mPendingStarts` 用全局自增 startSeq 暂存请求；新进程 `attachApplication(mAppThread, startSeq)` 时凭序号对号入座，再把 pid 登记进 PidMap。它同时是 PROC_START_TIMEOUT 判定的依据。

Q4 · Launcher 启动过程中抛出 ActivityNotFoundException 会怎样？

`resolveHomeActivity` 返回 null → `startHomeOnTaskDisplayArea` 直接 false，系统无桌面可显示。AMS 的 Home 超时（15s）监控会记日志，但不会崩溃 —— 所以"卸载所有桌面"的机器表现为黑屏 + logcat 里的 `No home screen found` wtf，而不是 boot loop。

Q5 · 副屏的桌面从哪来？

`startHomeOnTaskDisplayArea` 对非默认 DisplayArea 走 `resolveSecondaryHomeActivity()`，使用 `getSecondaryHomeIntent()`（可带 `vdmCustomHome()` 自定义桌面组件），副屏可以跑与主屏不同的 Home 实现。主屏 Home 永远只有一个。

## 11 总结

1. **触发**：`SystemServer → AMS.systemReady → mAtmInternal.startHomeOnAllDisplays("systemReady")`，从 AMS 世界切入 ATMS/WM 世界。
2. **定位**：`RootWindowContainer` 逐屏解析 `CATEGORY_HOME` Intent（PMS 仲裁出 launcher3），`ActivityStartController` 确保 root home task 后交给 `ActivityStarter.execute()`。
3. **建栈**：`executeRequest → startActivityInner` 创建 ActivityRecord 放入 home task，再 `resumeFocusedTasksTopActivities`。
4. **fork**：resume 发现无进程 → `startProcessAsync → ProcessList.startProcess → Process.start` 经 socket 请 Zygote `forkAndSpecialize`，entryPoint = `android.app.ActivityThread`。
5. **握手**：新进程 `ActivityThread.main → attach(false, startSeq) → AMS.attachApplicationLocked`：先 `bindApplication`（进程初始化），后 `mAtmInternal.attachApplication`（Activity 事务）。

6. **显形**：`realStartActivityLocked` 下发 `LaunchActivityItem + ResumeActivityItem` 事务，客户端 `performLaunchActivity → Launcher.onCreate`，Model 异步绑定工作区，首帧上屏 —— 桌面启动完成。

一句话记住 Launcher 的启动 = **"系统自己点了一次图标"**：CATEGORY_HOME 的 Intent 在 systemReady 时被系统发起，剩下的每一步（冷启动 → fork → bindApplication → onCreate）与用户点击图标启动任意 App **完全同构**。读懂这一条链路，就读懂了 Android 所有应用的冷启动。

### 参考源码（AOSP main 分支）

- frameworks/base/services/java/com/android/server/SystemServer.java
- frameworks/base/services/core/java/com/android/server/am/ActivityManagerService.java（systemReady / attachApplicationLocked）
- frameworks/base/services/core/java/com/android/server/wm/ActivityTaskManagerService.java（getHomeIntent / LocalService）
- frameworks/base/services/core/java/com/android/server/wm/RootWindowContainer.java（startHomeOn* 全家族）
- frameworks/base/services/core/java/com/android/server/wm/ActivityStartController.java / ActivityStarter.java / ActivityTaskSupervisor.java / Task.java
- frameworks/base/services/core/java/com/android/server/am/ProcessList.java（startProcess / handleProcessStartedLocked）
- frameworks/base/core/java/android/app/ActivityThread.java（main / attach / handleBindApplication / performLaunchActivity）
- frameworks/base/core/java/android/os/Process.java · android.app.ZygotePreload 相关：ZygoteProcess（socket/USAP）
- packages/apps/Launcher3/src/com/android/launcher3/Launcher.java（onCreate / Model 绑定）
{% endraw %}
