---
title: "进程优先级与 lmkd：oom adj 计算与低内存查杀"
date: 2026-12-23 08:10:00 +0800
layout: post
toc: true
description: "OomAdjuster.updateOomAdjLSP → ProcessList.setOomAdj → lmkd PSI 监听 → SIGKILL · 基于 AOSP main…"
categories: [Framework]
tags: [Knowledge, Android, Framework]
permalink: /kb/framework/09-process-priority-lmkd-study-notes/
---
{% raw %}

# 进程优先级与 lmkd：oom adj 计算与低内存查杀

OomAdjuster.updateOomAdjLSP() → ProcessList.setOomAdj() → lmkd PSI 监听 → SIGKILL　·　基于 AOSP `main` 分支（2026-11 快照），代码有删减、行号以实际源码为准

相对旧版本（Android 8~10 教材记忆）的主要变化（2026-11 main 分支） ① `lmkd` 已从 `system/core/lmkd` 迁到 **system/memory** 仓库（`lmkd/` 目录），老内核 lowmemorykiller 驱动路径（`use_inkernel_interface`）已基本退场。
② `OomAdjuster` 大方法拆分：入口 `updateOomAdjLSP()` 有**全量**与**单进程**两个变体，内部分为 `performUpdateOomAdjLSP` → `updateOomAdjInnerLSP` → `computeOomAdjLSP` → `applyOomAdjLSP`，并有 `mOomAdjUpdateOngoing` + pending 队列防止重入。
③ 旧教材里的 `setAttackedSchedGroup()` 已不存在，调度组落盘改为 `applyOomAdjLSP` 里 switch SchedGroup → `android.os.Process.setProcessGroup()`（写 cpuset/cgroup）。
④ AMS → lmkd 新增批量命令 `LMK_PROCS_PRIO`（`batchSetOomAdj`，一次 socket 往返最多 3 个进程）；连接建立时先 `LMK_PROCPURGE` 再重发 `LMK_TARGET` 并订阅 `LMK_ASYNC_EVENT_KILL/STAT`。
⑤ main 分支上 OomAdjuster **不再自动给 app 下发 onTrimMemory**：`scheduleTrimMemory()` 在 system 侧只剩 shell 调试入口 `AMS.setProcessMemoryTrimLevel()`（`am send-trim-memory`）。

## 00 全链路鸟瞰

一句话总览 **system_server 里的 OomAdjuster 负责“算”**（按进程状态给每个 app 进程算 oom_score_adj，前台 0、缓存 900~999），**lmkd 负责“写”与“杀”**（通过 socket 接收 AMS 下发的 adj 并写入 `/proc/<pid>/oom_score_adj`，同时监听内核 PSI 压力事件），**内核 OOM killer 只是最后兜底**——lmkd 按 adj 从高到低提前杀，尽量让内核 OOM 不发生。

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">system_serverOomAdjusterupdateOomAdjLSP 状态机ProcessListsetOomAdj / batchSetOomAdj / LRUActivityManagerServiceupdateLruProcessLockedKillHandler 线程持有 lmkd 连接lmkd（system/memory/lmkd）socket 命令处理cmd_procprio</div>
<div class="dg-down">↓</div>
<div class="dg-node">写 oom_score_adjpidhash + procadjslot_listpid</div>
<div class="dg-down">↓</div>
<div class="dg-node">proc；按 adj 挂桶PSI 监听 epoll/proc/pressure/memory 三档mp_event_common</div>
<div class="dg-down">↓</div>
<div class="dg-node">find_and_kill_processkernelPSI（pressure stall）some/full stall 统计cgroup v2 / cpusetschedgroup 落盘OOM killer（兜底）看 oom_score 兜底选牺牲者/proc/&lt;pid&gt;/oom_score_adjLMK_PROCPRIOwritePSI 事件LMK_PROCKILL 通知算（framework）</div>
<div class="dg-down">↓</div>
<div class="dg-node">写（lmkd 代持）</div>
<div class="dg-down">↓</div>
<div class="dg-node">等（PSI）</div>
<div class="dg-down">↓</div>
<div class="dg-node">杀（lmkd SIGKILL）</div>
<div class="dg-down">↓</div>
<div class="dg-node">收尸（AMS + zygote/init）</div>
</div>
</div>

图 0 · 三方角色与数据流：adj 的“算-写-杀”分工

### 角色表

| 角色            | 源码位置                               | 职责                                                                       | 关键接口                                                              |
|---------------|------------------------------------|--------------------------------------------------------------------------|-------------------------------------------------------------------|
| OomAdjuster   | `services/.../am/OomAdjuster.java` | 全量/单进程重算 adj、procState、schedGroup、capability                             | `updateOomAdjLSP / computeOomAdjLSP / applyOomAdjLSP`             |
| ProcessList   | `services/.../am/ProcessList.java` | ADJ 常量表、LRU 维护、与 lmkd 的 socket 协议封装                                      | `setOomAdj / batchSetOomAdj / writeLmkd / updateLruProcessLocked` |
| lmkd          | `system/memory/lmkd/lmkd.cpp`      | 代持写 oom_score_adj；PSI 监听；按策略 SIGKILL                                     | `cmd_procprio / mp_event_common / find_and_kill_process`          |
| kernel        | PSI / OOM killer / cgroup          | 压力统计、CPU 归组、内存耗尽兜底                                                       | `/proc/pressure/memory`、`oom_score`、cpuset                        |
| zygote / init | 与《Zygote 启动链路》笔记呼应                 | app 进程死后：zygote Socket 读到 pid 关闭即回收；init 的 `Service::Reap` 收 native 子进程尸 | 进程组 `setpgid`，kill 进程组时整组回收                                       |

## 01 谁在算 adj：OomAdjuster 状态机

services/core/java/com/android/server/am/ProcessList.java（常量定义）

```java
// 缓存进程区间：lmkd 的首选牺牲品
public static final int CACHED_APP_MAX_ADJ = 999;
public static final int CACHED_APP_MIN_ADJ = 900;
public static final int CACHED_APP_LMK_FIRST_ADJ = 950;  // 最先被杀档
// 老旧服务列表（service B），优先杀
public static final int SERVICE_B_ADJ = 800;
// 上一个 app：用户很可能切回去，尽量别杀

public static final int PREVIOUS_APP_ADJ = 700;
public static final int HOME_APP_ADJ = 600;      // 桌面
public static final int SERVICE_ADJ = 500;       // 后台 service
public static final int HEAVY_WEIGHT_APP_ADJ = 400;
public static final int BACKUP_APP_ADJ = 300;
public static final int PERCEPTIBLE_LOW_APP_ADJ = 250;
public static final int PERCEPTIBLE_MEDIUM_APP_ADJ = 225;
// 用户可感知（如后台放音乐），不想杀
public static final int PERCEPTIBLE_APP_ADJ = 200;
// 可见但非前台（被透明/对话框遮住的 activity）
public static final int VISIBLE_APP_ADJ = 100;
static final int VISIBLE_APP_LAYER_MAX = PERCEPTIBLE_APP_ADJ - VISIBLE_APP_ADJ - 1;
public static final int PERCEPTIBLE_RECENT_FOREGROUND_APP_ADJ = 50; // TOP→FGS 宽限期
public static final int FOREGROUND_APP_ADJ = 0;   // 前台 app
public static final int PERSISTENT_SERVICE_ADJ = -700;
public static final int PERSISTENT_PROC_ADJ = -800;
public static final int SYSTEM_ADJ = -900;       // system_server 自己
public static final int NATIVE_ADJ = -1000;      // native 进程

```

adj 值域记忆法 数轴从右到左越来越重要：非负区间 `0~999` 是 app 的世界（**0 前台 / 100 可见 / 200 可感知 / 500 服务 / 900~999 缓存**）；负数区间是系统自己的（-700 persistent service、-800 persistent、-900 system_server、-1000 native）。`-10000` 是 INVALID，`1001` 是 UNKNOWN（尚未算出）。内核接受的 oom_score_adj 范围是 `-1000~1000`。

### 1.1 PROCESS_STATE：驱动 adj 的上游状态

adj 不是凭空拍的，它由 **PROCESS_STATE（进程状态，定义在 `android.app.ActivityManager`，main 分支取值来自 ProcessStateEnum）**与组件计数（activity/service/broadcast/provider）共同推导。procState 是更细粒度的“进程正在干什么”，adj 是给内核/lmkd 看的“粗化优先级”：

| procState（main 分支）                                       | 含义                 | 对应 adj 大致档位     |
|----------------------------------------------------------|--------------------|-----------------|
| `PROCESS_STATE_PERSISTENT(0)`                            | persistent 进程      | -800            |
| `PROCESS_STATE_TOP(2)`                                   | 当前前台交互 app         | 0               |
| `PROCESS_STATE_FOREGROUND_SERVICE(4)`                    | 前台服务               | 200（fg-service） |
| `PROCESS_STATE_IMPORTANT_FOREGROUND(6)`                  | 重要（被前台绑等）          | ~300 及以下        |
| `PROCESS_STATE_SERVICE(9)`                               | 后台 service         | 500             |
| `PROCESS_STATE_RECEIVER(11)`                             | 正在处理广播             | 0（执行期临时抬升）      |
| `PROCESS_STATE_LAST_ACTIVITY(11+)`                       | 上上个后台 app          | ~700            |
| `PROCESS_STATE_CACHED_ACTIVITY(14)` / `CACHED_EMPTY(16)` | 缓存（含 activity / 空） | 900~999         |

### 1.2 updateOomAdjLSP：入口与拆分

services/core/java/com/android/server/am/OomAdjuster.java

```java
/** Update OomAdj for all processes in LRU list */
void updateOomAdjLocked(@OomAdjReason int oomAdjReason) {
    synchronized (mProcLock) {
        updateOomAdjLSP(oomAdjReason);
    }
}

@GuardedBy({"mService", "mProcLock"})
private void updateOomAdjLSP(@OomAdjReason int oomAdjReason) {
    if (checkAndEnqueueOomAdjTargetLocked(null)) {
        // Simply return as there is an oomAdjUpdate ongoing（防重入）
        return;
    }
    try {
        mOomAdjUpdateOngoing = true;
        performUpdateOomAdjLSP(oomAdjReason);
    } finally {
        // Kick off the handling of any pending targets enqueued during the above update
        mOomAdjUpdateOngoing = false;
        updateOomAdjPendingTargetsLocked(oomAdjReason);
    }
}

@GuardedBy({"mService", "mProcLock"})
private boolean updateOomAdjLSP(ProcessRecord app, @OomAdjReason int oomAdjReason) {
    // 单进程变体：OOMADJ_UPDATE_QUICK 开启时只算 app 及其“可达进程”
    if (app == null || !mConstants.OOMADJ_UPDATE_QUICK) {
        updateOomAdjLSP(oomAdjReason);   // 退化为全量
        return true;
    }
    if (checkAndEnqueueOomAdjTargetLocked(app)) return true;
    try {
        mOomAdjUpdateOngoing = true;
        return performUpdateOomAdjLSP(app, oomAdjReason);
    } finally {
        mOomAdjUpdateOngoing = false;
        updateOomAdjPendingTargetsLocked(oomAdjReason);
    }
}
```

读法 单进程变体先 `collectReachableProcessesLocked()` 沿 **service 绑定 / provider / activity 依赖**收集所有可达进程再一起算——因为把 A 抬到前台，绑着 A 的 B 也得跟着抬。全量变体则遍历 LRU 列表，从最不重要的缓存进程算起，最后算 top。

### 1.3 computeOomAdjLSP：优先级判定的 if-else 阶梯

```java
protected boolean computeOomAdjLSP(ProcessRecord app, int cachedAdj, ...) {
    int adj; int schedGroup; int procState;
    boolean hasVisibleActivities = false;
    if (app == topApp && PROCESS_STATE_CUR_TOP == PROCESS_STATE_TOP) {

        // The last app on the list is the foreground app.
        adj = FOREGROUND_APP_ADJ;                       // → 0
        if (mService.mAtmInternal.useTopSchedGroupForTopProcess()) {
            schedGroup = SCHED_GROUP_TOP_APP;           // 前台 CPU 组
            state.setAdjType("top-activity");
        } else {
            schedGroup = SCHED_GROUP_DEFAULT;           // 有动画竞争时降级
            state.setAdjType("intermediate-top-activity");
        }
        hasVisibleActivities = true;
        procState = PROCE
SS_STATE_TOP;
    } else if (state.isRunningRemoteAnimation()) {
        adj = VISIBLE_APP_ADJ;  schedGroup = SCHED_GROUP_TOP_APP;
        state.setAdjType("running-remote-anim");
        procState = PROCESS_STATE_CUR_TOP;
    } else if (app.getActiveInstrumentation() != null) {
        adj = FOREGROUND_APP_ADJ;                       // instrumentation 别杀
        schedGroup = SCHED_GROUP_DEFAULT;
        state.setAdjType("instrumentation");
        procState = PROCESS_STATE_FOREGROUND_SERVICE;
    } else if (state.
getCachedIsReceivingBroadcast(mTmpSchedGroup)) {
        adj = FOREGROUND_APP_ADJ;                       // 处理广播 ≈ 前台
        schedGroup = mTmpSchedGroup[0];
        state.setAdjType("broadcast");
        procState = ActivityManager.PROCESS_STATE_RECEIVER;
    } else if (psr.numberOfExecutingServices() > 0) {
        adj = FOREGROUND_APP_ADJ;                       // 正在执行 service 回调
        schedGroup = psr.shouldExecServicesFg() ? SCHED_GROUP_DEFAULT : SCHED_GROUP_BACKGROUND;
        state.setAdjType("exec-service");
        procState = PROCESS_STATE_SERVICE;
    } else {
        // As far as we know the process is empty. 先当缓存进程，后面再抬升
        schedGroup = SCHED_GROUP_BACKGROUND;
        adj = cachedAdj;                                // 900~999
        procState = PROCESS_STATE_CACHED_EMPTY;
        state.setAdjType("cch-empty");
    }
    // ……后面再按 activity 可见性、FGS、provider、绑定 client 等逐级“抬升” adj ……
}

```

核心思想：先降到最低，再逐条件抬升 `computeOomAdjLSP` 先假设进程是"cch-empty"（最低），然后按 **可见 activity → FGS → 前台 service 连接 → provider client → recent task** 的顺序，只要命中一个“重要理由”就把 adj 拉到对应档位。所以 `dumpsys activity oom` 里每个进程的 `adjType` 字段就是最后命中（或保持）的那条理由，是分析 adj 异常的第一入口。

### 1.4 LRU 与缓存槽位：updateLruProcessLocked

adj 只决定“档位”，同档位内谁先死还要看 **LRU（最近最少使用）**。
`mLruProcesses` 把活动进程与普通进程分段维护，activity 相关的永远排在普通进程前面：

services/core/java/com/android/server/am/ProcessList.java

```java
void updateLruProcessLocked(ProcessRecord app, boolean activityChange,
        ProcessRecord client) {
    final ProcessServiceRecord psr = app.mServices;
    final boolean hasActivity = app.hasActivitiesOrRecentTasks() || psr.hasClientActivities()

            || psr.isTreatedLikeActivity();

    if (!activityChange && hasActivity) {
        // 有 activity 的进程只允许因 activity 事件移动，
        // 防止 service 绑定之类的操作把“带界面的缓存”挤乱序。
        return;
    }
    if (app.getPid() == 0 && !app.isPendingStart()) {
        // 已被杀且清理完成的进程不再参与 LRU 更新
        return;
    }
    synchronized (mProcLock) {
        updateLruProcessLSP(app, client, hasActivity, hasService);
    }
}
```

入口在 `ActivityManagerService.updateLruProcessLocked`（`attachApplicationLocked`、activity 生命周期事件等都会调）。与上一份笔记呼应：**LRU 决定“谁在缓存区间的队尾”**，而 lmkd 的 `proc_adj_tail()` 正是从“同 adj 桶的尾部”选牺牲者，两者口径一致。

## 02 怎么写进内核：oom_score_adj 与 cgroup

### 2.1 applyOomAdjLSP：算完之后的一次性落盘

services/core/java/com/android/server/am/OomAdjuster.java

```java
protected boolean applyOomAdjLSP(ProcessRecord app, boolean doingAll, long now,
        long nowElapsed, @OomAdjReason int oomAdjReson, boolean isBatchingOomAdj) {
    final ProcessStateRecord state = app.mState;
    final int oldOomAdj = state.getSetAdj();
    if (state.getCurAdj() != state.getSetAdj()) {
        if (isBatchingOomAdj && mConstants.ENABLE_BATCHING_OOM_ADJ) {
            mProcsToOomAdj.add(app);            // 攒批，稍后 LMK_PROCS_PRIO 一次发
        } else {
            mInjector.setOomAdj(app.getPid(), app.uid, state.getCurAdj());
        }
        state.setSetAdj(state.getCurAdj());
    }

    // …… schedGroup 变化 → switch 到 THREAD_GROUP_* ……
    final int curSchedGroup = state.getCurrentSchedulingGroup();
    else if (state.getSetSchedGroup() != curSchedGroup) {
        int processGroup;
        switch (curSchedGroup) {
            case SCHED_GROUP_BACKGROUND:  processGroup = THREAD_GROUP_BACKGROUND; break;
            case SCHED_GROUP_TOP_APP:
            case SCHED_GROUP_TOP_APP_BOUND:
                                          processGroup = THREAD_GROUP_TOP_APP; break;
            case SCHED_GROUP_RESTRICTED:  processGroup = THREAD_GROUP_RESTRICTED; break;
            case SCHED_GROUP_FOREGROUND_WINDOW:
                                          processGroup = THREAD_GROUP_FOREGROUND_WINDOW; break;
            default:                      processGroup = THREAD_GROUP_DEFAULT; break;
        }

        setAppAndChildProcessGroup(app, processGroup);  // 子进程跟着走
        try {
            final int renderThreadTid = app.getRenderThreadTid();
            if (curSchedGroup == SCHED_GROUP_TOP_APP && oldSchedGroup != SCHED_GROUP_TOP_APP) {
                // top app 的 RenderThread 进一步提到 RT 优先级（略）
            }
        }
    }
}

```

旧教材对不上号？ 老版本 OomAdjuster 里有个 `setAttackedSchedGroup()`（“被攻击时临时抬调度组”），main 分支已删除。现在的落盘路径就是上面这段：SchedGroup 变化 → `android.os.Process.setProcessGroup(pid, group)` → libprocessgroup 写 `/dev/cpuset` / `/dev/cpuctl`（cgroup v2 统一层级）。注意 system_server 自己被跳过（`setProcessGroup` 开头特判 `MY_PID`）。

### 2.2 setOomAdj：AMS 侧的 socket 协议封装

关键认知：**AMS 自己不写 `/proc/<pid>/oom_score_adj`** ，它把 adj 通过 `/dev/socket/lmkd` 发给 lmkd，由 lmkd（持有 `CAP_SYS_RESOURCE`）代写。协议是定长小端 int 流：

services/core/java/com/android/server/am/ProcessList.java

```java
// LMK_TARGET <minfree> <minkillprio> ... (up to 6 pairs)
// LMK_PROCPRIO <pid> <uid> <prio>
// LMK_PROCREMOVE <pid> / LMK_PROCPURGE / LMK_GETKILLCNT / LMK_SUBSCRIBE
// LMK_PROCKILL(单向通知) / LMK_UPDATE_PROPS / LMK_KILL_OCCURRED
// LMK_START_MONITORING / LMK_BOOT_COMPLETED / LMK_PROCS_PRIO(批量)
static final byte LMK_TARGET = 0;
static final byte LMK_PROCPRIO = 1;
static final byte LMK_PROCREMOVE = 2;
static final byte LMK_PROCS_PRIO = 11;  // Batch option for LMK_PROCPRIO

public static void setOomAdj(int pid, int uid, int amt) {
    if (pid <= 0) return;
    if (amt == UNKNOWN_ADJ) return;
    long start = SystemClock.elapsedRealtime();
    ByteBuffer buf = ByteBuffer.allocate(4 * 4);
    buf.putInt(LMK_PROCPRIO);
    buf.putInt(pid);
    buf.putInt(uid);
    buf.putInt(amt);
    writeLmkd(buf, null);
    long now = SystemClock.elapsedRealtime();
    if ((now - start) > 250) {
        Slog.w("ActivityManager", "SLOW OOM ADJ: " + (now - start) + "ms for pid " + pid);
    }
}

public static void batchSetOomAdj(ArrayList<ProcessRecord> apps) {
    // LMK_PROCS_PRIO：一个包最多 3 个 (pid, uid, amt, procType)，减少 socket 往返
    buf.putInt(LMK_PROCS_PRIO);
    for (...) { buf.putInt(pid); buf.putInt(uid); buf.putInt(amt); buf.putInt(0); }
    writeLmkd(buf, null);
}

```

开机时 AMS 还要把“6 档 minfree 水位 + 对应 adj”下发给 lmkd（`LMK_TARGET`），这就是 lmkd `use_minfree_levels` 模式的数据来源：

```java
// These are the various interesting memory levels that we will give to
// the OOM killer. Note that the OOM killer only supports 6 slots.
private final int[] mOomAdj = new int[] {
        FOREGROUND_APP_ADJ, VISIBLE_APP_ADJ, PERCEPTIBLE_APP_ADJ,
        PERCEPTIBLE_LOW_APP_ADJ, CACHED_APP_MIN_ADJ, CACHED_APP_LMK_FIRST_ADJ
};   // 0, 100, 200, 250, 900, 950

if (write) {
    ByteBuffer buf = ByteBuffer.allocate(4 * (2 * mOomAdj.length + 1));
    buf.putInt(LMK_TARGET);
    for (int i = 0; i < mOomAdj.length; i++) {
        buf.putInt((mOomMinFree[i] * 1024) / PAGE_SIZE);   // minfree 页数
        buf.putInt(mOomAdj[i]);                              // 触发的 adj 档
    }
    writeLmkd(buf, null);
    mOomLevelsSet = true;
}

```

### 2.3 lmkd 侧：cmd_procprio 真正写 /proc

system/memory/lmkd/lmkd.cpp

```c
if (!params.for_lmkd_only) {
    /* gid containing AID_READPROC required */
    /* CAP_SYS_RESOURCE required */
    snprintf(path, sizeof(path), "/proc/%d/oom_score_adj", params.pid);
    snprintf(val, sizeof(val), "%d", params.oomadj);
    if (!writefilestring(path, val, false)) {
        ALOGW("Failed to open %s; errno=%d: process %d might have been killed", path, errno,
            params.pid);
        /* If this file does not exist the process is dead. */
        return;
    }
    if (use_inkernel_interface) { /* 老内核 lowmemorykiller 路径，如今基本不用 */ }
}
register_oom_adj_proc(params, cred);   // 登记进 pidhash + adj 桶，供查杀时选人
```

`register_oom_adj_proc` 底层是两套数据结构（呼应 bird's-eye 图）：

system/memory/lmkd/lmkd.cpp（pidhash 与 adj 桶）

```cpp
#define PIDHASH_SZ 1024
static struct proc *pidhash[PIDHASH_SZ];
#define pid_hashfn(x) ((((x) >> 8) ^ (x)) & (PIDHASH_SZ - 1))

#define ADJTOSLOT(adj) ((adj) + -OOM_SCORE_ADJ_MIN)
// procadjslot_list：以 adj 为下标的“桶链表”，头插尾取 → 天然 LRU
static struct adjslot_list procadjslot_list[ADJTOSLOT_COUNT];

static void proc_insert(struct proc *procp) {
    int hval = pid_hashfn(procp->pid);
    procp->pidhash_next = pidhash[hval];    // 链地址法挂进 pidhash
    pidhash[hval] = procp;
    proc_slot(procp);                        // 同时按 adj 挂进桶
}
```

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">时序① 用户切到后台 App B，A 的 oom_score_adj 如何生效用户 / WMSOomAdjusterProcessListlmkdB 进前台（activity 事件）updateOomAdjLSP(app)computeOomAdjLSP：A</div>
<div class="dg-down">↓</div>
<div class="dg-node">900+, B</div>
<div class="dg-down">↓</div>
<div class="dg-node">0applyOomAdjLSP</div>
<div class="dg-down">↓</div>
<div class="dg-node">setOomAdj组包 LMK_PROCPRIOwriteLmkd(/dev/socket/lmkd)pid, uid, adj=900cmd_procpriowritefilestring/proc/&lt;pidA&gt;/oom_score_adj+ register_oom_adj_proc 进桶同一轮里 schedGroup 也会经 setProcessGroup 写 cgroup；持久进程不参与此流程</div>
</div>
</div>

图 1 · adj 从计算到落盘的完整调用链（AMS → socket → lmkd → procfs）

## 03 谁来杀：kernel OOM killer vs lmkd

为什么要 lmkd，不直接靠内核 OOM killer？ ① **时机太晚**：内核 OOM killer 只在分配内存失败（区水位耗尽、直接回收也无济于事）时才触发，此时系统往往已经卡顿、掉帧甚至 watchdog 超时；lmkd 靠 PSI 在“开始有内存压力”时就提前动手。
② **选择标准不同**：OOM killer 按 `oom_score = oom_score_adj × oom_score_base / rss` 综合打分（会偏好杀大内存进程），不理解“上一个 app 用户马上要切回”这类 Android 语义；lmkd 直接按 AMS 算好的 adj 从高到低杀，语义与产品预期一致。
③ **历史兼容**：内核 4.12 起 Android 的 lowmemorykiller 驱动被移出主线，用户态 lmkd 成为唯一实现；老驱动路径 `use_inkernel_interface` 在新代码里已是死分支。

|        | kernel OOM killer       | lmkd                                               |
|--------|-------------------------|----------------------------------------------------|
| 触发时机   | 分配失败 / 水位崩了（最后兜底）       | PSI some/full stall 超阈值（压力刚起）                      |
| 选人依据   | `oom_score`（adj×内存占用综合） | adj 从高到低；同 adj 看 LRU 尾部或 rss 最大                    |
| 执行方式   | 内核直接 `SIGKILL`          | lmkd `kill(pid, SIGKILL)`（reaper 线程池）              |
| 分级策略   | 无，一次杀一个直到成功             | `use_minfree_levels` 6 档水位 / 新策略按 thrashing、swap 等 |
| 通知 AMS | 不通知，靠进程死亡事件             | 主动回发 `LMK_PROCKILL` / `LMK_KILL_OCCURRED`          |

两者写的**是同一份** `/proc/<pid>/oom_score_adj`：lmkd 平时按 AMS 意愿维护它，内核 OOM killer（万一真触发）也读它选人。所以“adj 谁算的”答案是 OomAdjuster，“adj 谁写的”答案是 lmkd。

## 04 lmkd 的 PSI 监听与查杀选择

### 4.1 PSI 是什么

PSI（Pressure Stall Information）是内核 4.20+ 提供的资源压力统计：因为**等待**某资源（内存/IO/CPU）而停摆的时间占比。内存 PSI 在 `/proc/pressure/memory`，分 `some`（部分任务停摆）与 `full`（所有非空闲任务都停摆）两行，各给 10s/60s/300s 窗口的 avg 与 total（µs）。lmkd 向内核注册“窗口 + 阈值”后，超阈值由内核 epoll 通知，**无需轮询**（lmkd 只在事件后开 10ms/100ms 短轮询补充采样）。

### 4.2 三档压力等级与阈值

system/memory/lmkd/lmkd.cpp

```cpp
static struct psi_threshold psi_thresholds[VMPRESS_LEVEL_COUNT] = {
    { PSI_SOME, 20 },    /* 20ms out of 1sec for partial stall → VMPRESS_LEVEL_LOW  */
    { PSI_SOME, 30 },    /* 30ms out of 1sec for partial stall → VMPRESS_LEVEL_MEDIUM */
    { PSI_FULL, 20 },    /* 20ms out of 1sec for complete stall → VMPRESS_LEVEL_CRITICAL */
};

static bool init_psi_monitors() {
    // 新策略（默认：低内存设备或不用 minfree 档位）下覆盖阈值：
    if (use_new_strategy) {
        /* Do not us
e low pressure level */
        psi_thresholds[VMPRESS_LEVEL_LOW].threshold_ms = 0;                 // 禁用
        psi_thresholds[VMPRESS_LEVEL_MEDIUM].threshold_ms = psi_partial_stall_ms;
        psi_thresholds[VMPRESS_LEVEL_CRITICAL].threshold_ms = psi_complete_stall_ms;
    }
    if (!init_mp_psi(VMPRESS_LEVEL_LOW, use_new_strategy)) return false;
    if (!init_mp_psi(VMPRESS_LEVEL_MEDIUM, use_new_strategy)) { ... }
    if (!init_mp_psi(VMPRESS_LEVEL_CRITICAL, use_new_strategy)) { ... }
    return true;
}

```

| 档位                       | 注册阈值（新策略默认）                                               | 含义         | 旧策略动作                                   |
|--------------------------|-----------------------------------------------------------|------------|-----------------------------------------|
| `VMPRESS_LEVEL_LOW`      | 禁用（threshold=0）                                           | 轻度压力，只记录水位 | 记录 low pressure 水位，几乎不杀                 |
| `VMPRESS_LEVEL_MEDIUM`   | PSI some ≥ 70ms/1s（`ro.lmk.psi_partial_stall_ms`，低端机 200） | 部分任务因内存停摆  | 杀 `ro.lmk.medium`(默认 800) 以上的进程         |
| `VMPRESS_LEVEL_CRITICAL` | PSI full ≥ 700ms/1s（`ro.lmk.psi_complete_stall_ms`）       | 整机几乎停摆     | 杀 `ro.lmk.critical`(默认 0) 以上，即所有进程都可能被杀 |

### 4.3 mp_event_common：一次压力事件的处理

system/memory/lmkd/lmkd.cpp

```cpp
static void mp_event_common(int data, uint32_t events, struct polling_params *poll_params) {
    enum vmpressure_level level = (enum vmpressure_level)data;
    /* Start polling after initial PSI event：事件后切 10ms 短轮询 */
    if (events) {
        if (!poll_params->poll_handler || data > poll_params->poll_handler->data) {
            poll_params->polling_interval_ms = PSI_POLL_PERIOD_SHORT_MS;  // 10ms
            poll_params->update = POLLING_START;
        }
    }
    // 上一次 kill 还在等待收尸 → 跳过本次事件（kill_timeout 内不连杀）
    if (is_kill_pending()) { kill_skip_count++; return; }

    if (meminfo_parse(&mi) < 0 || zoneinfo_parse(&zi) < 0) return;

    if (use_minfree_levels) {

        other_free = mi.field.nr_free_pages - zi.totalreserve_pages;
        other_file  = mi.field.nr_file_pages - mi.field.shmem
                    - mi.field.unevictable - mi.field.swap_cached;
        min_score_adj = OOM_SCORE_ADJ_MAX + 1;
        for (i = 0; i < lowmem_targets_size; i++) {   // 6 档，从小到大
            minfree = lowmem_minfree[i];
            if (other_free < minfree && other_file < minfree) {
                min_score_adj = lowmem_adj[i];        // 命中最先跌破的水位档
                break;
            }
        }
        if (min_score_adj == OOM_SCORE_ADJ_MAX + 1) return;  // 内存还够，不杀
        goto do_kill;
    }
    // 新策略：按 level_oomadj[level] 定 min_score_adj，辅以 swap/thrashing 判定（略）
}
```

minfree 分级查杀的本质 `LMK_TARGET` 下发的 6 组 `(minfree, adj)`：空闲内存（`other_free`）**与**文件缓存（`other_file`）同时跌破第 i 档水位，就允许杀 adj ≥ `lowmem_adj[i]` 的进程。水位越低，允许杀的 adj 越小（越重要）——这就是“分级提前杀”：在 `other_free < 12288KB(12MB)` 时就可以开始杀缓存进程，而不是等内存彻底耗尽。

### 4.4 选人：find_and_kill_process

system/memory/lmkd/lmkd.cpp

```cpp
/*
 * Find one process to kill at or above the given oom_score_adj level.
 */
static int find_and_kill_process(int min_score_adj, ...) {
    int killed_size = 0;
    bool choose_heaviest_task = kill_heaviest_task;

    for (i = OOM_SCORE_ADJ_MAX; i >= min_score_adj; i--) {  // 999 → min，从高到低
        if (!choose_heaviest_task && i <= PERCEPTIBLE_APP_ADJ) {
            /* 不得不杀可感知进程时，改杀最重的，尽量一击致命少杀几个 */
            choose_heaviest_task = true;
        }
        while (true) {
            procp = choose_heaviest_task ? proc_get_heaviest(i) : proc_adj_tail(i);
            if (!procp) break;
            killed_size = kill_one_process(procp, min_score_adj, ki, mi, wi, tm, pd);
            if (killed_size >= 0) return killed_size;
        }
    }
    return killed_size;
}

static struct proc *proc_adj_tail(int oomadj) {
    // 取 adj 桶链表尾部 = 该档位里最久没动的（LRU 最老）
    return (struct proc *)adjslot_tail(&procadjslot_list[ADJTOSLOT(oomadj)]);
}

```

两个查杀参数 `ro.lmk.kill_heaviest_task=true` 时永远选 `proc_get_heaviest`（读 `/proc/pid/statm` 取 rss 最大者，好决策但慢）；默认 `false` 选 `proc_adj_tail`（快决策）。另外杀之前 `kill_one_process` 会重读 `/proc/<pid>/status` 校验 **tgid 一致（防 pid 复用）**、跳过僵尸进程，杀完 `pid_remove()` 出桶并经 `ctrl_data_write_lmk_kill_occurred` 回发通知。

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">时序② 内存吃紧：PSI 事件</div>
<div class="dg-down">↓</div>
<div class="dg-node">lmkd 查杀</div>
<div class="dg-down">↓</div>
<div class="dg-node">AMS/zygote 收尸kernel PSIlmkd被杀缓存进程 Xsystem_server / zygoteepoll：PSI some 70ms/1s 超阈VMPRESS_LEVEL_MEDIUMmp_event_commonmeminfo/zoneinfo 解析minfree 档位</div>
<div class="dg-down">↓</div>
<div class="dg-node">min_score_adjfind_and_kill_processadj 从高到低扫桶proc_adj_tail 选中 X (adj 950)kill(pidX, SIGKILL)pidfd 死亡通知 / 收尸LMK_PROCKILL (pid, uid, adj)AMS 清 ProcessRecord；zygote 感知 fd 关闭；native 子进程由 init Service::Reap 收尸若内存仍不足</div>
<div class="dg-down">↓</div>
<div class="dg-node">继续事件循环杀下一个；极端情况才由内核 OOM killer 兜底</div>
</div>
</div>

图 2 · 一次 MEDIUM 级 PSI 事件的生命周期（查杀 + 双端收尸）

### 4.5 onTrimMemory 从哪触发（main 分支现状）

应用侧 `onTrimMemory(int level)` 的最终入口是 `ActivityThread.scheduleTrimMemory()`。但注意 main 分支的变化：

- 历史上 OomAdjuster 会在进程从 important 跌入 cached 时调 `app.thread.scheduleTrimMemory(TRIM_MEMORY_*)`；**main 分支已删**，grep 整个 `services/core/.../am/` 只剩一个调用点：

services/core/java/com/android/server/am/ActivityManagerService.java

```java
public boolean setProcessMemoryTrimLevel(String process, int userId, int level) {
    if (!isCallerShell()) throw new SecurityException("Only shell can call it");

    // ……校验进程存在、level 只能升不能降、前台进程不许收 background trim……
    thread.scheduleTrimMemory(level);
    synchronized (mProcLock) { app.mProfile.setTrimMemoryLevel(level); }
    return true;
}
```

- 即如今 system 侧只保留 `am send-trim-memory <pid> <level>` 的调试入口；app 内常规的 trim 回调主要剩组件生命周期内的 `TRIM_MEMORY_UI_HIDDEN`（activity 全部不可见时，由客户端 ActivityThread 逻辑触发）与 onLowMemory 等客户端路径。系统省内存的重心已转移到 **CachedAppOptimizer（cache 压缩 / freezer）+ lmkd 查杀**。
- 进程被杀后的清理与 `trimApplicationsLocked()`（退出 empty 进程 → 重跑全量 oomAdj）衔接，最终回到第 1 章的状态机。

## 05 关键问答（面试高频）

Q1：oom_score_adj 到底是谁算的、谁写的？

算：system_server 的 `OomAdjuster`（`computeOomAdjLSP` 按进程状态/组件算出 `curAdj`）。写：AMS 不直接碰 procfs，而是经 `ProcessList.setOomAdj/batchSetOomAdj` 走 `/dev/socket/lmkd` 发 `LMK_PROCPRIO`，由 lmkd 的 `cmd_procprio` 写 `/proc/<pid>/oom_score_adj`（权限隔离：app 无权改别人进程的 adj，system_server 也没有 CAP_SYS_RESOURCE，lmkd 有）。

Q2：adj、PROCESS_STATE、cgroup（schedGroup）三套体系什么关系？

**procState 是输入，adj 是输出之一，schedGroup 是另一路输出。**OomAdjuster 的 computeOomAdjLSP 同时产出 `(procState, adj, schedGroup, capability)` 四元组：procState 描述“进程在干嘛”给 framework 统计与策略用；adj 是给 lmkd/内核的“死得不冤”排序；schedGroup 决定 CPU cgroup（top-app/background/restricted 等），影响调度优先级但**不影响查杀**。三者都在 `applyOomAdjLSP` 里“有变化才落盘”。

Q3：为什么需要 lmkd？内核 OOM killer 不够吗？

三点：① 时机——OOM killer 在分配失败才触发，此时已卡顿；lmkd 用 PSI 在压力初起时动手。② 语义——OOM killer 的 oom_score 混合了内存大小，不懂 Android 的“上一个 app 要保留”语义；lmkd 按 AMS 给的 adj 排序，产品可控。③ 现实——Android lowmemorykiller 驱动自内核 4.12 出主线，用户态 lmkd（PSI 方案）是唯一路径。内核 OOM killer 只作最后兜底。

Q4：keepalive / persistent 进程和 cached 进程的差异？

persistent 进程（如电话、SystemUI）adj 为 -800，在 `computeOomAdjLSP` 之外直接定档，且 `updateLruProcessLocked` 里明确“persistent 进程不关心 LRU 位置”——lmkd 的 `find_and_kill_process` 只会扫 adj ≥ min_score_adj 的桶，负数 adj 永远不在候选集。cached 进程 adj 900~999，是最先被选中的牺牲品；kill_heaviest_task=false 时同档取 LRU 尾部。

Q5：lmkd 怎么决定杀谁？为什么“adj 相同看 rss”？

`find_and_kill_process` 从 adj=999 往 min_score_adj 逐档扫：默认 `proc_adj_tail`（同 adj 桶链表尾 = LRU 最老）；若 `kill_heaviest_task` 开启、或扫到 adj ≤ 200（可感知进程不得不杀）则自动切 `proc_get_heaviest`——杀 rss 最大的一个，避免对重要进程“杀一个不解决问题再连杀第二个”。

Q6：PSI 三档阈值是什么？和 minfree 档位什么关系？

PSI 是**触发器**（some 20/30ms、full 20ms/1s 窗口；新策略改为 medium=partial_stall(默认70ms)、critical=complete_stall(默认700ms)、low 禁用），minfree 档位是**决策器**：事件到来后读 meminfo/zoneinfo，看 `other_free/other_file` 跌破 6 档 `(minfree, adj)` 的哪一档，得出本轮 `min_score_adj`，再交给 find_and_kill_process。旧策略（`ro.lmk.use_minfree_levels=true`）只在低内存设备用，且要求 memcg v1。

Q7：app 进程被 lmkd 杀掉后，尸体谁收？

分两路：① framework 侧——lmkd 回发 `LMK_PROCKILL`，AMS 主动清理 ProcessRecord（否则也要等 binder 死亡通知兜底）；app 进程是 zygote fork 的，zygote 在监听 socket 上收到“子进程 fd 关闭”，配合 `waitpid` 收尸（见 Zygote 笔记的 usap/Socket 闭环）。② native 侧——由 init 的子进程，init 主循环 `Service::Reap` 用 `waitpid` 收尸并按 svc->Recover 重启标记了 `oneshot/offrestart` 之外需要重启的服务。

Q8：onTrimMemory 现在还会被系统自动触发吗？

main 分支上 OomAdjuster 已不再自动下发 trim（旧版在进程跌入 cached 时发 TRIM_MEMORY_*）。保留的 system 侧入口只有 `AMS.setProcessMemoryTrimLevel`（仅 shell 可调，对应 `am send-trim-memory`）。应用侧常见回调是全部 UI 不可见时的 `TRIM_MEMORY_UI_HIDDEN`（客户端触发）。现代省内存三板斧是：cache 进程压缩（CachedAppOptimizer compact）、freezer 冻结（adj ≥ 900 才有资格）、lmkd 查杀。

## 06 调试与源码索引

### 6.1 调试命令速查

| 目的         | 命令                                             | 看点                                                                             |
|------------|------------------------------------------------|--------------------------------------------------------------------------------|
| 全量 adj 快照  | `adb shell dumpsys activity oom`               | 每个进程的 adj/procState/**adjType**（第 1 章阶梯命中的理由）、LRU 顺序                           |
| 单进程当前 adj  | `adb shell cat /proc/<pid>/oom_score_adj`      | lmkd 实际写入内核的值；与 dumpsys 对不上 = lmkd 通道有问题                                       |
| 内存明细       | `adb shell dumpsys meminfo <pkg>`              | rss/pss/swapPss 分布，判断“谁该被杀”                                                    |
| 查杀日志       | `adb logcat -s lmkd`                           | `Kill 'xxx' (pid), uid, oom_score_adj ... to free ...` 及原因（pressure/thrashing） |
| PSI 现状     | `adb shell cat /proc/pressure/memory`          | some/full 的 avg10/avg60/avg300，对照 4.2 阈值表                                      |
| lmkd 配置生效值 | `adb shell getprop \| grep ro.lmk`              | use_minfree_levels / psi_*_stall_ms / kill_heaviest_task 等                     |
| 模拟 trim    | `adb shell am send-trim-memory <pid> COMPLETE` | 走 `setProcessMemoryTrimLevel`（仅 shell 权限）                                      |
| 查杀统计回读     | `LMK_GETKILLCNT`（dumpsys 内部）                   | AMS 周期性对账 lmkd 的 kill 计数                                                       |

### 6.2 源码索引

| 文件                                                                     | 关键符号                                                                                                                                                           | 本章小节                  |
|------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------|
| `services/core/java/com/android/server/am/ProcessList.java`            | `OOM_ADJ_* 常量`、`LMK_*` 协议、`setOomAdj/batchSetOomAdj/writeLmkd/onLmkdConnect`、`mOomAdj/mOomMinFree`、`updateLruProcessLocked`                                    | 1.4 / 2.2             |
| `services/core/java/com/android/server/am/OomAdjuster.java`            | `updateOomAdjLSP(两个变体)`、`performUpdateOomAdjLSP`、`computeOomAdjLSP`、`applyOomAdjLSP`、`setProcessGroup`                                                         | 1.2 / 1.3 / 2.1       |
| `services/core/java/com/android/server/am/ActivityManagerService.java` | `updateLruProcessLocked(入口转发)`、`setProcessMemoryTrimLevel`、`trimApplicationsLocked`                                                                            | 4.5                   |
| `core/java/android/app/ActivityManager.java`                           | `PROCESS_STATE_*`（取值源自 ProcessStateEnum）                                                                                                                       | 1.1                   |
| `system/memory/lmkd/lmkd.cpp`                                          | `main()`、`psi_thresholds/init_psi_monitors`、`pidhash/procadjslot_list`、`cmd_procprio`、`mp_event_common`、`find_and_kill_process/proc_adj_tail/kill_one_process` | 2.3 / 4.2 / 4.3 / 4.4 |
| 关联笔记                                                                   | 《Zygote 启动链路》：进程组 `setpgid`、usap 收尸；《init》：init 主循环 `Service::Reap`                                                                                            | Q7                    |

## 07 一页速查

| ADJ 档位（ProcessList.java）            | ADJ 档位（ProcessList.java）                                           |
|-------------------------------------|--------------------------------------------------------------------|
| `-1000 / -900 / -800 / -700`        | native / system_server / persistent / persistent-service（lmkd 不杀区） |
| `0`                                 | 前台（top-activity / broadcast / exec-service / instrumentation）      |
| `50 / 100`                          | TOP→FGS 宽限期 / 可见（VISIBLE_APP_ADJ，+0~99 层级偏移）                       |
| `200 / 225 / 250`                   | 可感知（fg-service）/ medium / low                                      |
| `300 / 400 / 500 / 600 / 700 / 800` | backup / heavy-weight / service / home / previous / service-b      |
| `900~999`                           | cached（950 档优先杀）；`1001`=UNKNOWN                                    |
| lmkd 关键事实 | lmkd 关键事实                                                                                                                             |
|-----------|---------------------------------------------------------------------------------------------------------------------------------------|
| 仓库        | `system/memory/lmkd/lmkd.cpp`（已迁出 system/core）                                                                                        |
| 触发        | PSI：`/proc/pressure/memory`，medium=some 70ms/1s、critical=full 700ms/1s（新策略默认）                                                         |
| 决策        | minfree 6 档 `(12288,18432,24576,36864,43008,49152)KB ↔ (0,100,200,250,900,950)`；`other_free<min && other_file<min` 命中即定 min_score_adj |
| 选人        | adj 从 999 降到 min_score_adj；同档默认 LRU 尾（`proc_adj_tail`），重要档/配置开关切 rss 最大（`proc_get_heaviest`）                                          |
| 执行        | `kill(pid, SIGKILL)` → `pid_remove` 出桶 → `LMK_PROCKILL` 通知 AMS                                                                        |
| socket 协议 | `LMK_TARGET / PROCPRIO / PROCREMOVE / PROCPURGE / GETKILLCNT / SUBSCRIBE / PROCKILL / PROCS_PRIO(批量≤3)`                               |

走读结论 ① Android 的进程优先级本质是 **OomAdjuster 在 AMS 里算出的 oom_score_adj**，它是 procState 的粗化投影；② 这份 adj **不由 AMS 直接落盘**，而是经 socket 交给 lmkd 代写 procfs 并登记进 adj 桶；③ **lmkd 是主力查杀者**（PSI 触发 + minfree/thrashing 决策 + adj 降序选人），内核 OOM killer 只兜底；④ 优先级三件套各司其职：adj 管“杀的顺序”，procState 管“框架语义”，schedGroup/cgroup 管“CPU 调度”——面试时把三条线分开讲再交汇到 `applyOomAdjLSP`，就完整了。结合前两篇：**进程的生（zygote fork）、死（lmkd SIGKILL）、收尸（AMS + zygote/init Reap）已在 framework 内闭环。**
{% endraw %}
