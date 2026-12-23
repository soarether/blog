---
title: "Linux 进程调度器：从 CFS 到 EEVDF"
date: 2026-12-23 08:36:00 +0800
layout: post
toc: true
description: "进程三部曲收官篇。前两篇讲了进程怎么出生、怎么死亡——本篇讲它活着的时候：CPU 时间这块蛋糕按什么规则切分？红黑树上的 vruntime 如何保证\"完全公平\"？nice 值背后是…"
categories: [Linux]
tags: [Knowledge, Linux]
permalink: /kb/linux/linux-scheduler-cfs-eevdf/
---
{% raw %}

# Linux 进程调度器：从 CFS 到 EEVDF

进程三部曲收官篇。前两篇讲了进程怎么出生、怎么死亡——本篇讲它活着的时候：CPU 时间这块蛋糕按什么规则切分？红黑树上的 vruntime 如何保证"完全公平"？nice 值背后是什么数学？以及 Linux 6.6 起接棒的 EEVDF 调度器凭什么取代运行了近 20 年的 CFS。

## 📑 目录

01. [为什么需要调度器](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/43ee1b267f525c4a0baff66eb5d79b82-1c2d7597dd68452e93c55d59ad91b5e4.html?t=6afd4af0&sign=98be16569b96f0eef475b09d906493e821415977#s1)
02. [调度类：内核里的五层priority](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/43ee1b267f525c4a0baff66eb5d79b82-1c2d7597dd68452e93c55d59ad91b5e4.html?t=6afd4af0&sign=98be16569b96f0eef475b09d906493e821415977#s2)
03. [实时调度：FIFO / RR / DEADLINE](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/43ee1b267f525c4a0baff66eb5d79b82-1c2d7597dd68452e93c55d59ad91b5e4.html?t=6afd4af0&sign=98be16569b96f0eef475b09d906493e821415977#s3)

04. [CFS 核心思想：vruntime 与红黑树](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/43ee1b267f525c4a0baff66eb5d79b82-1c2d7597dd68452e93c55d59ad91b5e4.html?t=6afd4af0&sign=98be16569b96f0eef475b09d906493e821415977#s4)
05. [nice 值的数学：权重与时间切分](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/43ee1b267f525c4a0baff66eb5d79b82-1c2d7597dd68452e93c55d59ad91b5e4.html?t=6afd4af0&sign=98be16569b96f0eef475b09d906493e821415977#s5)

06. [组调度与容器 CPU 配额](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/43ee1b267f525c4a0baff66eb5d79b82-1c2d7597dd68452e93c55d59ad91b5e4.html?t=6afd4af0&sign=98be16569b96f0eef475b09d906493e821415977#s6)
07. [schedule()：一次调度的完整旅程](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/43ee1b267f525c4a0baff66eb5d79b82-1c2d7597dd68452e93c55d59ad91b5e4.html?t=6afd4af0&sign=98be16569b96f0eef475b09d906493e821415977#s7)
08. [多核负载均衡](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/43ee1b267f525c4a0baff66eb5d79b82-1c2d7597dd68452e93c55d59ad91b5e4.html?t=6afd4af0&sign=98be16569b96f0eef475b09d906493e821415977#s8)

09. [EEVDF：凭什么取代 CFS](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/43ee1b267f525c4a0baff66eb5d79b82-1c2d7597dd68452e93c55d59ad91b5e4.html?t=6afd4af0&sign=98be16569b96f0eef475b09d906493e821415977#s9)
10. [实战工具箱](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/43ee1b267f525c4a0baff66eb5d79b82-1c2d7597dd68452e93c55d59ad91b5e4.html?t=6afd4af0&sign=98be16569b96f0eef475b09d906493e821415977#s10)
11. [常见陷阱与调优清单](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/43ee1b267f525c4a0baff66eb5d79b82-1c2d7597dd68452e93c55d59ad91b5e4.html?t=6afd4af0&sign=98be16569b96f0eef475b09d906493e821415977#s11)
12. [全图总结](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/43ee1b267f525c4a0baff66eb5d79b82-1c2d7597dd68452e93c55d59ad91b5e4.html?t=6afd4af0&sign=98be16569b96f0eef475b09d906493e821415977#s12)

## 01 为什么需要调度器 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/43ee1b267f525c4a0baff66eb5d79b82-1c2d7597dd68452e93c55d59ad91b5e4.html?t=6afd4af0&sign=98be16569b96f0eef475b09d906493e821415977#top)

CPU 核心数永远少于"想跑的进程数"（现代服务器动辄上千进程、几十核心）。调度器要回答一个永恒的问题：**下一个让谁上 CPU？跑多久？**

#### 公平 vs 效率

平均分给每人 1/N？简单但不合理——编译任务和交互命令该有不同优先级。CFS 用"权重化公平"解决。

#### 吞吐 vs 延迟

批处理要吞吐（跑得越多越好），交互/低延迟要响应（点击后 10ms 内要有反应）。两者天然冲突。

#### 保证 vs 尽力

工业控制要求"每 1ms 必须执行一次"（硬实时）；桌面只是"尽量快"（软实时/尽力而为）。调度类分层满足不同需求。

**📌 历史脉络**Linux 2.4 是 O(n) 调度器（每次遍历全部进程，万人服务器崩溃）；2.6.23 起换成 **CFS（Completely Fair Scheduler）**，统治了 16 年；6.6（2023）起默认换为 **EEVDF**。本篇以 CFS 建立心智模型，再讲 EEVDF 改了什么——两者共享绝大部分基础设施。

## 02 调度类：内核里的五层优先级 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/43ee1b267f525c4a0baff66eb5d79b82-1c2d7597dd68452e93c55d59ad91b5e4.html?t=6afd4af0&sign=98be16569b96f0eef475b09d906493e821415977#top)

Linux 不存在"一个调度算法"，而是**调度类（sched_class）**的分层链表，从高到低依次询问"你有可运行的进程吗"，最高优先级的类说了算：

<div class="dg-card dg-seq">
<ol class="dg-steps">
<li><span class="dg-num">01</span><div class="dg-text"></div></li>
<li><span class="dg-num">02</span><div class="dg-text"></div></li>
<li><span class="dg-num">03</span><div class="dg-text"></div></li>
<li><span class="dg-num">04</span><div class="dg-text"></div></li>
<li><span class="dg-num">05</span><div class="dg-text">↻ pick_next_task()自上而下询问</div></li>
</ol></div>

图 2-1：调度类分层——实时类有任何可运行进程，CFS 类就一根毛都摸不到

这个设计的含义非常实际：**一个 SCHED_FIFO 优先级 1 的进程就能饿死全部普通进程**。这就是为什么 `chrt` 需要 root 权限、实时线程 Bug 会拖垮整机（看门狗触发 kernel panic）。

## 03 实时调度：FIFO / RR / DEADLINE [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/43ee1b267f525c4a0baff66eb5d79b82-1c2d7597dd68452e93c55d59ad91b5e4.html?t=6afd4af0&sign=98be16569b96f0eef475b09d906493e821415977#top)

| 策略               | 规则                                                              | 适用               |
|------------------|-----------------------------------------------------------------|------------------|
| `SCHED_FIFO`     | 同优先级先来先得，不主动让就一直跑；更高优先级随时抢占                                     | 短小关键的路径（IRQ 线程化） |
| `SCHED_RR`       | 同 FIFO，但同级之间按时间片轮转                                              | 多个同优先级实时任务       |
| `SCHED_DEADLINE` | 每个任务声明 (runtime, deadline, period)，内核用 EDF+CBS 算法保证供给，超供给直接拒绝启动 | 硬实时：音视频、工业控制     |

```bash

# FIFO 优先级 80 运行（1~99，数字越大越优先）

$ sudo chrt -f 80 ./my_rt_task

# 查看进程实时属性

$ chrt -p $$
pid 1234's current scheduling policy: SCHED_OTHER   # 普通进程

# 实时进程可用 CPU 上限（防止实时任务锁死系统）

$ cat /proc/sys/kernel/sched_rt_runtime_us    # 默认 950000/1000000 = 95%
```

**⚠️ throttle 保护**内核限制实时任务最多占 CPU 的 95%（默认），留 5% 给普通任务——否则一个死循环的 FIFO 线程能让整台机器（含 SSH）永久失去响应，只能物理重启。

## 04 CFS 核心思想：vruntime 与红黑树 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/43ee1b267f525c4a0baff66eb5d79b82-1c2d7597dd68452e93c55d59ad91b5e4.html?t=6afd4af0&sign=98be16569b96f0eef475b09d906493e821415977#top)

CFS 的哲学一句话：**理想情况下所有可运行进程应该同时平分 CPU**。既然硬件做不到，就用"虚拟运行时间"来模拟——谁欠得少就让谁跑。

### vruntime（虚拟运行时间）

- 每个进程记录自己的 `vruntime`：真实运行时间经过**权重折算**后的值；
- 权重越高（nice 越小），vruntime 增长越慢 → 同样的真实时间被"记账"得更少 → 获得更多 CPU；
- 调度规则简单到极致：**永远挑 vruntime 最小的进程运行**。

CFS 就绪队列：按 vruntime 排序的红黑树min_vruntime根节点 = 最该被调度的进程vr=10.0vr=12.5vr=11.2vr=11.8pick_next = 树的最左节点（O(log n)，且节点缓存在 leftmost 指针 O(1)）时间片（slice）耗尽后重排队A 运行中：vr 增长 10.0 → 14.2vr 超过树中最小者 → 主动让位B (vr=12.5) 上位运行新进程醒来入队：vruntime 初值 = min_vruntime（睡多久都不白占便宜，防"长眠突袭"）

图 4-1：红黑树按 vruntime 排序，最左节点永远先跑；时间片耗尽重新入队

### 三个精妙设计

1. **min_vruntime**：队列记录所有进程 vruntime 的最小值基准。睡眠进程唤醒时 vruntime 被拉到不小于 min_vruntime，防止进程睡 1 小时后带着极小的 vruntime 回来"霸占" CPU；
2. **leftmost 缓存**：红黑树最左节点被缓存在 `cfs_rq->left`，选进程 O(1)，插入删除 O(log n)——对比 O(n) 调度器是万级进程也能扛的根基；
3. **动态时间片**：`slice = 调度周期 × 进程权重 / 总权重`。运行进程越少，每人分到的时间片越长（缓存友好、切换少）；越多则越短（响应快）。CFS 没有固定时间片概念。

## 05 nice 值的数学：权重与时间切分 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/43ee1b267f525c4a0baff66eb5d79b82-1c2d7597dd68452e93c55d59ad91b5e4.html?t=6afd4af0&sign=98be16569b96f0eef475b09d906493e821415977#top)

用户面对的 nice 值是 -20（最高）到 +19（最低），内核把它查表换算成权重（load_weight）。关键设定：**nice 每差 1 级，CPU 份额比约为 1.25 倍**（10% 的差距感知阈值）。

| nice | 权重   | 与 nice 0 的份额比 |
|------|------|---------------|
| -5   | 3121 | ≈ 3.0×        |
| 0    | 1024 | 1×（基准）        |
| 5    | 335  | ≈ 0.33×       |
| 19   | 15   | ≈ 0.015×      |

份额公式：`进程获得 CPU ≈ 自身权重 / 就绪队列总权重`。两个进程 nice 0 + nice 5 竞争单核：1024/(1024+335) ≈ 75% vs 25%。

```bash

# 以 nice 10 启动（对系统友好的后台任务）

$ nice -n 10 ./batch_job

# 调整已在运行的进程

$ renice -n 5 -p 12345

# 观察实际调度信息：vruntime 一目了然

$ cat /proc/12345/sched
se.vruntime                     :  152843.771624
se.sum_exec_runtime             :  48352.190125
nr_switches                     :  20114
```

**💡 反直觉点**nice 是**相对**指标不是绝对配额：nice 19 的进程在 CPU 空闲时照样能跑满所有核心——它只在竞争时让路。想要"硬顶"某进程用量，用 cgroup 配额（下一章）而不是 nice。

## 06 组调度与容器 CPU 配额 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/43ee1b267f525c4a0baff66eb5d79b82-1c2d7597dd68452e93c55d59ad91b5e4.html?t=6afd4af0&sign=98be16569b96f0eef475b09d906493e821415977#top)

问题：用户 A 起 200 个 nice 0 的进程，用户 B 起 2 个 nice 0 进程——按进程公平，A 拿走 99%。合理吗？**组调度（group scheduling）**让公平性以"组"为单位：先在用户之间公平分，再在用户内部分。

用户 A 组（cgroup）shares=1024200 个进程在组内再公平竞争 50%用户 B 组 shares=10242 个进程共享另外 50%顶层 cfs_rq 只看两个"组实体"（调度实体 sched_entity 递归嵌套）→ 各得 50%容器本质：cgroup v2 的 cpu.max（配额硬限制）+ 权重（软份额）共同控制 CPU 资源

图 6-1：组调度——公平的单位从"进程"上升到"组"，调度实体递归嵌套

### cgroup v2 的两个 CPU 旋钮

| 接口           | 语义                                       | 例子                                          |
|--------------|------------------------------------------|---------------------------------------------|
| `cpu.max`    | **硬配额**：每周期最多用多少，超了被 throttle（强制暂停到下个周期） | `"200000 100000"` = 每 100ms 最多跑 200ms（2 个核） |
| `cpu.weight` | **软份额**：竞争时的比例（对应 nice），1-10000          | A=100, B=300 → 竞争时 A:B = 1:3                |

**⚠️ CPU 限流（throttling）**容器进程被 `cpu.max` 掐住的瞬间进入 throttle 等待，所有线程一起冻结到下个周期——这是容器**P99 延迟毛刺的头号元凶**。症状：`nr_throttled` 增长、监控显示 CPU 用量远低于配额却卡顿。解法：提高配额、增大周期、或改用权重限制。

## 07 schedule()：一次调度的完整旅程 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/43ee1b267f525c4a0baff66eb5d79b82-1c2d7597dd68452e93c55d59ad91b5e4.html?t=6afd4af0&sign=98be16569b96f0eef475b09d906493e821415977#top)

调度的触发时机只有两类：**进程主动让出**（睡眠、IO 等待、时间片耗尽），和**被动抢占**（更高优先级进程唤醒，中断返回前检查 `TIF_NEED_RESCHED` 标志）。

① 触发：时间片耗尽 / 唤醒② 置 TIF_NEED_RESCHED③ 安全点检查标志④ __schedule() → pick_next_task()自上而下问调度类：stop → deadline → rt → fair → idle⑤ context_switch()：切换地址空间（CR3/页表基址）　　　　　　　　　+ 切换 CPU 寄存器与内核栈旧进程现场存入自己的 task_struct，等下次被选中再"复活"

图 7-1：schedule() 流程——调度决策与上下文切换

**📌 上下文切换的成本（衔接内存管理教程）**切换分两笔账：**直接成本**（保存/恢复寄存器，约 1-2μs）与**间接成本**（TLB/缓存被新进程污染，可达数十 μs——切换地址空间刷 TLB 后，后续每次访存都要重新走页表）。这就是调度器偏爱"少切换、长时间片"的深层原因，也是 PCID/ASID 硬件特性存在的意义。

## 08 多核负载均衡 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/43ee1b267f525c4a0baff66eb5d79b82-1c2d7597dd68452e93c55d59ad91b5e4.html?t=6afd4af0&sign=98be16569b96f0eef475b09d906493e821415977#top)

每个 CPU 有自己的运行队列（rq → cfs_rq），互相独立。任务都挤在 CPU 0 上跑、CPU 1-7 睡觉显然不行——**负载均衡**负责把任务在核间搬运。

### 两个方向

- **推（periodic balance）**：每个核周期性（约每 64ms 起，逐级翻倍）检查别的队列是否比自己忙得多，忙就把任务"拉"过来；
- **拉（idle balance）**：核要空闲时（newidle balance）先看一圈，有活就顺手捞一份——避免核空转。

### 调度域（sched_domain）层级

搬运不是全局乱搬，而是按物理拓扑分域：超线程兄弟核（最便宜）→ 同物理核 → 同 NUMA 节点 → 跨节点（最贵，尽量不做）。`lscpu` 可看拓扑。

**⚠️ 核心权衡：迁移成本 vs 负载均衡**把任务搬走 = 丢掉它的缓存热度（cache affinity）。调度器宁可让核闲一会儿，也不轻易搬"热"任务。`sched_migration_cost_ns`（默认 0.5ms）定义"多新的热度不值得搬"。

**💡 绑核实践**低延迟服务用 `taskset -c 2,3 ./server` 或 pthread_setaffinity 绑核，减少迁移与缓存失效；同时用 cgroup cpuset 隔离中断处理核，避免网卡软中断打扰业务核。

## 09 EEVDF：凭什么取代 CFS [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/43ee1b267f525c4a0baff66eb5d79b82-1c2d7597dd68452e93c55d59ad91b5e4.html?t=6afd4af0&sign=98be16569b96f0eef475b09d906493e821415977#top)

2024 年起 Linux 6.6 默认启用 **EEVDF（Eligible Virtual Deadline First）**。它 1995 年就发表了（学术界老论文），比 CFS 还"老"，但内核工程化是新事。CFS 被替换的原因：公平但**对延迟不敏感**——CFS 的世界里只有"谁欠得多"，没有"谁等得急"。

CFS 的选择：vruntime 最小者只看一个维度：vruntime交互进程（频繁睡眠/唤醒）与批处理进程无差别排队延迟需求无法表达时间片 = 周期均摊，硬编码凑数EEVDF 的选择：合格 + 截止早者两个维度：lag + 虚拟截止时间合格性（eligible）：lag ≥ 0 才有资格截止时间（deadline）：请求大小/权重短请求、高权重 → 截止更早 → 先跑延迟由数学保证，无需 feature 开关效果：交互延迟显著改善（桌面/音频场景），启发式补丁（autogroup 等）可删减

图 9-1：CFS vs EEVDF 决策维度对比

### EEVDF 三个关键概念

1. **lag（落后量）**：理想公平份额 − 实际获得量。lag < 0 表示已经跑过头了（不合格，不许跑），lag ≥ 0 才 eligible——"合格性"检查保证公平底线；
2. **虚拟截止时间**：由"本次请求的运行时长（slice）÷ 权重"计算。**请求小（如网卡软中断处理）或权重高的进程截止时间更早**——短平快任务天然插队，交互延迟由算法内生保证；
3. **显式 slice**：CFS 靠调度周期均摊时间片，EEVDF 让每个唤醒/阻塞事件声明自己的时长需求，时间片不再靠猜。应用可通过 `sched_setattr()` 调节自身 slice 来表达延迟偏好。

**📌 对使用者的实际影响**①`/proc/sys/kernel/sched_latency_ns` 等一堆 CFS 调参项消失，`sched_latency`/`min_granularity` 特性被移除；② nice 语义不变，权重换算完全兼容；③ 大多数服务无需任何改动，但**音频/桌面/低延迟 RPC 场景通常直接受益**。

## 10 实战工具箱 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/43ee1b267f525c4a0baff66eb5d79b82-1c2d7597dd68452e93c55d59ad91b5e4.html?t=6afd4af0&sign=98be16569b96f0eef475b09d906493e821415977#top)

| 工具                                       | 用途                                           |
|------------------------------------------|----------------------------------------------|
| `top` / `pidstat -w 1`                   | 看 cs（上下文切换）列——非自愿切换多说明 CPU 竞争激烈              |
| `vmstat 1` 的 r 列                         | 运行队列长度：r 持续 > 核心数 = CPU 饱和                |
| `perf sched record / perf sched latency` | 调度延迟分析：每个进程等了多久才被调度，找延迟元凶                    |
| `chrt / nice / renice / taskset`         | 改策略 / 改 nice / 绑核                            |
| `cgroup v2: cpu.stat`                    | 容器看 `nr_throttled`/`throttled_usec`——限流是否在发生 |
| `/proc/sys/kernel/sched_*`               | 调度器运行时参数（EEVDF 时代项目已精简）                      |

### 典型排障：服务 P99 突刺

1. `pidstat -w` 看非自愿上下文切换是否暴增 → CPU 过载；
2. 容器环境查 `cpu.stat` 的 throttled 时间 → 大概率配额限流；
3. `perf sched latency --sort max_wait` 找出等待调度最久的进程；
4. 处理：调大 cpu.max / 绑核隔离 / 降低低价值后台任务优先级（renice）。

## 11 常见陷阱与调优清单 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/43ee1b267f525c4a0baff66eb5d79b82-1c2d7597dd68452e93c55d59ad91b5e4.html?t=6afd4af0&sign=98be16569b96f0eef475b09d906493e821415977#top)

#### 滥用实时优先级

SCHED_FIFO 死循环 = 整机假死。非明确硬实时需求不用 chrt；记得内核默认留了 5% 保护带。

#### nice 当配额用

nice 只在竞争时生效，CPU 空闲时 nice 19 照样跑满。要硬限制用 cgroup cpu.max。

#### 容器 CPU 用不满却卡

多线程突发撞上 cpu.max 周期配额 → throttle。查 nr_throttled，考虑加大配额或拉长周期。

#### 盲目绑核

绑核提升缓存命中，但绑到错误核（与网卡中断同核）反而恶化。先看 /proc/interrupts 分布。

#### 内核升级后的参数失效

6.6+ 换 EEVDF 后 sched_latency/min_granularity 等 CFS 参数已删除，老调优脚本会静默失效。

#### 把线程数当性能

CPU 密集任务线程数超过核数只增加切换开销与 P99。黄金法则：计算型线程数 ≈ 核数。

## 12 全图总结 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/43ee1b267f525c4a0baff66eb5d79b82-1c2d7597dd68452e93c55d59ad91b5e4.html?t=6afd4af0&sign=98be16569b96f0eef475b09d906493e821415977#top)

实时层：FIFO / RR / DEADLINE优先级碾压普通层 · 95% 保护带普通层：CFS → EEVDF权重化公平 · nice · 组调度CFS 心智模型红黑树按 vruntime 排序永远跑"欠账最多"的进程份额 = 权重 / 总权重EEVDF 升级lag 合格性 + 虚拟截止时间短请求高权重先跑 → 延迟内生保证公平的数学下限不变多核：每核独立队列 + 分域负载均衡（迁移要付缓存代价）容器：cpu.max 硬配额（throttle 风险）+ cpu.weight 软份额（nice 的组级版本）

图 12-1：调度器全景

### 一句话记忆

- **调度类分层**：实时碾压普通，普通碾压 idle，99.9% 的进程活在 fair 类；
- **CFS**：红黑树 + vruntime，谁欠得多谁先跑——"完全公平"是记账的艺术；
- **nice**：差一级 = 1.25 倍份额，是竞争时的相对让路，不是绝对配额；
- **组调度**：公平的单位是组，容器 CPU 限制的底层就是它；
- **EEVDF**：在公平之上加了"截止时间"，让短而急的任务先跑，延迟由数学保证；
- **负载均衡**：核之间搬任务要付缓存代价，调度器永远在"均衡"与"亲和"之间走钢丝。

**🔗 系列收官**进程三部曲完结：《fork 进程创建》（出生）→《进程生命周期》（死亡）→《进程调度器》（活着）。接下来推荐开新坑《Linux 文件系统：VFS 与 ext4》——inode/dentry 背后，内存管理教程里的 Page Cache 正是文件系统与内存的交汇点。
{% endraw %}
