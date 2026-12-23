---
title: "Linux 内存管理详解教程"
date: 2026-12-23 08:33:00 +0800
layout: post
toc: true
description: "从进程视角的虚拟地址空间，到内核的页表映射、伙伴系统、Slab 分配器、页回收与交换，再到 OOM Killer —— 一篇讲透 Linux 内存管理的完整脉络。"
categories: [Linux]
tags: [Knowledge, Linux]
permalink: /kb/linux/linux-memory-management/
---
{% raw %}

# Linux 内存管理详解教程

从进程视角的虚拟地址空间，到内核的页表映射、伙伴系统、Slab 分配器、页回收与交换，再到 OOM Killer —— 一篇讲透 Linux 内存管理的完整脉络。

## 📑 目录

01. [为什么需要内存管理](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/304ecc968177475600190162283e6552-51640fdf816c4a3587fa53a03050134a.html?t=6afd48df&sign=c0434af6957c4328de56a11fd025712a89e791bd#s1)
02. [虚拟地址空间（进程视角）](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/304ecc968177475600190162283e6552-51640fdf816c4a3587fa53a03050134a.html?t=6afd48df&sign=c0434af6957c4328de56a11fd025712a89e791bd#s2)

03. [虚拟内存 → 物理内存：页表与 MMU](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/304ecc968177475600190162283e6552-51640fdf816c4a3587fa53a03050134a.html?t=6afd48df&sign=c0434af6957c4328de56a11fd025712a89e791bd#s3)
04. [物理内存的组织：节点、区、页框](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/304ecc968177475600190162283e6552-51640fdf816c4a3587fa53a03050134a.html?t=6afd48df&sign=c0434af6957c4328de56a11fd025712a89e791bd#s4)
05. [伙伴系统（Buddy System）](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/304ecc968177475600190162283e6552-51640fdf816c4a3587fa53a03050134a.html?t=6afd48df&sign=c0434af6957c4328de56a11fd025712a89e791bd#s5)
06. [Slab / SLUB 分配器](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/304ecc968177475600190162283e6552-51640fdf816c4a3587fa53a03050134a.html?t=6afd48df&sign=c0434af6957c4328de56a11fd025712a89e791bd#s6)

07. [缺页异常（Page Fault）](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/304ecc968177475600190162283e6552-51640fdf816c4a3587fa53a03050134a.html?t=6afd48df&sign=c0434af6957c4328de56a11fd025712a89e791bd#s7)
08. [页缓存 Page Cache 与 mmap](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/304ecc968177475600190162283e6552-51640fdf816c4a3587fa53a03050134a.html?t=6afd48df&sign=c0434af6957c4328de56a11fd025712a89e791bd#s8)

09. [内存回收、Swap 与 kswapd](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/304ecc968177475600190162283e6552-51640fdf816c4a3587fa53a03050134a.html?t=6afd48df&sign=c0434af6957c4328de56a11fd025712a89e791bd#s9)
10. [OOM Killer](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/304ecc968177475600190162283e6552-51640fdf816c4a3587fa53a03050134a.html?t=6afd48df&sign=c0434af6957c4328de56a11fd025712a89e791bd#s10)
11. [大页（HugePages）与 THP](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/304ecc968177475600190162283e6552-51640fdf816c4a3587fa53a03050134a.html?t=6afd48df&sign=c0434af6957c4328de56a11fd025712a89e791bd#s11)
12. [实战：观测内存的常用工具](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/304ecc968177475600190162283e6552-51640fdf816c4a3587fa53a03050134a.html?t=6afd48df&sign=c0434af6957c4328de56a11fd025712a89e791bd#s12)

## 01 为什么需要内存管理 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/304ecc968177475600190162283e6552-51640fdf816c4a3587fa53a03050134a.html?t=6afd48df&sign=c0434af6957c4328de56a11fd025712a89e791bd#top)

在早期操作系统中，进程直接使用物理内存。这带来三个致命问题：

#### 地址冲突

两个进程可能使用同一物理地址，互相踩踏数据。

#### 内存碎片

进程频繁申请释放，物理内存被切割得支离破碎，大块申请失败。

#### 无隔离

任何进程都能读写任意物理地址，一个进程的 Bug 可以摧毁整个系统。

Linux 用**虚拟内存（Virtual Memory）**机制一次性解决这些问题，它带来四大收益：

- **隔离与保护**：每个进程拥有独立的虚拟地址空间，互不可见、无法越界。
- **按需分配**：虚拟地址可以先"预订"，真正访问时才分配物理页（惰性分配）。
- **超额使用**：物理内存 + Swap 可以大于实际物理内存，冷数据可换出到磁盘。
- **共享内存**：多个进程的虚拟页可映射到同一物理页（如共享库、shm）。

**💡 核心思想**在进程和物理内存之间加一层"地址翻译"：进程看到的是连续的虚拟地址，内核与 MMU 负责把它翻译成任意位置的物理地址。翻译规则由页表定义。

## 02 虚拟地址空间（进程视角）[↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/304ecc968177475600190162283e6552-51640fdf816c4a3587fa53a03050134a.html?t=6afd48df&sign=c0434af6957c4328de56a11fd025712a89e791bd#top)

在 64 位系统上，每个进程拥有一个巨大的虚拟地址空间（x86-64 理论上 264，实际 Linux 通常只用 48 位，即 256TB），并被划分为**用户空间**和**内核空间**两部分。

图 2-1：64 位 Linux 进程虚拟地址空间典型布局（自低地址向高地址）

### 描述这片空间的机制：VMA

内核并不为每个虚拟地址建表，而是用 **VMA（vm_area_struct，虚拟内存区域）**来管理：一段地址连续、访问权限相同的区域作为一个 VMA，记录它的起止地址、权限（rwx）、映射文件或匿名等属性。可通过 `/proc/<pid>/maps` 查看：

```bash
$ cat /proc/self/maps

# 地址范围           权限  偏移       设备  inode   映射对象

00400000-0040b000 r--p 00000000 08:01 12345   /usr/bin/cat      # 代码段(只读)
0040b000-0040f000 rw-p 0000b000 08:01 12345   /usr/bin/cat      # 数据段
7f2a4c000000-7f2a4c021000 rw-p 00000000 00:00 0       # 匿名映射
7ffd9a5a1000-7ffd9a5c2000 rw-p 00000000 00:00 0       [stack]           # 栈
```

**📌 关键点**虚拟地址空间只是一个"地址账本"，分配时不消耗任何物理内存。真正消耗物理内存的是**缺页时**的物理页分配。所以 `malloc(1GB)` 成功不代表真的有 1GB 可用。

## 03 虚拟内存 → 物理内存：页表与 MMU[↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/304ecc968177475600190162283e6552-51640fdf816c4a3587fa53a03050134a.html?t=6afd48df&sign=c0434af6957c4328de56a11fd025712a89e791bd#top)

虚拟地址到物理地址的翻译以**页（Page）**为单位进行。x86-64 默认页大小为 **4KB**。负责翻译的硬件是 **MMU（内存管理单元）**，它查的表就是**页表（Page Table）**。

### 多级页表

如果用单级页表，映射 256TB 空间需要天文数字的表项。Linux 采用**多级页表**（x86-64 常规配置为 4 级，最新硬件支持 5 级），只有实际使用到的分支才分配页表，大幅节省内存。

一个 48 位虚拟地址被切分为 4 个索引 + 页内偏移：

图 3-1：x86-64 四级页表的地址切分与翻译过程

### TLB：翻译结果的缓存

一次访存要查 4 次页表，代价太高。CPU 用 **TLB（Translation Lookaside Buffer）**缓存最近用过的"虚拟页号 → 物理页号"映射。TLB 命中时翻译零成本；进程切换时需刷新（或依赖 PCID/ASID 标记避免刷新）。

### PTE 中的关键权限位

| 位     | 名称              | 作用                                         |
|-------|-----------------|--------------------------------------------|
| `P`   | Present         | 该页是否在物理内存中。为 0 时访问触发缺页异常（页可能在 Swap 中或尚未分配） |
| `R/W` | Writable        | 读写权限。向只读页写入触发缺页（如 COW、写 text 段）            |
| `U/S` | User/Supervisor | 用户态/内核态权限，防止用户程序访问内核内存                     |
| `A`   | Accessed        | 被访问过置 1，回收算法用它判断页是否活跃                      |
| `D`   | Dirty           | 被写过置 1，回收时脏页需先写回                           |
| `NX`  | No-Execute      | 禁止执行，用于数据页，防缓冲区溢出攻击                        |

## 04 物理内存的组织：节点、区、页框[↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/304ecc968177475600190162283e6552-51640fdf816c4a3587fa53a03050134a.html?t=6afd48df&sign=c0434af6957c4328de56a11fd025712a89e791bd#top)

视角切换到物理内存侧，内核用三层结构管理物理内存：

图 4-1：物理内存的 NUMA 节点与 Zone 层级

- **Node（pg_data_t）**：NUMA 架构下每个 CPU 插槽的本地内存为一个节点。UMA 单核机器只有一个 node 0。
- **Zone**：节点内按地址范围/用途划分。x86-64 上主要是 `ZONE_DMA`、`ZONE_DMA32`、`ZONE_NORMAL`（32 位系统还有 `ZONE_HIGHMEM`）。
- **Page（页框，struct page）**：物理内存管理的最小单位（4KB）。每个物理页框对应一个 `struct page`，用 `mem_map` 数组（flmem）统一管理。

**📌 两种页的划分**内核把页分为**匿名页**（进程堆、栈等，无文件背景，回收时只能 Swap）和**页缓存页**（有文件背景，回收时可写回文件或直接丢弃）——这个区别直接决定回收策略。

## 05 伙伴系统（Buddy System）[↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/304ecc968177475600190162283e6552-51640fdf816c4a3587fa53a03050134a.html?t=6afd48df&sign=c0434af6957c4328de56a11fd025712a89e791bd#top)

伙伴系统是 Linux 管理**物理页框**分配的核心算法，以 **2 的幂次**（页数为 1、2、4、8 … 1024）为单位分配连续物理页，对应内核接口：

```c
/* 分配 2^order 个连续物理页，返回第一个页的 struct page* */
struct page *alloc_pages(gfp_t gfp_mask, unsigned int order);
/* 返回虚拟地址（内核直接映射区） */
unsigned long __get_free_pages(gfp_t gfp_mask, unsigned int order);
```

### 工作原理示例：申请 1 页，但 free_list[0] 为空

1. 查找 order=0 链表 → 空；
2. 向上找 order=1 链表 → 有一块 2 页的（地址 0x1000）；**把它劈成两半**：0x1000 和 0x1001，这对"伙伴"互为备份；
3. 一半（0x1000）交给申请者，另一半（0x1001）挂回 order=0 链表。

释放时反向操作：如果释放的页的"伙伴"（地址只差一位的相邻块）也是空闲的，就**合并**成更大的块，逐级向上，尽量消除碎片。

图 5-1：伙伴系统的合并过程

**⚠️ 局限**伙伴系统最小分配单位是**一整页（4KB）**。内核中大量的小对象（如 inode、task_struct）如果直接用它，一个 4KB 页只放一个对象会浪费严重。这就轮到 Slab 分配器出场。

## 06 Slab / SLUB 分配器[↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/304ecc968177475600190162283e6552-51640fdf816c4a3587fa53a03050134a.html?t=6afd48df&sign=c0434af6957c4328de56a11fd025712a89e791bd#top)

Slab 分配器建立在伙伴系统之上，把一个物理页切割成**等大小的对象**来分配，是内核的"malloc"。它按对象类型建立**缓存（kmem_cache）**，例如 `task_struct`、`mm_struct`、inode、dentry 各有专属缓存。

图 6-1：Slab 缓存由多个 Slab（页）组成，每页切分为等大小对象

- **分配优先级**：本地 CPU 的 freelist（无锁、快）→ 部分空闲的 Slab → 全空闲 Slab → 向伙伴系统要新页。
- **对象着色（coloring）**：调整对象起始偏移，让不同 Slab 的对象落在不同 CPU cache 行，减少伪共享。
- **构造/析构复用**：释放的对象不真正销毁，只清引用，下次分配可快速"复活"，并保留 CPU cache 热度。

Linux 2.6.23 之后默认实现为 **SLUB**（简化版 Slab，去掉队列，更省内存、多核扩展性更好）。
用户接口：

```c
struct kmem_cache *cachep;
/* 创建对象缓存 */
cachep = kmem_cache_create("my_obj", sizeof(struct my_obj), 0,
                           SLAB_HWCACHE_ALIGN, NULL);
struct my_obj *obj = kmem_cache_alloc(cachep, GFP_KERNEL);  /* 分配 */
kmem_cache_free(cachep, obj);                                /* 释放 */

/* 通用小块：kmalloc 背后是按大小分档的通用缓存 */
void *p = kmalloc(128, GFP_KERNEL);   /* 命中 kmalloc-128 缓存 */
kfree(p);
```

## 07 缺页异常（Page Fault）[↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/304ecc968177475600190162283e6552-51640fdf816c4a3587fa53a03050134a.html?t=6afd48df&sign=c0434af6957c4328de56a11fd025712a89e791bd#top)

虚拟内存的"惰性分配"全靠缺页异常驱动。当 CPU 访问的页在页表中无有效映射（P 位=0）或权限不符时，MMU 触发异常，陷入内核的 `do_page_fault()`。

### 缺页的三种类型

| 类型             | 触发场景                                       | 开销          |
|----------------|--------------------------------------------|-------------|
| **次缺页（Minor）** | 页已在 Page Cache 中（如共享库被其他进程加载过）、COW 复制、零页映射 | 低，无需磁盘 I/O  |
| **主缺页（Major）** | 页在 Swap 中或从未读入，必须从磁盘读取（Swap In / 文件读）      | 高，毫秒级磁盘 I/O |
| **无效缺页**       | 访问非法地址（野指针、越界），内核查不到合法 VMA → 发送 `SIGSEGV`  | 直接杀死进程      |

### 一次典型的 malloc 后首次写入流程

1. `malloc(4KB)` → glibc 扩展堆（brk），仅修改 VMA，不分配物理页，返回地址；
2. 程序写入该地址 → MMU 查页表发现 P=0 → 触发缺页异常；
3. 内核检查：地址落在合法的匿名 VMA 内 → 属于匿名缺页；
4. 先尝试映射**零页**（只读共享的清零页，省内存）；发现是**写**操作 → COW：分配新物理页、清零、填 PTE（置 RW）；
5. 更新 TLB，返回用户态重新执行那条写指令 —— 程序毫无感知。

**💡 验证方法**用 `ps -o min_flt,maj_flt -p <pid>` 或 `perf stat -e page-faults ./prog` 观察进程缺页次数；主缺页多说明内存压力大或文件访问模式不友好。

## 08 页缓存 Page Cache 与 mmap[↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/304ecc968177475600190162283e6552-51640fdf816c4a3587fa53a03050134a.html?t=6afd48df&sign=c0434af6957c4328de56a11fd025712a89e791bd#top)

Linux 会把磁盘文件的内容缓存在空闲物理内存中（**Page Cache**），读写文件都先经过这层缓存，重复访问直接命中内存，速度提升几个数量级。Page Cache 也是"内存用满才是好"这一 Linux 哲学的体现——空闲内存被拿来做缓存，需要时立刻可回收。

```bash

# 观察 cached 列：这就是 Page Cache 占用量

$ free -h
               total   used   free   shared  buff/cache   available
Mem:            31Gi  8.2Gi  2.1Gi   412Mi      21Gi        22Gi
Swap:          8.0Gi     0B  8.0Gi
```

### 两种文件访问路径对比

|      | read / write 系统调用                  | mmap 内存映射                            |
|------|------------------------------------|--------------------------------------|
| 数据路径 | 磁盘 → Page Cache → **用户缓冲区拷贝** → 应用 | 磁盘 → Page Cache → **用户态直接映射访问**（零拷贝） |
| 适用场景 | 顺序读写、小文件、通用                        | 随机访问大文件、共享内存、加载数据库/可执行文件             |
| 一致性  | 简单直观                               | 多进程共享需自行同步；写回由内核管理（msync）            |

```c
/* mmap：把文件映射进进程地址空间 */
void *addr = mmap(NULL, file_size,
                  PROT_READ | PROT_WRITE,   /* 保护和打开模式要匹配 */
                  MAP_SHARED,               /* PRIVATE 则为 COW 私有映射 */
                  fd, 0);
/* 之后像访问普通内存一样访问文件内容，首次访问触发缺页从磁盘调入 */
munmap(addr, file_size);
```

**📌 一致性小知识**mmap 写的是 Page Cache，内核会在合适时机（pdflush/回写线程、30 秒默认间隔）异步刷盘；调用 `msync(MS_SYNC)` 或 `fsync(fd)` 可强制落盘。

## 09 内存回收、Swap 与 kswapd[↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/304ecc968177475600190162283e6552-51640fdf816c4a3587fa53a03050134a.html?t=6afd48df&sign=c0434af6957c4328de56a11fd025712a89e791bd#top)

物理内存终究有限。当空闲内存不足时，内核启动**页面回收（Reclaim）**，核心算法是改进的 **LRU（最近最少使用）**。

### 双链表 LRU：active 与 inactive

每个 Zone/Node 维护两组链表，各有匿名页和文件页两个维度：

- **active list**：最近被访问过的页；**inactive list**：最近没被访问的页，是回收的候选。
- 页被访问（缺页、通过 PTE 的 A 位检测）时在两链间"晋升"；长期不动则"降级"进入 inactive，最后被回收。

图 9-1：active / inactive 双链表与页的晋升、降级、回收出口

### 回收的三种触发方式

- **kswapd 后台回收**：空闲水位低于 `low` 时唤醒后台内核线程 kswapd，慢慢回收到 `high` 水位，对应用透明。
- **直接回收（direct reclaim）**：分配时内存已低于 `min` 水位，分配者自己同步做回收——这是造成**内存压力卡顿**的主要原因。
- **zone watermark 算法**：`min / low / high` 三条水位线由 `/proc/sys/vm/min_free_kbytes` 等参数控制。

### Swap 的角色

匿名页没有文件背景，回收时必须写入 **Swap 分区/文件**（换出 swap out），再次访问时换回（swap in）。虽然磁盘慢，但 Swap 换出的是"冷"匿名页，能腾出物理内存给热数据，**适度的 Swap 反而提升整体吞吐**。

| 参数（/proc/sys/vm/）    | 默认值 | 含义                                    |
|----------------------|-----|---------------------------------------|
| `swappiness`         | 60  | 回收时匿名页(Swap)与文件页的权衡，0~200，越大越积极用 Swap |
| `dirty_ratio`        | 20  | 脏页占总内存百分比上限，超过则同步阻塞写回                 |
| `vfs_cache_pressure` | 100 | 回收 inode/dentry 缓存的倾向，越大越激进           |

## 10 OOM Killer[↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/304ecc968177475600190162283e6552-51640fdf816c4a3587fa53a03050134a.html?t=6afd48df&sign=c0434af6957c4328de56a11fd025712a89e791bd#top)

当回收 + Swap 都救不了系统（连 Swap 也耗尽），内核启动最后手段：**Out-Of-Memory Killer**。它按 **badness 评分**挑出一个进程强制杀死，释放内存保住系统。

### 评分机制

- 基础分 = 进程占用的 RSS + Swap + 页表内存；
- 乘以 `oom_score_adj` 权重：范围 `-1000`（永不杀）到 `+1000`（优先杀）。设为 `-1000` 的进程被豁免。

```bash

# 查看进程 OOM 评分（越低越安全）

$ cat /proc/<pid>/oom_score
$ cat /proc/<pid>/oom_score_adj

# 保护关键进程（如数据库），root 执行：

$ echo -1000 > /proc/<pid>/oom_score_adj

# 查看内核 OOM 杀手日志

$ dmesg | grep -i "out of memory"
```

**⚠️ 实践建议**容器/守护进程部署时，合理设置 `oom_score_adj` 或 cgroup 的 `memory.max`，让 OOM Killer "杀对人"；另一个思路是配置 `vm.overcommit_memory=2` 禁止内存超额承诺，在 malloc 阶段就拒绝不合理的申请。

## 11 大页（HugePages）与 THP[↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/304ecc968177475600190162283e6552-51640fdf816c4a3587fa53a03050134a.html?t=6afd48df&sign=c0434af6957c4328de56a11fd025712a89e791bd#top)

4KB 页在大内存场景下开销明显：256GB 内存 → 6700 万个页表项，TLB 覆盖率低、缺页频繁。解决方案是**大页**（x86-64 上 2MB 或 1GB），同样的 TLB 条目能覆盖成百上千倍的内存。

#### 静态大页 hugetlbfs

启动时预留，专用文件系统挂载，分配后不参与回收。适合数据库（Oracle、Redis 显式支持）。
`sysctl vm.nr_hugepages=1024`

#### 透明大页 THP

内核自动把连续的 4KB 匿名页合并为 2MB 大页，应用无感。缺点是合并/拆分可能引入延迟毛刺——**低延迟服务（如 Redis 官方）通常建议关闭**。

```bash

# 查看与调整 THP 模式

$ cat /sys/kernel/mm/transparent_hugepage/enabled
always [madvise] never
$ echo never > /sys/kernel/mm/transparent_hugepage/enabled   # 关闭 THP

# 观察进程大页使用情况

$ grep -i huge /proc/meminfo
AnonHugePages:    204800 kB
HugePages_Total:    1024
```

## 12 实战：观测内存的常用工具[↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/304ecc968177475600190162283e6552-51640fdf816c4a3587fa53a03050134a.html?t=6afd48df&sign=c0434af6957c4328de56a11fd025712a89e791bd#top)

### 关键概念：free 输出怎么看

`free -h` 中**不必恐慌 cached/buff/cache 大**——那是 Page Cache，随时可让出。判断内存是否紧张要看 `available` 列：它估算"不发生 Swap 的前提下还能给应用多少内存"。

| 工具                 | 用途                                              |
|--------------------|-------------------------------------------------|
| `free -h`          | 总览：总量、已用、Page Cache、available、Swap 使用           |
| `vmstat 1`         | 动态：si/so（Swap 进出速率）、bi/bo、缺页率，si/so 持续非零 = 内存不足 |
| `top / htop`       | 进程级 RSS（常驻内存）、VIRT（虚拟）、SHR（共享）                  |
| `psmem / smem`     | 按进程统计内存，smem 能计算去重后的 PSS（容器场景更准）                |
| `pmap -x <pid>`    | 进程地址空间明细：每段 VMA 的大小、RSS、映射对象                    |
| `/proc/meminfo`    | 内存的全量细分：Slab、AnonPages、Cached、Dirty 等           |
| `slabtop`          | 实时查看内核 Slab 缓存占用（dentry/inode 异常增长时排查）          |
| `numastat / lscpu` | NUMA 节点内存分布与本地/远端访问命中                           |

### 内存泄露排查思路

1. `free`/`vmstat` 确认可用内存在持续下降、Swap 开始增长；
2. `top` 按 RES 排序找到嫌疑进程；
3. `pmap -x` 看泄漏的地址段是匿名（堆）还是 mmap；
4. 用户态用 **Valgrind** / **AddressSanitizer**（ASan）定位未释放的分配点；
5. 内核态（Slab 异常）用 `slabtop` + `/proc/slabinfo` 定位哪个 kmem_cache 在膨胀。

### 常用 sysctl 调优速查

```bash

# 降低对 Swap 的倾向（数据库类常用）

vm.swappiness = 10

# 禁止内存超额承诺（更早暴露问题，牺牲灵活性）

vm.overcommit_memory = 2
vm.overcommit_ratio = 80

# 提高预读与脏页回写节奏（减少直接回收时的突发 I/O）

vm.dirty_background_bytes = 268435456   # 256MB

# 数据库服务器预分配静态大页

vm.nr_hugepages = 4096
vm.hugetlb_shm_group = 1001
```

## 📌全图总结：Linux 内存管理全景

图 12-1：Linux 内存管理全景——用户虚拟地址空间 → MMU/页表翻译 → 内核分配器 → 物理内存

### 一句话记忆每层

- **虚拟内存**：给每个进程一个"假装拥有全部内存"的谎言；
- **页表 + MMU + TLB**：让谎言以 4KB 为单位落地成真的硬件翻译；
- **伙伴系统**：物理页的批发商，只做 2 的幂次的大生意；
- **Slab/SLUB**：物理页的零售商，把 4KB 切成小对象卖给内核；
- **Page Cache**：拿空闲内存当磁盘缓存，"免费的"性能；
- **回收 + Swap**：内存紧张时的腾挪术，热留冷走；
- **OOM Killer**：一切手段失效后的"断臂求生"。
{% endraw %}
