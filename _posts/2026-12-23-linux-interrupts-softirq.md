---
title: "Linux 中断与软中断：上半部与下半部"
date: 2026-12-23 08:31:00 +0800
layout: post
toc: true
description: "网卡包到了、磁盘读完了、时钟走了一拍——硬件怎么\"叫醒\"内核？本篇拆解中断体系的完整分层：硬中断的极速响应、下半部的三种机制（softirq / tasklet / workque…"
categories: [Linux]
tags: [Knowledge, Linux]
permalink: /kb/linux/linux-interrupts-softirq/
---
{% raw %}

# Linux 中断与软中断：上半部与下半部

网卡包到了、磁盘读完了、时钟走了一拍——硬件怎么"叫醒"内核？本篇拆解中断体系的完整分层：硬中断的极速响应、下半部的三种机制（softirq / tasklet / workqueue）、网卡收包的 NAPI 路径（衔接 I/O 栈篇的 epoll 事件源头），以及多核下的中断分发与调优。

## 📑 目录

01. [为什么需要中断](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/56c6e3610cffe60ccff6f52b2b747fd0-9454b9a16db14334aab1897a0b726c43.html?t=6afd5256&sign=867f3758e7642c5e3943c079a2b48f85e8f8db2f#s1)
02. [硬中断的处理流程](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/56c6e3610cffe60ccff6f52b2b747fd0-9454b9a16db14334aab1897a0b726c43.html?t=6afd5256&sign=867f3758e7642c5e3943c079a2b48f85e8f8db2f#s2)
03. [中断上下文：为什么不能睡眠](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/56c6e3610cffe60ccff6f52b2b747fd0-9454b9a16db14334aab1897a0b726c43.html?t=6afd5256&sign=867f3758e7642c5e3943c079a2b48f85e8f8db2f#s3)
04. [上半部 / 下半部哲学](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/56c6e3610cffe60ccff6f52b2b747fd0-9454b9a16db14334aab1897a0b726c43.html?t=6afd5256&sign=867f3758e7642c5e3943c079a2b48f85e8f8db2f#s4)

05. [软中断 softirq](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/56c6e3610cffe60ccff6f52b2b747fd0-9454b9a16db14334aab1897a0b726c43.html?t=6afd5256&sign=867f3758e7642c5e3943c079a2b48f85e8f8db2f#s5)
06. [tasklet 与 workqueue](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/56c6e3610cffe60ccff6f52b2b747fd0-9454b9a16db14334aab1897a0b726c43.html?t=6afd5256&sign=867f3758e7642c5e3943c079a2b48f85e8f8db2f#s6)
07. [网卡收包全路径：NAPI](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/56c6e3610cffe60ccff6f52b2b747fd0-9454b9a16db14334aab1897a0b726c43.html?t=6afd5256&sign=867f3758e7642c5e3943c079a2b48f85e8f8db2f#s7)

08. [多核中断分发：affinity/RSS/XDP](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/56c6e3610cffe60ccff6f52b2b747fd0-9454b9a16db14334aab1897a0b726c43.html?t=6afd5256&sign=867f3758e7642c5e3943c079a2b48f85e8f8db2f#s8)
09. [性能问题：si 风暴与单核打满](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/56c6e3610cffe60ccff6f52b2b747fd0-9454b9a16db14334aab1897a0b726c43.html?t=6afd5256&sign=867f3758e7642c5e3943c079a2b48f85e8f8db2f#s9)

10. [实战工具箱](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/56c6e3610cffe60ccff6f52b2b747fd0-9454b9a16db14334aab1897a0b726c43.html?t=6afd5256&sign=867f3758e7642c5e3943c079a2b48f85e8f8db2f#s10)
11. [陷阱清单](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/56c6e3610cffe60ccff6f52b2b747fd0-9454b9a16db14334aab1897a0b726c43.html?t=6afd5256&sign=867f3758e7642c5e3943c079a2b48f85e8f8db2f#s11)
12. [全图总结](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/56c6e3610cffe60ccff6f52b2b747fd0-9454b9a16db14334aab1897a0b726c43.html?t=6afd5256&sign=867f3758e7642c5e3943c079a2b48f85e8f8db2f#s12)

## 01 为什么需要中断 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/56c6e3610cffe60ccff6f52b2b747fd0-9454b9a16db14334aab1897a0b726c43.html?t=6afd5256&sign=867f3758e7642c5e3943c079a2b48f85e8f8db2f#top)

如果没有中断，内核想知道"磁盘读完了没"只有两种办法：**轮询**（CPU 空转反复问，浪费到无法接受）或让设备自己等。中断机制让硬件具备**主动叫醒内核**的能力——事件驱动的物理基础。

#### 硬件中断

网卡、磁盘、键盘、时钟等外设通过中断控制器（APIC）向 CPU 发信号。异步：随时可能到来。

#### 异常

CPU 执行指令自己触发的同步事件：缺页异常（内存管理篇主角）、除零、系统调用（syscall 指令本质也是异常）。处理机制与中断共用一套。

#### 核间中断 IPI

CPU 之间互发的信号：TLB 刷新广播、调度迁移、停止机器（stop_sched_class 的载体）。

**📌 与系列前作的关系**epoll 事件从哪来？本篇给出答案：网卡 DMA 写好包 → 发硬中断 → 内核软中断收包 → socket 就绪 → epoll_wait 返回。I/O 栈篇的水，本篇来接。

## 02 硬中断的处理流程 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/56c6e3610cffe60ccff6f52b2b747fd0-9454b9a16db14334aab1897a0b726c43.html?t=6afd5256&sign=867f3758e7642c5e3943c079a2b48f85e8f8db2f#top)

设备（网卡/磁盘）硬件 IRQ 信号中断控制器 APIC路由到某 CPUCPU 打断当前执行流内核处理五步曲① 保存被打断进程的寄存器现场 → ② 查 IDT（中断描述符表）找处理函数③ 执行 driver 的 ISR（只做最紧急的事）→ ④ 标记下半部、退出时触发软中断⑤ 恢复现场：可能回到被打断的进程，也可能顺便调度（IRQ 结点是调度时机之一）

图 2-1：硬中断从设备到内核的五步处理流程

- **IDT（中断描述符表）**：中断号 → 处理函数的映射表，内核启动时填好；`/proc/interrupts` 可见每个 IRQ 线在各 CPU 上的计数；
- **ISR（中断服务程序）**：驱动注册的处理函数，铁律是**越快越好**——它执行期间同线其他中断可能被屏蔽；
- **顶层的禁止/使能**：内核用 `local_irq_disable/enable` 保护极短临界区，长了会造成中断丢失与延迟毛刺。

## 03 中断上下文：为什么不能睡眠 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/56c6e3610cffe60ccff6f52b2b747fd0-9454b9a16db14334aab1897a0b726c43.html?t=6afd5256&sign=867f3758e7642c5e3943c079a2b48f85e8f8db2f#top)

"中断处理程序不能睡眠"是内核开发第一铁律，原因不是规定而是**数学**：

进程上下文（可睡眠）背后有 task_struct、有内核栈睡眠 = 摘下 CPU 换别人跑，醒来再续代表：系统调用的执行、内核线程中断上下文（不可睡眠）不属于任何进程，"借"了被打断者的栈睡眠后没有"人"来唤醒它 —— 死局代表：硬中断 ISR、softirq、tasklet

图 3-1：进程上下文 vs 中断上下文——睡的前提是"有人管你的死活"

- 睡眠的本质是 `schedule()` 换出当前执行流——但中断上下文没有独立的 task_struct 可以被换出/唤醒；
- 推论：中断处理中**不能调用任何可能睡眠的函数**（mutex_lock、kmalloc 的 GFP_KERNEL、copy_from_user 等）；
- 也正因此中断上下文**没有进程实体**——`top` 里看不到"中断进程"，只有 si/hi 时间占比列。

## 04 上半部 / 下半部哲学 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/56c6e3610cffe60ccff6f52b2b747fd0-9454b9a16db14334aab1897a0b726c43.html?t=6afd5256&sign=867f3758e7642c5e3943c079a2b48f85e8f8db2f#top)

矛盾：ISR 必须快（否则屏蔽其他中断太久），但工作往往很多（收包、解析、递交给应用）。解法：**把工作劈成两半**。

上半部（硬中断）微秒级：应答硬件、拷走/标记关键数据、挂起下半部标志只做"不能等"的事，立刻让出中断线稍后异步执行 ↓下半部慢工出细活：解析、协议栈处理、递交 socket、唤醒进程期间中断是开着的，不阻塞新事件类比：前台接待登记来访（上半部），后台团队处理业务（下半部）

图 4-1：上半部抢时间、下半部干重活

下半部有三个实现代际，共存至今、各有领地——这是本篇的核心考点：

## 05 软中断 softirq [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/56c6e3610cffe60ccff6f52b2b747fd0-9454b9a16db14334aab1897a0b726c43.html?t=6afd5256&sign=867f3758e7642c5e3943c079a2b48f85e8f8db2f#top)

softirq 是最早的下半部机制：**静态编译期定义**的一小组类型（不能动态加载），分布在哪些时机执行？——硬中断返回时、`ksoftirqd` 内核线程里、local_bh_enable 时：

| softirq 类型              | 职责                 | 触发频率   |
|-------------------------|--------------------|--------|
| `HI_SOFTIRQ`            | 高优先级 tasklet       | 低      |
| `TIMER_SOFTIRQ`         | 定时器到期处理（内核无数超时的心脏） | 高      |
| `NET_TX / NET_RX`       | 网络发包 / 收包协议栈处理     | **极高** |
| `BLOCK / BLOCK_IOPOLL`  | 块设备 I/O 完成         | 高      |
| `TASKLET_SCHED`         | 普通 tasklet         | 中      |
| `SCHED / RCU / HRTIMER` | 调度、RCU 回收、高精度定时器   | 高      |

### 执行的两个舞台

- **顺手做**：硬中断 ISR 返回前检查 pending 位图，有软中断就地执行（最快路径，但独占式——一次最多循环几轮）；
- **ksoftirqd/N 线程兜底**：软中断积压时唤醒每 CPU 一个的内核线程（`ps` 里可见的 ksoftirqd/0…N），在**进程上下文以低优先级**慢慢消化——这就是 `top` 里 si 列的来源，也是软中断风暴时 CPU 被"隐形进程"吃掉的元凶。

**⚠️ 同类 softirq 不并发**同一类型的 softirq 不会在两个 CPU 同时跑（串行化保证），但**不同类型可以并发**——所以 NET_RX 与 NET_TX 能在多核并行，共享数据仍需锁或 RCU。

## 06 tasklet 与 workqueue [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/56c6e3610cffe60ccff6f52b2b747fd0-9454b9a16db14334aab1897a0b726c43.html?t=6afd5256&sign=867f3758e7642c5e3943c079a2b48f85e8f8db2f#top)

softirq 只有内核核心子系统在用，驱动开发者面对的是它的两个封装：

|       | tasklet            | workqueue（工作队列）           |
|-------|--------------------|---------------------------|
| 运行上下文 | 中断上下文（softirq 的马甲） | **进程上下文**（内核线程 kworker）   |
| 能否睡眠  | ❌ 不能               | ✅ 能（mutex、kmalloc、IO 随便用） |
| 延迟    | 低（微秒级机会执行）         | 较高（要调度内核线程）               |
| 适用    | 快而轻的收尾活            | 可能睡眠的重活（配置设备、分配内存）        |

决策树一句话：**需要睡眠 → workqueue；不睡且要求快 → tasklet（新代码建议用 threaded IRQ，见下）**。

### 现代方案：线程化中断

```c
/* 上半部只做硬实时判断，重活丢给内核线程 —— 兼得低延迟与可睡眠 */
request_threaded_irq(irq,
    my_hardirq_handler,   /* 上半部：返回 IRQ_WAKE_THREAD 表示需要后续 */
    my_threaded_fn,       /* 下半部：独立内核线程，可睡眠 */
    IRQF_SHARED, "mydev", dev);
```

ps 里可见的 `irq/N-mydev` 线程就是它——实时系统（PREEMPT_RT）大量采用，把中断延迟变成可调度的线程优先级问题。

## 07 网卡收包全路径：NAPI [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/56c6e3610cffe60ccff6f52b2b747fd0-9454b9a16db14334aab1897a0b726c43.html?t=6afd5256&sign=867f3758e7642c5e3943c079a2b48f85e8f8db2f#top)

把本篇与 I/O 栈篇接通。高流量下"每个包一个硬中断"会把 CPU 打爆（中断风暴），NAPI（New API）的方案：**中断只敲一次门，然后轮询搬完一车货**。

<div class="dg-card dg-seq">
<ol class="dg-steps">
<li><span class="dg-num">01</span><div class="dg-text">网卡 DMA 收包入 ring硬中断</div></li>
<li><span class="dg-num">02</span><div class="dg-text">ISR：关闭 IRQ + 挂 NAPI触发软中断</div></li>
<li><span class="dg-num">03</span><div class="dg-text">NET_RX softirq</div></li>
<li><span class="dg-num">04</span><div class="dg-text">poll 轮询：一次搬满 weight 个包没搬完 → 继续轮询（中断保持关闭）搬完了 → 重新打开 IRQ 等下次中断</div></li>
<li><span class="dg-num">05</span><div class="dg-text">协议栈逐层上送ip_rcv → tcp_v4_rcv → 按 4元组找 socket数据放入接收队列 → sk_data_ready</div></li>
<li><span class="dg-num">06</span><div class="dg-text">唤醒等在 epoll_wait 的进程（I/O 栈篇的"事件"由此产生）低负载：包少，中断模式为主（快）高负载：包洪流，轮询模式为主（省中断开销）自动切换，两全其美 —— NAPI 精髓</div></li>
</ol></div>

图 7-1：NAPI 收包——中断敲门 + 轮询搬货，低负载快、高负载稳

**📌 串起三篇**网卡包 → 中断（本篇）→ softirq 协议栈 → socket 就绪 → epoll 事件（I/O 栈篇）→ 进程被调度执行（调度器篇）→ 读写走 Page Cache（内存管理篇）。内核主线就此闭环。

## 08 多核中断分发：affinity / RSS / XDP [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/56c6e3610cffe60ccff6f52b2b747fd0-9454b9a16db14334aab1897a0b726c43.html?t=6afd5256&sign=867f3758e7642c5e3943c079a2b48f85e8f8db2f#top)

单核收所有包会成为吞吐瓶颈。多核分发有三代技术：

| 层级    | 机制                            | 说明                                                |
|-------|-------------------------------|---------------------------------------------------|
| 硬件层   | **RSS**（Receive Side Scaling） | 网卡按包的 4 元组哈希，直接 DMA 到不同 CPU 的队列——最优，多队列网卡标配       |
| 内核软件层 | **RPS / RFS**                 | 硬件不支持时，内核把包转到其他 CPU 处理（RFS 还保证转到应用所在 CPU，保缓存热度）   |
| 早早期拦截 | **XDP**（eXpress Data Path）    | 包一进网卡驱动就执行 eBPF 程序：丢弃/转发/重写，快于协议栈——DDoS 清洗、负载均衡神器 |

```bash

# 查看各 IRQ 在各 CPU 上的分布

$ cat /proc/interrupts | grep eth0

# 手动把网卡队列 IRQ 绑到指定核（降低业务核被软中断打扰）

$ echo 2 > /proc/irq/48/smp_affinity     # 位掩码：0x2 = CPU1

# 检查 RSS 多队列是否启用

$ ethtool -l eth0        # Combined 8 = 8 个硬件收发队列
$ ethtool -x eth0        # 查看哈希 indirection table

```

**💡 经典组合拳**高性能网关/代理标配：RSS 多队列分散收包 → 每个 IRQ 绑定专属核（irqaffinity 隔离）→ 应用线程也绑核到对应队列核（缓存亲和）→ 关键路径再上 XDP。全链路"一包一核到底"。

## 09 性能问题：si 风暴与单核打满 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/56c6e3610cffe60ccff6f52b2b747fd0-9454b9a16db14334aab1897a0b726c43.html?t=6afd5256&sign=867f3758e7642c5e3943c079a2b48f85e8f8db2f#top)

### 症状识别

- `top` 的 **si 列**（softirq）持续 > 20%：软中断吃掉大量 CPU；
- **某个核 100% 且 us/sy 都很低、si 很高**：所有网络中断挤在一个核上——经典单核软中断瓶颈；
- `ksoftirqd/N` 线程长期高 CPU：软中断处理不过来开始排队，**丢包和延迟抖动的前兆**。

### 处理路径（按顺序检查）

1. `/proc/interrupts` 确认中断是否集中 → 启用 RSS 多队列（`ethtool -L combined 8`）；
2. 硬件不支持 → 开 RPS/RFS 软件分发（`/sys/class/net/eth0/queues/rx-*/rps_cpus`）；
3. 增量包是攻击/垃圾流量 → XDP 早丢（在协议栈之前，成本最低）；
4. 调 `net.core.netdev_budget`（每轮 poll 处理包数上限）与 `netdev_budget_usecs`——只是延缓不是根治；
5. 终极手段：业务层限流/分流，或换更高队列数网卡。

**📌 衔接调度器篇**ksoftirqd 以普通优先级运行，会被实时任务饿死——实时场景软中断延迟反而失控。反之软中断风暴也会挤占普通进程。中断处理与 CPU 调度共享同一块蛋糕，这是"隔离"思想的由来（cpuset 划分业务核/中断核）。

## 10 实战工具箱 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/56c6e3610cffe60ccff6f52b2b747fd0-9454b9a16db14334aab1897a0b726c43.html?t=6afd5256&sign=867f3758e7642c5e3943c079a2b48f85e8f8db2f#top)

| 工具/文件                               | 用途                                    |
|-------------------------------------|---------------------------------------|
| `top` 的 hi/si 列                     | hi=硬中断、si=软中断的 CPU 占比                 |
| `cat /proc/interrupts`              | 每个 IRQ 线在每核的触发计数——查集中与分布              |
| `cat /proc/softirqs`                | 各 softirq 类型的触发计数与时间分布（看 NET_RX 增速）   |
| `mpstat -P ALL 1`                   | 逐核 CPU 分解：%irq/%soft 列定位中断热点核         |
| `ethtool -S eth0`                   | 网卡级计数：丢包(rx_missed)、ring 溢出           |
| `/proc/net/softnet_stat`            | 第三列 = 因 budget 用尽而丢帧的次数（time_squeeze） |
| `perf top -e irq:irq_handler_entry` | 追踪中断处理耗时分布                            |

### 一分钟定位中断瓶颈

```bash
$ mpstat -P ALL 1 | awk '$3+0 > 50'        # 找出 %soft 超过 50% 的核
$ cat /proc/interrupts | grep -E "eth0|NVMe" # 这些 IRQ 是不是都堆在那几个核？
$ cat /proc/net/softnet_stat | awk '{print $3}'  # time_squeeze 在涨吗？

# 是 → RSS/RPS 分流（第 8 章组合拳）

```

## 11 陷阱清单 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/56c6e3610cffe60ccff6f52b2b747fd0-9454b9a16db14334aab1897a0b726c43.html?t=6afd5256&sign=867f3758e7642c5e3943c079a2b48f85e8f8db2f#top)

#### 中断里调用了睡眠函数

mutex/GFP_KERNEL/copy_from_user 在 ISR 或 tasklet 里 = 内核 Bug，可能死锁或 oops。需要睡眠就 workqueue 或 threaded IRQ。

#### 绑核绑反了

把所有 IRQ 绑到 CPU0"避免干扰"反而制造单核瓶颈。正确姿势是多队列 RSS + 均匀分布 + 与业务核隔离。

#### ksoftirqd 被实时任务饿死

软中断延迟在实时负载下失控。实时系统需把关键 IRQ 线程化并设高优先级（PREEMPT_RT 思路）。

#### netdev_budget 调优迷信

加大 budget 只是让单个核每轮多干活，单核瓶颈依旧。根因是分发不均，RSS/RPS 才是药。

## 12 全图总结 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/56c6e3610cffe60ccff6f52b2b747fd0-9454b9a16db14334aab1897a0b726c43.html?t=6afd5256&sign=867f3758e7642c5e3943c079a2b48f85e8f8db2f#top)

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">硬件事件：网卡收包 / 磁盘完成 / 时钟 tick / 键盘上半部：硬中断（微秒级，不可睡眠）应答硬件 · 标记数据 · 挂下半部 —— 快进快出下半部三选一：softirq（核心子系统）｜ tasklet（快但不睡）｜ workqueue（可睡）现代演进：request_threaded_irq 把下半部变成可调度的内核线程网卡主线：RSS 多队列</div>
<div class="dg-down">↓</div>
<div class="dg-node">NAPI 轮询</div>
<div class="dg-down">↓</div>
<div class="dg-node">NET_RX softirq</div>
<div class="dg-down">↓</div>
<div class="dg-node">socket 就绪</div>
<div class="dg-down">↓</div>
<div class="dg-node">epoll（I/O 栈篇）XDP 在最前端拦截 · RPS/RFS 在软件层分流多核分发：RSS(硬件) &gt; RPS/RFS(软件) &gt; 单核排队(瓶颈)</div>
</div>
</div>

图 12-1：中断体系全景——从硬件事件到 epoll 事件

### 一句话记忆

- **中断**：硬件叫醒内核的机制，代价是打断当前执行流；
- **中断上下文不能睡眠**：因为它没有 task_struct，睡了没人管；
- **上半部/下半部**：抢时间登记 vs 慢工细活，前台与后台的分工；
- **三种下半部**：softirq 是引擎（静态5+类），tasklet 是快件（不可睡），workqueue 是慢件（可睡）；
- **NAPI**：低负载中断驱动、高负载轮询搬运，自动切换两全其美；
- **多核分发**：RSS 硬件分流是正解，单核 si 100% 是病，XDP 是特种部队。

**🔗 系列衔接**本篇补上了"事件从哪来"。下一篇推荐《Linux 同步与锁：从自旋锁到 RCU》——中断上下文（不能睡）与进程上下文（能睡）并发访问同一数据时的保护艺术，RCU 更是内核最优雅的发明。
{% endraw %}
