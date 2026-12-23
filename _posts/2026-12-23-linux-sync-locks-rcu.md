---
title: "Linux 同步与锁：从自旋锁到 RCU"
date: 2026-12-23 08:37:00 +0800
layout: post
toc: true
description: "内核是史上最大规模的并发程序：多核抢一个链表、中断打断持锁进程、softirq 与进程上下文互踩。本篇梳理内核同步的全家福——原子操作、自旋锁、互斥锁、读写锁、per-CPU，以及…"
categories: [Linux]
tags: [Knowledge, Linux]
permalink: /kb/linux/linux-sync-locks-rcu/
---
{% raw %}

# Linux 同步与锁：从自旋锁到 RCU

内核是史上最大规模的并发程序：多核抢一个链表、中断打断持锁进程、softirq 与进程上下文互踩。本篇梳理内核同步的全家福——原子操作、自旋锁、互斥锁、读写锁、per-CPU，以及最优雅的发明 RCU：读不加锁的底气从何而来。

## 📑 目录

01. [谁和谁在竞争](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/4d95b5db250a9dfcd2061d7532caf98b-e47f20e1715045e9aa6f1fdfff711709.html?t=6afd52eb&sign=0aa7d2a8f1bd224d96e74c2ac90cf271aea37c7f#s1)
02. [原子操作与内存屏障](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/4d95b5db250a9dfcd2061d7532caf98b-e47f20e1715045e9aa6f1fdfff711709.html?t=6afd52eb&sign=0aa7d2a8f1bd224d96e74c2ac90cf271aea37c7f#s2)
03. [自旋锁：忙等的艺术](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/4d95b5db250a9dfcd2061d7532caf98b-e47f20e1715045e9aa6f1fdfff711709.html?t=6afd52eb&sign=0aa7d2a8f1bd224d96e74c2ac90cf271aea37c7f#s3)
04. [互斥锁与信号量：睡一会再抢](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/4d95b5db250a9dfcd2061d7532caf98b-e47f20e1715045e9aa6f1fdfff711709.html?t=6afd52eb&sign=0aa7d2a8f1bd224d96e74c2ac90cf271aea37c7f#s4)

05. [读写锁与 seqlock](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/4d95b5db250a9dfcd2061d7532caf98b-e47f20e1715045e9aa6f1fdfff711709.html?t=6afd52eb&sign=0aa7d2a8f1bd224d96e74c2ac90cf271aea37c7f#s5)
06. [死锁：规则与检测](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/4d95b5db250a9dfcd2061d7532caf98b-e47f20e1715045e9aa6f1fdfff711709.html?t=6afd52eb&sign=0aa7d2a8f1bd224d96e74c2ac90cf271aea37c7f#s6)
07. [per-CPU：最好的锁是没有锁](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/4d95b5db250a9dfcd2061d7532caf98b-e47f20e1715045e9aa6f1fdfff711709.html?t=6afd52eb&sign=0aa7d2a8f1bd224d96e74c2ac90cf271aea37c7f#s7)
08. [RCU：读侧零开销](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/4d95b5db250a9dfcd2061d7532caf98b-e47f20e1715045e9aa6f1fdfff711709.html?t=6afd52eb&sign=0aa7d2a8f1bd224d96e74c2ac90cf271aea37c7f#s8)

09. [RCU 实践：宽限期](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/4d95b5db250a9dfcd2061d7532caf98b-e47f20e1715045e9aa6f1fdfff711709.html?t=6afd52eb&sign=0aa7d2a8f1bd224d96e74c2ac90cf271aea37c7f#s9)
10. [选型矩阵：什么场景用什么锁](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/4d95b5db250a9dfcd2061d7532caf98b-e47f20e1715045e9aa6f1fdfff711709.html?t=6afd52eb&sign=0aa7d2a8f1bd224d96e74c2ac90cf271aea37c7f#s10)
11. [实战工具箱](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/4d95b5db250a9dfcd2061d7532caf98b-e47f20e1715045e9aa6f1fdfff711709.html?t=6afd52eb&sign=0aa7d2a8f1bd224d96e74c2ac90cf271aea37c7f#s11)
12. [全图总结](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/4d95b5db250a9dfcd2061d7532caf98b-e47f20e1715045e9aa6f1fdfff711709.html?t=6afd52eb&sign=0aa7d2a8f1bd224d96e74c2ac90cf271aea37c7f#s12)

## 01 谁和谁在竞争 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/4d95b5db250a9dfcd2061d7532caf98b-e47f20e1715045e9aa6f1fdfff711709.html?t=6afd52eb&sign=0aa7d2a8f1bd224d96e74c2ac90cf271aea37c7f#top)

内核的并发对手盘比用户态多得多：

#### SMP 多核

N 个 CPU 同时跑内核代码，访问同一份全局数据。最经典的竞争源。

#### 中断打断

进程正改到一半的链表，硬中断/softirq 插进来也要访问它（中断篇的上下文冲突）。

#### 抢占

调度器随时可能把进程切走，半途状态被冻结（可抢占内核 CONFIG_PREEMPT）。

**💡 用户态 vs 内核态的锁**用户态 pthread_mutex 睡眠由内核兜底；内核自己得"自力更生"——且还要面对"持锁时被中断打断"这种用户态不存在的难题。所以内核锁的选型与上下文强绑定（第 10 章矩阵）。

## 02 原子操作与内存屏障 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/4d95b5db250a9dfcd2061d7532caf98b-e47f20e1715045e9aa6f1fdfff711709.html?t=6afd52eb&sign=0aa7d2a8f1bd224d96e74c2ac90cf271aea37c7f#top)

最简单的同步不需要锁——单条 CPU 指令天然不可分割：

```c
/* 原子变量：基于 LOCK 前缀指令（x86: lock add/cmpxchg）*/
atomic_t v = ATOMIC_INIT(0);
atomic_inc(&v);                    /* 计数+1，多核安全 */
if (atomic_dec_and_test(&v))       /* 减到 0 才返回 true —— 引用计数的标配 */
    release_resource();

/* CAS：比较交换，无锁算法的积木 */
int old = atomic_cmpxchg(&v, expect, new);  /* v==expect ? v=new : 返回旧值 */
```

**内存屏障（memory barrier）**：编译器和 CPU 会重排指令，多核下"写者顺序"≠"读者所见顺序"。屏障强制保序：

- `smp_wmb()`：写屏障——屏障前的写先于屏障后的写对其他核可见；
- `smp_rmb()` / `smp_mb()`：读屏障 / 全屏障；
- 典型场景：生产者"先填数据、最后置标志"，消费者"先看标志、再读数据"——两端各需一个屏障。

**⚠️ 反直觉点**x86 是强内存序（TSO），很多屏障在 x86 上是空操作（no-op），但你的代码可能在 ARM（弱序）上跑——**按规范写屏障，而不是按"x86 上测过了"**。这是并发 Bug 只在 ARM 服务器上复现的经典原因。

## 03 自旋锁：忙等的艺术 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/4d95b5db250a9dfcd2061d7532caf98b-e47f20e1715045e9aa6f1fdfff711709.html?t=6afd52eb&sign=0aa7d2a8f1bd224d96e74c2ac90cf271aea37c7f#top)

抢不到锁就原地空转（自旋），不放弃 CPU。适合**临界区极短**的场景——睡一觉再醒的开销（上下文切换 μs 级）远大于转几圈：

```c
spinlock_t lock;
spin_lock_init(&lock);

spin_lock(&lock);
/* 临界区：改一个链表头，几十纳秒 */
spin_unlock(&lock);

/* 中断可能打断本 CPU 时，必须用禁中断版本 */
unsigned long flags;
spin_lock_irqsave(&lock, flags);   /* 关中断 + 拿锁 */
/* ... */
spin_unlock_irqrestore(&lock, flags);
```

**⚠️ 为什么持自旋锁时不能睡**两个死法：①你睡了，别人自旋等你，但唤醒你的调度需要别的锁/时间——依赖环；②你睡了 CPU，想拿锁的人也只能干耗 CPU（自旋锁持有者睡眠 = 拖累整个系统）。所以：**持自旋锁期间禁睡眠**，这是与 mutex 的本质分界。

实现演进：TAS → ticket lock（排队公平）→ **qspinlock**（排队自旋于本地缓存行，多核扩展性最好，x86 默认）。

## 04 互斥锁与信号量：睡一会再抢 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/4d95b5db250a9dfcd2061d7532caf98b-e47f20e1715045e9aa6f1fdfff711709.html?t=6afd52eb&sign=0aa7d2a8f1bd224d96e74c2ac90cf271aea37c7f#top)

临界区长、或可能睡眠的场合，用会睡的锁：抢不到就挂起，锁释放时被唤醒——不浪费 CPU，代价是两次上下文切换。

|       | spinlock           | mutex         | semaphore |
|-------|--------------------|---------------|-----------|
| 等待方式  | 忙等                 | 睡眠            | 睡眠        |
| 临界区   | 极短（<1μs）        | 较长            | 较长        |
| 上下文限制 | 中断上下文可用（irqsave 版） | 仅进程上下文        | 仅进程上下文    |
| 持有者可睡 | ❌                  | ✅             | ✅         |
| 计数    | 1                  | 1（含 owner 调试） | N（资源池语义）  |

**📌 内核 mutex 的混合策略**先自旋一小会儿（乐观自旋），不行再睡——兼得两者之长。用户态的 futex（fast userspace mutex）同理：无竞争时纯用户态原子操作完成，有竞争才陷内核睡眠——pthread_mutex 的高性能根基。

## 05 读写锁与 seqlock [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/4d95b5db250a9dfcd2061d7532caf98b-e47f20e1715045e9aa6f1fdfff711709.html?t=6afd52eb&sign=0aa7d2a8f1bd224d96e74c2ac90cf271aea37c7f#top)

读多写少的数据（路由表、配置），允许多读者并行：

- **rwlock / rw_semaphore**：读者共享、写者独占。缺点：写者可能饿死（读者源源不断）→ 有 prefer-write 变体；
- **seqlock（顺序锁）**：更激进——读者不用锁，读前后各查一次序列号，**不一致就重读**（写者永不等待）。适合数据小、读频繁、偶发重读无伤的场景（jiffies、时间数据）。

```c
/* seqlock 读侧：循环直到读到一致快照 */
unsigned seq;
do {
    seq = read_seqbegin(&sl);
    x = data.a; y = data.b;
} while (read_seqretry(&sl, seq));   /* 序列号变了？重读 */
```

## 06 死锁：规则与检测 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/4d95b5db250a9dfcd2061d7532caf98b-e47f20e1715045e9aa6f1fdfff711709.html?t=6afd52eb&sign=0aa7d2a8f1bd224d96e74c2ac90cf271aea37c7f#top)

死锁四条件（互斥、持有等待、不可剥夺、循环等待）在内核里花样繁多：

- **AB-BA 死锁**：CPU0 先锁 A 再锁 B，CPU1 先锁 B 再锁 A。规则：**全内核统一加锁顺序（锁层次）**；
- **自死锁**：非递归锁被同一线程拿两次；
- **中断反噬死锁**：进程持 spinlock 时被本核中断打断，ISR 里又抢同一把锁——必须用 `spin_lock_irqsave` 让中断"不许插队"。

**💡 lockdep：内核的锁体检仪**CONFIG_PROVE_LOCKING 开启后，内核实时记录所有锁的获取顺序历史图，**预测**潜在死锁（哪怕这次没发生）并当场告警。开发内核模块必开；用户态对应的有 ThreadSanitizer。

## 07 per-CPU：最好的锁是没有锁 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/4d95b5db250a9dfcd2061d7532caf98b-e47f20e1715045e9aa6f1fdfff711709.html?t=6afd52eb&sign=0aa7d2a8f1bd224d96e74c2ac90cf271aea37c7f#top)

比优化锁更狠的思路：**让竞争根本不发生**——每个 CPU 一份独立副本，只动自己那份：

```c
DEFINE_PER_CPU(int, my_counter);

this_cpu_inc(my_counter);        /* 本核计数+1：零锁零竞争 */

/* 汇总时才加锁遍历各核 */
int total = 0;
for_each_possible_cpu(cpu)
    total += per_cpu(my_counter, cpu);
```

内核无处不在：`per_cpu 变量`（统计计数）、每 CPU 运行队列（调度器篇）、每 CPU 页缓存快照、SLUB 的本地 freelist（内存管理篇）。代价：占内存（核数倍）、汇总要遍历——**写多读少的统计场景完美契合**。

## 08 RCU：读侧零开销 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/4d95b5db250a9dfcd2061d7532caf98b-e47f20e1715045e9aa6f1fdfff711709.html?t=6afd52eb&sign=0aa7d2a8f1bd224d96e74c2ac90cf271aea37c7f#top)

内核大量数据结构是"读爆炸多、写很少"（路由表、dentry 树、模块列表）。加锁再便宜也是开销——RCU（Read-Copy-Update）直接让**读侧零锁零原子零内存屏障**：

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">读者（无限并发，零开销）rcu_read_lock(); /* 禁抢占而已 */p = rcu_dereference(ptr);rcu_read_unlock();写者（复制-修改-换指针）new = copy(old); modify(new);rcu_assign_pointer(ptr, new);旧副本不急着删</div>
<div class="dg-down">↓</div>
<div class="dg-node">等宽限期宽限期（grace period）：等所有"存量读者"都离开读者要么还在读旧副本（安全，它看得见），要么已退出且之后只会看到新副本宽限期过后</div>
<div class="dg-down">↓</div>
<div class="dg-node">旧副本再无人引用</div>
<div class="dg-down">↓</div>
<div class="dg-node">call_rcu() 安全释放内存代价：写者要复制 + 等待；读者无感知 —— 读多写少的终极答案</div>
</div>
</div>

图 8-1：RCU 三幕剧——读者直读、写者换指针、宽限期后回收

安全性证明的核心：**写者不删数据，只换指针**。拿到旧指针的读者依然安全（旧对象还在）；新读者通过新指针看到新数据。"删除"被推迟到确定无人再持有旧指针的时刻。

## 09 RCU 实践：宽限期 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/4d95b5db250a9dfcd2061d7532caf98b-e47f20e1715045e9aa6f1fdfff711709.html?t=6afd52eb&sign=0aa7d2a8f1bd224d96e74c2ac90cf271aea37c7f#top)

```c
/* 同步等待：阻塞到宽限期结束（进程上下文专用）*/
synchronize_rcu();          /* 之后旧数据确定无读者 */
kfree(old);

/* 异步回收：不阻塞，回调在宽限期后由 RCU 线程执行 */
call_rcu(&old->rcu_head, my_free_callback);

/* 可睡眠读者的变体：SRCU（读者临界区里可以睡）*/
int idx = srcu_read_lock(&ss);
/* ... 可能睡眠的操作 ... */
srcu_read_unlock(&ss, idx);
```

- **何时用 RCU**：读远多于写、数据能以"整体替换"方式更新、读者不能忍受锁开销（网络包路径、dentry 查找）；
- **何时不该**：读写各半（复制成本大于收益）、数据无法原子替换；
- 内核日常：路由表、fd 表、dentry、模块链表、NAPI、selinux 状态——`git grep rcu_dereference | wc -l` 数以万计。

## 10 选型矩阵：什么场景用什么锁 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/4d95b5db250a9dfcd2061d7532caf98b-e47f20e1715045e9aa6f1fdfff711709.html?t=6afd52eb&sign=0aa7d2a8f1bd224d96e74c2ac90cf271aea37c7f#top)

| 场景          | 推荐                  | 理由             |
|-------------|---------------------|----------------|
| 计数器、标志位     | atomic / per-CPU 变量 | 无锁化，成本最低       |
| 中断会访问的短临界区  | spin_lock_irqsave   | 禁中断防反噬死锁       |
| 进程上下文、临界区较长 | mutex               | 睡眠等待不烧 CPU     |
| 读多写少的共享结构   | rwlock / RCU        | 读者并行；极致性能用 RCU |
| 读多、数据小、容忍重读 | seqlock             | 写者零阻塞          |
| 读者需睡眠       | rw_semaphore / SRCU | 睡眠版读写保护        |
| 每核独立的统计     | per-CPU             | 根本不给竞争机会       |

**📌 衔接中断篇**中断上下文（ISR/softirq/tasklet）只能用：原子操作、自旋锁（irqsave 版）、RCU 读者——**一切会睡眠的同步原语都禁止**。这张矩阵是内核模块开发的第一道安全门。

## 11 实战工具箱 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/4d95b5db250a9dfcd2061d7532caf98b-e47f20e1715045e9aa6f1fdfff711709.html?t=6afd52eb&sign=0aa7d2a8f1bd224d96e74c2ac90cf271aea37c7f#top)

| 工具                            | 用途                              |
|-------------------------------|---------------------------------|
| lockdep（CONFIG_PROVE_LOCKING） | 死锁预测：锁顺序图 + 中断上下文违规即时告警         |
| `perf lock record/report`     | 锁竞争画像：哪把锁争得最凶、平均/最长等待           |
| `/proc/lock_stat`             | CONFIG_LOCK_STAT：各锁的持有/等待时间统计   |
| `perf c2c`                    | 伪共享检测：定位多核互踩同一 cache 行的变量       |
| hung_task / soft lockup 检测    | 内核看门狗：报告长时间持锁不自旋推进的任务           |
| RCU stall warning             | 宽限期超时告警（某读者卡死在 rcu_read_lock 里） |

**💡 用户态映射**pthread_mutex=futex（无竞争纯用户态）、pthread_rwlock、std::atomic、thread sanitizer。读内核锁的设计再回看用户态锁，会突然看懂它们"为什么这么设计"。

## 12 全图总结 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/4d95b5db250a9dfcd2061d7532caf98b-e47f20e1715045e9aa6f1fdfff711709.html?t=6afd52eb&sign=0aa7d2a8f1bd224d96e74c2ac90cf271aea37c7f#top)

目标：保护共享数据 —— 但更好的做法是消灭共享自旋锁忙等 · 临界区极短 · 可用于中断互斥锁 / 信号量睡眠 · 临界区长 · 仅进程上下文读写系：rwlock/seqlock读并行 · 读多写少per-CPU：每核一份副本统计场景 · 零竞争 · 汇总时遍历RCU：读零锁 · 写复制换指针宽限期后回收 · 内核读路径的基石阶梯：能不用锁 → 用 per-CPU → 用原子 → 读写锁 → RCU → 普通锁，成本逐级上升

图 12-1：同步原语全景与选择阶梯

### 一句话记忆

- **选锁先看上下文**：中断里只能自旋/原子/RCU 读，能睡的场合才轮到 mutex；
- **自旋锁禁睡**：持有者睡觉 = 全系统陪它干耗；
- **禁中断版本**：数据被中断共享时，用 irqsave 防止"中断反噬死锁"；
- **per-CPU**：最高级的同步是不同步——每核一份，汇总再说；
- **RCU**：写者换指针不删数据，读者永远安全，宽限期后回收——读多写少的终极答案；
- **lockdep**：让死锁在测试阶段就现形，而不是在生产环境 3 点钟。
{% endraw %}
