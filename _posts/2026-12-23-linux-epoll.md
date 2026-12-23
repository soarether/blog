---
title: "从 shell 到 *epoll*"
date: 2026-12-23 08:28:00 +0800
layout: post
toc: true
description: "FIELD MANUAL / 内核下潜"
categories: [Linux]
tags: [Knowledge, Linux]
permalink: /kb/linux/linux-epoll/
---
{% raw %}
FIELD MANUAL / 内核下潜

# 从 shell 到 *epoll*

你已经读懂了 Framework 的 Java 层，却发现每一次 **Handler.post**、每一次 Binder 调用，最后都消失在某个看不见的地方。这份手册带你顺着系统调用往下走：先补上 Linux 的底层常识，再把 epoll 拆到红黑树和回调函数，最后回到 Android，看你每天都在用的那套机制。

**epoll_wait()** 就在这一格里：
它在等一个 fd 变成「可读」，
等不到就让出 CPU，等到就被回调唤醒。

FIG. 0 — 一次下潜的剖面

01

COORDINATES / 坐标系

## Android 底下那台机器不是"跑在 Linux 上的 App"，而是一套以 Linux 为内核的操作系统发行版。

你熟悉的 Activity、Handler、Binder、ART，全部活在用户态。它们能做的事，被一条边界严格限制：想碰文件、网络、内存映射、设备、其他进程，必须**穿过这条边界进内核**。这条边界叫系统调用，而 Linux 的知识，本质上就是"内核里有哪些对象、这些对象被哪些接口操作、状态怎么变"。

所以别把 Linux 当成第二门语言去背命令。它更像一套 C 写的运行时：有对象（task、file、inode、socket）、有接口（syscall 与 file_operations）、有状态机（就绪、阻塞、唤醒）。Framework 是你熟悉的那层封装，Linux 是封装下面的实现。

FIG. 1 — ANDROID 栈YOUR POSITION: 前两层

### 你已经会的东西，内核里长什么样

最快的学习路径不是从 ls 开始，而是拿你每天在写的 Framework 代码去反查内核。下面这张表就是你的入口地图——左列是你已经掌握的，右列是这次要补上的。

| 你在 Framework 里做的事                 | 内核里对应的机制                        | 关键点                                         |
|-----------------------------------|---------------------------------|---------------------------------------------|
| **new Thread().start()** 或线程池提交任务 | clone() → task_struct           | 线程不是"轻量进程"的比喻，而是**共享了地址空间与 fd 表的 task**     |
| **Handler.post() 到主线程**           | write(eventfd) → epoll_wait 返回  | 主线程并没有"一直循环查消息"，它睡在 **epoll_wait** 里        |
| **Binder 调用（AIDL）**               | ioctl(/dev/binder) + wait_queue | 一次同步调用 = 写命令 + 阻塞等 reply，本质是一次**驱动层阻塞 I/O** |
| **读文件 / SharedPreferences**       | open / read / write / fsync     | 经过 VFS 四层对象，数据先进 **page cache**，不一定落盘       |
| **System.loadLibrary()**          | mmap() 映射 ELF                   | .so 不是"读进内存"，而是**按页映射**，缺页时才真正加载            |
| **OkHttp / Socket 通信**            | socket / connect / epoll        | 你设置的 timeout，最后是内核里的定时器 + 唤醒                |
| **ANR、卡顿、Watchdog**               | 调度延迟 / futex 等锁                 | 很多"卡"不是代码慢，是**线程没拿到 CPU 或在等锁**              |

读这张表的方式：先挑一行你最熟的，问自己"它在内核里到底碰了哪个对象"。能答出来，这一行就算学会了；答不出来，就是下一章要补的概念。

### 内核的五个子系统，只需要记职责

Linux 内核代码上千万行，但对外只承诺五件事。你未来 90% 的困惑都能落进这五格里，先记住"谁负责什么"，细节可以后补。

**sched进程调度**

决定哪个 task 此刻占用哪个 CPU。对象是 task_struct 与 runqueue，你感知到的是"延迟""优先级""CPU 亲和性"。

**mm内存管理**

虚拟地址到物理地址的映射、页表、缺页异常、page cache、匿名页与文件页。你感知到的是 VmRSS、OOM、mmap。

**vfs虚拟文件系统**

用一套统一接口抽象所有"可读写的东西"：磁盘文件、目录、设备、socket、eventfd、epoll 自己。这是"一切皆文件"的实现。

**net网络栈**

socket 层、TCP/IP、netfilter、网卡驱动。你感知到的是连接、TIME_WAIT、收发包队列。

**drivers驱动与 IPC**

字符设备、块设备、中断、DMA。Android 的 Binder、Input、ashmem、VSync 都在这一层露出接口。

Android 没有发明并发模型，它只是给 Linux 的 task 起了个 Java 名字，又给一次 ioctl 起了个 Binder 的名字。记住这句话，后面所有"原来如此"都从这里长出来

还有一条贯穿全篇的线索，现在就点出来：**内核从不让线程"轮询"**。它让线程睡进一个等待队列（wait queue），等条件成立时由别人把它叫醒。epoll 之所以高效，就是把这套"睡—醒"机制做成了批量、可注册、带回调的版本。第 04 章会把这台机器完全拆开。

02

FIVE PRIMITIVES / 五个底座

## 先把这五个概念钉死fd、task、VFS、系统调用、阻塞唤醒。epoll 只是它们的一次组合。

初学者最容易犯的错，是把 Linux 当成一堆命令来记。命令只是外壳。真正的底座只有五个概念，它们互为因果：进程是 task，task 通过 fd 表访问 VFS 对象，访问必须经过系统调用，而等待结果时 task 会阻塞在等待队列上。

### task_struct：进程和线程是同一个东西

内核里没有"进程"和"线程"两个结构，只有一个 task_struct。区别不在类型，而在创建时**共享了哪些资源**：共享地址空间（mm）、共享 fd 表（files）、共享信号处理（sighand）的，就是用户眼中的线程；各自独立的，就是进程。

include/linux/sched.h · 结构节选（示意）KERNEL

```c
// 一个 task 就是一个可被调度执行的实体
struct task_struct {
    volatile long state;          // TASK_RUNNING / INTERRUPTIBLE / ...
    struct mm_struct   *mm;        // 地址空间：线程之间共享同一个
    struct files_struct *files;    // fd 表：线程之间共享同一张
    struct signal_struct *signal;  // 信号：线程组共享
    pid_t pid, tgid;              // tgid 才是用户看到的"进程号"
    /* ... 调度、时间、命名空间、cgroup 等 */
};

```

于是 pthread_create 的底层就是一次带共享标志的 clone：

bionic / glibc 中 pthread_create 的实质USERSPACE

```c
clone(CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND

      | CLONE_THREAD | CLONE_SYSVSEM | CLONE_SETTLS
      | CLONE_PARENT_SETTID | CLONE_CHILD_CLEARTID, ...)

```

这一行解释了两件你在 Android 上天天遇到的事：① 线程共享 fd，所以一个线程打开的 socket，另一个线程也能读；② CLONE_CHILD_CLEARTID 让线程退出时内核去清一个用户态地址并触发 futex 唤醒——这就是 Thread.join() 能"等线程结束"的底层机制。

**顺手澄清一个常见混淆：**Android 的 /proc/<pid>/status 里，Pid 是线程 id（tid），Tgid 才是进程 id。你在 ps -T 里看到的多个线程共享一个 Tgid，就是这个结构决定的。

### fd：只是一个整数下标

fd（file descriptor）不是句柄、不是指针、不是资源本身。它只是**每个进程一张表里的数组下标**。这张表叫 files_struct，条目指向一个内核对象 struct file。

FIG. 2 — 一次 open() 之后发生了什么PER-PROCESS

这个"下标"模型能直接解释很多现象：为什么 fd 从 0、1、2 开始（stdin/stdout/stderr 占位）；为什么 close() 后同一个号会被复用；为什么 fork 出来的子进程里 fd 号一模一样（表被复制，条目指向同一个 file）；为什么 Android 的 fd 泄漏会导致 EMFILE——表满了（默认上限常见 1024，可用 ulimit -n 或 RLIMIT_NOFILE 调整）。

epoll 自己也是一个 fd。eventfd 也是。socket 也是。它们都不是"文件"这个词的日常含义，但都遵守同一套接口。这就是"一切皆文件"真正的意思：统一接口，不是统一内容

### VFS：四层对象与一次多态

"一切皆文件"能成立，靠的是 VFS 把五花八门的东西抽象成四层对象。记住这四层，你再看 /proc、/sys、/dev 就不会觉得神秘——它们只是挂了不同 file_operations 的文件系统。

| 对象          | 代表什么                   | 粒度与生命周期                           |
|-------------|------------------------|-----------------------------------|
| super_block | 一个挂载好的文件系统实例           | 每挂载一次一个，如 /system、/data           |
| inode       | 一个真实对象：文件、目录、socket、设备 | 每个对象唯一；同一文件多次 open 仍是**一个 inode** |
| dentry      | 目录项：路径里的一段名字           | 由 dcache 缓存，负责"名字 → inode"的解析     |
| file        | 一次打开：偏移量、标志、操作表        | 每次 open 一个；**fd 指向它**             |

真正的"魔法"是 struct file 里那一个函数指针表。内核不认识"文件"和"socket"，它只调用 f_op->read_iter()，谁实现的谁负责。这就是 C 语言里的多态，也是 epoll 能监听任意 fd 的根本原因：它只需要调用目标对象的 ->poll()，问一句"你现在就绪吗"。

include/linux/fs.h · 截选KERNEL

```c
struct file_operations {
    ssize_t (*read_iter)(struct kiocb *, struct iov_iter *);
    ssize_t (*write_iter)(struct kiocb *, struct iov_iter *);
    __poll_t (*poll)(struct file *, struct poll_table_struct *);   // epoll 靠它
    long (*ioctl)(struct file *, unsigned int, unsigned long);
    int (*mmap)(struct file *, struct vm_area_struct *);
    /* ... */
};
```

### 系统调用：穿过边界的唯一门

用户态不能直接读写内核结构，只能通过一个受控入口。read() 看起来像普通函数，其实是 libc 里的一小段汇编：把系统调用号放进寄存器，执行一条陷入指令，CPU 切到内核态，按号查表跳到具体实现。

arm64 上一次 read() 的寄存器约定ARCH

```text
x8  = __NR_read (63)     // 系统调用号
x0  = fd                 // 参数 1
x1  = buf                // 参数 2
x2  = count              // 参数 3
svc #0                   // 陷入内核，x0 带回返回值
// 返回值 < 0 且 >= -4095 时，libc 把它转成 -1 并设置 errno
```

知道这一点，你就明白为什么系统调用"贵"：不是函数调用贵，而是**特权级切换 + 参数校验 + 用户态内存访问检查**贵。也明白为什么 Android 要把 Binder 一次调用塞进一个 ioctl——因为每穿过一次边界都要付这笔固定成本，能合并就合并。

### 阻塞与唤醒：让出 CPU 是主动行为

这是全篇最重要的一节。初学者以为"阻塞"是线程被卡住了；真相是：**线程主动把自己的状态改成"睡眠"，然后调用调度器让出 CPU**。等条件满足时，另一个执行流（通常是中断处理或另一个线程）把它重新标记为可运行，并放进运行队列。

wait_event 的核心动作（简化）KERNEL

```c
// 伪代码：睡进等待队列，直到 condition 成立
prepare_to_wait(wq, &wait, TASK_INTERRUPTIBLE);
if (!condition)
    schedule();              // 让出 CPU，这一行之后可能过了几百毫秒
finish_wait(wq, &wait);

// 别人那边：
wake_up(&wq);               // 把队列里的 task 标记为 RUNNING，放回 runqueue
```

**把这句话记牢：**一个阻塞的线程并不"占着 CPU 等"，它已经从 runqueue 里摘出去了。所以 1000 个阻塞的连接几乎不吃 CPU；它们只占内存。这直接回答了"为什么 epoll 能撑住上万连接"。

到这里，五个底座已经齐了：**task**（谁在跑）、**fd**（它能碰到什么）、**VFS + f_op**（碰到的东西怎么操作）、**syscall**（怎么穿过边界）、**wait_queue**（等不到时怎么睡、怎么醒）。下一章先用工具在真机上验证这些概念，再进 epoll。

03

HANDS ON / 动手

## 在真机上验证，而不是想象四个实验，一台 root 过的设备或模拟器，十分钟就能看见内核。

Linux 有一点特别好：它把大量内部状态直接导出成了文件。你不需要装调试器、不需要编译内核，只要 cat 一个路径，就能看到某个线程此刻睡在哪个函数里。这一章把上一章的抽象全部落到你的手机上。

### 三个窗口：/proc、/sys、/dev

**/proc内核的体检报告**

procfs。每个进程一个目录（以 pid 命名），里面有 status、fd、task、maps、stack；还有全局的 meminfo、loadavg、interrupts。**只读为主，看状态用它。**

**/sys设备与驱动的对象树**

sysfs。每个设备、每条总线、每个驱动都是一个目录，属性是可读写的文件。Android 的背光、充电、温控、CPU 频率都在这里。**调参、看硬件用它。**

**/dev设备节点**

devtmpfs。字符设备与块设备以文件形式出现，如 /dev/binder、/dev/ashmem、/dev/input/event0。**读写设备用它。**

准备：一台 userdebug/eng 版本设备或 AOSP 模拟器，能 adb root。普通零售机上 /proc/<pid>/stack 会被 SELinux 挡住，看到的是权限拒绝而不是空文件——那不是你命令写错了。

### 实验一：亲眼看见 fd 表

**EXP 01**任意设备 · 无需 root

```bash
adb shell ls -l /proc/self/fd
```

输出形如 0 -> /dev/pts/0 1 -> /dev/pts/0 2 -> /dev/pts/0 3 -> /dev/pts/0。0/1/2 是 stdin/stdout/stderr，因为 adb shell 开的是伪终端，所以都指向同一个 pts 设备。右边那一列不是"文件内容"，而是**内核对象的名字**。

把 self 换成目标进程，你会看到完全不同的东西（看别的 App 需要 root，否则会得到 Permission denied）：anon_inode:[eventpoll]（Looper 的 epoll 实例）、anon_inode:[eventfd]（唤醒用的 eventfd）、socket:[12345]、/dev/binder、/dev/kgsl-3d0（GPU）。**一个 App 进程的 fd 列表，就是它的"资源清单"**。

在设备上执行（把 PID 换成你的 App）adb shell

```bash
PID=$(pidof com.example.app)
ls -l /proc/$PID/fd | head -20
```

### 实验二：线程就是 task 目录

**EXP 02**任意设备 · 无需 root

```bash
adb shell cat /proc/$PID/status | grep -E 'Tgid|Pid|Threads'
adb shell ls /proc/$PID/task
adb shell ps -T -p $PID
```

/proc/<pid>/task/ 下的每个子目录就是一个线程目录，目录名是 tid。打开其中一个的 status，会看到 Tgid 相同、Pid 不同——这就是 2.1 节那个结构的直接证据。

接着看 voluntary_ctxt_switches 与 nonvoluntary_ctxt_switches。前者是"自己让出 CPU"（等锁、等 I/O、sleep），后者是"被调度器抢走"（时间片用完或被更高优先级抢占）。**如果 nonvoluntary 持续高速增长，说明这个线程在抢不到 CPU，问题不在代码逻辑而在系统负载。**

### 实验三：读内核栈，看见"它正睡在哪一行"

这是我觉得最值回票价的操作。一个线程被阻塞时，内核栈会保留着导致它阻塞的调用链。cat .../stack 直接把这条链打印出来。

**EXP 03**需 root（userdebug / 模拟器）

```bash
adb root
adb shell 'cat /proc/$(pidof com.example.app)/task/*/stack' 2>/dev/null
```

典型输出（一个 Binder 线程）：

真实形态的内核栈 · 已脱敏ROOT

```text
[<0>] __switch_to+0x...        // 已经切走，停在这里
[<0>] binder_thread_read+0x...
[<0>] binder_ioctl_write_read+0x...
[<0>] __arm64_sys_ioctl+0x...
[<0>] invoke_syscall+0x...
// 说明：这个线程正在等 Binder 的对端回复
```

如果你抓到一个主线程的栈里出现 do_epoll_wait，那说明它此刻空闲、正睡在 Looper 里等消息——这是健康状态。如果出现 futex_wait_queue 且很久不动，通常是**持锁等待**或死锁；如果出现 binder_thread_read 且用户态在等，说明是同步 Binder 调用阻塞。这条判断链比看 trace 名字更接近真相。

### 实验四：用 strace 看系统调用流水

**EXP 04**需 root 或 userdebug 上的 strace

```bash
adb shell su -c 'strace -f -p $(pidof com.example.app) \
  -e trace=epoll_wait,ioctl,read,write -tt'
```

然后在 App 里点一下、滑一下。你会看到：空闲时 epoll_wait(..., -1) 长时间挂着，一有触摸事件或消息就返回；一次跨进程调用后跟着 ioctl(fd, BINDER_WRITE_READ, ...)。这就是「Framework 一次点击」的物理形态。

**提醒：**strace 会让被跟踪进程变慢几十倍，别在性能测试里开。它的价值是看清"顺序"，不是测"耗时"。想看耗时用 perf 或 atrace。

### 值得记住的 /proc 路径

| 路径                                       | 它回答什么问题                            |
|------------------------------------------|------------------------------------|
| /proc/<pid>/status                 | 进程状态、线程数、VmRSS、上下文切换次数             |
| /proc/<pid>/task/<tid>/stack | 这个线程此刻睡在哪个内核函数（需 root）             |
| /proc/<pid>/maps                   | 虚拟地址空间里都映射了什么（.so、堆、栈、ashmem）      |
| /proc/<pid>/fd                     | 它打开了哪些资源，epoll/eventfd/socket 一目了然 |
| /proc/meminfo                            | MemAvailable、Cached、Swap——判断内存压力   |
| /proc/PID/task/TID/sched                 | 这个线程的调度统计：运行时间、等待时间、抢占次数           |

做完这四个实验，第 02 章的五个概念就不再是文字了：你能指出哪个 fd 是 epoll，能指出哪个线程在等锁，能看见一次 Binder 调用留下的 ioctl。现在可以正面拆 epoll 了。

04

I/O MODEL / 核心章

## 一次 read 到底卡在哪把"等就绪"和"拷贝数据"拆开，epoll 的存在理由就自己显现了。

所有 I/O 问题都能拆成两段：**等设备就绪**，**把数据搬到用户空间**。很多人把这两段混成一件事，于是永远想不通为什么需要 epoll。这一章先把一段 read 走完，再回过头看"多路复用"到底复用了什么。

### 一次 read() 的完整旅程

假设你从一个 socket 读数据，但数据还没到。这一行 read(fd, buf, len) 会依次穿过：

FIG. 3 — 阻塞读的时间线ONE THREAD

注意第 4 步和第 6 步是**两件不同的事**。第 4 步是"等"，第 6 步是"搬"。谁在等、等多久，才是各种 I/O 模型的差别所在；"搬"这一段在同步 I/O 里永远得在调用返回前完成。

### 五种 I/O 模型，只差在"谁在等"

| 模型                                 | 等就绪时谁在承担           | 代价 / 适用                                     |
|------------------------------------|--------------------|---------------------------------------------|
| **阻塞 I/O** blocking                | 调用线程睡在等待队列         | 最简单；一个线程只能管一个 fd。Android 的 Binder 线程就是这么等的  |
| **非阻塞 I/O** non-blocking           | 没人等，立刻返回 EAGAIN    | 靠自己反复重试，纯轮询会烧 CPU；只在"顺便看一眼"时才有意义            |
| **I/O 多路复用** select / poll / epoll | 一个线程睡在"多个 fd 的集合"上 | 一个线程管上万 fd，事件驱动；epoll 是 Linux 的最优解          |
| **信号驱动** SIGIO                     | 内核发信号通知，不阻塞        | 异步感强，但信号处理限制多、易丢事件；实际很少用于高并发                |
| **异步 I/O** POSIX AIO / io_uring    | 内核做完"等 + 拷"，再通知    | 真正一步到位；io_uring 是近年主流，是否在 Android 启用取决于内核配置 |

把它们排在同一条时间线上，分界很清楚：前四种都是"同步 I/O"——数据拷贝阶段一定发生在你的线程里；只有最后一种把整件事都交给了内核。

1983

**select*4.2BSD***

第一个多路复用接口。用位图表示 fd 集合，上限被写死在 1024。

1997

**poll*Linux 2.1 系列***

改用 pollfd 数组，去掉 1024 硬上限；但"全量拷贝 + 全量扫描"的本质没变。

2002

**epoll*Linux 2.5.44 · Davide Libenzi***

把"关注哪些 fd"变成内核里一份常驻数据结构，事件发生由回调推入就绪链表。今天所有高并发服务端与 Android 主循环的基础。

2019

**io_uring*Linux 5.1 · Jens Axboe***

用一对共享内存环形队列提交与回收 I/O，几乎不产生系统调用，真正做到异步。

### select / poll 的三笔固定开销

很多人背过"select 是 O(N)，epoll 是 O(1)"，却说不清 N 是什么、慢在哪一步。把三笔开销拆开就清楚了：

**拷贝每次调用都要搬一遍集合**

select 复制 fd_set 位图，poll 复制 pollfd 数组。**监听 8000 个 fd，即使一个都没就绪，这 8000 份描述符也要从用户态搬进内核，再搬回来。**

**扫描内核逐个问"你好了吗"**

内核必须对集合里每一个 fd 调用一次 ->poll()。这是轮询（pull）：没人知道谁就绪，只能挨个问。

**再扫描用户态还得自己找一遍**

返回时只告诉你"有 k 个就绪"，不告诉你是哪几个。你还得把整个集合遍历一遍，才知道谁该读。

三笔开销都随**监听总数**增长，而不是随**就绪数**增长。这就是症结：在"一万个连接、每秒只有几十个活跃"的场景里，99.9% 的工作是白做的。

顺便修正一个流传很广的说法：epoll 不是严格 O(1)。epoll_wait 的复杂度是 **O(就绪数 k)**，epoll_ctl 的插入是 **O(log N)**。它真正的好处是把成本从"连接总数"换成了"活跃事件数"。

LAB 01 / 成本可视化

## 同一件事，三种成本

把连接数从 128 拉到 8192，只让其中 1 个活跃。点「跑一轮」，看三种接口各自要碰多少次描述符。注意 epoll 那条带上根本不出现扫描头——它没有"挨个问"这个动作。

SCAN COST · 每轮系统调用的实际接触面READY

监听总数 N

128 1 024 8 192

本轮就绪 k

1 8

跑一轮

内核检查次数**1 024*epoll：1***select / poll 逐 fd 调 poll()

描述符搬运**2 048*epoll：2***用户态 ↔ 内核，进出两趟

用户态再遍历**1 024*epoll：1***返回后自己找是哪个 fd

本轮成本与 N 的关系**∝ N*epoll：∝ k***是否随连接总数增长

监听 **1 024** 个 fd、本轮只有 **1** 个就绪：select 与 poll 要检查 1 024 次、并把 1 024 份描述符来回搬两趟；epoll 只碰 1 个就绪项，**工作量差 1 024 倍**。连接数越大、活跃比例越低，这个差距越夸张。

LAB 02 / 数据结构

## epoll 把"关注谁"变成了一份常驻的账本

select 每次都重新提交一份名单；epoll 只在注册时提交一次，内核把名单记住。下面这张图就是它的全部家当：一棵红黑树、一条就绪链表、一个等待队列。点任意一块看它在干什么。

EPOLL INTERNALS · fs/eventpoll.c点击图元查看职责

eventpoll 红黑树 epitem 就绪链表 设备等待队列 回调 等待线程 注册入口

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">struct eventpoll一个 epoll fd 的全部内核状态rbr · 红黑树：全部已注册的 epitemepitem · fd 7rbn + event 掩码epitem · fd 9epitem · fd 12共 N 个，按 (file, fd) 排序rdllist（就绪）fd 7 就绪fd 12 就绪O(1) 入链 / 摘链只放有事件的wqepoll_wait 线程没有事件就睡在这被监听对象的 wait_queuesocket / binder / eventfd 各挂一份socket · sk_sleep 队列eppoll_entry</div>
<div class="dg-down">↓</div>
<div class="dg-node">ep_poll_callback/dev/binder · thread waiteppoll_entry</div>
<div class="dg-down">↓</div>
<div class="dg-node">ep_poll_callbackeventfd · wqheppoll_entry</div>
<div class="dg-down">↓</div>
<div class="dg-node">ep_poll_callback注册时 poll_wait() 把回调挂在这里21epoll_ctl(ADD)</div>
<div class="dg-down">↓</div>
<div class="dg-node">ep_insert：分配 epitem、插红黑树、注册回调2数据到达</div>
<div class="dg-down">↓</div>
<div class="dg-node">ep_poll_callback：挂进 rdllist、唤醒等待线程3epoll_wait</div>
<div class="dg-down">↓</div>
<div class="dg-node">ep_send_events：取走就绪项、拷到用户态4LT 未读空</div>
<div class="dg-down">↓</div>
<div class="dg-node">重新挂回；ET 不做这一步</div>
</div>
</div>

**epitem**　一个 fd 对应一个 epitem，它同时在三处出现：红黑树节点 rbn、就绪链节点 rdllink、以及注册到设备等待队列时的回调参数。记住这三个身份，epoll 源码就不再绕。

三个系统调用分工明确：**epoll_create1** 建账本；**epoll_ctl** 增删改条目；**epoll_wait** 只取"已就绪"的那一页。

LAB 03 / 通知语义

## 水平触发与边沿触发，差别只在"什么时候再通知你"

缓冲区里有 6 块数据，你每次只读 2 块。切到 ET 模式后不读到 EAGAIN 会发生什么？亲手点几下就明白了——这是实际项目里最常见的 epoll bug。

LT / ET · 事件通知语义LEVEL-TRIGGERED

触发模式

LT 水平 ET 边沿

read 2 块 新数据到达 重置

SOCKET 接收缓冲区**6 块待读**

LT 已通知（可被取走） 未读空

EPOLL_WAIT 视角**就绪 · epoll_wait 返回**

初始状态：注册时缓冲区已有 6 块，poll 发现就绪，直接入 rdllist

LT：只要缓冲区还有数据，每次 epoll_wait 都会立即返回。**所以 LT 的读循环也必须读到 EAGAIN**，否则会变成 100% CPU 的忙等。

### 一个事件从网卡走到你的 events[]

把上一张图串成一次真实的事件旅程。这是 epoll 的全部秘密，读三遍，之后看任何源码都不会迷路。

**① 注册epoll_ctl(ADD)**

内核分配一个 epitem，把它插进红黑树；然后调用目标文件的 ->poll()，借这次调用把 ep_poll_callback 挂到目标对象自己的等待队列上。**注意：注册时顺便查了一次当前状态，已经就绪的会立刻记进就绪链表**，不会漏掉"注册前就来的数据"。

**② 到达设备把事件推上来**

数据到达 → 协议栈 sk_data_ready() → wake_up() 遍历等待队列 → 调用之前挂上去的回调 ep_poll_callback。**此刻没有任何线程在轮询，是中断上下文主动把账记上。**

**③ 记账ep_poll_callback**

检查这个事件是否在用户关心的掩码里，然后把 epitem 链进 rdllist，再唤醒睡在 ep->wq 上的线程。同一个 epitem 只会被链入一次，靠 rdllink 是否为空判断。

**④ 取走epoll_wait**

如果就绪链表为空，当前线程挂到 ep->wq 上睡；非空则 ep_send_events 逐个重查掩码、copy_to_user 到你的数组，返回数量。**返回的只是"曾经就绪"的快照，不代表数据还在。**

**⑤ 重挂LT 的补记动作**

LT 模式下，如果 ep_item_poll 复查发现仍然就绪，就把 epitem 再挂回就绪链表——这就是"没读完会一直通知你"的机制来源。ET 模式跳过这一步。

**看出精髓了吗：**epoll 把"我关心什么"从**每次调用的参数**，变成了**内核里长期存在的状态 + 一条挂在设备上的回调**。所以等待期间内核什么都不用做，事件来了才动一下。这是 push 取代 pull 的经典范例。

### 五个会让你在生产环境掉坑的地方

**1ET 不读到 EAGAIN**

边沿只在"状态变化"的那一刻通知。剩下没读的数据不会再触发事件，直到下一次有新数据到达。表现是：偶发卡住、日志显示数据丢了、压测时更明显。**ET 的 read 循环必须一直到返回 EAGAIN 才退出。**

**2ET 配了阻塞 fd**

最后一次 read 没有数据可读时，阻塞 fd 会挂住整个线程——你等的是一个永远不会来的 EAGAIN。ET 的正确组合固定是：O_NONBLOCK + ET + 读到 EAGAIN。

**3LT 只读一次就回去等**

如果一次没读空，epoll_wait 立刻又返回，你的循环变成 100% CPU 的忙等。这比 ET 丢事件更隐蔽，因为它"功能正常，只是风扇狂转"。

**4把 EPOLLIN 当成"数据收完了"**

EPOLLIN 只说"现在可以读，且至少有一个字节"。流式协议里一次事件可能只对应半个包，粘包拆包是应用层的事，内核不管。

**5忽略 EPOLLERR / EPOLLHUP**

这两个事件即使你没在 events 里注册也会被投递。对端异常断开时如果你只看 EPOLLIN，就会漏掉错误状态，fd 变成僵尸。**读返回 0 或错误时，先 DEL 再 close。**

补一个进阶点：多个线程同时 accept 同一个监听 fd，新连接到达会唤醒所有线程，只有一个成功，其余白白醒来——这是"惊群"。内核用 EPOLLEXCLUSIVE 让等待者只唤醒一个；旧版本则靠应用层加锁（Nginx 的 accept mutex 就是这个）。

### 写一个能跑的最小 epoll 服务器

看完理论必须落一次地。下面这份代码没有框架、没有第三方库，全部依赖就是内核接口，正确实现了 ET 模式下的读空与退出去。

epoll_echo.c · 完整可编译ET + NONBLOCK

```c
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <errno.h>
#include <fcntl.h>
#include <sys/epoll.h>
#include <sys/socket.h>
#include <netinet/in.h>

#define MAX_EVENTS 64
#define BUF_SIZE   4096

static int set_nonblock(int fd) {
    int fl = fcntl(fd, F_GETFL, 0);
    if (fl < 0) return -1;
    return fcntl(fd, F_SETFL, fl | O_NONBLOCK);
}

int main(int argc, char **argv) {
    int port = (argc > 1) ? atoi(argv[1]) : 9000;

    int lfd = socket(AF_INET, SOCK_STREAM, 0);
    int one = 1;
    setsockopt(lfd, SOL_SOCKET, SO_REUSEADDR, &one, sizeof(one));

    struct sockaddr_in addr = {0};

    addr.sin_family      = AF_INET;
    addr.sin_addr.s_addr = htonl(INADDR_ANY);
    addr.sin_port        = htons(port);
    if (bind(lfd, (struct sockaddr *)&addr, sizeof(addr)) < 0) {
        perror("bind"); return 1;
    }
    listen(lfd, 128);
    set_nonblock(lfd);

    // 1) 建账本
    int ep = epoll_create1(EPOLL_CLOEXEC);

    // 2) 登记监听 fd（监听 fd 用 LT 就够，accept 循环自己会读空）
    struct epoll_event ev = {0};
    ev.events  = EPOLLIN;
    ev.data.fd = lfd;
    epoll_ctl(ep, EPOLL_CTL_ADD, lfd, &ev);

    struct epoll_event evs[MAX_EVENTS];
    for (;;) {
        // 3) 一次性取走就绪事件；-1 表示无限等待
        int n = epoll_wait(ep, evs, MAX_EVENTS, -1);
        if (n < 0) {
            if (errno == EINTR) continue;
            perror("epoll_wait"); break;
        }

        for (int i = 0; i < n; i++) {
            int fd = evs[i].data.fd;

            if (fd == lfd) {

                // 新连接：ET 风格必须 accept 到 EAGAIN 为止
                for (;;) {
                    int c = accept4(lfd, NULL, NULL,
                                   SOCK_NONBLOCK | SOCK_CLOEXEC);
                    if (c < 0) {
                        if (errno == EAGAIN || errno == EWOULDBLOCK) break;
                        if (errno == EINTR) continue;
                        perror("accept"); break;
                    }
                    struct epoll_event ce = {0};
                    ce.events  = EPOLLIN | EPOLLET | EPOLLRDHUP;
                    ce.data.fd = c;
                    epoll_ctl(ep, EPOLL_CTL_ADD, c, &ce);
                }
                continue;
            }

            // 连接可读：必须处理 EPOLLERR / EPOLLHUP，否则 fd 会僵死
            if (evs[i].events & (EPOLLERR | EPOLLHUP)) {
                epoll_ctl(ep, EPOLL_CTL_DEL, fd, NULL);
                close(fd);
                continue;
            }

            // ET：一直读到 EAGAIN 才算这一轮处理完

            for (;;) {
                char buf[BUF_SIZE];
                ssize_t r = read(fd, buf, sizeof(buf));
                if (r > 0) {
                    // 生产环境不要把写放这里：写也可能 EAGAIN，
                    // 需要发送缓冲区 + EPOLLOUT 驱动
                    (void)write(fd, buf, r);
                    continue;
                }
                if (r == 0) {                       // 对端关闭
                    epoll_ctl(ep, EPOLL_CTL_DEL, fd, NULL);
                    close(fd);
                    break;
                }
                if (errno == EAGAIN || errno == EWOULDBLOCK) break; // 读空了
                if (errno == EINTR) continue;
                epoll_ctl(ep, EPOLL_CTL_DEL, fd, NULL);
                close(fd);
                break;
            }
        }
    }
    close(ep);
    close(lfd);
    return 0;
}

```

在电脑上编译运行，用 nc 连上去打字，你会看到回声：

**RUN**Linux / WSL / macOS

```bash
cc -O2 -o epoll_echo epoll_echo.c
./epoll_echo 9000

# 另一个终端

nc 127.0.0.1 9000
```

命令行参数就是端口。想在 Android 上跑，用 NDK 里的 clang 交叉编译再 push：

交叉编译到设备NDK

```bash
$NDK/toolchains/llvm/prebuilt/linux-x86_64/bin/aarch64-linux-android30-clang \
    -O2 -o epoll_echo epoll_echo.c
adb push epoll_echo /data/local/tmp/
adb shell chmod 755 /data/local/tmp/epoll_echo
adb shell /data/local/tmp/epoll_echo 9000
```

跑通之后做一次压力验证：开 200 个连接只让 3 个说话，观察 CPU 占用。LT 和 ET 各跑一遍，你会第一次"用手"感受到第 4.3 节那三笔开销的差别。

05

BACK TO ANDROID / 回到你的战场

## 你的主线程，就睡在 epoll_wait 里Handler、Choreographer、Input、init，全都在用同一套机制。

现在回到你最熟的地方，但换一双眼睛看。你以前知道 **Handler.post 会把消息放进队列、主线程会取出来执行**；现在你要能补上中间那句：主线程取不到消息时在干什么？答案是——它把自己挂在一个 epoll 实例上睡着了，直到 eventfd 被人写了一下。

### 一次 post 到执行的完整链路

FIG. 4 — Handler.post() 的物理路径JAVA → KERNEL

反过来，当队列空、也没有定时消息时，MessageQueue.next() 会调用 nativePollOnce(ptr, -1)，一路走到 epoll_wait(epollFd, ..., -1)。**这个 -1 就是"永久等待"**；如果有延时消息，它会被换算成毫秒超时传给 epoll_wait——所以 Android 的 Looper 不需要额外的定时器线程，epoll 的超时就是它的闹钟。

system/core/libutils/Looper.cpp · pollInner 简化重写AOSP

```cpp
int Looper::pollInner(int timeoutMillis) {
    struct epoll_event eventItems[EPOLL_MAX_EVENTS];
    // 整个主线程的"睡眠"就发生在这一行
    int eventCount = epoll_wait(mEpollFd.get(), eventItems,
                                EPOLL_MAX_EVENTS, timeoutMillis);

    for (int i = 0; i < eventCount; i++) {
        int fd = eventItems[i].data.fd;
        uint32_t epollEvents = eventItems[i].events;

        if (fd == mWakeEventFd.get()) {
            if (epollEvents & EPOLLIN) {
                awoken();          // 把 eventfd 读空，计数器归零
            }
        } else {
            // addFd() 注册进来的：InputChannel、vsync、自定义 fd
            // 按 sequence 找到对应 callback 并回调
        }
    }
    // 再处理到期的定时消息，并重算下一次 epoll_wait 的超时
}

```

为什么用 eventfd 而不是 pipe？eventfd 只有一个计数器、一个 fd、读写都是 32 位整数，内核里没有缓冲区分配，比 pipe 轻。写 1 次就是把计数器加 1，读一次就清零——"有人叫过我"这件事，用计数表达最省。

### 同一套机制，在你熟悉的其他模块里

| Android 模块         | 它监听的 fd            | 为什么用它                                                     |
|--------------------|--------------------|-----------------------------------------------------------|
| **主线程 Looper**     | mWakeEventFd       | 让"投递消息"变成一次 fd 写，跨线程唤醒零锁竞争                                |
| **Choreographer**  | vsync fd           | SurfaceFlinger 把 vsync 写到这个 fd，App 的 Looper 收到才开始 doFrame |
| **InputReader**    | /dev/input/event*  | 触摸、按键都是设备节点，用 epoll 等它们可读                                 |
| **Binder 线程**      | /dev/binder        | 驱动实现了 poll，可放进 epoll；但 Java 线程池默认用阻塞 ioctl 等回复            |
| **init 进程**        | signalfd + inotify | 把"收到信号"和"属性变化"都变成 fd 事件，一个循环处理完                           |
| **SurfaceFlinger** | vsync + Binder fd  | 合成器主循环也睡在 epoll 上，等 vsync 与客户端请求                          |

这张表值得贴在工位上。它说明一件事：**你在 Framework 层看到的"回调""监听""唤醒"，绝大多数在底层都是一次 fd 就绪。**理解了 epoll，你就有了从 Java 现象直接推到内核状态的能力。

**顺手解释一个现象：**为什么"主线程有消息要处理"时，你抓 /proc/<pid>/task/<tid>/stack 常看到 do_epoll_wait？因为它在两次消息之间就是睡在那里的。如果它长期停在 futex_wait_queue，才说明它在等锁——那才是真问题。

### Binder 与 epoll：不是同一层，但共享同一个"睡"

很多同学学完 epoll 后会误以为 Binder 也跑在 epoll 上。准确的说法是：Binder 驱动实现了 poll，所以你可以把 /dev/binder 放进自己的 epoll；但 Android 的 Java Binder 线程池走的是另一条路——它阻塞在 ioctl(BINDER_WRITE_READ) 里，由驱动的 wait_event_interruptible_exclusive 挂起。

两条路的差别只是"等"的姿势：一个睡在文件对象的等待队列上（可被 epoll 统一管理），一个睡在驱动自己的队列上（一醒来就是干活）。**但本质是同一个东西——task 让出 CPU，等另一个执行流把它叫醒。**驱动里那个"最多 16 个 Binder 线程"的上限，也是靠这套唤醒机制做节流的：没有请求时线程都睡着，不会空转。

你在 Java 层写的每一个"异步"，在下面都是某个 fd 上的一次 write；你看到的每一个"卡住"，在下面都是一个 task 睡在了某个等待队列上。这就是从 Framework 走向系统层的分界线

06

ROADMAP / 路线

## 三个月，把 Linux 补成你的第二母语不是学完一本书，而是建立一条"从现象回到机制"的肌肉记忆。

以你的底子（15 年 Android、熟悉 Framework 调用链），最大的风险不是学不会，而是**从内核源码第一页开始读**，三周后放弃。正确的顺序是反过来的：先用工具建立"看得见"的手感，再补系统调用，最后才进源码，而且只读一条线。

**如果你今天只有一个小时：**先看 1.1 那张对照表，再做实验三（读一次自己 App 的内核栈），然后读 4.3 与 4.4，最后看 5.1 的 post 链路。四段读完，你就已经能把日常现象翻译成内核状态了。

W1–2

**阶段一 · 用户态手感**

**目标**能解释"一个进程此刻在干什么"。

**动手**第 03 章四个实验全做一遍，每天抓一次自己 App 的内核栈。

**学会标准**看到 do_epoll_wait / futex_wait / binder_thread_read 能立刻说出线程状态。

W3–4

**阶段二 · 系统调用与 I/O**

**目标**能自己写出 epoll 服务器并解释每一行。

**读**APUE 第 3、5、14 章；man 2 epoll_wait、man 7 epoll。

**动手**在 4.6 的代码上加发送缓冲与 EPOLLOUT，处理写不出去的情况。

**学会标准**能徒手画出 LT 漏读导致 CPU 100% 的时序。

W5–8

**阶段三 · 内核机制（只读一条线）**

**目标**理解 task、等待队列、VFS、epoll 实现。

**读**《Linux 内核设计与实现》第 3、4 章（进程与调度）+ 第 13 章（VFS）；然后精读 fs/eventpoll.c。

**动手**给内核打一个 printk，观察 ep_poll_callback 被调用的时机（模拟器即可）。

**学会标准**能口述 epitem 的三个身份：红黑树节点、就绪链节点、回调参数。

W9–12

**阶段四 · 与 Android 对齐**

**目标**把两条知识线合并成一条。

**读**Looper.cpp 的 pollOnce / pollInner / addFd；MessageQueue 的 nativePollOnce 与 nativeWake；binder.c 的 binder_poll 与 binder_thread_read。

**动手**选一个真实 bug（启动慢、滑动掉帧、ANR）用 strace + 内核栈定位到具体 syscall。

**学会标准**能画出一帧从 vsync 到 doFrame 的完整 fd 链路。

### 源码只读这九个函数

fs/eventpoll.c 有上千行，但主干只有九个函数。按这个顺序读，一个下午能读完，而且不会迷失在锁和边界条件里。

| 函数                   | 读它要回答的问题                         |
|----------------------|----------------------------------|
| epoll_create1        | eventpoll 结构怎么分配？为什么它自己也是一个 fd？  |
| do_epoll_ctl         | ADD / MOD / DEL 三条路径分别做什么校验？     |
| ep_insert            | epitem 怎么进红黑树？注册时那次 poll 调用干了什么？ |
| ep_ptable_queue_proc | 回调是怎么挂到目标设备等待队列上的？               |
| ep_poll_callback     | 事件发生时，谁把这笔账记进 rdllist？           |
| do_epoll_wait| 没事件时线程怎么睡？超时怎么设？                 |
| ep_send_events       | 怎么把内核状态拷到用户态数组？                  |
| ep_item_poll         | LT 的"重新挂回"是怎么实现的？                |
| ep_free / ep_remove  | fd 关闭时，内核怎么自动清理注册？               |

### 四本书，各管一段

**APUEUNIX 环境高级编程（第 3 版）**

系统调用的标准教材：文件 I/O、进程、信号、线程、I/O 多路复用。当工具书查，不要通读。

**TLPILinux/UNIX 系统编程手册（Michael Kerrisk）**

比 APUE 更细，几乎覆盖所有 Linux 系统调用，还带大量示例代码。遇到"这个 syscall 到底怎么用"就翻它。

**LKDLinux 内核设计与实现（Robert Love，第 3 版）**

内核入门的最佳密度：进程、调度、中断、VFS 各一章，读完能建立整体结构感。它对应 2.6 内核，细节以源码为准。

**man pagesman 2 / man 7**

最被低估的资料。epoll 的语义、边界、错误码，man 7 epoll 写得比大多数博客准确。离线可装 man-pages。

### 三个不要做

**不要从《深入理解 Linux 内核》开始。**它是参考书不是入门书，一上来读会把兴趣耗尽。**不要背命令。**命令会忘，"fd 是下标、阻塞是让出 CPU"这类模型不会忘。**不要脱离 Android 学 Linux。**你去学它是有明确用途的：解释你手上的现象。每学一个机制，立刻回到一个真实现象上验证，知识才会长在身上。

07

CHECK / 自测

## 六道题，检验你的模型不是考记忆，是考"能不能用机制解释现象"。

选一个答案，立刻看到解释。答错不要紧，解释里写了为什么。

Q1**同一个文件被 open 两次，得到 fd 3 和 fd 7。内核里有几个 struct file、几个 inode？**

*A*一个 file、一个 inode，fd 只是别名 *B*两个 file、一个 inode *C*两个 file、两个 inode，各自独立 *D*一个 file、两个 inode，取决于文件系统

**B。**每次 open 都创建一个 struct file（记录自己的偏移量 f_pos、标志、f_op），但同一个文件只有一个 inode。这就是为什么两个 fd 各自读互不影响偏移量，却能看见同一份内容。

Q2**Linux 内核里，"进程"和"线程"的本质区别是什么？**

*A*线程有独立的 task_struct，进程没有 *B*两者都是 task_struct，区别在 clone 时是否共享 mm、files 等资源 *C*线程由 Java 层管理，内核不感知 *D*线程没有 pid，只有 tid

**B。**内核只有一种可调度实体。共享地址空间与 fd 表的叫线程，各自独立的叫进程；用户看到的"进程号"是 tgid，"线程号"是 pid（在 task 视角）。

Q3**epoll_wait 返回 1，说明什么？**

*A*那个 fd 的数据已经完整读进你的缓冲区了 *B*那个 fd 在某一刻曾就绪，现在仍需你自己 read 去确认 *C*内核已经保证这次 read 不会阻塞 *D*只有一个 fd 注册在 epoll 里

**B。**epoll 只承诺"曾经就绪"。数据可能被别的线程读走、可能只到了一部分、也可能是错误事件。所以每次都要 read 并处理 EAGAIN。

Q4**ET 模式下，read 循环为什么必须读到 EAGAIN 才退出？**

*A*为了让代码更简洁 *B*否则缓冲区里剩下的数据可能再也不触发事件，直到有新数据到达 *C*内核要求 ET 必须配 EAGAIN 才算合法 *D*这样可以避免惊群

**B。**边沿只在"空 → 非空"的那一下通知。没读空就回去等，剩下的数据不会被再次上报，表现为偶发丢数据或请求卡住。

Q5**一万个空闲连接、每秒几十个活跃，为什么 epoll 仍高效？**

*A*因为红黑树查找是 O(1) *B*因为事件由设备回调推入就绪链表，等待时不扫描全部连接 *C*因为 epoll 用了多个内核线程并行扫描 *D*因为内核把数据提前拷贝进了用户态

**B。**成本从"连接总数"变成"活跃事件数"。红黑树只负责注册与查找（O(log N)），跟每次等待的开销无关。

Q6**Handler.post 之后，主线程从睡眠到执行，最关键的中间一步是？**

*A*主线程按固定间隔醒来查队列 *B*向 eventfd 写入，使 epoll_wait 返回，从而唤醒 Looper *C*内核给主线程发 SIGIO 信号 *D*Binder 驱动直接唤醒主线程

**B。**nativeWake → Looper::wake → write(mWakeEventFd)。fd 变可读，epoll 的回调把它记进就绪链表，epoll_wait 返回，MessageQueue.next 才拿到消息。

## 到这里，你手上有两套坐标系了

一套是 Java：Activity、Handler、Binder、VSync。另一套是内核：task、fd、VFS、等待队列、就绪链表。真正的成长不是多背一套名词，而是能把它们对接起来——看到一个卡顿，能想到"主线程是不是睡在 futex 上"；看到一次唤醒，能想到"是谁往 eventfd 里写了一下"。

**接下来 48 小时**做完第 03 章的四个实验，抓一次自己 App 的内核栈。

**这一周**把 4.6 的服务器跑起来，加上发送缓冲区与 EPOLLOUT。

**这个月**读完 fs/eventpoll.c 的九个函数，并回看 Looper 的 pollInner。

epoll 只是第一块砖。沿着"对象 + 接口 + 状态"这条线，调度、内存、Binder、文件系统都会变成同一套语法的不同章节。
{% endraw %}
