---
title: "ANR 与 Watchdog 源码走读"
date: 2026-12-23 08:16:00 +0800
layout: post
toc: true
description: "超时矩阵 → appNotResponding → AnrHelper → /data/anr traces → 弹框/静默/kill · 基于 AOSP main 分支（2026…"
categories: [Framework]
tags: [Knowledge, Android, Framework]
permalink: /kb/framework/15-anr-watchdog-study-notes/
---
{% raw %}

# ANR 与 Watchdog 源码走读

超时矩阵 → appNotResponding → AnrHelper → /data/anr traces → 弹框/静默/kill　·　基于 AOSP `main` 分支（2026-11 快照，经 aosp-mirror GitHub 镜像取证），代码有删减、行号以实际拉取快照为准

先立住三个容易答错的点（2026-11 main 分支取证） ① **ANR 不一定弹框**：`ProcessErrorStateRecord.isSilentAnr()` 返回 true（后台进程且不可见）时直接 `killLocked("bg anr")`，全程无对话框。
② **ANR 进程不一定当场被杀**：前台 ANR 只是把 `SHOW_NOT_RESPONDING_UI_MSG` 发给 `mUiHandler` 弹框，用户点"等待"就继续活着；`WindowProcessController.appNotResponding()` 返回 true（有 ANR controller 接管）时 AMS 甚至直接 return。
③ **Watchdog ≠ ANR**：Watchdog 监护的是 `system_server` 自己的关键线程/锁，超时输出 trace 后 `Process.killProcess(myPid) + System.exit(10)` **自杀重启整个 framework**；ANR 是杀（或惩罚）某个 App 进程。

## 00 全链路鸟瞰

一句话概括：**system_server 里到处埋着"闹钟"（超时矩阵），任何一个前台组件超过配额没干完活，AMS 就把 ANR 事件排进 `AnrHelper` 队列；AnrConsumer 线程异步收集 `/data/anr/` 下的全量 trace，再按"可见性"决定弹框还是静默杀掉。而 system_server 自身卡死则由 Watchdog 用另一套更狠的机制兜底——杀自己。**

App 主线程InputDispatcher(native)AMS / WMSAnrHelperAnrConsumer 线程输入事件派发后 5s 无响应no_window_response → AMS.appNotRespondingmAnrHelper.appNotRespondingAnrRecord 入队 + 去重early dump 先抢 trace（几秒就陈旧）dumpStackTracesTempFile（early executor）AnrConsumerThread 出队处理写 /data/anr/ tracedropbox "anr" + statsdProcessErrorStateRecord.appNotRespondingisSilentAnr?后台且不可见 → kill("bg anr")否 → 弹 ANR 对话框SHOW_NOT_RESPONDING_UI_MSG → 用户选择关闭/等待

图 1 · ANR 判定主链路：超时探测 → AnrHelper 异步收集 → 可见性分流（弹框 or 静默杀）。广播/Service/Provider 超时从各自的定时消息进入同一入口

为什么收集 trace 要异步 + "抢跑"？
 源码注释原话：主进程的 dump *"can go stale in a few hundred milliseconds, and the average full ANR dump takes a few seconds"*（AnrHelper.java）。所以 `appNotResponding()` 一进来就先把 **肇事 pid** 丢给 early dump 线程池立刻抓快照，剩余 pid（系统进程、对端进程等）排队由 AnrConsumer 慢慢补。这就是为什么 `/data/anr/` 里肇事进程的栈往往"最新鲜"，后面的系统进程栈反而可能是几秒后的状态。

## 01 ANR 超时矩阵

硬数字所有数值均从 main 分支源码常量中核实（`Build.HW_TIMEOUT_MULTIPLIER` 为编译期倍率，默认 1，下表按默认值写）：

| 类型                   | 超时     | 常量（实际取证的值）                                                                                                                                                    | 源码位置                                                                                                                                                                                         |
|----------------------|--------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **输入事件派发**           | `5s`   | `IInputConstants.UNMULTIPLIED_DEFAULT_DISPATCHING_TIMEOUT_MILLIS = 5000` → `InputConstants.DEFAULT_DISPATCHING_TIMEOUT_MILLIS = 5000 × HW_TIMEOUT_MULTIPLIER` | `core/java/android/os/IInputConstants.aidl:26`、`InputConstants.java:21`；Java 侧由 `ActivityTaskManagerService` 读取（instrumentation 调试时放宽为 60s，`INSTRUMENTATION_KEY_DISPATCHING_TIMEOUT_MILLIS`） |
| **前台广播**             | `10s`  | `BROADCAST_FG_TIMEOUT = 10 * 1000 * HW_TIMEOUT_MULTIPLIER`                                                                                                    | `ActivityManagerService.java:581`，构造 `foreConstants` 注入 `BroadcastQueueModernImpl`（~L18960）                                                                                                  |
| **后台广播**             | `60s`  | `BROADCAST_BG_TIMEOUT = 60 * 1000 * HW_TIMEOUT_MULTIPLIER`                                                                                                    | `ActivityManagerService.java:582`，注入 `backConstants`；modern impl 按 `r.isForeground()` 选 `mFgConstants.TIMEOUT / mBgConstants.TIMEOUT`（`BroadcastQueueModernImpl.java:1145`）                  |
| **Service（前台）**      | `20s`  | `DEFAULT_SERVICE_TIMEOUT = 20 * 1000 * HW_TIMEOUT_MULTIPLIER`                                                                                                 | `ActivityManagerConstants.java:313`；`ActiveServices` 按 `execStartForeground` 与进程前台态选择（L7536-7537）                                                                                            |
| **Service（后台）**      | `200s` | `DEFAULT_SERVICE_BACKGROUND_TIMEOUT = DEFAULT_SERVICE_TIMEOUT * 10`                                                                                           | `ActivityManagerConstants.java:318`                                                                                                                                                          |
| **Provider publish** | `10s`  | `CONTENT_PROVIDER_PUBLISH_TIMEOUT_MILLIS = 10 * 1000 * HW_TIMEOUT_MULTIPLIER`                                                                                 | `ContentResolver.java:786`；AMS 以 `CONTENT_PROVIDER_PUBLISH_TIMEOUT_MSG` 定时（`ActivityManagerService.java:4619-4622`）                                                                          |

别把矩阵背成"拍脑袋数字" 面试说出数值只是及格线，加分点是说出**乘数机制**：所有值都乘 `Build.HW_TIMEOUT_MULTIPLIER`（给低速车机/IoT 设备留余量），且多数可通过 Settings/DeviceConfig 覆盖（如 `BroadcastConstants` 走 `Settings.Global.BROADCAST_FG_CONSTANTS`）。另外注意：现代广播队列里**前台/后台是两条独立配置**，超时值由 `BroadcastRecord.isForeground()` 决定，不是队列级别一刀切。

### 还有几个不进经典矩阵、但同属一族的超时

- **App 启动 ANR**：`TimeoutRecord.forAppStart()`（AMS ~L5028），进程启动后迟迟不进入 idle 也走 `mAnrHelper` 同一条链路。
- **startForeground 超时**：`SERVICE_START_FOREGROUND_TIMEOUT`（`ActivityManagerConstants`），`startForeground()` 迟迟不被调用的另一半检测。
- **输入 60s 特例**：instrumentation 运行时输入超时放宽到 60 秒，自动化测试不再被 5s 打断。

## 02 ANR 判定链路源码走读

### 2.1 入口收敛：AMS.appNotResponding

frameworks/base/services/core/java/com/android/server/am/ActivityManagerService.java

```java
// AMS ~L6982：对外统一入口，各路超时最终都汇到这里
public void appNotResponding(final String reason) {
    appNotResponding(reason, /*isContinuousAnr*/ false);
}

// 找到对应 ProcessRecord 后交给 AnrHelper
mAnrHelper.appNotResponding(app, null, app.info, null, null, false, timeoutRecord);

// AMS ~L1453：成员就在 AMS 上，随 AMS 生命周期
final AnrHelper mAnrHelper = new AnrHelper(this);
```

谁会调用它？三类：**① WMS 侧输入超时回调**（InputDispatcher 判定 window 无响应后经 `InputManagerCallback` 上抛）；**② AMS 内部定时消息**——`SERVICE_TIMEOUT_MSG`、`BROADCAST_TIMEOUT`（由 `BroadcastQueueModernImpl` 的 `MSG_DELIVERY_TIMEOUT` 触发）、`CONTENT_PROVIDER_PUBLISH_TIMEOUT_MSG`；**③ 主动判定**，如进程启动超时 `TimeoutRecord.forAppStart()`。所有路径携带一个 `TimeoutRecord`（原因 + 延迟统计）。

### 2.2 AnrHelper：排队 + 去重 + 抢跑 dump

frameworks/base/services/core/java/com/android/server/am/AnrHelper.java

```java
// 同一 pid 的重复 ANR 会被三道闸拦掉（节选）：
if (mProcessingPid == incomingPid) { // 正在处理的
    Slog.i(TAG, "Skip duplicated ANR, pid=" + incomingPid); return;
}
if (!mTempDumpedPids.add(incomingPid)) { // 正在预 dump 的
    return;
}
// 队列里已存在的也跳过 …

// 抢跑：另开线程立刻给肇事进程抓一份临时 trace
Future<File> firstPidDumpPromise = mEarlyDumpExecutor.submit(() -> {
    File tracesFile = StackTracesDumpHelper.dumpStackTracesTempFile(incomingPid, ...);
    mTempDumpedPids.remove(incomingPid);
    return tracesFile;
});

// 真正的 ANR 记录排队，由单线程 AnrConsumer 消费
mAnrRecords.add(new AnrRecord(anrProcess, activityShortComponentName, ...));
startAnrConsumerIfNeeded();  // CAS 保证只起一个 "AnrConsumer" 线程
```

设计要点 ANR 处理是**全局串行**的（单消费线程）。多个 App 同时 ANR 时排队处理，避免 dump trace 的 IO 风暴反过来拖死 system_server；同时 `mProcessingPid`/`mTempDumpedPids`/队列三重去重，防止同一进程被多个超时源（比如输入超时 + 广播超时同时到期）重复处理。

### 2.3 ProcessErrorStateRecord.appNotResponding：收尾与分流

frameworks/base/services/core/java/com/android/server/am/ProcessErrorStateRecord.java（~L293 起）

```java
// 正在调试的进程：完全跳过（连 trace 都不收）
if (mApp.isDebugging()) { Slog.i(TAG, "Skipping debugged app ANR"); return; }

// 关键分流①：后台且不可见 → 静默 ANR，不弹框直接杀
if (isSilentAnr() && !mApp.isDebugging()) {
    mApp.killLocked("bg anr", ApplicationExitInfo.REASON_ANR, true);
    return;
}

// 关键分流②：前台进程 → 弹 "App Not Responding" 对话框
Message msg = Message.obtain();
msg.what = ActivityManagerService.SHOW_NOT_RESPONDING_UI_MSG;
msg.obj = new AppNotRespondingDialog.Data(mApp, aInfo, aboveSystem, isContinuousAnr);
mService.mUiHandler.sendMessageDelayed(msg, anrDialogDelayMs);

// 旁路：WindowProcessController.appNotResponding 返回 true（有 controller 接管）则 AMS 直接 return
// trace 落盘后还会：addErrorToDropBox("anr", ...) + FrameworkStatsLog.ANR_OCCURRED + scheduleLogAnrTrace
```

`isSilentAnr()` 的判定就一行：`return !getShowBackground() && !isInterestingForBackgroundTraces();`——即**用户根本看不见这个进程**时，弹框毫无意义，直接静默杀掉。这也解释了线上大量 ANR 为什么"用户无感"：后台进程的 ANR 不会打断任何人，只留下 `/data/anr/` 和 dropbox 记录。

### 2.4 kill 时机

- 入口早期就有一次 `mApp.killLocked("anr", REASON_ANR, true)` 的预备调用（`appEarlyNotResponding` 回调路径），防 trace 收集期间进程又活了造成状态错乱；
- 静默 ANR 路径：trace 写完 → `killLocked("bg anr")`；
- 前台 ANR：进程先活着弹框，用户选"关闭应用"才杀；选"等待"则继续跑（但 `notResponding` 标记与 exitReason 已记录）。

## 02 +各超时源的代码现场

取证矩阵里每个数字在源码里都有一个"上闹钟"的位置，逐个看一遍，面试被追问细节时才有底气。

### 2 B.1 广播超时：BroadcastQueueModernImpl 按 receiver 计时

frameworks/base/services/core/java/com/android/server/am/BroadcastQueueModernImpl.java

```java
// 每个 receiver 的投递都有独立的软超时（~L1145）
final int softTimeoutMillis = (int) (r.isForeground()
        ? mFgConstants.TIMEOUT      // 10s，来自 AMS.BROADCAST_FG_TIMEOUT
        : mBgConstants.TIMEOUT);    // 60s，来自 AMS.BROADCAST_BG_TIMEOUT

// 到点后 MSG_DELIVERY_TIMEOUT 消息落地（~L1328）：先标记再上抛
finishReceiverActiveLocked(queue, BroadcastRecord.DELIVERY_TIMEOUT, ...);
mLocalHandler.sendMessageAtTime(..., Message.obtain(mLocalHandler,
        MSG_DELIVERY_TIMEOUT, "BROADCAST_TIMEOUT", ...));

// 超时的 receiver 被记录为 deliveryState == DELIVERY_TIMEOUT，
// 由 AMS 转成 appNotResponding(annotation 里写明哪条广播、哪个接收者)
```

goAsync / 有序广播怎么算时 调了 `goAsync()` 的 receiver 在 `onReceive()` 返回后仍处于"未完成"状态，超时窗一直开到 `PendingResult.finish()` 为止——后台广播 60s 的宽限就是给这种异步场景的；有序广播则是每个 receiver 依次计时，前面任何一个卡住，整条链都过不去。

### 2 B.2 Service 超时：ActiveServices 的两档闹钟

frameworks/base/services/core/java/com/android/server/am/ActiveServices.java

```java
// 超时值的选择（~L7536）：进程前台态决定走哪一档
final long timeout = (foreground
        ? mAm.mConstants.SERVICE_TIMEOUT            // 20s（前台）
        : mAm.mConstants.SERVICE_BACKGROUND_TIMEOUT); // 200s（后台，= 20s × 10）

// 定时消息（~L779）由 AMS 的 SERVICE_TIMEOUT_MSG（msg.what = 12）承接
mAm.mHandler.sendMessageAtTime(mAm.mHandler.obtainMessage(
        ActivityManagerService.SERVICE_TIMEOUT_MSG, r), nextTime);
```

注意"前台 Service 超时"和"`startForeground()` 超时"是两件事：后者是 `startForegroundService()` 启动的服务必须在一个更短的窗（`SERVICE_START_FOREGROUND_TIMEOUT`）内调 `startForeground()`，否则抛 `ForegroundServiceDidNotStartInTimeException`（这是 crash，不是 ANR）。面试区分这两者很加分。

### 2 B.3 Provider 超时：publish 的 10 秒之约

ActivityManagerService.java（~L4619）+ ContentResolver.java（L786）

```java
// AMS 等 provider 进程发布完成
Message msg = mHandler.obtainMessage(CONTENT_PROVIDER_PUBLISH_TIMEOUT_MSG);
mHandler.sendMessageAtTime(msg, endTime);   // endTime = now + 10s

// 值定义（core 层，服务端引用）
public static final int CONTENT_PROVIDER_PUBLISH_TIMEOUT_MILLIS =
        10 * 1000 * Build.HW_TIMEOUT_MULTIPLIER;
```

应用进程启动 provider（`acquireProvider` 触发进程启动 + `onCreate`）超过 10s 还没 publish，AMS 主动 `appNotRespondingViaProvider` → ANR。常见病因：provider 的 `onCreate` 里做数据库迁移/大文件初始化。旁边还有个 `CONTENT_PROVIDER_RETAIN_TIME = 20s`（ActivityManagerConstants.java:199），那是空闲 provider 的保留时间，与 ANR 无关，别混。

### 2 B.4 输入超时：native 判定，Java 收口

core/java/android/os/IInputConstants.aidl（L26）→ services/core/java/com/android/server/wm/ActivityTaskManagerService.java（~L4968）

```java
// 5s 的源头（aidl 常量）
const int UNMULTIPLIED_DEFAULT_DISPATCHING_TIMEOUT_MILLIS = 5000;

// Java 侧包装一次倍率
// InputConstants.java: DEFAULT_DISPATCHING_TIMEOUT_MILLIS = 5000 * HW_TIMEOUT_MULTIPLIER

// ATMS 读取时的两个旁路（~L4968）：
if (instrumentation 调试中) {
    return INSTRUMENTATION_KEY_DISPATCHING_TIMEOUT_MILLIS;  // 60s，给自动化测试让路
}
return DEFAULT_DISPATCHING_TIMEOUT_MILLIS;
```

流程上 InputDispatcher（native）把事件派给 focused window 后开始计时；窗口超时未消费（事件还压在 InputQueue/应用侧没回执），native 侧标记 `no_window_response` 类状态，经 `InputManagerCallback` 回到 Java（WMS → ATMS/AMS），最终仍汇入 `mAnrHelper.appNotResponding(...)` 同一条链——**四种超时源，一个收口**。

## 03 Watchdog：system_server 的自我监护

App 卡死杀 App 就行，可 `system_server` 自己卡死没有任何外部裁判——Watchdog 就是那个自聘裁判：它让关键线程**周期性"喂狗"**（check-in），狗饿过头就收 trace、杀自己、让整个 framework 重启。

### 3.1 两个监护模型：Monitor 接口与 HandlerChecker

frameworks/base/services/core/java/com/android/server/Watchdog.java

```java
// Watchdog.java ~L101

private static final long DEFAULT_TIMEOUT = DB ? 10 * 1000 : 60 * 1000;
// DB（debuggable 构建）10 秒方便调试，user 构建默认 60 秒；
// 可被 Settings.Global.WATCHDOG_TIMEOUT_MILLIS 覆盖（~L564）

// 模型一：Monitor 接口 —— 服务实现 monitor()，狗叫时挨个调用；
// monitor() 里拿不到锁就卡住 = "被点名点不动"
public interface Monitor { void monitor(); }

// 模型二：HandlerChecker —— 包装一个 Handler（线程），
// scheduleCheckLocked 往该线程 post 一个 Runnable，
// 线程空闲才能执行到"打卡"代码；执行到了 = 线程活着
public static class HandlerChecker implements Runnable {
    public void scheduleCheckLocked(long handlerCheckerTimeoutMillis) { ... }
    ...
}

// Binder 线程池也在监护名单里（~L510）：连 Binder 线程都耗尽说明 system_server 已实质瘫痪
addMonitor(new BinderThreadMonitor());

// 典型被监护对象：AMS、PMS、IMS、PowerManagerService 等实现 Monitor 接口挂上 mMonitorChecker；
// UI 线程、DisplayThread、FgThread 等 Handler 通过 addThread(handler, timeout) 挂上
```

两类 Checker 的本质区别：**Monitor 是"锁还拿不拿得到"**（狗叫时主动去碰它的锁），**HandlerChecker 是"线程还跑不跑得动"**（post 一个消息看它多久被处理）。一个盯死锁，一个盯主线程/工作线程卡顿，合起来覆盖 system_server 最常见的两种死法。

### 3.2 喂狗循环与判定

```java
// Watchdog.java ~L748 / ~L879：每半个超时周期跑一轮
private int evaluateCheckerCompletionLocked() {
    // 取所有 Checker 中"最慢完成度"：WAITING → WAITED_HALF → OVERDUE
    int status = COMPLETED;
    for (HandlerCheckerAndTimeout hc : mScheduledCheckers) {
        status = Math.max(status, hc.checker().getCompletionStatusLocked());
    }
    return status;
}

// 主循环（run()）：COMPLETE → 下一轮重新喂；WAITING → 继续等半周期；
// WAITED_HALF → pre_watchdog：先收一次 trace 但不杀（logWatchog(doWaitedPreDump=true)）；
// OVERDUE → 正式 Watchdog：收全量 trace → 杀
```

Watchdog.run() 主循环每 DEFAULT_TIMEOUT/2（默认 30s）评估一轮scheduleCheckLocked给每个受监护 Handler post 打包任务BinderThreadMonitor + Monitor 对象待点名开工：发狗粮evaluateCheckerCompletionLocked所有 Checker 的最慢状态决定全局状态等最多半周期COMPLETED全部打卡 → 回到循环开头重新喂狗粮吃掉了，循环继续WAITED_HALF（等满一半 = 30s 没打卡）logWatchog(preDump=true)：先收集一次 tracedropbox 标签 "pre_watchdog"，不杀，继续观察OVERDUE（满 60s 还没打卡）describeCheckersLocked 找出是谁卡了logWatchog 收全量 trace + dropbox "watchdog"Process.killProcess(myPid) + System.exit(10)* 调试器连着 → 不杀（debuggerWasConnected）* allowRestart=false → 只记录不杀system_server 死亡 → Zygote 拉起 → framework 重启

图 2 · Watchdog 喂狗循环：COMPLETED 继续转圈；半程超时只记 pre_watchdog；全程超时收 trace 后杀 system_server 自杀重启

Watchdog kill 的三个"仁慈开关"（源码实证） ① `Debug.isDebuggerConnected()` / 曾经连过：不杀，方便断点调试；
② `allowRestart == false`（如 `am crash system_server` 之外的某些测试场景、`mAllowRestart` 被关）：只记录不杀；
③ 有 `IActivityController`（如自动化测试框架）时先问它：`systemNotResponding()` 返回 ≥0 就继续等。
否则 `Process.killProcess(Process.myPid()); System.exit(10);`（Watchdog.java ~L960-961），init 检测到 zygote 死亡级联重启。

### 3.3 system_server 里谁在被监护

| 监护方式                  | 典型对象                                                                                                  | 盯的是什么                                               |
|-----------------------|-------------------------------------------------------------------------------------------------------|-----------------------------------------------------|
| `addThread(handler)`  | UI 线程、`FgThread`、`DisplayThread`、`AnimationThread` 等                                                  | 线程消息队列是否还能消化（打卡 Runnable post 得进去才算活）               |
| `addMonitor(monitor)` | AMS、PMS、PowerManagerService、PackageManagerService、NetworkManagementService 等实现 `Watchdog.Monitor` 的服务 | 服务的内部锁是否还能被获取（`monitor()` 即一句 `synchronized(this)`） |
| `BinderThreadMonitor` | system_server 的 binder 线程池                                                                            | binder 线程是否全部阻塞（耗尽 = 系统级瘫痪前兆）                       |
| 注册位置                  | `SystemServer.startBootstrapServices()` 最早阶段 `Watchdog.getInstance().start()`，各服务 init 时自行注册          | ——                                                  |

为什么 UI 线程最优先被盯 system_server 的主线程（UI 线程）跑着 `SystemServer.run()` 的大本营和大量 binder oneway 回调；AMS 的许多入口（如 `broadcastIntent`）也直接跑在它上面。它一卡，后面所有服务的锁竞争、生命周期派发全部堵成多米诺——所以 HandlerChecker 的第一个注册者永远是它。

### 3.4 Watchdog 输出长什么样

```java
// Watchdog.java ~L980-1032（logWatchog 内部）
final String dropboxTag;
if (doWaitedPreDump) { dropboxTag = "pre_watchdog"; }
else { dropboxTag = "watchdog"; }

final File stack = StackTracesDumpHelper.dumpStackTraces(
        pids, processCpuTracker, new SparseBooleanArray(),
        CompletableFuture.completedFuture(getInterestingNativePids()), ...);
SystemClock.sleep(5000);  // "系统都卡这么久了，多等一秒不吃亏"——等 trace 写完
// 写 dropbox 时带 Watchdog-Type 头；非 preWatchdog 还会 doSysRq('w'/'m'/'l') 触发内核 dump 阻塞线程
```

落盘位置与 ANR trace 同为 `/data/anr/`（文件名 `Watchdog_*` 前缀），同时 dropbox 里出现 `system_server_watchdog` 条目。排查系统重启时先 `ls /data/anr/ | grep Watchdog`，再看 dropbox。

## 04 trace 文件结构怎么读

### 4.1 /data/anr/ 目录与文件头

```bash

# 一台刚出过 ANR 的设备

adb shell ls /data/anr/

# anr_2026-11-26-17-20-01-234   ← ANR 全量 trace（多进程拼一份）

# Watchdog_2026-11-26-...-456   ← Watchdog 收的 system_server trace

# trace00 / trace01 ...         ← 环形滚动的历史文件（老版本布局）

# 文件头（每个 trace 文件开头）

----- pid 12345 at 2026-11-26 17:20:01 -----
Cmd line: com.example.app            ← 先认进程，再认线程
Build fingerprint: 'google/.../userdebug'
ABI: 'arm64'
```

一个 ANR trace 文件 = **文件头 + 若干个进程段**：第一个段是肇事进程（AnrHelper 的 early dump，保证最新鲜），后面跟 system_server、可能的对端进程（binder 对端）、被 `mInterestingJavaPids` 收录的其他相关进程。每段以 `----- pid NNNN -----` 开始、`----- end NNNN -----` 结束。

### 4.2 单线程栈怎么读

```text
"main" prio=5 tid=1 Blocked          ← 线程名 / 优先级 / tid / ★Java 线程状态★

  | group="main" sCount=1 dsCount=0 flags=1 obj=0x12c4a000 self=0x7a3c...
  | sysTid=12346 nice=-10 cgrp=default sched=0/0 handle=0x7b1f...
  | state=S schedstat=( 128000000 240000000 305 ) utm=12 stm=2 core=6

                             ↑ 累计运行/等待时间(ns)与调度次数——判断"忙死了"还是"闲死了"

  at com.example.app.NetworkRepo.fetch(NetworkRepo.java:42)
  - waiting to lock <0x0e5a1b2c> (a java.lang.Object) held by thread 5   ← 谁持锁
  at com.example.app.MainActivity.onCreate(MainActivity.java:30)
  ...
"binder:12345_3" prio=5 tid=9 Native
  #00 pc ... ioctl   ← 卡在 binder 驱动 = 对端(system_server/其他进程)不回话
```

### 4.3 线程状态与"凶手模式"速判

| 主线程状态                                 | 含义                 | 常见病因                                                                         |
|---------------------------------------|--------------------|------------------------------------------------------------------------------|
| `Blocked`                             | 等 monitor 锁        | 看 `held by thread N`，跳到 tid=N 那个线程看它在干嘛——典型死锁/长临界区                           |
| `Waiting`                             | 显式 `wait()/join()` | 等另一个线程的结果，顺藤摸瓜找被等者                                                           |
| `Sleeping` / `Native`（在 `ioctl/read`） | 卡在系统调用             | **binder 对端不响应**（最常见：主线程同步 binder 到一个也在等 system_server 的进程 → 环）、网络/socket 阻塞 |
| `Runnable`                            | 在跑但没跑完             | 死循环或巨量计算；看 `schedstat` 的 utm/stm 是否持续增长                                      |

Binder 线程耗尽如何导致 ANR 每个进程的 binder 线程池默认 **16 个**（`DEFAULT_MAX_BINDER_THREADS`）。当 16 个 `binder:pid_N` 线程全部阻塞在慢操作（慢 DB、慢 SP、持锁的 provider 调用），后续到达的 binder 请求只能在驱动队列里排队——其中就包括 **system_server 发来的输入事件派发回调 / 生命周期事务**。于是：主线程明明空闲，却"收不到"事务 → 5s/10s 计时到期 → ANR。trace 特征：`binder:12345_1.._16` 全部 `Native` 且栈底是 `__ioctl`，同时主线程 `Native` 停在 `epoll_wait` 之后被"饿死"。这也是 Watchdog 专门用 `BinderThreadMonitor` 盯 system_server 自己 binder 线程的原因——同一套病，系统进程也会得。

### 4.4 ANR annotation → 病因对照表

`logcat` 里 `ANR in xxx (yyy)` 下一行的 `Reason:`（即源码里的 annotation，取自 `TimeoutRecord.mReason`）已经把超时源写明了，先读它再开 trace：

| annotation 关键词                                   | 超时源                  | trace 第一眼看哪                                             |
|--------------------------------------------------|----------------------|---------------------------------------------------------|
| `Input dispatching timed out`                    | 输入 5s                | 主线程状态 + binder 线程池是否耗尽 + InputQueue 是否有未处理事件            |
| `Broadcast of Intent` / `BroadcastTimeout`       | 广播 10s/60s           | 主线程 `onReceive` 位置；goAsync 的 `PendingResult` 是否没 finish |
| `Timeout executing service`                      | Service 20s/200s     | `onCreate/onStartCommand` 卡点；是否等锁/等 binder              |
| `Timeout publishing content provider`            | Provider publish 10s | `ContentProvider.onCreate`（DB 迁移重灾区）                    |
| `App start timeout`（`TimeoutRecord.forAppStart`） | 进程/Activity 启动超时     | 冷启动路径：Application attach、ContentProvider init、首帧        |

## 05 真实案例排查套路

SOP拿到一份 `/data/anr/` trace，按固定六步走，两分钟内定位 80% 的案例：

1. **认进程**：从 `logcat` 找 ANR 行 `ANR in com.example.app (com.example.app/.MainActivity)`，拿到 pid；或直接在 trace 里搜 `Cmd line: com.example.app`。
2. **找主线程**：定位 `"main" ... tid=1` 那一段，先看尖括号状态：`Blocked/Waiting/Native/Runnable`。
3. **Blocked → 追锁**：读 `waiting to lock ... held by thread N`，全局搜 `tid=N` 或 `sysTid`，看持锁线程卡在哪个业务行号。循环跳转（A 等 B、B 等 A）即死锁。

4. **Native/ioctl → 追 binder 对端**：栈顶是 `ioctl` 的 binder 线程，说明在等对端进程回包。用 `binder:12345_*` 的调用上下文（通常上方还有 Java 帧指明在调哪个服务）确定对端，再去对端进程段找对称的阻塞点。经典闭环：**App 主线程同步 binder → system_server，而 system_server 正在等 App 主线程处理生命周期 → 互相等死，超时双双超时**。
5. **Runnable → 看 CPU**：`schedstat=(runtime wait nsched)` 中 runtime 巨大 = 算力耗尽（死循环/大序列化）；配合 `ProcessCpuTracker` 段（文件尾部 CPU 统计）确认是否单核打满。

6. **复盘环境**：trace 头部的 `nice`、`cgrp`（是否被压进后台 cgroup 被限流）、`state`、设备负载；再交叉 `dropbox` 里同包的历史 ANR——**重复出现的 ANR 才值得立项修**。

trace 里的 priority/scheduler 信息怎么用 `nice=-10`（前台主线程通常为负）说明调度优先级正常，此时卡顿不是被抢占；`nice=10` + `cgrp=background` 的进程还触发前台行为 ANR，大概率是**进程优先级计算（oom adj / setProcessGroup）没跟上**；`schedstat` 三元组（运行 ns / 等待 ns / 调度次数）可区分"CPU 饥饿"（wait 极大）与"单线程空转"（runtime 极大）。

### 案例模板：输入 ANR + 锁等待

```bash
// logcat
ANR in com.example.app (com.example.app/.MainActivity)
Reason: Input dispatching timed out (Waiting to send key event because the focused
        window has not finished processing all of the input events...)

// /data/anr/anr_2026-...：Cmd line: com.example.app 段
"main" prio=5 tid=1 Blocked
  at com.example.app.DbHelper.migrate(DbHelper.java:120)
  - waiting to lock <0x0abc> (a com.example.app.DbHelper) held by thread 6
"binder:12345_1" prio=5 tid=6 Blocked   ← binder 线程反持业务锁！
  at com.example.app.SlowSpReader.readAll(SlowSpReader.java:88)
  - locked <0x0abc>
```

结论一句话就能写进 bug 单： **binder 回调线程持业务锁执行慢 IO（SP 全量读），主线程等锁导致输入超时**。修复方向不是"加线程"，而是让 binder 回调别碰大锁/慢 IO。

### 5.2 留证的第二落点：dropbox 与 ApplicationExitInfo

`/data/anr/` 只有 root/debuggable 设备可直接读，量产设备上排查线上 ANR 依赖两条间接通道：

- **DropboxManager（"dropbox" 服务）**：AMS 侧 `addErrorToDropBox("anr", ...)`（ProcessErrorStateRecord 内）把 **trace 文件 + CPU 统计 + 进程信息** 压缩归档；Watchdog 写的是 `watchdog`/`pre_watchdog` 标签。releasing 设备可用 `dumpsys dropbox --print` 分标签读取。
- **ApplicationExitInfo**（API 30+）：静默 ANR 被杀的进程可用 `ActivityManager.getHistoricalProcessExitReasons()` 查到 `REASON_ANR` 及 `description`（如 `"bg anr"`、annotation 摘要），配合 `scheduleLogAnrTrace` 写入的 ANR trace 片段，应用开发者无 root 也能还原现场。

线上归因小技巧 statsd 的 `ANR_OCCURRED` atom 里带了 `isInstantApp / foreground_state / process_class` 等维度（ProcessErrorStateRecord 源码可见），Play Console / 内部口径的 ANR 率就是从它聚合的。归因时先分桶"前台可见 ANR"（伤害用户）与"后台静默 ANR"（伤害电量/稳定性指标），两类的修复优先级和手法完全不同。

## 06 关键问答（面试高频）

Q1 · ANR 一定会弹框吗？

不会。只有**前台可见进程**的 ANR 才弹框。源码里 `ProcessErrorStateRecord.isSilentAnr() = !getShowBackground() && !isInterestingForBackgroundTraces()`，静默路径直接 `killLocked("bg anr")`，无任何 UI。另外正在调试的进程完全跳过 ANR 处理，有 ANR controller（IActivityController.appNotResponding）接管时 AMS 也不弹。线上绝大多数 ANR 是后台静默 ANR，只在 dropbox/trace 里留痕。

Q2 · 发生 ANR 后进程一定被杀吗？

不一定。前台 ANR 弹框后进程继续存活：用户点"等待"就一直活着，点"关闭应用"才走 `killLocked`。真正的"立刻杀"只发生在静默 ANR 路径和 trace 收集早期的预防性 `appEarlyNotResponding` kill 回调。但无论杀不杀，`ApplicationExitInfo(REASON_ANR)`、statsd 的 `ANR_OCCURRED`、dropbox 的 `anr` 条目都已落账，"用户取消了"不影响系统侧记录。

Q3 · Watchdog 和 ANR 的区别？

三点：**对象**——ANR 管 App 进程（+ AMS 内对 App 行为的计时），Watchdog 只管 system_server 自己（受监护线程 + Monitor 锁 + Binder 线程池）；**超时**——ANR 矩阵 5s/10s/20s/60s/200s 分场景，Watchdog 默认 60s（debuggable 构建 10s）；**处置**——ANR 弹框或静默杀 App，Watchdog 收完 trace 直接 `Process.killProcess(myPid)+System.exit(10)` 自杀，导致 zygote 级联重启、整个 framework 重新拉起（手机表现为短暂黑屏回到 launcher）。二者产出都进 `/data/anr/`，dropbox 标签不同（`anr` vs `watchdog`/`pre_watchdog`）。

Q4 · 为什么 binder 线程耗尽会引发 ANR？明明主线程没在干活。

因为 Android 的输入事件、生命周期事务都是 system_server 通过 **binder 同步调用**送进 App 的。App 的 binder 线程池默认 16 线程，若全部阻塞在慢操作（慢 DB/SP、持锁 IO、互相等锁），新事务只能在驱动队列排队；主线程没收到事务，看起来"空闲"，InputDispatcher 侧却已 5s 未完成派发 → ANR。trace 特征：16 个 `binder:pid_N` 线程全 Native 停在 `ioctl`。所以 ANR 分析不能只看主线程，**binder 线程也是"主线程的一部分"**。

Q5 · Watchdog 为什么同时要 Monitor 接口和 HandlerChecker 两套机制？

两套机制盯两种死法。**HandlerChecker**（`addThread`）验证"线程还能不能执行消息"：post 一个打卡任务，跑不到就是卡了——盯线程卡顿/消息队列堵塞。**Monitor**（`addMonitor`）验证"锁还能不能被获取"：Watchdog 线程周期性调用各服务的 `monitor()`，里面就一句 `synchronized(this)`，拿不到锁就挂在那——盯死锁（典型如某服务持锁等 binder，全局 AMS 锁被拖死）。Binder 线程池还有专门的 `BinderThreadMonitor`，因为 system_server 的 binder 线程耗尽约等于系统瘫痪。三者互补，缺一个就有盲区。

Q6 · trace 里的 priority/scheduler 信息怎么用？

每线程元信息行有四个关键字段：`prio/nice`（调度优先级，前台主线程通常 -10）、`cgrp`（所属控制组，`background` 意味着被限流）、`schedstat=(runtime wait nsched)`（累计运行/等待时间与调度次数）、`state`（内核态 R/S/D）。用法：**nice 正常但卡 → 排除抢占，查锁/binder**；**cgrp=background 还在等前台事务 → 查进程组设置（oom adj 联动）**；**schedstat runtime 巨大 → CPU 密集死循环**；**wait 巨大 → CPU 饥饿/限流**。配合 trace 尾部的 CPU 统计段交叉验证。

Q7 · 前台广播 10s 是"整个广播串行 10s"吗？超时后系统做什么？

不是。modern impl（`BroadcastQueueModernImpl每个 receiver 的投递状态计时：scheduleDeliveryTimeout 时长取 r.isForeground() ? mFgConstants.TIMEOUT : mBgConstants.TIMEOUT（10s/60s），到期若该 receiver 还没回 finishReceiver 就标 DELIVERY_TIMEOUT，BROADCAST_TIMEOUT 消息进入 AMS → appNotResponding（广播 ANR 会带 BroadcastRecord 与接收者组件信息，annotation 里写明是哪条广播）。也就是说 10s 计的是"从派发给这个 receiver 到它 onReceive 完成返回"，且多个并行 receiver 各自计时。`

`Q8 · 系统偶发重启且 logcat 有 "*** WATCHDOG KILLING SYSTEM PROCESS"，怎么排查？ 三步：① 找 /data/anr/Watchdog_* 文件（或 dropbox system_server_watchdog 条目），看文件里 system_server 段——Watchdog 打印的 subject（describeCheckersLocked 产物）直接点名卡住的 Checker；② 若卡的是 Monitor 类型，看哪个服务的 monitor() 拿不到锁，全局搜这把锁的持有线程，通常是"服务线程同步 binder 到一个拖慢的对端"；③ 交叉 dropbox 里更早的 pre_watchdog 条目（30s 时已预 dump 一次）对比两份 trace，确认卡点是持续同一处还是漂移。若是 crash loop（userdebug），Watchdog 还有 isCrashLoopFound()/breakCrashLoop() 逻辑可从属性里看频次。
 Q9 · 从应用侧视角，ANR 的系统性规避手段有哪些？ 按超时源对症下药：输入 ANR——主线程不做磁盘/网络/重锁操作，重活交给 WorkManager/线程池；binder 耗尽型——oneway 回调（如 onServiceConnected）里也别碰大锁，耗时的 binder 服务实现里用线程池异步化；广播 ANR——onReceive 十秒内干完，异步用 goAsync 但务必 finish()，大批量任务改 JobScheduler/WorkManager；Service ANR——onCreate/onStartCommand 轻量化，前台服务及时 startForeground()；Provider ANR——onCreate 别做 DB 迁移，迁移也异步化。通用兜底：StrictMode 开主线程磁盘/网络检测，dvm_lock_sample/binder_sample 事件流上线监控，在 ANR 发生前就把慢点消掉。
 07调试索引与一页速查 7.1 常用命令 # 1. ANR 现场三件套 adb shell ls -lt /data/anr/ | head # 最新 trace（需 root/debuggable） adb shell dumpsys dropbox --print data_app_anr # App ANR 摘要（含 annotation） adb shell dumpsys dropbox --print system_server_watchdog # Watchdog 条目 adb logcat -b events | grep -i anr # am_anr / am_kill 事件流 # 2. 实时观察超时矩阵 adb shell dumpsys activity constants | grep -iE "service_timeout|broadcast" adb shell dumpsys activity broadcasts | grep -iE "timeout|delivered" adb shell settings get global watchdog_timeout_millis # Watchdog 可调超时 # 3. 手动触发/演练 adb shell am monitor # 挂上 ActivityController，可拦截 ANR/Crash adb bugreport bugreport.zip # 全量：/data/anr + dropbox + dumpsys 一网
打尽 adb shell dumpsys activity processes | grep -A3 nonresponding # 当前带 ANR 标记的进程 7.2 logcat 事件流：ANR 排查的"黑匣子"标签 tag含义排查价值am_anrANR 发生：进程、组件、annotation、以上系统进程快照确认超时源与肇事 pid，是整条排查链的起点am_kill / am_proc_died进程被杀 / 自然死亡（含 reason）确认静默 ANR 是否真的执行了 killLockeddvm_lock_sampleART 锁竞争采样（持锁者、等待时长、双方栈首行）不用等 ANR 就能发现"谁长期持锁"，ANR 前兆预警binder_sample慢 binder 调用采样（接口、code、耗时）定位拖慢 system_server 的对端调用，是 Watchdog 卡点的前兆watchdog（main log，Slog）WATCHDOG KILLING SYSTEM PROCESS: <subject> 等subject 直接点名卡住的 Checker，配合 Watchdog_* trace 使用7.3 一页速查 要点一句话记忆超时矩阵输入 5s / 前台广播 10s / 后台广播 60s / 前台 Service 20s / 后台 Service 200s / Provider publish 10s，全部 ×HW_TIMEOUT_MULTIPLIER判定链路超时源（Input/AMS 定时消息）→ AMS.
appNotResponding → AnrHelper（去重 + early dump 抢跑）→ AnrConsumer 串行收 /data/anr trace → dropbox + statsd → isSilentAnr ? 静默杀 : 弹框静默 ANR!getShowBackground() && !isInterestingForBackgroundTraces() → killLocked("bg anr")，用户无感WatchdogMonitor（盯锁）+ HandlerChecker（盯线程）+ BinderThreadMonitor（盯 binder 池）；30s 一评，半程 pre_watchdog 预 dump，全程收 trace 后 killProcess + exit(10) 自杀重启trace 六步法找 pid → Cmd line → 主线程状态 → Blocked 追 held by / Native 追 binder 对端 → Runnable 看 schedstat → 复盘 nice/cgrp/历史 ANRbinder 耗尽16 线程全 ioctl 阻塞 → 生命周期/输入事务排队 → "看起来空闲"的主线程背锅 ANR；binder 线程 = 隐形主线程调试入口ls /data/anr/ · dumpsys dropbox --print data_app_anr · am monitor · bugreport 输入 5s（native 判定）广播 10s / 60sService 20s/200s · Provider 10sAMS.
appNotResponding四种超时源 · 一个收口（TimeoutRecord 带原因）AnrHelper：去重 + early dumpAnrConsumer 串行收 /data/anr traceisSilentAnr → 静默 kill("bg anr")后台不可见进程，用户无感前台 → SHOW_NOT_RESPONDING_UI_MSG 弹框 图 3 · 速记：四源一口三分流——超时判定同步发生，trace 收集异步进行，处置按可见性分级 收尾心智模型 把 system_server 想成一个到处装了秒表的管家：每个租客（App）做事超时就记过（ANR），记过流程异步留证（trace），严重的当众警告（弹框）、轻的直接请走（静默杀）；而管家自己也要被秒表管着（Watchdog），自己迟到就引咎辞职、整个宅子重开（framework 重启）。秒表是同步的，留证是异步的，处置是分级的——记住这十五个字，ANR 体系就通了。`
{% endraw %}
