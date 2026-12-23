---
title: "Linux I/O 栈与零拷贝：从 read 到 io_uring"
date: 2026-12-23 08:32:00 +0800
layout: post
toc: true
description: "上一篇的 read 全路径只是起点。本篇回答两个贯穿高性能服务器设计的问题：数据为什么被拷贝了四次？等待 I/O 的一万种姿势里哪种最高效？从传统 read/write 一路演进到…"
categories: [Linux]
tags: [Knowledge, Linux]
permalink: /kb/linux/linux-io-stack-zerocopy-iouring/
---
{% raw %}

# Linux I/O 栈与零拷贝：从 read 到 io_uring

上一篇的 read() 全路径只是起点。本篇回答两个贯穿高性能服务器设计的问题：**数据为什么被拷贝了四次？等待 I/O 的一万种姿势里哪种最高效？**从传统 read/write 一路演进到 epoll，再到终结系统调用开销的 io_uring。

## 📑 目录

01. [I/O 的两个原罪：拷贝与等待](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e78861820094978555d0616516931e87-32f6ae25f149440c9b989e49797aa439.html?t=6afd51b3&sign=8e559d5989ffe53dca8c5c31e39f3bdd8265a3a4#s1)
02. [传统 read+write：四次拷贝的账单](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e78861820094978555d0616516931e87-32f6ae25f149440c9b989e49797aa439.html?t=6afd51b3&sign=8e559d5989ffe53dca8c5c31e39f3bdd8265a3a4#s2)
03. [缓冲 I/O vs Direct I/O](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e78861820094978555d0616516931e87-32f6ae25f149440c9b989e49797aa439.html?t=6afd51b3&sign=8e559d5989ffe53dca8c5c31e39f3bdd8265a3a4#s3)

04. [零拷贝三剑客：mmap / sendfile / splice](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e78861820094978555d0616516931e87-32f6ae25f149440c9b989e49797aa439.html?t=6afd51b3&sign=8e559d5989ffe53dca8c5c31e39f3bdd8265a3a4#s4)
05. [真正的零拷贝：DMA gather](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e78861820094978555d0616516931e87-32f6ae25f149440c9b989e49797aa439.html?t=6afd51b3&sign=8e559d5989ffe53dca8c5c31e39f3bdd8265a3a4#s5)
06. [五种 I/O 模型](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e78861820094978555d0616516931e87-32f6ae25f149440c9b989e49797aa439.html?t=6afd51b3&sign=8e559d5989ffe53dca8c5c31e39f3bdd8265a3a4#s6)
07. [epoll 深入：为什么吊打 select](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e78861820094978555d0616516931e87-32f6ae25f149440c9b989e49797aa439.html?t=6afd51b3&sign=8e559d5989ffe53dca8c5c31e39f3bdd8265a3a4#s7)

08. [io_uring：异步 I/O 的终局](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e78861820094978555d0616516931e87-32f6ae25f149440c9b989e49797aa439.html?t=6afd51b3&sign=8e559d5989ffe53dca8c5c31e39f3bdd8265a3a4#s8)
09. [io_uring 进阶：SQPOLL 与零拷贝](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e78861820094978555d0616516931e87-32f6ae25f149440c9b989e49797aa439.html?t=6afd51b3&sign=8e559d5989ffe53dca8c5c31e39f3bdd8265a3a4#s9)

10. [实战工具箱](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e78861820094978555d0616516931e87-32f6ae25f149440c9b989e49797aa439.html?t=6afd51b3&sign=8e559d5989ffe53dca8c5c31e39f3bdd8265a3a4#s10)
11. [选型决策与陷阱](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e78861820094978555d0616516931e87-32f6ae25f149440c9b989e49797aa439.html?t=6afd51b3&sign=8e559d5989ffe53dca8c5c31e39f3bdd8265a3a4#s11)
12. [全图总结](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e78861820094978555d0616516931e87-32f6ae25f149440c9b989e49797aa439.html?t=6afd51b3&sign=8e559d5989ffe53dca8c5c31e39f3bdd8265a3a4#s12)

## 01 I/O 的两个原罪：拷贝与等待 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e78861820094978555d0616516931e87-32f6ae25f149440c9b989e49797aa439.html?t=6afd51b3&sign=8e559d5989ffe53dca8c5c31e39f3bdd8265a3a4#top)

所有 I/O 优化史，就是一部与两件事斗争的历史：

#### 拷贝（copy）

数据在磁盘 → 内核缓冲 → 用户缓冲 → socket 缓冲 → 网卡之间反复搬家。每次拷贝耗 CPU、污染缓存。零拷贝运动就是消灭它。

#### 等待（wait）

磁盘/网络比 CPU 慢 5~7 个数量级。进程怎么等（阻塞？轮询？事件回调？）决定了并发能力。多路复用和异步 I/O 就是优化它。

**📌 一个量级感受**内存随机访问 ~100ns，SSD ~100μs（千倍），HDD 寻道 ~10ms（十万倍），跨机房网络 ~50ms（五十万倍）。所以：能少一次拷贝就少一次，能不阻塞就不阻塞。

## 02 传统 read+write：四次拷贝的账单 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e78861820094978555d0616516931e87-32f6ae25f149440c9b989e49797aa439.html?t=6afd51b3&sign=8e559d5989ffe53dca8c5c31e39f3bdd8265a3a4#top)

最朴素的"把文件发给网络"写法：`read(file, buf); write(sock, buf)`。它背后的完整数据路径：

磁盘磁盘 / 网卡 (DMA)内核空间Page Cachesocket 缓冲区用户空间应用缓冲区 buf① DMA② CPU 拷贝③ CPU 拷贝④ DMA→ 发往网络read() 阶段：用户态→内核态切换 · 若无缓存则阻塞等磁盘 · ① DMA 到 Page Cache · ② 拷到 bufwrite() 阶段：内核态切换 · ③ buf 拷到 socket 缓冲 · ④ DMA 到网卡 · 返回账单：4 次拷贝（2 次 CPU + 2 次 DMA）+ 2 次系统调用/上下文切换中间那份数据（buf）纯粹是过路财神——没有任何加工，白住白走一遭

图 2-1：read+write 发送文件的四次拷贝与两次系统调用

关键洞察：**应用缓冲区 buf 在整条链路中没有产生任何价值**——数据原封不动地过了一次手。零拷贝的全部目标就是把这个"中间商"踢出局。

## 03 缓冲 I/O vs Direct I/O [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e78861820094978555d0616516931e87-32f6ae25f149440c9b989e49797aa439.html?t=6afd51b3&sign=8e559d5989ffe53dca8c5c31e39f3bdd8265a3a4#top)

打开文件时 `open(path, flags)` 的一个标志位，决定数据走不走 Page Cache（文件系统篇已埋下伏笔）：

|      | 缓冲 I/O（默认）           | O_DIRECT 直 I/O               |
|------|----------------------|------------------------------|
| 数据路径 | 磁盘 ↔ Page Cache ↔ 用户 | 磁盘 ↔ 用户缓冲（内核只做转发）            |
| 读性能  | 热数据命中缓存极快；预读优化顺序读    | 永远真实读盘，应用需自带缓存               |
| 一致性  | 断电可能丢最近写入（异步回写）      | 配合 O_SYNC 可精确控制落盘点           |
| 对齐要求 | 无                    | 缓冲区地址、长度、偏移须按块对齐（通常 512B/4K） |
| 谁在用  | 绝大多数普通应用             | MySQL InnoDB、PG、大数据引擎（自建缓存池） |

**⚠️ O_DIRECT 与 Page Cache 互斥**直 I/O 写入的数据**不会进入 Page Cache**，之后若用普通 read 读同一文件，可能读到缓存里的旧数据（不同访问方式混合使用时的一致性陷阱）。选定一种访问模式就全文件生命周期贯彻。

## 04 零拷贝三剑客：mmap / sendfile / splice [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e78861820094978555d0616516931e87-32f6ae25f149440c9b989e49797aa439.html?t=6afd51b3&sign=8e559d5989ffe53dca8c5c31e39f3bdd8265a3a4#top)

### ① mmap + write：让"拷贝"变成可见内存

把文件映射进地址空间（内存管理篇讲过），应用直接读映射区，省掉 read 的"Page Cache → 用户 buf"那次 CPU 拷贝：

```c
char *addr = mmap(NULL, file_size, PROT_READ, MAP_SHARED, fd, 0);
write(sockfd, addr, file_size);   /* 仍有一次 CPU 拷贝到 socket 缓冲 */
```

拷贝次数：4 → 3。适合需要**就地修改**数据的场景；纯转发场景不如 sendfile，且映射/缺页管理有隐性成本。

### ② sendfile：一条系统调用顶两条

磁盘 (DMA)Page Cache↳ 附加元数据到 socket 缓冲网卡 (DMA)① DMA② DMA(零CPU拷贝)sendfile(out_sock, in_file, NULL, count)数据全程不进用户态：仅位置描述符（长度+偏移）被追加到 socket 缓冲，DMA 直达网卡

图 4-1：sendfile——2 次拷贝（均 DMA）、1 次系统调用，CPU 全程不碰数据

对比传统方式：**4 次拷贝 → 2 次（全 DMA），2 次系统调用 → 1 次**。这就是 nginx `sendfile on;`、Kafka 高吞吐的秘密。限制：数据只能"从 A 搬到 B"不能加工；两端的 fd 有类型约束（file→socket）。

### ③ splice：管道版的通用零拷贝

```c
/* 通过管道在任意两个 fd 间零拷贝搬运（fd 类型更自由）*/
pipe(pipefd);
splice(file_fd, NULL, pipefd[1], NULL, len, SPLICE_F_MOVE);
splice(pipefd[0], NULL, sock_fd, NULL, len, SPLICE_F_MOVE);
```

底层是页引用的"移动"而非数据复制。适合需要中途切换协议层、或 fd 组合 sendfile 不支持的代理/网关场景。

**💡 命名避坑**三种方式中文都叫"零拷贝"，严格说 mmap/sendfile（无 DMA gather）仍各有一次 DMA 拷贝——它们的准确卖点是**CPU 零拷贝**（CPU 不参与数据搬运）。真正连 DMA 都只发生一次的见下一章。

## 05 真正的零拷贝：DMA gather [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e78861820094978555d0616516931e87-32f6ae25f149440c9b989e49797aa439.html?t=6afd51b3&sign=8e559d5989ffe53dca8c5c31e39f3bdd8265a3a4#top)

网卡支持 **scatter-gather DMA** 时，sendfile 达到理论极致：Page Cache 页只需把**页描述符**（内存地址+长度）挂到 socket 缓冲，网卡直接按描述符列表从内存抓数据打包。

| 方式                | CPU 拷贝 | DMA 拷贝 | 系统调用 | 适用           |
|-------------------|--------|--------|------|--------------|
| read + write      | 2      | 2      | 2    | 需要对数据加工      |
| mmap + write      | 1      | 2      | 2    | 需就地修改        |
| sendfile          | **0**  | 2      | 1    | 静态文件服务       |
| sendfile + SG-DMA | **0**  | **1**  | 1    | 极致转发达成"真零拷贝" |

**📌 Java 视角**`FileChannel.transferTo()` 底层就是 sendfile；Kafka 消费者拉取消息、RocketMQ 的 TransientStorePool 都在吃这份红利。Netty 的 CompositeByteBuf/Zero-Copy Capable Buffer 则是用户态层面的"逻辑组合代替物理拷贝"。

## 06 五种 I/O 模型 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e78861820094978555d0616516931e87-32f6ae25f149440c9b989e49797aa439.html?t=6afd51b3&sign=8e559d5989ffe53dca8c5c31e39f3bdd8265a3a4#top)

拷贝解决"数据搬得快"，I/O 模型解决"等得聪明"。POSIX 把它们分为五类：

| 模型       | 等数据时进程在哪                  | 取数据时      | 代表 API                       |
|----------|---------------------------|-----------|------------------------------|
| 阻塞 I/O   | 睡着（内核挂起）                  | 内核拷贝完才返回  | 默认 read/accept               |
| 非阻塞 I/O  | 轮询（O_NONBLOCK，EAGAIN 就回来） | 同上        | fcntl 设标志 + 循环 read          |
| I/O 多路复用 | 睡着，但**一次睡等一万个 fd**        | 同上（仍阻塞拷贝） | select / poll / epoll        |
| 信号驱动     | 收到 SIGIO 再处理              | 同上        | 不常用（TCP 上意义有限）               |
| 异步 I/O   | 全程不参与，内核包办等待+拷贝           | 内核拷完才通知你  | **io_uring**（POSIX AIO 是库模拟） |

**📌 关键分界线**前四种在"数据从内核拷到用户缓冲"这一步都要自己参与（同步 I/O）；只有真正的异步 I/O（io_uring）连拷贝都由内核完成——这就是 Node.js/Go 运行时、以及新一代存储引擎全部转向 io_uring 的原因。

## 07 epoll 深入：为什么吊打 select [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e78861820094978555d0616516931e87-32f6ae25f149440c9b989e49797aa439.html?t=6afd51b3&sign=8e559d5989ffe53dca8c5c31e39f3bdd8265a3a4#top)

select / poll：每轮全量重申每次调用把全部 fd 集合拷进内核内核线性扫描所有 fd → O(n)select 还有 1024 上限epoll：注册一次，回调就绪epoll_ctl 注册一次，内核红黑树常驻fd 就绪 → 回调挂入就绪链表 → O(1)epoll_wait 只返回就绪的少数 fd万级连接只有 100 个活跃的典型场景：select：每轮拷贝+扫描 10000 个 fd（浪费 99%）epoll：拷贝+处理 100 个就绪 fd —— 这就是 C10K 问题的答案

图 7-1：select/poll 的 O(n) 全量扫描 vs epoll 的 O(1) 就绪回调

### 三个系统调用 + 一个关键选项

```c
int ep = epoll_create1(0);
struct epoll_event ev = { .events = EPOLLIN, .data.fd = listen_fd };
epoll_ctl(ep, EPOLL_CTL_ADD, listen_fd, &ev);   /* 注册一次 */
struct epoll_event outs[64];
int n = epoll_wait(ep, outs, 64, -1);            /* 只拿到就绪者 */

/* ET vs LT：边缘触发 vs 水平触发 */
/* LT(默认)：没读完就一直提醒 —— 编程简单 */
/* ET：只在状态变化时提醒一次 —— 必须配合非阻塞fd循环读到EAGAIN，性能更好 */
ev.events = EPOLLIN | EPOLLET;
```

**⚠️ 惊群问题**多个进程/线程等同一个 listen fd，新连接到达会唤醒多个却只有一个 accept 成功（其余白白醒来）。解法：`EPOLLEXCLUSIVE` 标志、SO_REUSEPORT 多监听队列，或 nginx 的 accept_mutex 模式。

## 08 io_uring：异步 I/O 的终局 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e78861820094978555d0616516931e87-32f6ae25f149440c9b989e49797aa439.html?t=6afd51b3&sign=8e559d5989ffe53dca8c5c31e39f3bdd8265a3a4#top)

epoll 解决了"等"，但每次操作仍要陷入系统调用（上下文切换 ~1μs，百万 QPS 下可观的 CPU 税）。
Linux 5.1 引入的 **io_uring** 用一对**共享内存环形队列**把系统调用也基本消灭：

用户态SQ（提交队列）：应用往里写请求CQ（完成队列）：应用从里收结果mmap 共享，无锁，批量操作内核态内核线程消费 SQ → 执行 I/O完成后把结果写入 CQeventfd 通知应用来收提交完成对比传统：N 个请求 = N 次系统调用 + N 次上下文切换io_uring：N 个请求一次 io_uring_enter 批量提交（或 SQPOLL 模式下 0 次）请求与完成异步解耦：提交完立刻回来干活，结果到了再说 —— 真·异步

图 8-1：io_uring 的 SQ/CQ 共享环——提交与完成通过内存队列解耦

```c
/* io_uring 最小骨架（liburing）*/
struct io_uring ring;
io_uring_queue_init(256, &ring, 0);

/* 提交一个异步 read —— 不阻塞 */
struct io_uring_sqe *sqe = io_uring_get_sqe(&ring);
io_uring_prep_read(sqe, fd, buf, len, offset);
io_uring_submit(&ring);              /* 批量推给内核 */

/* 随时收割完成 —— 不阻塞 */
struct io_uring_cqe *cqe;
io_uring_wait_cqe(&ring, &cqe);
printf("read %d bytes\n", cqe->res);
io_uring_cqe_seen(&ring, cqe);
```

**📌 为什么说它是"终局"**①支持的不只网络/文件——fsync、recv、send、open、stat 皆可异步；②批量+共享内存把每请求成本压到百纳秒级；③NAPI 集成、multishot 接收等持续进化。Redis 8、新存储引擎、高速代理纷纷切换。

## 09 io_uring 进阶：SQPOLL 与零拷贝 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e78861820094978555d0616516931e87-32f6ae25f149440c9b989e49797aa439.html?t=6afd51b3&sign=8e559d5989ffe53dca8c5c31e39f3bdd8265a3a4#top)

#### SQPOLL 内核轮询线程

内核起专用线程盯着 SQ，应用写完内存立即生效——**连 io_uring_enter 都不用调，0 次系统调用**。代价：占一个核。极低延迟场景专用。

#### Registered Buffers/FD

提前把缓冲区和 fd 注册给内核，省掉每次的映射与引用计数开销。配合固定 buffer 的 recv/send，内核可直取。

#### Multishot

一次提交，持续收割（如 accept 多个连接、recv 多次数据）。对高并发 accept 场景是数量级优化。

#### 链式请求 IOSQE_IO_LINK

把 read→处理→write 组成内核内流水线，中间不用回到用户态。类 SQL 存储引擎的读路径可用它压缩延迟。

### 落地建议

- **先用对再用好**：绝大多数服务把 epoll 模型写对（ET+非阻塞+惊群处理）已够用；io_uring 的收益要在极高 QPS 或高吞吐存储路径才显著；
- **安全注意**：io_uring 攻击面大，部分发行版默认限制 root 使用；容器里可能被 seccomp 拦截；
- **可移植性**：macOS/Windows 无对应物，跨平台产品需抽象层（libuv 正在集成 io_uring 后端）。

## 10 实战工具箱 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e78861820094978555d0616516931e87-32f6ae25f149440c9b989e49797aa439.html?t=6afd51b3&sign=8e559d5989ffe53dca8c5c31e39f3bdd8265a3a4#top)

| 工具                                      | 用途                                   |
|-----------------------------------------|--------------------------------------|
| `strace -c -e trace=network,desc ./app` | 统计系统调用次数与耗时——syscall 开销一眼见           |
| `iostat -x 1`                           | %util、await、队列深度——磁盘是不是瓶颈先看这         |
| `pidstat -d 1`                          | 进程级读写吞吐（kB_rd/s、kB_wr/s）             |
| `ss -s / ss -ti`                        | 连接全景与每连接 TCP 详细信息（RTT、cwnd）          |
| `ethtool -k eth0 \| grep scatter`        | 确认网卡 SG-DMA 能力（sendfile 真零拷贝的前提）     |
| `perf trace / bpftrace`                 | 低开销追踪 I/O 路径上的每个环节                   |
| `fio`                                   | 存储基准测试的事实标准：randread/seqwrite/各种队列深度 |

### nginx 配置中的 I/O 栈影子

```text
http {
    sendfile        on;          # 静态文件走 sendfile 零拷贝
    tcp_nopush      on;          # 配合 sendfile，攒够 MSS 再发包
    tcp_nodelay     on;          # keepalive 连接禁 Nagle，小包即发
    aio             threads;     # 大文件异步线程池读
    directio        8m;          # 超过 8M 的大文件绕过 Page Cache 直读
}
```

## 11 选型决策与陷阱 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e78861820094978555d0616516931e87-32f6ae25f149440c9b989e49797aa439.html?t=6afd51b3&sign=8e559d5989ffe53dca8c5c31e39f3bdd8265a3a4#top)

### I/O 技术选型速查

| 场景          | 推荐                         | 理由                        |
|-------------|----------------------------|---------------------------|
| 静态文件/代理转发   | sendfile（+SG-DMA）          | 零 CPU 拷贝，最省心的高吞吐          |
| 万级并发连接服务    | epoll ET + 非阻塞             | 成熟、生态全（netty/libuv/nginx） |
| 百万 QPS、极致延迟 | io_uring（+SQPOLL）          | 消灭系统调用，提交成本趋近于零           |
| 数据库/存储引擎    | O_DIRECT + 自建缓存 + io_uring | 精确控制缓存与落盘语义               |
| 需要就地修改大文件   | mmap                       | 缺页调入+写回自动管理               |

#### 零拷贝不是万能药

数据需要加工（压缩/加密/转码）就必须进用户态，零拷贝不适用。小文件场景 sendfile 收益也不明显。

#### ET 模式忘循环读

EPOLLET 只通知一次，没读干净事件就丢了。铁律：ET 必配非阻塞 fd + while 循环读到 EAGAIN。

#### O_DIRECT 对齐踩坑

缓冲区/偏移/长度不对齐直接 EINVAL。通常按 4K 对齐，POSIX memalign 分配。

#### 把 await 当磁盘慢

iostat 的 await 高不一定是盘慢——队列过深（并发打爆）同样推高 await，先看 %util 和队列深度。

## 12 全图总结 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e78861820094978555d0616516931e87-32f6ae25f149440c9b989e49797aa439.html?t=6afd51b3&sign=8e559d5989ffe53dca8c5c31e39f3bdd8265a3a4#top)

起点：read+write = 4 次拷贝 + 2 次系统调用 + 阻塞等待两个原罪：拷贝（CPU 白搬砖）与等待（并发上不去）治"拷贝"治"等待"零拷贝演进mmap+write（4→3 次拷贝）sendfile（CPU 0 拷贝）+SG-DMA → 真·一次 DMA 直达网卡I/O 模型演进阻塞 → 轮询 → select/poll(O(n))→ epoll（O(1) 就绪回调）→ io_uring（连系统调用都省掉）终点：io_uring + SG-DMA —— 数据从盘到网卡全程 CPU 不碰、应用不阻塞、内核不切换

图 12-1：I/O 优化的两条主线与最终汇合

### 一句话记忆

- **四次拷贝的账单**：中间商 buf 没产生任何价值——优化从踢掉它开始；
- **sendfile**：CPU 零拷贝 + 一条系统调用，nginx/Kafka 高吞吐的基石；
- **O_DIRECT**：绕过 Page Cache 是权利也是责任——缓存自己建，对齐自己保证；
- **epoll**：注册一次、回调就绪，把 O(n) 扫描变 O(1)，C10K 的答案；
- **io_uring**：共享内存环形队列，把"系统调用税"也免了——异步 I/O 的终局形态；
- **选型哲学**：先写对（epoll 模型），再写快（sendfile/零拷贝），最后才上 io_uring。

**🔗 系列衔接**本篇收官"数据路径"主线（内存管理 → 文件系统 → I/O 栈）。下一篇推荐《Linux 中断与软中断：上半部与下半部》——网卡收包到 epoll 事件触发之间的内核暗线，也是网络调优（RSS/RPS/XDP）的地基。
{% endraw %}
