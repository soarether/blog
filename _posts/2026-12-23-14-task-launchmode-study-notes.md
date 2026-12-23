---
title: "Task 与启动模式源码走读"
date: 2026-12-23 08:15:00 +0800
layout: post
toc: true
description: "launchMode → TaskFragment · Activity 栈管理 · 基于 AOSP main 分支（2026-11 快照，经 aosp-mirror GitHub…"
categories: [Framework]
tags: [Knowledge, Android, Framework]
permalink: /kb/framework/14-task-launchmode-study-notes/
---
{% raw %}

# Task 与启动模式源码走读

launchMode → TaskFragment · Activity 栈管理　·　基于 AOSP `main` 分支（2026-11 快照，经 aosp-mirror GitHub 镜像取证），代码有删减、行号以实际源码为准

main 分支关键事实（2026-11） ① **代码里已经没有"Stack"这个运行时容器了**：老版本 AMS 时代的 `ActivityStack`/`ActivityStackSupervisor` 已被 `Task`/`TaskFragment`+`ActivityTaskSupervisor` 彻底取代，dumpsys 输出里也只有 `#0 Task` 这样的条目。
② 容器层级为 `RootWindowContainer → DisplayContent → TaskDisplayArea → Task → (TaskFragment) → ActivityRecord`； **`Task 继承自 TaskFragment`** ，TaskFragment 是"能装 ActivityRecord（也能装子 TaskFragment）并管理其生命周期/可见性"的基础容器。
③ 启动主线：`ActivityStarter.executeRequest → startActivityUnchecked → startActivityInner → setInitialState / computeLaunchingTaskFlags / resolveReusableTask / computeTargetTask`，最后落到 `Task.reuseTask / addOrReparentStartingActivity` 与 `movedToFront`。

④ `ActivityInfo` 共 5 个 launchMode 常量：`LAUNCH_MULTIPLE=0 / LAUNCH_SINGLE_TOP=1 / LAUNCH_SINGLE_TASK=2 / LAUNCH_SINGLE_INSTANCE=3`，以及 API 31+ 新增的 `LAUNCH_SINGLE_INSTANCE_PER_TASK=4`。
⑤ 回退栈语义没有变：返回键沿 Task 内 ActivityRecord 逆序回退，Task 间按 `mLastActiveTime` 排序；**变的只是名字**——"栈顶"现在是"焦点 Task 的顶部 ActivityRecord"。

## 00 全景鸟瞰

一句话概括这条主线：**用户点图标或调用 `startActivity`，请求经 Binder 进入 system_server，由 `ActivityStarter` 根据「launchMode + Intent flag + taskAffinity + windowLayout」决策出目标 Task（复用现有 / 新建 / 移交），再把 `ActivityRecord` 挂进 TaskFragment 树、决定是 `deliverNewIntent` 还是真启动进程，最后 resume 焦点 Task 的顶部 Activity。
**

| 角色                    | 所在文件（wm 包）                        | 职责                                                                                              |
|-----------------------|-----------------------------------|-------------------------------------------------------------------------------------------------|
| `ActivityStarter`     | `ActivityStarter.java`            | 启动请求的"总指挥"：解释 launchMode/flag、定位或创建 Task、处理 onNewIntent / clear-top / move-to-front             |
| `Task`                | `Task.java`                       | 回退栈与 recents 的单位，`class Task extends TaskFragment`，可跨显示区移动                                      |
| `TaskFragment`        | `TaskFragment.java`               | 基础容器：装载 ActivityRecord、驱动生命周期迁移、支持 Jetpack ActivityEmbedding 分裂                                 |
| `ActivityRecord`      | `ActivityRecord.java`             | 窗口管理侧的"Activity 实体"，持有 `ActivityInfo`（含 launchMode）、token、状态机                                   |
| `RootWindowContainer` | `RootWindowContainer.java`        | 窗口树根：持有所有 `DisplayContent`，提供 `findTask`/`findActivity` 全局检索与 `resumeFocusedTasksTopActivities` |
| `ActivityInfo`        | `android.content.pm.ActivityInfo` | 清单文件的镜像，`launchMode / taskAffinity / documentLaunchMode / allowTaskReparenting` 都在这             |

## 01 为什么需要 Task：返回键语义与 Activity 归属

设计动机Android 的导航契约是**「返回键把用户带回上一个界面，与进程无关」**。用户从 App A 的页面跳到 App B，按返回应该回到 A——但 B 的进程可能刚被拉起、A 的进程可能已经死了。要在"进程随时可被杀"的前提下保证这个契约，就必须把"用户走过的路径"记在一个与进程解耦、由 system_server 独占管理的容器里，这就是 **Task**。

- **Task = 一段用户叙事**：栈内 ActivityRecord 按被打开的先后排列，返回键沿逆序弹栈，弹到栈底就退到上一个 Task（而不是直接退桌面）。
- **Task 与进程解耦**：Task 及其 ActivityRecord 全部活在 system_server（wm 包）里，宿主进程死了 ActivityRecord 还在（表现为"正在恢复/重新创建"），这就是点掉线任务能"复活"的原因。
- **Task 是 recents 的单位**：概览页里每张卡片对应一个（leaf）Task，卡片上的截图序列就是 Task 内 ActivityRecord 的缩略。
- **launchMode 是"归箱算法"**：一个新 ActivityRecord 到底放进哪个 Task、要不要复用已有实例，完全由 launchMode + Intent flag + affinity 三方共同决定——这正是 `ActivityStarter` 那 3000 多行代码的使命。

一句话记忆 **进程管"活不活着"，Task 管"从哪来、回哪去"。**launchMode 决定的是一个 Activity 属于哪个 Task、是否复用实例；flag 决定的是启动瞬间的行为修饰；affinity 决定的是 Task 的"户口本"。

## 02 四种 launchMode 深入

先看常量的本源——`frameworks/base/core/java/android/content/pm/ActivityInfo.java`：

frameworks/base/core/java/android/content/pm/ActivityInfo.java

```java
public static final int LAUNCH_MULTIPLE = 0;              // standard（默认）
public static final int LAUNCH_SINGLE_TOP = 1;            // singleTop
public static final int LAUNCH_SINGLE_TASK = 2;           // singleTask
public static final int LAUNCH_SINGLE_INSTANCE = 3;       // singleInstance
public static final int LAUNCH_SINGLE_INSTANCE_PER_TASK = 4; // API 31+
```

| launchMode                       | Task 归属                                                          | 实例复用                             | onNewIntent 触发条件                | 典型场景                    |
|----------------------------------|------------------------------------------------------------------|----------------------------------|---------------------------------|-------------------------|
| `standard`                       | 跟谁启动它就进谁的 Task（Service/Context 直接启动会被强制加 `NEW_TASK`）             | 永不复用，每次新建实例                      | 不触发（总是走 onCreate）               | 普通页面流                   |
| `singleTop`                      | 同 standard                                                       | 仅当它已在**目标 Task 顶部**时复用           | 已在栈顶时触发                         | 消息通知跳转、搜索页防止自我叠加        |
| `singleTask`                     | 总是试图进入**以自己 affinity 命名的 Task**（无则新建，且自己当栈底）                     | 全系统仅一个实例；再次启动把所在 Task 带到前台       | 实例已存在时触发（配合 CLEAR_TOP 弹掉上面的再触发） | App 主页、浏览器入口            |
| `singleInstance`                 | 独占一个全新 Task，**该 Task 永远只有它一个 Activity**；别人的 Activity 只能开到别的 Task | 全系统仅一个实例                         | 实例已存在时触发                        | 来电页、视频通话这类不能被返回键"穿越"的界面 |
| `singleInstancePerTask`（API 31+） | 每个 Task 的**根 Activity** 只能是它自己；可配合 `setReparentAllowed(false)`   | 每个 Task 内仅一个实例，**不同 Task 可各有一个** | 目标 Task 的根已是自己时触发               | 多窗口/桌面级应用（如共享屏）         |

### 2.1 singleTop：源码里的判据只有一处

singleTop 的复用判断在 `ActivityStarter.deliverToCurrentTopIfNeeded`，条件非常严格——必须是**焦点 Task 的顶部、同 userId、还活着**，且 flag 或 launchMode 两者之一带 singleTop：

services/core/java/com/android/server/wm/ActivityStarter.java — deliverToCurrentTopIfNeeded()

```java
final ActivityRecord top = topRootTask.topRunningNonDelayedActivityLocked(mNotTop);
final boolean dontStart = top != null
        && top.mActivityComponent.equals(mStartActivity.mActivityComponent)
        && top.mUserId == mStartActivity.mUserId
        && top.attachedToProcess()
        && ((mLaunchFlags & FLAG_ACTIVITY_SINGLE_TOP) != 0

            || LAUNCH_SINGLE_TOP == mLaunchMode)

        && (!top.isActivityTypeHome() || top.getDisplayArea() == mPreferredTaskDisplayArea);
if (!dontStart) return START_SUCCESS;
...
deliverNewIntent(top, intentGrants);          // → top.deliverNewIntentLocked → onNewIntent
return START_DELIVERED_TO_TOP;
```

注意最后两个条件：**不在栈顶就不复用**（哪怕 Task 中部还有一个同组件实例，也会照常新建压上去）；Home Activity 有豁免逻辑，避免切副屏时错误地复用主屏 Home。

### 2.2 singleTask / singleInstance：决策入口在 resolveReusableTask

这两个模式的共性是**强制"复用现有 Task"**，差异在检索方式——singleInstance 走全局单例检索 `findActivity`，singleTask 走 `findTask`（按 affinity/组件匹配 Task）：

services/core/java/com/android/server/wm/ActivityStarter.java — resolveReusableTask()

```java
boolean putIntoExistingTask =
        ((mLaunchFlags & FLAG_ACTIVITY_NEW_TASK) != 0
            && (mLaunchFlags & FLAG_ACTIVITY_MULTIPLE_TASK) == 0)

        || isLaunchModeOneOf(LAUNCH_SINGLE_INSTANCE, LAUNCH_SINGLE_TASK);

putIntoExistingTask &= mInTask == null && mStartActivity.resultTo == null;

if (putIntoExistingTask) {
    if (LAUNCH_SINGLE_INSTANCE == mLaunchMode) {
        // singleInstance 全局只有一个实例，且必在独立 Task，直接按组件检索
        intentActivity = mRootWindowContainer.findActivity(mIntent, mStartActivity.info,
                false /* compareIntentFilters */);
    } else if ((mLaunchFlags & FLAG_ACTIVITY_LAUNCH_ADJACENT) != 0) {
        intentActivity = mRootWindowContainer.findActivity(mIntent, mStartActivity.info,
                !(LAUNCH_SINGLE_TASK == mLaunchMode));
    } else {
        // singleTask：按 affinity + 组件找最合适的现有 Task
        intentActivity = mRootWindowContainer.findTask(mStartActivity,
                mPreferredTaskDisplayArea, includeLaunchedFromBubble);
    }
}

```

singleInstance 的"独占"是怎么强制的 两个方向同时约束：**① 目标是 singleInstance** → `computeLaunchingTaskFlags` 强制加 `FLAG_ACTIVITY_NEW_TASK`，resolve 时若该实例已在别的 Task，`startActivityInner` 里还会把"错挂在源 Task 的旧实例"`destroyIfPossible("Removes redundant singleInstance")`；**② 源 Activity 是 singleInstance** → 它启动的任何 Activity 也强制加 `NEW_TASK`，保证它独占的 Task 里不会混入别人。

### 2.3 singleInstancePerTask：main 分支的第 5 种模式

API 31 引入，行为落在两处：`setInitialState` 里强制加 `NEW_TASK`（避免落进源 Task）：

services/core/java/com/android/server/wm/ActivityStarter.java — setInitialState()

```java
if (mLaunchMode == LAUNCH_SINGLE_INSTANCE_PER_TASK) {
    // Adding NEW_TASK flag for singleInstancePerTask launch mode activity,
    // so that the activity won't be launched in source record's task.
    mLaunchFlags |= FLAG_ACTIVITY_NEW_TASK;
}
```

以及 `resolveReusableTask` 里要求命中 Task 的**根 Activity 就是自己**，否则视为未命中：

```java
if (intentActivity != null && mLaunchMode == LAUNCH_SINGLE_INSTANCE_PER_TASK
        && !intentActivity.getTask().getRootActivity().mActivityComponent
            .equals(mStartActivity.mActivityComponent)) {
    // The task could be selected due to same task affinity.
    // Do not reuse the task ...
    intentActivity = null;
}
```

## 03 Intent flag 与 launchMode 组合矩阵

flag 定义在 `android.content.Intent`，但真正"做决定"的是 ActivityStarter。先记三个最重要的：

- `FLAG_ACTIVITY_NEW_TASK`：允许/强制开新 Task（注意单靠它**不一定**新开——若已有 affinity 匹配的 Task 仍会复用，除非再加 MULTIPLE_TASK）。
- `FLAG_ACTIVITY_CLEAR_TOP`：目标实例上方全部 finish；目标实例自身是否也 finish，看 launchMode 与 SINGLE_TOP 的组合。
- `FLAG_ACTIVITY_SINGLE_TOP`：与 launchMode=singleTop 等价的 flag 版本，两者判定走同一段代码。

### 3.1 组合矩阵

| 组合                              | 目标实例已存在（Task 中部）                                               | 目标实例已在顶部                                         | 实例不存在                    |
|---------------------------------|----------------------------------------------------------------|--------------------------------------------------|--------------------------|
| `standard`（无 flag）              | 新实例压到当前 Task 顶                                                 | 新实例继续压顶                                          | 新建实例                     |
| `CLEAR_TOP`                     | 重点上面全部 finish，**目标自己也 finish 再新建**（因为 standard 不吃 onNewIntent） | 新实例压顶（旧顶部不动）                                     | 新建实例                     |
| `singleTop` 或 `SINGLE_TOP` flag | 新实例压顶（中部实例无关）                                                  | **复用 + onNewIntent**，返回 `START_DELIVERED_TO_TOP` | 新建实例                     |
| `CLEAR_TOP + SINGLE_TOP`        | 上面 finish，**目标复用 + onNewIntent**（生产中最常用的"回到某页并刷新"）             | 复用 + onNewIntent                                 | 新建实例                     |
| `singleTask`（等效 NEW_TASK）       | 所在 Task 整体前移，上面的 Activity 被清，目标收到 onNewIntent                  | Task 前移 + onNewIntent                            | 新建（可能连带新 Task）并把 Task 前移 |
| `NEW_TASK + MULTIPLE_TASK`      | 无视已存在实例，**一定开新 Task 新实例**                                      | 同左                                               | 新 Task + 新实例             |
| `singleInstance`                | 全局单例：Task 前移 + onNewIntent；错位实例被 `destroyIfPossible`           | Task 前移 + onNewIntent                            | 新建独占 Task + 新实例          |

### 3.2 clear-top 的源码落点：Task.clearTopActivities

services/core/java/com/android/server/wm/Task.java — clearTopActivities()

```java
private ActivityRecord clearTopActivities(ActivityRecord newR, int launchFlags, int[] finishCount) {
    final ActivityRecord r = findActivityInHistory(newR.mActivityComponent, newR.mUserId);
    if (r == null) return null;

    moveTaskFragmentsToBottomIfNeeded(r, finishCount);
    // 从顶部向下，把目标实例之上的 Activity 全部 finish
    forAllActivities(f /* finishActivityAbove(ar, boundaryActivity, ...) */);

    // 若是 standard 且没带 SINGLE_TOP，把目标实例本身也 finish，好让新实例"顶替"
    if (r.launchMode == ActivityInfo.LAUNCH_MULTIPLE
            && (launchFlags & Intent.FLAG_ACTIVITY_SINGLE_TOP) == 0
            && !ActivityStarter.isDocumentLaunchesIntoExisting(launchFlags)) {
        if (!r.finishing) {
            r.finishIfPossible("clear-task-top", false /* oomAdj */);
        }
    }
    return r;
}

```

表格第 1、4 行的源码依据就是这一段 「`CLEAR_TOP` 单独用 = 重建」vs「`CLEAR_TOP + SINGLE_TOP` = 复用」，区别只在 `launchMode == LAUNCH_MULTIPLE && 无 SINGLE_TOP flag` 时那个 `finishIfPossible`。这也是面试最常考的差异点。

### 3.3 flag 的二次修正：computeLaunchingTaskFlags

这个方法把"谁启动谁"的隐含规则写死在 system_server 侧，三方强制加 `NEW_TASK`：

services/core/java/com/android/server/wm/ActivityStarter.java — computeLaunchingTaskFlags()

```java
if (mInTask == null) {
    if (mSourceRecord == null) {
      // 非 Activity 上下文（Service/Application/BroadcastReceiver）启动：
      // startActivity called from non-Activity context; forcing NEW_TASK
      mLaunchFlags |= FLAG_ACTIVITY_NEW_TASK;
    } else if (mSourceRecord.launchMode == LAUNCH_SINGLE_INSTANCE) {
      // 源是 singleInstance：新 Activity 必须去别的 Task，保住"独占"
      mLaunchFlags |= FLAG_ACTIVITY_NEW_TASK;
    } else if (isLaunchModeOneOf(LAUNCH_SINGLE_INSTANCE, LAUNCH_SINGLE_TASK)) {

      // 目标是 singleInstance/singleTask：总有自己的 Task
      mLaunchFlags |= FLAG_ACTIVITY_NEW_TASK;
    }
}
// 空 Task 且目标是 singleTask/singleInstance → 校验组件一致，否则直接抛异常：
//   IllegalArgumentException("Trying to launch singleInstance/Task ... into different task")
// NEW_TASK 且 NEW_DOCUMENT/resultTo==null → 追加 NEW_TASK 等衍生规则见 setInitialState
```

## 04 startActivity 源码主线：executeRequest → startActivityUnchecked → 定位/创建 Task

客户端调用 `Context.startActivity` 后，请求经 `ActivityTaskManagerService.startActivityAsUser` 包装成 `ActivitySt
arter.Request`，随后进入三段式主线：

### 4.1 executeRequest：校验与解析

services/core/java/com/android/server/wm/ActivityStarter.java — executeRequest()

```java
private int executeRequest(Request request) {
    ...
    final int launchMode = aInfo != null ? aInfo.launchMode : 0;
    request.logMessage.append("START u").append(userId)
        .append(" { ... } with ").append(launchModeToString(launchMode))
        .append(" from uid ").append(callingUid);
    ...
    ActivityRecord sourceRecord = null;
    if (resultTo != null) {

      // 调用方是某个已存在的 Activity：拿到"源"，resultTo 链条决定了 setResult 的送达路径
      sourceRecord = ActivityRecord.isInAnyTask(resultTo);
      if (sourceRecord != null && requestCode >= 0 && !sourceRecord.finishing) {
        resultRecord = sourceRecord;   // startActivityForResult 必须由 Activity 发起的原因
      }
    }
    ...// 权限/BAL(Background Activity Launch)/PendingIntent 等校验后：
    return startActivityUnchecked(r, sourceRecord, voiceSession, voiceInteractor,
            startFlags, options, inTask, inTaskFragment, balVerdict, intentGrants,
            realCallingUid, transition, isIndependentLaunch);
}
```

2026-11 快照备注 本版 `executeRequest` 里已经能看到 `TaskFragment inTaskFragment` 参数与 `BalVerdict`（后台启动豁免裁决）——前者服务 ActivityEmbedding，后者是近几年 BAL 收紧政策的核心产物，老的 `ActivityStackSupervisor` 时代签名里没有它们。

### 4.2 startActivityUnchecked：薄壳，只管窗口布局事务

services/core/java/com/android/server/wm/ActivityStarter.java — startActivityUnchecked()

```java
private int startActivityUnchecked(...) {
    int result = START_CANCELED;
    final Task startedActivityRootTask;
    try {
        mService.deferWindowLayout();          // 冻结布局，批量提交
        r.mTransitionController.collect(r);    // Shell 过渡动画（Transitions）收集
        try {
            result = startActivityInner(r, ...);   // 决策主体
        } finally {
            startedActivityRootTask = handleStartResult(r, options, result, ...);
        }
    } finally {
        mService.continueWindowLayout();
    }
    postStartActivityProcessing(r, result, startedActivityRootTask);
    return result;
}

```

### 4.3 startActivityInner：决策主体（八步走）

services/core/java/com/android/server/wm/ActivityStarter.java — startActivityInner()

```java
setInitialState(r, options, inTask, ...);      // ① 复位状态机、初始化 mLaunchMode/mLaunchFlags
computeLaunchingTaskFlags();                   // ② 按"源/目标"关系修正 flag（3.3 节）
mIntent.setFlags(mLaunchFlags);

final Task reusedTask = resolveReusableTask(includeLaunchedFromBubble);
                                               // ③ 全局找"可复用 Task"（singleTask/singleInstance/NEW_TASK）
final Task targetTask = reusedTask != null ? reusedTask : computeTargetTask();
final boolean newTask = targetTask == null;   // ④ 都没有 → 真要新建 Task
mTargetTask = targetTask;

computeLaunchParams(r, sourceRecord, targetTask);
int startResult = isAllowedToStart(r, newTask, targetTask);
if (startResult != START_SUCCESS) return startResult;  // ⑤ 显示区/权限闸门

final ActivityRecord targetTaskTop = newTask ? null : targetTask.getTopNonFinishingActivity();
if (targetTaskTop != null) {

    // ⑥ singleInstance 去重：错挂在别的 Task 的旧实例直接销毁
    if (LAUNCH_SINGLE_INSTANCE == mLaunchMode && targetTask == mSourceRecord.getTask()) {
        final ActivityRecord activity = mRootWindowContainer.findActivity(mIntent, mStartActivity.info, false);
        if (activity != null && activity.getTask() != targetTask) {
            activity.destroyIfPossible("Removes redundant singleInstance");
        }
    }
    startResult = recycleTask(targetTask, targetTaskTop, reusedTask, intentGrants, balVerdict);
                  // ⑦ 复用 Task：内部走 complyActivityFlags（CLEAR_TOP）/ deliverToCurrentTopIfNeeded
    if (startResult != START_SUCCESS) return startResult;
}
if (newTask) {
    final Task taskToAffiliate = ...;
    setNewTask(taskToAffiliate);                // ⑧a 新建 Task 并把 r 设为根
} else if (mAddingToTask) {
    addOrReparentStartingActivity(targetTask, "adding to task");  // ⑧b 挂进现有 Task
}
...
if (mDoResume) {
    mRootWindowContainer.resumeFocusedTasksTopActivities(targetTask, ...);
}
return mMovedToFront ?
 START_TASK_TO_FRONT : START_DELIVERED_TO_TOP;  // 结果语义
```

三个关键返回值对应的用户可感行为：

| 返回值                      | 含义                   | 客户端对应现象                                               |
|--------------------------|----------------------|-------------------------------------------------------|
| `START_SUCCESS`          | 真启动了新 ActivityRecord | 走 onCreate → onStart → onResume                       |
| `START_DELIVERED_TO_TOP` | 复用顶部实例，投递了新 Intent   | 走 `onNewIntent`（不清栈、不重建）                              |
| `START_TASK_TO_FRONT`    | 整个 Task 被搬到前台        | 常伴随 onNewIntent + 其他 Activity 的 onNewIntent/onPause 链 |

executeRequest()校验 caller/组件/BAL 权限startActivityUnchecked()deferWindowLayout 事务包裹startActivityInner()决策主体（八步）setInitialState +computeLaunchingTaskFlagsresolveReusableTask()singleTask/singleInstance/NEW_TASK 检索targetTask 存在？setNewTask()newTask==true → 新建 Taskr 成为根 ActivityRecord否recycleTask()复用现有 Task是deliverToCurrentTopIfNeededSINGLE_TOP 且已在顶部 → onNewIntentcomplyActivityFlags / clearTopCLEAR_TOP → clearTopActivities()movedToFrontTask 前移 / mMovedToFront=trueresumeFocusedTasksTopActivitiesresume 焦点 Task 顶部 Activity返回值：START_SUCCESS=真启动 · START_DELIVERED_TO_TOP=复用顶部+onNewIntent · START_TASK_TO_FRONT=Task 前移

图 1 · startActivity 决策流程：executeRequest → startActivityInner 八步 → 新建/复用 Task → movedToFront

## 05 Task 与 TaskFragment 容器树（含 TaskDisplayArea）

窗口管理侧是一棵严格的组合树。`TaskFragment` 的 Javadoc 说得很清楚：

services/core/java/com/android/server/wm/TaskFragment.java

```java
/**
 * A basic container that can be used to contain activities or other {@link TaskFragment},
 * which also able to manage the activity lifecycle and updates the visibilities
 * of the activities in it.
 */
class TaskFragment extends WindowContainer<WindowContainer> {
    // 持有 mChildren：ActivityRecord 或子 TaskFragment；驱动生命周期迁移；
    // 支持 TaskFragmentOrganizer（Jetpack ActivityEmbedding 的底层通道）
}
```

services/core/java/com/android/server/wm/Task.java

```java
class Task extends TaskFragment {
    // 回退栈 / recents 的单位；比 TaskFragment 多出：
    //   mLastActiveTime（Task 排序依据）、removeImmediately、
    //   getBaseIntent、affinity、跨显示区 reparent、clearTopActivities ...
}

```

为什么 Task 继承 TaskFragment 而不是反过来 TaskFragment 是"能装 Activity 并管理生命周期"的**最小公共能力**。Task 在此之上叠加回退栈、recents、窗口化（分屏/自由窗口）语义。这样 Jetpack 的 `SplitPlaceholderRule` 等嵌入方案就能在 Task 内部再开 TaskFragment 装副屏 Activity，而不必真的新开 Task——**容器能力下放，Task 保持"栈"的唯一身份**。

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">RootWindowContainer窗口树根 · 持有所有 DisplayContentDisplayContent (×N)一块物理屏 / VirtualDisplayTaskDisplayArea（默认 + 外接副屏各自有）getDefaultTaskDisplayArea() · 容纳 Task 的"桌面"Task #4（leaf，在顶）recents 卡片 · mLastActiveTime 最新Task #2（singleInstance 独占）永远只有一个 ActivityRecordTask #1（Home，在最底）ACTIVITY_TYPE_HOMETask #4 内部（children 逆序渲染）ActivityRecord D（顶部·可见）TaskFragment（嵌入分裂）AR B1AR B2ActivityRecord A（根·返回键最后一站）↑ 返回顺序：D</div>
<div class="dg-down">↓</div>
<div class="dg-node">(B2/B1)</div>
<div class="dg-down">↓</div>
<div class="dg-node">A</div>
<div class="dg-down">↓</div>
<div class="dg-node">退到 下一个 Task（按 mLastActiveTime）dumpsys 每行对应一个节点：* TaskFragment / * Task / * ActivityRecord</div>
</div>
</div>

图 2 · 容器树：RootWindowContainer → DisplayContent → TaskDisplayArea → Task → (TaskFragment) → ActivityRecord

## 06 回退栈与 Recents

### 6.1 回退栈语义

- **Task 内回退**：返回键触发 `ActivityRecord.finishIfPossible`，栈顶出栈，下面的 Activity 走 onRestart/onStart/onResume。
- **Task 间回退**：弹到 Task 根后，焦点切到 `mLastActiveTime` 仅次于当前的 Task；若没有别的 Task，回 Home。
- **排序**：TaskDisplayArea 内 Task 按 `mLastActiveTime` 从旧到新排列（children 末尾即顶部）——这就是"焦点 Task"的物理含义，对应 `getFocusedRootTask()`。

### 6.2 Recents 概览

recents 的数据源在 `ActivityTaskSupervisor.mRecentTasks`（`RecentTasks.java`）。要点：

- 每张概览卡片对应一个 **leaf Task**；Task 内 ActivityRecord 快照列表由 `TaskThumbnailCache/TaskSnapshotCache` 提供。
- 容量与可见性由 `ActivityManagerService` 的 `maxRecents`（默认每用户 250）与 `FLAG_ACTIVITY_EXCLUDE_FROM_RECENTS` 控制；`singleInstance`/document 模式下同一 Task 可能展示多张卡片（`NUM_*` 分组）。
- 概览页滑掉卡片 = `Task.removeImmediately` / `performRemoveTask`，把 Task 从 TaskDisplayArea 摘除并 finish 所有 ActivityRecord。
- Laucher 查询走 `ActivityTaskManager.getTasks()` / `getRecentTasks()`（现由 `RootWindowContainer.getTasks()` 遍历各 TaskDisplayArea 汇总，可见 Task 在前）。

老版本对照 老教材里的 `getRunningTasks(1)` 拿"栈顶"——现在等价于 `RootWindowContainer.getFocusedActivity` / `topRunningActivity`；`ActivityStack.getTasks()` 这样的 API 已整体消失，全文检索 `stack` 只会命中变量名或注释。

### 6.3 与 Activity 生命周期的联动（回退时的回调序列）

- **新页面压顶**：旧顶部 Activity 走 `onPause →（完全被遮挡）onStop`；system_server 侧对应 ActivityRecord 状态从 RESUMED 迁移到 PAUSED/STOPPED，并记录进 `mStoppingActivities` 批处理。
- **返回出栈**：顶部 ActivityRecord `finishIfPossible` 后，下面一个先 `onRestart → onStart → onResume`（若之前只到 onStop）；整个回退动作在 wm 侧是"状态机迁移 + ClientTransaction 下发"两步。
- **Task 切换**：上一个 Task 的顶部 Activity 走 `onStop`（若被完全遮挡），新 Task 顶部 resume；Task 顺序按 `mLastActiveTime` 重排——这就是"回退栈"在容器树上的物理表现。
- **进程被杀后回退**：ActivityRecord 与 Task 仍在 system_server，返回到它时走完整重建（onCreate + savedInstanceState），用户无感正是 Task 与进程解耦的价值。

## 07 亲和性 affinity、allowTaskReparenting、documentLaunchMode

### 7.1 taskAffinity：Task 的"户口本"

- 默认值是包名；`singleTask` 模式找"可复用 Task"时，第一优先匹配的就是 **affinity 相同且根组件一致** 的 Task（`RootWindowContainer.findTask → getOrCreateTask → TaskDisplayArea` 一路按 affinity 比对）。
- 只有配合 `FLAG_ACTIVITY_NEW_TASK`（或 singleTask/singleInstance 隐含的 NEW_TASK）时 affinity 才生效——standard 模式下 affinity 形同虚设。
- `taskAffinity=""`（显式置空）是"拒绝进入任何已有 Task"的常用技巧。

### 7.2 allowTaskReparenting：运行时"改户口"

清单里 `android:allowTaskReparenting="true"` 的 Activity，当所属 Task 转入后台后，若又出现一个 affinity 匹配的 Task 转到前台，这个 Activity 会被**整体搬移**过去。源码落点是 `ActivityStarter.findTask → sendNewTaskResultRequestIfNeeded / reparent` 相关链路，以及 `ActivityRecord.reparent`。典型场景：浏览器内核 Activity 被多个应用复用。

### 7.3 documentLaunchMode：多文档多窗口

API 21 引入，取值 `intoNew / always / never`。在 `setInitialState` 里能看到它对 flag 的改写：

services/core/java/com/android/server/wm/ActivityStarter.java — setInitialState()（节选）

```java
mLaunchFlags = adjustLaunchFlagsToDocumentMode(r,
        LAUNCH_SINGLE_INSTANCE == mLaunchMode,
        LAUNCH_SINGLE_TASK == mLaunchMode,
        mIntent.getFlags());

if ((mLaunchFlags & FLAG_ACTIVITY_NEW_DOCUMENT) != 0 && r.resultTo == null) {
    mLaunchFlags |= FLAG_ACTIVITY_NEW_TASK;       // document 启动必然新 Task
}
if ((mLaunchFlags & FLAG_ACTIVITY_NEW_TASK) != 0) {
    if (mLaunchTaskBehind

            || r.info.documentLaunchMode == DOCUMENT_LAUNCH_ALWAYS) {

        mLaunchFlags |= FLAG_ACTIVITY_MULTIPLE_TASK; // always：同一文档也可多 Task
    }
}
```

`FLAG_ACTIVITY_NEW_DOCUMENT`（或 `documentLaunchMode`）让"同一个 Activity 的多个文档实例"各占一个 Task、各一张 recents 卡片，配合 `android:autoRemoveFromRecents` 在文档关闭时自动清卡。

## 08 面试问答（高频）

Q1 · onNewIntent 什么时候触发？和 onStart 的顺序？

**触发条件只有一类：system_server 决定复用一个已存在的 ActivityRecord 实例**。两条路径都会走到 `ActivityStarter.deliverNewIntent`：① singleTop（或 flag）且目标已是顶部，返回 `START_DELIVERED_TO_TOP`；② singleTask/singleInstance/CLEAR_TOP+SINGLE_TOP 命中历史实例。若实例正处在前台（resumed），只回调 `onNewIntent`；若在后台被拉回，则 `onNewIntent → onRestart → onStart → onResume`（也有可能直接走 onStop 之后的路径）。Activity 侧拿 Intent 的老坑：`onNewIntent` 默认**不会**更新 `getIntent()`，API 31 起系统会 setIntent，但建议自己 `setIntent(intent)` 兜底。

Q2 · singleTask 和 FLAG_ACTIVITY_CLEAR_TOP 有什么区别？

**作用域不同**。singleTask 是**归属决策**：决定这个 Activity 永远住在哪个 Task（affinity 匹配的 Task，无则新建当根），并且全系统单实例；CLEAR_TOP 是**栈内清理动作**：对"当前要进的这个 Task"从顶往下清到目标实例，对 Task 的选择毫无影响。两者可独立使用：`standard + CLEAR_TOP` 会清栈但重建实例（`clearTopActivities` 里 `launchMode==LAUNCH_MULTIPLE && 无 SINGLE_TOP` 分支会把自己也 finish）；`singleTask` 不加 CLEAR_TOP 也会清掉上面的 Activity（复用逻辑内建），但**不会**把其他 Task 里的相关页面清掉。生产口诀：想"回到某页并刷新"用 `CLEAR_TOP+SINGLE_TOP`，想"App 唯一入口"用 singleTask。

Q3 · Activity 栈管理运行在哪个线程？

全部在 **system_server 的主线程**（AMS/ATMS 生命周期驱动的 "android.fg" 之外的 binder 调用最终都 post 回 system_server 主线程的 Handler）。启动链路 `startActivityAsUser → executeRequest → ...` 是应用进程的 Binder 线程进入 `ActivityTaskManagerService` 后，经 `mHandler` 序列化执行的关键决策段；Activity 真正的生命周期回调则由 system_server 通过 `ClientTransaction`（binder）发到**应用进程主线程**的 `ActivityThread` 执行。一句话：**决策在 system_server，回调在 App 进程**，两边都不是"binder 线程里跑生命周期"。

Q4 · 为什么在 Service/Application 里 startActivity 必须加 FLAG_ACTIVITY_NEW_TASK？

因为 `ActivityStarter.computeLaunchingTaskFlags` 写死了：`mSourceRecord == null`（没有 Activity 源，即不知道该"进谁的 Task"）时，若没带 NEW_TASK 会打 log 并**强制加上**（旧版本直接抛异常）。没有源 Activity 就没有"当前 Task"这个锚点，只能按 affinity 另起（或复用）Task——这正是 NEW_TASK 的语义。同理，别忘了非 Activity 上下文还需要 `FLAG_ACTIVITY_NEW_TASK` 之外的 BAL（后台启动）豁免，否则 Android 10+ 直接静默拦截。

Q5 · singleInstance 和 singleTask 到底差在哪？

**对"整个 Task"的排他性**。singleTask 只保证"自己是单实例、住自己的（或 affinity 匹配的）Task 且在其根部"，但**别的 Activity 可以压进同一个 Task**（比如它再开详情页）。singleInstance 则保证它独占的 Task **永远只有它一个 ActivityRecord**——它启动的任何 Activity 都被 `computeLaunchingTaskFlags` 强制加 NEW_TASK 落到别的 Task；别的应用再想启动它也只会拿到那唯一实例（错位的旧实例会被 `destroyIfPossible("Removes redundant singleInstance")` 清理）。可观察验证：`dumpsys activity activities` 里 singleInstance 的 Task 永远只嵌一个 ActivityRecord。

Q6 · 按 Home 回到桌面再点图标，为什么回到的是原页面而不是重建？

点 Launcher 图标触发的是"把**以该应用为主干**的现有 Task 前移"：Launcher 通过 `startActivity` 携带应用的入口 Intent + `NEW_TASK`，system_server 在 `resolveReusableTask/computeTargetTask` 阶段发现已有 affinity 匹配且非 finishing 的 Task，走 `recycleTask → movedToFront`，顶部 Activity 走 `onRestart → onStart → onResume`，**不触发 onNewIntent（Intent 未变、非 SINGLE_TOP 命中）也不重建**。而如果用户从概览页把该 Task 划掉再点图标，Task 已被 remove，才会真正冷启动。

Q7 · FLAG_ACTIVITY_MULTIPLE_TASK 什么时候有用？

它是 NEW_TASK 的"反悔开关"：`resolveReusableTask` 里 `putIntoExistingTask` 的第一判据就是 `(NEW_TASK 且 !MULTIPLE_TASK)`，一旦带上 MULTIPLE_TASK，复用分支被整体短路，**必定新建 Task 新实例**（对 standard 无意义，因为它本来就不复用；价值在于强制 singleTask 式组件或 document 任务多开，如"再开一个浏览器窗口"）。`setInitialState` 里 `DOCUMENT_LAUNCH_ALWAYS` 和 `setLaunchTaskBehind` 也会自动补上这个 flag。

## 09 调试索引

### 9.1 dumpsys

adb shell（需要 root/debuggable，user 版可用 bugreport 间接获取）

```bash

# 核心：全量容器树 + Task/ActivityRecord 状态（替代老版 dumpsys activity stack）

adb shell dumpsys activity activities

# recents 快照列表（对应 RecentTasks）

adb shell dumpsys activity recents

# 只看 Task 列表与焦点

adb shell dumpsys activity activities | grep -E "Task|topResumedActivity"

# 单个 Task 明细（id 来自上面输出）

adb shell dumpsys activity activities 42
```

读输出时对号入座：`#0 TaskDispArea` 下按 `mLastActiveTime` 排 Task；每个 `*Task*` 条目里 `effectiveUid / baseIntent / affinity / launchedFromPackage` 一目了然；`*ActivityRecord*` 条目里的 `State=RESUMED/PAUSED/DESTROYED` 就是生命周期镜像。

### 9.2 am start 实验场

```bash

# 复现 NEW_TASK（默认就是从 shell 的非 Activity 上下文启动，必带 NEW_TASK）

adb shell am start -n com.example/.DetailActivity

# 显式组合 flag 实验：多次执行对比 onNewIntent 日志

adb shell am start --activity-clear-top --activity-single-top -n com.example/.DetailActivity
adb shell am start --activity-new-task   --activity-multiple-task -n com.example/.DocActivity

# 清掉全部 Task 回到冷启动状态（慎用，等于回到 Launcher）

adb shell input keyevent KEYCODE_HOME
```

### 9.3 日志钩子

- `executeRequest` 开头的 `logMessage`（`START u0 {...} with LAUNCH_SINGLE_TASK from uid 10xxx`）会随 `ActivityTaskManager` 的 log tag 输出，是**线上复现启动行为的第一现场**。
- 编 wm 包调试时可打开 `ActivityStarter` 内的 `DEBUG_RESULTS/DEBUG_TASKS` 局部开关，或用 `am start -W` 看端到端耗时与 `TaskRecord` 摘要。

Q8 · 如何验证某个 Activity 究竟跑在哪个 Task？

三步：**① `adb shell dumpsys activity activities`** ，在输出里搜目标包名，向上找最近的 `*Task*` 条目，记录它的 `Task id` 与 `affinity`；**② 看该 Task 的 `baseIntent` 与 `realActivity`** ——如果 `realActivity` 不是目标组件，说明它只是被"寄宿"在别人的 Task（standard 跟源走）；**③ 对照预期**：singleTask 应该看到 `affinity` 等于包名（或自定义值）且自己是根，singleInstance 应该看到 Task 下只有一个 ActivityRecord，singleInstancePerTask 应该看到根 Activity 即自己。运行期也可在 Activity 里打 `getTaskId()` 与 `isTaskRoot()` 快速核对。

## 10 一页速查

| 知识点                 | 一句话结论                                                                                           | 源码锚点                                          |
|---------------------|-------------------------------------------------------------------------------------------------|-----------------------------------------------|
| 容器树                 | RootWindowContainer → DisplayContent → TaskDisplayArea → Task → (TaskFragment) → ActivityRecord | `TaskFragment.java` / `Task.java:216`         |
| 继承关系                | `class Task extends TaskFragment`；TaskFragment 管生命周期与可见性，Task 叠加回退栈/recents                     | `TaskFragment.java:127`                       |
| launchMode 常量       | MULTIPLE=0 / SINGLE_TOP=1 / SINGLE_TASK=2 / SINGLE_INSTANCE=3 / SINGLE_INSTANCE_PER_TASK=4      | `ActivityInfo.java:79-99`                     |
| singleTop           | 仅"顶部且同组件同 userId 且存活"才复用 → onNewIntent，返回 START_DELIVERED_TO_TOP                                | `ActivityStarter.deliverToCurrentTopIfNeeded` |
| singleTask/Instance | 强制 putIntoExistingTask；Instance 走 findActivity 全局单例，Task 走 findTask 按 affinity                  | `ActivityStarter.resolveReusableTask`         |
| clear-top           | CLEAR_TOP 清目标之上；目标为 standard 且无 SINGLE_TOP 则自己也 finish（重建）                                      | `Task.clearTopActivities`                     |
| 强制 NEW_TASK 三方      | 非 Activity 源 / 源是 singleInstance / 目标是 singleTask·Instance                                      | `computeLaunchingTaskFlags`                   |
| 启动三返回值              | START_SUCCESS / START_DELIVERED_TO_TOP / START_TASK_TO_FRONT                                    | `startActivityInner` 尾部                       |
| Task 排序             | TaskDisplayArea 内按 `mLastActiveTime`，末位即焦点 Task                                                 | `TaskDisplayArea.getFocusedRootTask`          |
| 调试                  | `dumpsys activity activities`（树）、`dumpsys activity recents`（卡）、`am start --activity-*`（实验）      | —                                             |

延伸阅读建议 想继续深挖三条支线：① **ActivityEmbedding**：TaskFragmentOrganizer 与 `SplitController`，看 TaskFragment 如何被第三方"分裂"；② **Transitions**：`mTransitionController.collect(r)` 贯穿 startActivityInner，是 Android 12+ Shell 动画的入口；③ **BAL（Background Activity Launch）**：`BalVerdict` 与 `balDontBringExistingBackgroundTaskStackToFg`，是近几年启动管控的主战场。
{% endraw %}
