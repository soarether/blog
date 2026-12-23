---
title: "后台任务源码走读：JobScheduler / Doze / App Standby"
date: 2026-12-23 08:21:00 +0800
layout: post
toc: true
description: "schedule → 约束仲裁 → bind → onStartJob · 基于 AOSP main 分支（2026-11 快照，经 aosp-mirror GitHub 镜像取证…"
categories: [Framework]
tags: [Knowledge, Android, Framework]
permalink: /kb/framework/20-background-jobs-study-notes/
---
{% raw %}

# 后台任务源码走读：JobScheduler / Doze / App Standby

schedule() → 约束仲裁 → bind → onStartJob()　·　基于 AOSP `main` 分支（2026-11 快照，经 aosp-mirror GitHub 镜像取证），代码有删减、行号以实际源码为准

取证说明（2026-11 main 分支） ① JobScheduler 的服务端与 API 代码已整体迁入 **jobscheduler mainline 模块（APEX）**，老路径 `frameworks/base/services/core/java/com/android/server/job/…` 在 main 分支已 404，实际路径前缀为 `apex/jobscheduler/service/java/com/android/server/job/…`（API 层在 `apex/jobscheduler/framework/java/android/app/job/…`）。
② `DeviceIdleController`（Doze 状态机）同样在 APEX 内：`apex/jobscheduler/service/java/com/android/server/DeviceIdleController.java`。
③ 老面试题"job 超时 10 分钟"已过时：源码中不再有固定的 `JOB_TIMEOUT`，改为 `RUNTIME_MIN_GUARANTEE_MS = 10 分钟`（最低执行保障）+ `RUNTIME_FREE_QUOTA_MAX_LIMIT_MS = 30 分钟`（守配额应用的上限），详见第 5 章。

## 00 全链路鸟瞰

一句话概括：**App 通过 Binder 把一个带约束的 JobInfo 交给 system_server 里的 JobSchedulerService；它把任务包装成 JobStatus 排进待命队列，由一打 controller 持续裁决"约束是否满足"；一旦全部满足，就由 JobServiceContext bind 到 App 进程的 JobService 回调 onStartJob()，用系统持有的 partial wake lock 兜底，跑完 jobFinished() 交还。**而 Doze 与 App Standby Bucket 则从"设备什么时候允许干活""这个 App 一天配额多少"两个更高维度做节流。

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">App 进程JobScheduler.schedule()JobSchedulerServicesystem_server 单例mPendingJobQueue 就绪队列controllers（均 extends StateController）ConnectivityControllerTimeControllerBatteryControllerIdleControllerStorageControllerBackgroundJobsControllerDeviceIdleJobsControllerQuotaControllerContentObserverControllerPrefetch/Flexibility/…外部输入：ConnectivityManager / BatteryManager /UsageStats(bucket) / DeviceIdleController(Doze)StateChangedListeneronControllerStateChanged()JobServiceContext × 并发槽位bindService</div>
<div class="dg-down">↓</div>
<div class="dg-node">onStartJob()</div>
<div class="dg-down">↓</div>
<div class="dg-node">wake lock由 JobConcurrencyManager 统一分配App 的 JobServiceonStartJob() / onStopJob()jobFinished() 回报Binder注册 JobStatus约束满足</div>
<div class="dg-down">↓</div>
<div class="dg-node">onControllerStateChanged()maybeRunPendingJobs()bindjobFinished()</div>
</div>
</div>

图 1 · JobScheduler 顶层架构：controllers 感知系统状态，就绪后经 StateChangedListener 回流到调度核心，由 JobServiceContext 执行

三个易混角色，先分清 **JobSchedulerService**（常缩写 JSS）：system_server 里的调度大脑，管理所有 JobStatus。
**JobServiceContext**：执行槽位。每个槽位同一时刻只跑一个 job，负责 bind 到目标 App。
**JobService**：App 侧继承的组件，跑在 App 进程里，onStartJob() 是干活的入口。

## 01 为什么需要 JobScheduler（对比 AlarmManager / Service）

设计动机在 JobScheduler（API 21）出现之前，Android 后台只有两个原始工具：

- **AlarmManager**：到点就响，不关心网络、电量、设备是否在充电——想"只在 WiFi 下同步"就得自己写广播+判断+重试；
- **startService**：后台服务想跑多久跑多久，N 个 App 各养一个常驻服务，内存和电量双双崩盘（这正是 Android 8.0 引入后台限制的直接原因）。

JobScheduler 的核心思想是**把"任务"与"时机"解耦**：App 只声明"我要干什么 + 满足什么条件才干"，把裁决权交给系统。系统站在全局视角，可以把上百个 App 的后台任务**批量合并到同一批唤醒窗口**里执行，一次亮屏跑完所有人的任务，再一起睡回去。

| 机制             | 本质                  | 约束能力              | 进程死后存活                    | 典型用途             |
|----------------|---------------------|-------------------|---------------------------|------------------|
| `AlarmManager` | 内核定时唤醒（RTC/elapsed） | 无（纯时间触发）          | 是（重启需重注册）                 | 精确闹钟、到点必达的提醒     |
| `startService` | 拉起进程直接干活            | 无，且受后台启动限制        | 否                         | 前台服务类即时工作        |
| `JobScheduler` | 声明式约束 + 系统择机        | 网络/充电/空闲/配额/内容变更… | 是（持久化到 /data/system/job/） | 同步、上传、清理等可延迟工作   |
| `WorkManager`  | Jetpack 封装层         | 继承底层实现            | 是                         | 统一 API 的"必达"后台任务 |

WorkManager 与 JobScheduler 的关系 WorkManager 不是新的系统服务，而是 Jetpack 在应用层做的**兼容分发**：API 23+ 设备上最终就是调 `JobScheduler`（`SystemJobScheduler`）；API 21~22 走 GCMNetworkManager；更老设备走自己的 AlarmManager + BroadcastReceiver 兜底实现。所以在现代设备上，WorkManager 的任务最终也会出现在 `dumpsys jobscheduler` 里，包名是 WorkManager 的进程、jobId 是它内部分配的。

## 02 使用方式与 JobInfo 构建

apex/jobscheduler/framework/java/android/app/job/JobInfo.java · JobScheduler.java

客户端 API 面非常薄：`JobInfo.Builder(jobId, componentName)` 描述任务，`JobScheduler.schedule()` 提交。`schedule()` 的返回值只有两个：`RESULT_SUCCESS = 1` / `RESULT_FAILURE = 0`（JobScheduler.java:136-140）。

```java
JobScheduler js = context.getSystemService(JobScheduler.class);
int r = js.schedule(new JobInfo.Builder(1001,                      // jobId，同包内唯一
        new ComponentName(ctx, SyncJobService.class))          // 必须是 JobService 子类
    .setRequiredNetworkType(JobInfo.NETWORK_TYPE_UNMETERED)    // 约束：非计费网络
    .setRequiresCharging(true)                                // 约束：充电中
    .setRequiresBatteryNotLow(true)
    .setMinimumLatency(30_000)                                 // 至少延迟 30s
    .setOverrideDeadline(300_000)                              // 最多容忍 5min，到期无视约束强跑
    .setPersisted(true)                                        // 重启后恢复（需 RECEIVE_BOOT_COMPLETED）
    .setBackoffCriteria(JobInfo.BACKOFF_POLICY_EXPONENTIAL, 30_000,
            TimeUtil.MILLIS)
    .build());
```

### 2.1 网络类型常量（源码实锤）

```java
// JobInfo.java:149-157
public static final int NETWORK_TYPE_NONE = 0;
public static final int NETWORK_TYPE_ANY = 1;
public static final int NETWORK_TYPE_UNMETERED = 2;
public static final int NETWORK_TYPE_NOT_ROAMING = 3;
public static final int NETWORK_TYPE_CELLULAR = 4;   // 旧名 NETWORK_TYPE_METERED 的更名
```

setRequiredNetworkType 与 setMinimumLatency 的坑 周期任务（`setPeriodic()`）与 `setMinimumLatency/setOverrideDeadline` **互斥**，Builder 里同时设会抛 `IllegalArgumentException`。另外 `setOverrideDeadline` 一旦到期，系统会**无视未满足的约束直接跑**——"必须 WiFi 才能上传"这类硬约束不要依赖 deadline 兜底，否则可能走流量。

### 2.2 版本能力演进（决定你能用哪些 API）

| API 版本  | 新增能力                                                                                  |
|---------|---------------------------------------------------------------------------------------|
| API 21  | JobScheduler 诞生：周期任务、充电/空闲/网络约束                                                       |
| API 24  | `setMinimumLatency/setOverrideDeadline`（取代 setPeriodic 的浮动）、content trigger 稳定        |
| API 26  | 后台限制落地，job 成为少数合法后台通道；`JobScheduler.enqueue`（JobWorkItem 队列）                          |
| API 28  | 用户可见的"待处理任务"通知要求（`setUserInitiated` 前身）、预估流量 `setEstimatedNetworkBytes`               |
| API 30  | 本机文件访问约束 `setRequiresStorageNotLow` 生态完善、expedited 预热（expedited work via WorkManager） |
| API 31  | **Expedited jobs 正式 API**（`setExpedited(true)`）                                       |
| API 33+ | user-initiated jobs（需 `RUN_USER_INITIATED_JOBS` 权限，最长可到小时级）、stop reason 细化            |

## 03 JobSchedulerService 架构与 controllers

apex/jobscheduler/service/java/com/android/server/job/JobSchedulerService.java（6390 行）

JSS 是标准的 system_server 服务：启动时构造全部 controller，接收 Binder 调用 `schedule()`，内部维护待命队列 `mPendingJobQueue`（JobSchedulerService.java:366）。controller 与核心之间用**观察者模式**双向通信：

### 3.1 StateChangedListener：controller → 核心

```java
// StateChangedListener.java（接口全文要点）
public interface StateChangedListener {
    void onControllerStateChanged(ArraySet<JobStatus> changedJobs);  // 约束状态变化，请重判
    void onRunJobNow(JobStatus jobStatus);                            // 无视约束立刻跑（null=冲刷队列）
    void onDeviceIdleStateChanged(boolean deviceIdle);               // Doze 进入/退出
    void onNetworkChanged(JobStatus jobStatus, Network newNetwork);   // 运行中网络切换
    void onRestrictedBucketChanged(List<JobStatus> jobs);             // 进入/离开 restricted bucket
}

```

### 3.2 StateController：每个约束一个裁判

apex/jobscheduler/service/java/com/android/server/job/controllers/StateController.java

```java
public abstract class StateController {
    // 每个 JobStatus 开始被跟踪时调用：controller 初始化自己的判定
    public abstract void maybeStartTrackingJobLocked(JobStatus jobStatus, JobStatus lastJob);
    // 停止跟踪（job 完成/取消）
    public abstract void maybeStopTrackingJobLocked(JobStatus jobStatus, JobStatus incomingJob);
    public abstract void dumpControllerStateLocked(IndentingPrintWriter pw, …);
}

```

### 3.3 JSS 构造器中的 controllers 清单

以下 12 个 controller 在 `JobSchedulerService` 构造器中创建（源码 2691~2715 行附近），顺序即注册顺序：

| Controller                  | 裁决的约束                           | 数据来源                                   |
|-----------------------------|---------------------------------|----------------------------------------|
| `TimeController`            | minimumLatency 到点 / deadline 到点 | AlarmManager                           |
| `ConnectivityController`    | requiredNetworkType 是否满足        | ConnectivityManager                    |
| `BatteryController`         | charging / batteryNotLow        | BatteryManager 广播                      |
| `StorageController`         | storageNotLow                   | StorageManager                         |
| `IdleController`            | setRequiresDeviceIdle（设备空闲）     | DeviceIdleController + IdlenessTracker |
| `BackgroundJobsController`  | 后台限制（bucket、前台判断）               | ActivityManager / UsageStats           |
| `DeviceIdleJobsController`  | Doze 下白名单外的 job 不满足约束           | DeviceIdleController                   |
| `QuotaController`           | WITHIN_QUOTA：bucket 时间/次数配额     | UsageStats（standby bucket）             |
| `ContentObserverController` | contentUri 变更触发                 | ContentObserver                        |
| `PrefetchController`        | setPrefetch（预计内容将流行）            | UsageStats                             |
| `FlexibilityController`     | 随时间放宽约束（给 job 更多机会）             | 其他 controller                          |
| `ComponentController`       | 目标组件被禁用时剔除                      | PackageManager                         |

还有一个正交维度：JobRestriction `job/restrictions/` 包下另有 `JobRestriction`（如 `ThermalStatusRestriction` 热限制），它不走 controller 通道，而是通过 `onRestrictionStateChanged()` 通知核心，可以**中途叫停正在跑的 job**。

## 04 JobStatus 与约束模型

apex/jobscheduler/service/java/com/android/server/job/controllers/JobStatus.java（3340 行）

JobStatus 是 JobInfo 在服务端的"活体"：持有约束的实时满足位图 + 调度时间窗 + 持久化/统计字段。约束用 `int` 位掩码表达，**每 bit 一个约束**：

| 约束常量（JobStatus.java:113-128）           | 位                                               | 说明                             |
|----------------------------------------|-------------------------------------------------|--------------------------------|
| `CONSTRAINT_CHARGING`                  | 1<<0（复用 JobInfo.CONSTRAINT_FLAG_CHARGING） | 充电中                            |
| `CONSTRAINT_BATTERY_NOT_LOW`           | 复用 JobInfo flag                                 | 电量不低                           |
| `CONSTRAINT_IDLE`                      | 1<<2（CONSTRAINT_FLAG_DEVICE_IDLE）         | 设备空闲                           |
| `CONSTRAINT_STORAGE_NOT_LOW`           | 复用 JobInfo flag                                 | 存储不低                           |
| `CONSTRAINT_CONNECTIVITY`              | 1<<28                                     | 网络类型满足                         |
| `CONSTRAINT_CONTENT_TRIGGER`           | 1<<26                                     | 内容 URI 触发                      |
| `CONSTRAINT_TIMING_DELAY`              | 1<<31                                     | 最小延迟已过                         |
| `CONSTRAINT_DEADLINE`                  | 1<<30                                     | deadline 已到（可无视其他约束强跑）         |
| `CONSTRAINT_DEVICE_NOT_DOZING`         | 1<<25（隐式）                                 | 未处于 Doze（白名单豁免）                |
| `CONSTRAINT_WITHIN_QUOTA`              | 1<<24（隐式）                                 | bucket 配额内（QuotaController 裁决） |
| `CONSTRAINT_BACKGROUND_NOT_RESTRICTED` | 1<<22（隐式）                                 | App 未被用户限制后台                   |
| `CONSTRAINT_FLEXIBLE`                  | 1<<21（隐式）                                 | FlexibilityController 放宽判定     |

### 4.1 时间窗：earliestRunTime / latestRunTime

```java
// JobStatus.java:296-301
private final long earliestRunTimeElapsedMillis;   // minimumLatency 换算的最早可跑点
private final long latestRunTimeElapsedMillis;     // overrideDeadline 换算的最晚必跑点
// 周期任务的换算（JobStatus.java:852 附近）：
latestRunTimeElapsedMillis = elapsedNow + period;
earliestRunTimeElapsedMillis = latestRunTimeElapsedMillis - flex;  // flex 是周期浮动窗口
```

读法 一个 job 可以执行的条件 = **所有 controller 都把自己负责的 bit 置为 satisfied**，且处于 `WITHIN_QUOTA`、非 Doze 限制。任何一个 controller 反悔（比如断网），已排队任务会被打回 pending。`deadline` 是唯一"反悔条款"：到点后其他约束全部让路。

### 4.2 身份与来源字段

JobStatus 在系统内由三元组唯一标识：`(uid, namespace, jobId)`——同 App 内 jobId 唯一，重复 schedule 会**替换**旧任务并取消正在跑的实例（JSS `scheduleJobLocked` 里走到 `cancelJobImplLocked(oldJob, newJob, …)`，:2775）。此外它还携带一批"溯源"字段，调试时非常有用：

| 字段                                        | 含义                                                                    |
|-------------------------------------------|-----------------------------------------------------------------------|
| `getSourceUid() / getSourcePackageName()` | 真正登记任务的 uid/包名（可能与目标 service 不同，代理场景）                                 |
| `getStandbyBucket()`                      | 当前所属 standby bucket，QuotaController 与 BackgroundJobsController 的输入    |
| `getWakelockTag()`                        | 执行期持有的 wakelock 标签，dumpsys 里直接可见                                      |
| `changedUris / changedAuthorities`        | content trigger 已触发的内容记录，传给 JobParameters                             |
| `getWhenStandbyDeferred()`                | 因 standby 节流被推迟的时刻，executeRunnableJob 里据此上报 JOB_DEFERRED_EXECUTION 埋点 |

## 05 调度执行全链路时序

从 `schedule()` 到 `onStartJob()` 的完整链路如下（行号来自实际拉取的 main 分支源码）：

1. **注册**：Binder 进来后 JSS 创建 JobStatus，`startTrackingJobLocked()`（:2886）逐个通知 controller 开始跟踪；任务入 `mPendingJobQueue`（:2004）。
2. **仲裁**：controller 感知到状态变化 → `onControllerStateChanged()` → `maybeRunPendingJobsLocked()`（:4265）→ `mConcurrencyManager.assignJobsToContextsLocked()`（:4269）按 uid/进程/优先级把就绪 job 分配到空闲 JobServiceContext。
3. **执行**：`JobServiceContext.executeRunnableJob()`（JobServiceContext.java:348）：构造 `JobParameters`、申请 `PARTIAL_WAKE_LOCK`、进入 `VERB_BINDING` 并启动 bind 超时计时，随后 `bindServiceAsUser` 绑到目标 App 的 JobService。
4. **回调**：绑定成功 → `onServiceConnected` → 发送 onStartJob → App 返回后 `handleStartedLocked()`：返回 false 表示"没有活要干"，直接 `handleFinishedLocked(false, "onStartJob returned false")`，job 立即完结，且不会调 onStopJob（:1311）。返回 true 则进入 `VERB_EXECUTING`，等 `jobFinished()`。

5. **超时仲裁**：见下方"超时"小节。

<div class="dg-card dg-seq">
<div class="dg-head">App 进程JobSchedulerServiceJobServiceContextApp JobService</div>
<ol class="dg-steps">
<li><span class="dg-num">01</span><div class="dg-text">schedule(JobInfo)startTrackingJobLocked → controllersJobStatus 入 mPendingJobQueue</div></li>
<li><span class="dg-num">02</span><div class="dg-text">约束满足 onControllerStateChangedmaybeRunPendingJobs → assignJobsToContexts</div></li>
<li><span class="dg-num">03</span><div class="dg-text">executeRunnableJob(jobStatus)JobParameters + PARTIAL_WAKE_LOCKVERB_BINDING，bind 超时 18s 起表</div></li>
<li><span class="dg-num">04</span><div class="dg-text">bindService → onServiceConnected</div></li>
<li><span class="dg-num">05</span><div class="dg-text">onStartJob(params) → VERB_EXECUTING返回 false → 立即 handleFinished（不调 onStopJob）| true → 等待干活</div></li>
<li><span class="dg-num">06</span><div class="dg-text">jobFinished(params, false)</div></li>
<li><span class="dg-num">07</span><div class="dg-text">释放 wakelock / context 复用周期任务按 flex 窗口重新入队</div></li>
</ol></div>

图 2 · schedule → 仲裁 → bind → onStartJob → jobFinished 全链路时序

### 5.1 超时体系（main 分支实况）

老的固定 `JOB_TIMEOUT = 10min` 已被分层体系取代：

| 阶段                        | 常量 / 方法                                 | 默认值                              | 超时后果                                                                 |
|---------------------------|-----------------------------------------|----------------------------------|----------------------------------------------------------------------|
| bind 目标进程                 | `OP_BIND_TIMEOUT_MILLIS`（:106）          | 18s × HW_TIMEOUT_MULTIPLIER      | 放回队列重新调度，不杀 job                                                      |
| onStartJob / onStopJob 响应 | `OP_TIMEOUT_MILLIS`（:108）               | 8s                               | 新系统上直接给目标 App 触发 **ANR**（`ANR_PRE_UDC_APIS_ON_SLOW_RESPONSES` 变更启用后） |
| 最低执行保障                    | `RUNTIME_MIN_GUARANTEE_MS`（:791）        | 10 分钟                            | 此后可被系统随时叫停（约束破坏、配额、抢占）                                               |
| 普通 job 执行上限               | `RUNTIME_FREE_QUOTA_MAX_LIMIT_MS`（:789） | 30 分钟                            | 强停，reason = TIMEOUT；屡次超时的 App 只给 10 分钟                               |
| user-initiated job 上限     | `RUNTIME_UI_LIMIT_MS`（:795-797）         | max(6h, 10min) ~ max(12h, 30min) | 持有 RUN_USER_INITIATED_JOBS 权限才有长时限                                   |

getMaxJobExecutionTimeMs 的判定逻辑（JobSchedulerService.java:4229） `normalUpperLimit = isExpedited ? RUNTIME_MIN_GUARANTEE_MS(10min) : RUNTIME_FREE_QUOTA_MAX_LIMIT_MS(30min)`；若该 App 近期有超时前科（quota tracker 记账），直接降到 10 分钟；最终再取 `QuotaController.getMaxJobExecutionTimeMsLocked()`（受 bucket 4 小时总量上限约束）的最小值。源码注释原话："There's little reason to let them run longer than the normal 10 minutes."

### 5.2 停止原因：JobParameters 里的 STOP_REASON

apex/jobscheduler/framework/java/android/app/job/JobParameters.java

job 被系统中途叫停时，`onStopJob()` 之外还通过 `JobParameters.getStopReason()` 给出语义化原因（内部码经 `INTERNAL_STOP_REASON_*` 映射），排查"谁杀了我的 job"直接对表：

```java
// JobParameters.java:56-108（节选）
INTERNAL_STOP_REASON_CANCELED                  // 应用自己 cancel 了
INTERNAL_STOP_REASON_CONSTRAINTS_NOT_SATISFIED  // 约束中途被破坏（断网/拔电…）
INTERNAL_STOP_REASON_PREEMPT                    // 被更高优先级任务抢占
INTERNAL_STOP_REASON_TIMEOUT                    // 超出执行时限
INTERNAL_STOP_REASON_DEVICE_IDLE                // Doze 介入
INTERNAL_STOP_REASON_DEVICE_THERMAL             // 过热
INTERNAL_STOP_REASON_RESTRICTED_BUCKET          // 被压入 restricted bucket
INTERNAL_STOP_REASON_SUCCESSFUL_FINISH          // 正常完成
```

回调线程模型：JobService 内部是 `JobServiceEngine` 在 HandlerThread 上收到系统消息后分发给 `onStartJob/onStopJob`，因此这两个方法跑在**非主线程**——可以同步干慢活，但返回前必须决定 true/false 语义。

## 06 持久化与重启恢复

apex/jobscheduler/service/java/com/android/server/job/JobStore.java（2004 行）

标记了 `setPersisted(true)` 的 job 会被写盘。注意目录名是**单数 `job`** 、主文件才是 `jobs.xml`（很多笔记写错）：

```java
// JobStore.java:193-198
File systemDir = new File(dataDir, "system");
mJobFileDirectory = new File(systemDir, "job");          // → /data/system/job/
mJobsFile = createJobFile(new File(mJobFileDirectory, "jobs.xml"));  // 主清单
// 大户分文件：jobs_<uid>.xml（JOB_FILE_SPLIT_PREFIX，:102）
```

- **读**：`readJobMapFromDisk(jobSet, rtcGood)`（:545）在 JSS 构造 `JobStore` 时**阻塞读盘**；XML 里同时存了 elapsed 与 RTC 两个时间基准，重启后如果 RTC 可信就修正延迟/deadline。
- **写**：任务增删后异步写回；同一 uid 的 job 数量超过阈值会拆到 `jobs_<uid>.xml`（:745），避免一个 App 刷爆主清单。
- **恢复**：重启后重新 inflate 成 JobStatus、重新走 `startTrackingJobLocked()`，时间窗按持久化的原始值重建；未标 persisted 的 job 重启即消失。

运行中的任务不持久化"进度" 持久化的只是**任务定义**（JobInfo + 时间窗）。正在执行到一半的 job 重启后从头再跑——所以 job 内部工作要自己幂等（配合 JobParameters 的 transient extras 或落盘进度）。

## 07 Doze 深浅两种状态机

apex/jobscheduler/service/java/com/android/server/DeviceIdleController.java（5485 行）

DeviceIdleController（即 Doze）有**两套独立状态机**：浅度（light，基于屏幕关闭+静止的轻节流）和深度（deep，完整断网断任务的睡眠）。源码开头甚至内置了一张 ASCII 状态图（:201-246），状态推进统一由 `stepIdleStateLocked()` / `stepLightIdleStateLocked()` 驱动，触发源是 AlarmManager 的步进闹钟、位置/传感器 stationary 信号等。

### 7.1 深度 Doze 状态（:416-437）

```java
static final int STATE_INACTIVE = 1;            // 刚灭屏，还在等
static final int STATE_IDLE_PENDING = 2;       // 准备进入，倒计时
static final int STATE_SENSING = 3;            // 用传感器确认设备真的静止
static final int STATE_LOCATING = 4;           // 低功耗定位一次（维护窗口要用）
static final int STATE_IDLE = 5;               // 深睡：断网络/断 wakelock/延迟 Alarm/禁 job
static final int STATE_IDLE_MAINTENANCE = 6;   // 维护窗口：放行网络与任务，到点回 IDLE
static final int STATE_QUICK_DOZE_DELAY = 7;   // Quick Doze：跳过 sensing/locating 直接睡

```

<div class="dg-card dg-pano"><div class="dg-pano-body">深度 Doze（deep）INACTIVEIDLE_PENDINGSENSINGLOCATINGIDLEIDLE_MAINTENANCE维护窗口：放行网络/任务QUICK_DOZE_DELAY跳过 sensing/locating到点/早退判定stepIdleStateLocked()浅度 Doze（light，LIGHT_STATE_*，:468-484）ACTIVEINACTIVEIDLEWAITING_FOR_NETWORK等网络就绪再进维护IDLE_MAINTENANCE短维护窗口两套状态机的差异：· light：不关网络、不动 Alarm，只做 job/广播级节流，无白名单概念· deep：断网络、挂起 wakelock、延迟 Alarm、job 约束全灭（白名单除外）· 任何亮屏/运动信号都会退回 ACTIVE；maintenance 由 exitMaintenanceEarlyIfNeededLocked() 提前打断（来电、亮屏等）白名单体系：· 用户级：ACTION_POWER_SAVE_WHITELIST_CHANGED（:2763）· 临时白名单：temp whitelist（DeviceIdleJobsController:105）· JobInfo setRequiresDeviceIdle(false) 时 deep doze 中 约束不满足；白名单 App 的 setDisableInDoze 例外（:218）</div></div>

图 3 · Doze 深度/浅度两套状态机；stepIdleStateLocked() 与 stepLightIdleStateLocked() 是唯一的推进器

### 7.2 Doze 如何卡住 Job

DeviceIdleJobsController 监听 Doze 状态，进入 deep doze 时把所有非豁免 job 的 `CONSTRAINT_DEVICE_NOT_DOZING` 置为不满足：

```java
// DeviceIdleJobsController.java:217-219
final boolean whitelisted = isWhitelistedLocked(task);
final boolean enableTask = !mDeviceIdleMode || whitelisted || allowInIdle;
return task.setDeviceNotDozingConstraintSatisfied(nowElapsed, enableTask, whitelisted);
```

而 **Alarm 在 deep doze 下的延迟**发生在 AlarmManager 侧：Doze 进入 IDLE 时通过 `AlarmManager.setIdleUntil`/批量 deferral 把非白名单的 `setAndAllowWhileIdle` 之外的闹钟推迟到下一个 maintenance window——这就是"闹钟不准时"的经典根因。job 侧则表现为维护窗口内 Quota/约束放行后集中执行一批。

### 7.3 浅度 Doze 与深度 Doze 的作用面对比

| 能力           | 浅度（light）                                     | 深度（deep）                                       |
|--------------|-----------------------------------------------|------------------------------------------------|
| 网络访问         | 不限制                                           | 挂起（维护窗口放行）                                     |
| Wakelock     | 不处理                                           | 延迟到维护窗口（`POWER_SAVE_*` 系列）                     |
| Alarm        | `setAlarmClock/setExactAndAllowWhileIdle` 仍即时 | 普通 Alarm 批量推迟；`setAndAllowWhileIdle` 每小时一次豁免额度 |
| Job          | 延迟到 light maintenance（不涉及约束位图清零）              | `DEVICE_NOT_DOZING` 置否，白名单/allowInIdle 豁免      |
| Sync/Account | 延迟                                            | 延迟                                             |
| 白名单          | 无此概念                                          | 用户授权（电池优化白名单）+ 临时白名单                           |

维护窗口的节奏由 `stepIdleStateLocked()` 的逐次翻倍策略控制：第一次 IDLE 停留约 30 分钟，之后每轮维护结束翻倍，最长到数小时级；`mMaintenanceStartTime`（:531）记录进入维护的时刻，配合 `exitMaintenanceEarlyIfNeededLocked()` 在亮屏、来电等事件时提前打断维护、回到 IDLE。

## 08 App Standby Bucket 与 job 限额

系统按 App 使用热度分桶（`UsageStatsManager.STANDBY_BUCKET_*`），QuotaController 用"每桶一个时间窗 + 窗口内配额"模型做硬节流（QuotaController.java:3160-3208 的默认值）：

| Bucket             | 滚动窗口  | 窗口内 job 数上限 | 单次最长执行                                                                                                         | 体感 |
|--------------------|-------|-------------|----------------------------------------------------------------------------------------------------------------|----|
| `EXEMPTED`（系统豁免）   | 20 分钟 | 75          | 各桶累计 `DEFAULT_MAX_EXECUTION_TIME_MS = 4 小时`，且每窗口内允许执行 10 分钟配额（`DEFAULT_ALLOWED_TIME_PER_PERIOD_*_MS` 均为 10min） |    |
| `ACTIVE`（正在使用）     | 30 分钟 | 75          | 各桶累计 `DEFAULT_MAX_EXECUTION_TIME_MS = 4 小时`，且每窗口内允许执行 10 分钟配额（`DEFAULT_ALLOWED_TIME_PER_PERIOD_*_MS` 均为 10min） |    |
| `WORKING_SET`（常用）  | 4 小时  | 120         | 各桶累计 `DEFAULT_MAX_EXECUTION_TIME_MS = 4 小时`，且每窗口内允许执行 10 分钟配额（`DEFAULT_ALLOWED_TIME_PER_PERIOD_*_MS` 均为 10min） |    |
| `FREQUENT`（频繁）     | 12 小时 | 200         | 各桶累计 `DEFAULT_MAX_EXECUTION_TIME_MS = 4 小时`，且每窗口内允许执行 10 分钟配额（`DEFAULT_ALLOWED_TIME_PER_PERIOD_*_MS` 均为 10min） |    |
| `RARE`（很少用）        | 24 小时 | 48          | 各桶累计 `DEFAULT_MAX_EXECUTION_TIME_MS = 4 小时`，且每窗口内允许执行 10 分钟配额（`DEFAULT_ALLOWED_TIME_PER_PERIOD_*_MS` 均为 10min） |    |
| `RESTRICTED`（用户限制） | 24 小时 | 10          | 各桶累计 `DEFAULT_MAX_EXECUTION_TIME_MS = 4 小时`，且每窗口内允许执行 10 分钟配额（`DEFAULT_ALLOWED_TIME_PER_PERIOD_*_MS` 均为 10min） |    |

- 另有**速率限制**：任何桶每分钟最多启动 `DEFAULT_MAX_JOB_COUNT_PER_RATE_LIMITING_WINDOW = 20` 个 job（:3196-3197），防止单 App 疯狂刷短任务。

- `BackgroundJobsController` 负责另一个维度：前台 App 天然满足后台约束，进入 `RESTRICTED` 桶的 job 直接被 `CONSTRAINT_BACKGROUND_NOT_RESTRICTED` 拦下（BackgroundJobsController.java:388 附近有 bucket 一致性校验）。
- App Standby（未分桶时代的旧机制）会按"不活跃天数"把 App 压入更深桶；分桶时代两者的语义已合并到 bucket 里。

debug 手法 `adb shell am set-standby-bucket <pkg> rare` 强制降桶后观察 job 是否被推迟，是验证配额问题最快的路径；反向用 `active` 解除限制。

## 09 Expedited jobs（快速任务，API 31+）

apex/jobscheduler/framework/java/android/app/job/JobInfo.java（FLAG_EXPEDITED）

```java
// JobInfo.java:429
public static final int FLAG_EXPEDITED = 1 << 4;
// JobInfo.java:2046 Builder.setExpedited(boolean)
if (expedited) { mFlags |= FLAG_EXPEDITED; }
else { mFlags &= (~FLAG_EXPEDITED); }
```

- **定位**：介于"普通 job"与"前台服务"之间——用户可感知、必须尽快跑完的短任务（如发一条消息、保存一份草稿）。
- **豁免**：运行期间可无视多数约束（含 Doze 与 bucket 节流），`JobStatus.shouldTreatAsExpeditedJob()` 决定 JobParameters 里是否标记。
- **配额**：不是无限快。Expedited job 的执行上限就是 `RUNTIME_MIN_GUARANTEE_MS = 10 分钟`（JSS:4246-4249 的 `normalUpperLimitMs`），并有独立的 EJ 窗口配额（QuotaController `DEFAULT_EJ_WINDOW_SIZE_MS`）；超配额会被降级为普通 job 或直接拒绝。
- **代价**：如果 App 超额使用，系统会回以降权——这正是"不能拿 expedited 当前台服务用"的原因。

### 9.1 Expedited vs 普通 job vs 前台服务

| 维度      | 普通 job              | Expedited job                     | 前台服务                          |
|---------|---------------------|-----------------------------------|-------------------------------|
| 启动时机    | 约束满足后择机             | 尽快（多数约束豁免）                        | 立刻                            |
| 执行上限    | 10min 保障 / 30min 上限 | 10 分钟（`RUNTIME_MIN_GUARANTEE_MS`） | 无硬上限（受后台类型限制）                 |
| Doze 影响 | 非白名单被拦              | 豁免                                | 豁免（wakelock 层面受 deep doze 限制） |
| 用户可感知   | 否                   | 是（要求短平快）                          | 是（常驻通知）                       |
| 超额惩罚    | 超时降 10 分钟           | 降级为普通 job / 拒绝调度                  | 类型不合规直接崩溃                     |

QuotaController 侧为 expedited 设了独立的窗口统计（`DEFAULT_EJ_WINDOW_SIZE_MS`，:502），App 的 EJ 额度与最近使用频率挂钩——前台活跃时额度高，后台闲置时额度收紧。这就是"expedited 也可能不快"的根源：额度耗尽时 `shouldTreatAsExpeditedJob()` 返回 false，任务退化为普通节奏。

## 10 面试问答（高频）

Q1：onStartJob() 返回 false 会怎样？

JobServiceContext 的 `handleStartedLocked(false)` 走 `handleFinishedLocked(false, "onStartJob returned false")`（:1311）：job 立即标记完成、释放槽位与 wakelock，**onStopJob 不会被调用**，也不会视为失败重试（reschedule=false）。所以语义是"这次没活，任务已完成"；如果异步线程里又干起活来，系统已不再持有 wakelock，进程可能睡死。

Q2：job 超时是 10 分钟吗？超时后发生什么？

老版本是固定 10 分钟；main 分支已分层：bind 阶段 18s（超时重排队）、onStartJob/onStopJob 响应 8s（新系统直接 ANR）、执行阶段"最低保障 10 分钟 + 上限 30 分钟"（守配额的 App 才有 30 分钟，屡次超时降到 10 分钟）。执行超时以 `INTERNAL_STOP_REASON_TIMEOUT` 强停，job 视 backoff 策略可能重排。Expedited job 的上限就是 10 分钟。

Q3：Doze 模式下 AlarmManager 的闹钟会怎样？Job 呢？

deep doze 进入 STATE_IDLE 后，非白名单 App 的普通闹钟被推迟到下一个 maintenance window（`setExactAndAllowWhileIdle` 类 API 有每小时一次的豁免通道）；job 侧 DeviceIdleJobsController 把 `CONSTRAINT_DEVICE_NOT_DOZING` 置否，任务积压到维护窗口集中放行。白名单（用户授权或临时白名单）App 两边都豁免。

Q4：setOverrideDeadline 到期时约束没满足，job 会跑吗？

会。`CONSTRAINT_DEADLINE` 到点后 deadline 语义压过其他约束（isDeadlineExpired 传进 JobParameters），这是唯一"强行执行"通道。所以要区分"希望尽早"（deadline）与"必须条件"（别设 deadline 或设得很长）。

Q5：重启后 job 还在吗？怎么恢复的？

只有 `setPersisted(true)` 且持有 `RECEIVE_BOOT_COMPLETED` 的任务会经 `JobStore` 持久化到 `/data/system/job/jobs.xml`（大户拆 jobs_<uid>.xml），重启时 `readJobMapFromDisk()` 阻塞读回、重建 JobStatus 并重新注册到各 controller。执行进度不持久化，需要 App 自己幂等。

Q6：WorkManager 和 JobScheduler 是什么关系？为什么还要用 WorkManager？

API 23+ 上 WorkManager 底层就是 JobScheduler（Jetpack 的 SystemJobScheduler 直接调系统服务）。用 WorkManager 的理由：统一到 API 14 的兼容层、链式任务、观察 LiveData/Flow 进度、in-process 兜底（不需要进程存活也能快速执行）。读 dumpsys 时你会看到 WorkManager 的 job 就混在 jobscheduler 里。

Q7：为什么我的 job 排着不跑？给个排查清单。

① 约束位图：dumpsys 看 `Required constraints` 哪个不满足；② WITHIN_QUOTA：bucket 是不是被压到 rare/restricted，QuotaController 的窗口配额耗尽；③ Doze：deep doze 非白名单；④ App 后台被用户限制（BACKGROUND_NOT_RESTRICTED）；⑤ 周期任务的 flex 窗口还没到 earliestRunTime。可用 `cmd jobscheduler run` 手动触发验证。

Q8：多个 job 同时就绪，系统怎么决定谁先跑？

`JobConcurrencyManager.assignJobsToContextsLocked()` 按优先级排序（top app > expedited > 前台进程 > 常规），再结合 uid 公平性（防止一个 App 吃满全部并发槽位）、进程是否已启动（优先复用活进程省启动开销）逐槽位分配。JobInfo 还可设 `setPriority()` 与 `BIAS_SYNC_EXPEDITED = 10` 这类 bias。

Q9：周期任务的 flex 是什么？为什么 job 不是精确整点跑？

`setPeriodic(intervalMs, flexMs)` 的语义是"每个 interval 内必须跑一次，系统可在 [deadline-flex, deadline] 的浮动窗口内择机"。JobStatus 换算时 `latestRunTime = now + period`、`earliestRunTime = latestRunTime - flex`（JobStatus.java:852），系统再把这个窗口与其他约束（网络、充电、bucket 窗口、Doze 维护窗口）对齐批量执行——精确到秒的定时需求应该用 AlarmManager（setExactAndAllowWhileIdle）而不是 JobScheduler。

Q10：同一个 jobId 重复 schedule 会怎样？

JobStatus 以 (uid, namespace, jobId) 唯一，重复提交会走到 `cancelJobImplLocked(oldJob, newJob, STOP_REASON_SYSTEM_PROCESSING)`（JSS:2775）：旧任务被取消（若正在跑则触发 onStopJob，stop reason 为系统处理）、新 JobStatus 顶替入队。注意 newJob 会重置时间窗——想"改参数又不想打断"的场景应先查询（getPendingJob/getPendingJobReasons）再决定。

## 11 调试与延伸

| 命令                                                             | 用途                                                                            |
|----------------------------------------------------------------|-------------------------------------------------------------------------------|
| `adb shell dumpsys jobscheduler`                               | 全部 job 的约束位图、bucket、pending/running 状态、各 controller 判定明细（最常用，加 `-j <pkg>` 过滤） |
| `adb shell cmd jobscheduler run -f <pkg> <jobId>`              | 无视约束手动触发一个 job（-f 强制）                                                         |
| `adb shell cmd jobscheduler get-job-info <pkg> <jobId>`        | 查看注册的 JobInfo 原始参数                                                            |
| `adb shell dumpsys deviceidle`                                 | Doze 状态机：当前 deep/light 状态、白名单、step 历史（`sysrq step-dex` 类子命令可手动推进）             |
| `adb shell dumpsys deviceidle whitespace`                      | 查看 deep doze 用户白名单（temp whitelist 用 `whitetemp`）                              |
| `adb shell am set-standby-bucket <pkg> active\|rare\|restricted` | 手动改 bucket，验证配额节流                                                             |
| `adb shell dumpsys usagestats <pkg>`                           | 查看 bucket 历史与计算依据                                                             |

### 11.1 一个完整的排查工作流示例

```bash

# 1. 任务注册了吗？约束位图什么样？

adb shell dumpsys jobscheduler -j com.example.app

# 2. 看到 Required constraints 里有 UNMETERED 未满足：

#    确认设备是否连了 WiFi，ConnectivityController 的判定在 dump 下半段

# 3. 约束其实满足但 quota 不满足（QUOTA 出现在 unsatisfied 列表）：

adb shell am get-standby-bucket com.example.app    # 查当前桶
adb shell am set-standby-bucket com.example.app active  # 临时升桶验证

# 4. 仍然不跑？手动强制触发，排除系统状态问题

adb shell cmd jobscheduler run -f com.example.app 1001

# 5. 怀疑 Doze：看当前状态与 step 历史

adb shell dumpsys deviceidle | head -50
```

### 延伸阅读路线

- `JobConcurrencyManager.java`：并发槽位分配策略（top/foreground/background 三类 workType）。
- `JobPackageTracker.java`：历史执行记录统计（dumpsys 里的 "Job history" 段就来自它）。
- `apex/jobscheduler/service/java/com/android/server/job/controllers/idle/`：IdlenessTracker 家族（屏幕/移动/车载三种空闲判定源）。
- DeviceIdleController 源码头部的 ASCII 状态图（:201-300）——官方手绘，比任何二手资料都准。

## 12 一页速查

```text
┌────────────────── 后台任务速查（AOSP main，2026-11）──────────────────┐
│ 架构: App --Binder--> JobSchedulerService --> mPendingJobQueue
│       12 controllers(StateController) --onControllerStateChanged-->
│       maybeRunPendingJobs --> assignJobsToContexts --> JobServiceContext
│       --> bindService --> onStartJob() --> jobFinished()
│
│ 关键类: JobStatus(约束bitmask+时间窗) JobStore(/data/system/job/jobs.
xml)
│         StateChangedListener(回调接口) JobParameters(运行时参数)
│
│ 约束位: CHARGING<<0  IDLE<<2  CONNECTIVITY<<28  DEADLINE<<30
│         TIMING_DELAY<<31  NOT_DOZING<<25  WITHIN_QUOTA<<24
│         BG_NOT_RESTRICTED<<22
│
│ 超时:   bind 18s(重排)  onStartJob响应 8s(ANR)
│         执行保障 10min / 上限 30min(守配额) / EJ上限 10min
│
│ Doze:   deep: INACTIVE→PENDING→SENSING→LOCATING→IDLE↔MAINTENANCE
│               (+QUICK_DOZE_DELAY 跳步)   白名单豁免
│         light: ACTIVE→INACTIVE→IDLE→(WAITING_FOR_NETWORK)→MAINTENANCE
│
│ Bucket: ACTIVE 75/30min  WORKING 120/4h  FREQUENT 200/12h
│         RARE 48/24h  RESTRICTED 10/24h  速率限制 20 job/min
│         单 App 总执行 4h 上限
│
│ 调试:   dumpsys jobscheduler | cmd jobscheduler run -f
│         dumpsys deviceidle | am set-standby-bucket
└──────────────────────────────────────────────────────────────────┘
```

全文记忆锚点 一句话串起全部知识点：**JobScheduler 是"声明式约束 + 系统择机"的调度器，JobStatus 是约束位图，controllers 是各自的裁判，Doze 决定裁判什么时候闭嘴，standby bucket 决定你一天有多少配额，expedited 是带代价的插队卡。**

取证文件清单（aosp-mirror/platform_frameworks_base @ main，2026-11）： `apex/jobscheduler/service/java/com/android/server/job/JobSchedulerService.java` · `…/job/JobServiceContext.java` · `…/job/JobStore.java` · `…/job/JobPackageTracker.java` · `…/job/StateChangedListener.java` · `…/job/controllers/JobStatus.java` · `…/StateController.java` · `…/ConnectivityController.java` · `…/BackgroundJobsController.java` · `…/DeviceIdleJobsController.java` · `…/QuotaController.java` · `apex/jobscheduler/framework/java/android/app/job/JobInfo.java` · `…/JobScheduler.java` · `…/JobParameters.java` · `apex/jobscheduler/service/java/com/android/server/DeviceIdleController.java`。 旧路径 `frameworks/base/services/core/java/com/android/server/job/…` 与 GrapheneOS 镜像均 404，改以 APEX 实际路径取证。
{% endraw %}
