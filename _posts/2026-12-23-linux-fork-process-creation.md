---
title: "Linux 进程如何被创建，如何 Fork？"
date: 2026-12-23 08:30:00 +0800
layout: post
toc: true
description: "从用户态一次 fork 调用，到内核 copy_process、写时复制与 exec 替换的完整链路"
categories: [Linux]
tags: [Knowledge, Linux]
permalink: /kb/linux/linux-fork-process-creation/
---
{% raw %}

# Linux 进程如何被创建，如何 Fork？

从用户态一次 `fork()` 调用，到内核 `copy_process()`、写时复制与 exec 替换的完整链路

## 01 总览：Linux 没有"从零创建进程"的系统调用

Linux 上**所有用户进程都是"复制"出来的**（除了系统启动时手工构造的 0 号进程）。 创建新进程的标准模型是两步走：

- **`fork()`** ：复制当前进程，得到一个几乎一模一样的子进程；
- **`exec()`** ：把子进程的地址空间整体替换成新程序，PID 不变。

为什么设计成"复制 + 替换"两步？ 这是 Unix 最重要的架构决策之一。复制使得重定向（fork 后改文件描述符再 exec）、管道、shell 作业控制的实现极其简单——先复制环境，再按需改造。

## 02 祖先进程：0 号与 1 号从哪来

- **0 号进程（swapper / idle）**：内核启动时用静态数据**手工构造**，不经过任何 fork，是唯一的例外；
- **1 号进程（init，现代发行版是 systemd）**：由 0 号通过 `kernel_thread()` 创建，是所有用户进程的祖先；
- 此后系统里每一个进程，都是通过 `fork()`（或底层 `clone()`）诞生的。

## 03 fork 的内核执行路径

一次 `fork()` 从用户态到内核态的完整流程如下图：

用户态内核态用户进程调用 fork()glibc 包装函数触发 syscall 指令陷入内核态sys_fork() → kernel_clone()系统调用入口，位于 kernel/fork.c调用 copy_process()copy_process()：复制进程分配 task_struct、内核栈，复制页表与资源地址空间标记为写时复制写时复制（COW）物理内存页暂不复制，页表项置为只读子进程加入就绪队列fork() 返回两次父进程得到子 PID，子进程得到 0

图 1 · fork 系统调用从用户态到内核态的执行路径

## 04 copy_process() 关键步骤

`sys_fork()` 会汇聚到 `kernel_clone()`（旧内核叫 `do_fork` / `_do_fork`），真正的核心是 `copy_process()`：

1. **`dup_task_struct()`** ：为子进程分配新的 `task_struct`（进程描述符 / PCB）和**独立的内核栈**， 拷贝父进程的寄存器上下文、调度信息、统计信息；
2. **按 `clone_flags` 决定"复制还是共享"**： 文件描述符表（`files_struct`）、文件系统信息（`fs_struct`）、信号处理（`sighand_struct`） 默认**共享底层对象**（引用计数 +1）；
3. **虚拟地址空间**走 `copy_mm()` → `dup_mm()` → `copy_page_range()` ——注意，这里只复制**页表**，不复制物理页（见第 6 节 COW）；
4. **`alloc_pid()`** 分配新 PID，并通过 `parent` / `children` / `sibling` 链入进程家族树；
5. **把子进程内核栈中保存的返回寄存器清零**（x86 的 `rax` / ARM 的 `x0`），入口点设为 `ret_from_fork`；
6. **`wake_up_new_task()`** 把子进程放入就绪队列，等待调度器挑中它运行。

## 05 为什么"调用一次、返回两次"

复制完成后系统里已经存在**两个独立的执行流**：

- **父进程**：沿正常系统调用返回路径返回，得到子进程的 PID；
- **子进程**：从自己内核栈上保存的 `ret_from_fork` 处"醒来"执行， 返回值寄存器里是 `copy_process()` 预先填好的 `0`。

这也解释了区分父子进程的经典写法：

```c
#include <unistd.h>
#include <stdio.h>
#include <sys/wait.h>

int main(void) {
    pid_t pid = fork();            // 一次调用，两次返回
    if (pid < 0) {
        perror("fork");            // 进程数达上限 / 内存不足
        return 1;
    } else if (pid == 0) {
        printf("子进程，我的 PID=%d\n", getpid());
        execlp("ls", "ls", "-l", (char *)NULL);
        _exit(127);                // 只有 exec 失败才会走到这里
    } else {
        printf("父进程，子进程 PID=%d\n", pid);
        waitpid(pid, NULL, 0);     // 回收子进程，避免僵尸
    }
    return 0;
}

```

## 06 写时复制（Copy-On-Write）

如果 fork 时把几个 GB 的地址空间原样拷贝一遍，创建进程的开销将无法接受。Linux 的答案是 **写时复制**——fork 后父子进程的页表指向**同一批物理页**， 且这些页表项都被标记为**只读**：

fork 刚返回：共享页父进程页表子进程页表物理页 P页表项标记只读子进程写入：缺页复制写只读页 → 缺页异常 → 内核复制父进程页表子进程页表物理页 P父进程继续用物理页 P'新副本给子进程按需复制：只有被写的页才真正拷贝，其余页父子继续共享

图 2 · 写时复制的两个阶段：共享（左）→ 写入触发缺页复制（右）

当某一方真正执行**写操作**时，CPU 的 MMU 检测到"对只读页写入"，触发**缺页异常**（Page Fault）； 内核在异常处理里识别出这不是真错误而是 COW，于是**分配新物理页、拷贝内容、恢复写权限**。

COW 的意义 正因为 COW，`fork() + exec()` 这个高频组合才有意义——exec 会直接丢弃旧地址空间， 如果 fork 时真的把内存拷贝一遍，那些拷贝几乎全部白费；COW 让这步"假装复制"的成本接近于零。

## 07 fork / vfork / clone 三兄弟

| 系统调用      | 行为                                                      | 现状                             |
|-----------|---------------------------------------------------------|--------------------------------|
| `fork()`  | 完整复制进程，内存走写时复制（COW）                                     | 标准方式                           |
| `vfork()` | 挂起父进程，子进程**借用父进程地址空间**，只用于马上 exec                       | 历史产物，现代内核用 COW 实现它，已无必要        |
| `clone()` | 通过 `CLONE_VM`、`CLONE_FILES`、`CLONE_NEWNS` 等标志自由选择共享哪些资源 | fork/vfork 的底层实现，也是**线程**的创建方式 |

线程 = 共享更多的进程 `pthread_create()` 底层调用 `clone()` 并带上 `CLONE_VM | CLONE_FILES | CLONE_SIGHAND | CLONE_THREAD` 等标志， 走的还是同一个 `copy_process()`——线程只是"共享更多"的进程，这就是 Linux 把线程称为"轻量级进程"（LWP）的原因。

## 08 进程树与 fork + exec

shell 执行一条命令（如 `ls -l`）的过程，就是标准的"复制 - 替换"： bash 先 `fork()` 出自己的副本，子进程再 `exec()` 加载新程序：

init / systemd（1）fork + execbash（shell）fork()fork()子进程（bash 副本）fork 返回 0 的那一支子进程（bash 副本）继续执行 shell 脚本逻辑exec()exec("/bin/ls")地址空间被整体替换需要新程序时同样 fork+exec

图 3 · init → shell → fork → exec 的进程家族树

`exec()` 家族（`execl` / `execv` / `execle` …）**不创建新进程**， 而是"原地换血"：丢弃旧的代码、数据、堆栈，加载新 ELF 程序，**PID 不变**。

## 09 面试要点速查

Q1：fork 之后，子进程复制了父进程哪些东西？

独立拥有的：task_struct、内核栈、PID、页表（注意不是物理页）。共享的：物理内存页（COW）、文件表项（引用计数 +1，共享同一文件偏移）。

Q2：fork 前打开的文件，父子进程读写时偏移会互相影响吗？

会。fork 只复制文件描述符表（指针级别），父子共享同一个 file 对象，因此**共享文件偏移量**；这也是 shell 输出重定向能生效的原因。

Q3：写时复制为什么能提升 fork 性能？

fork 只复制页表并置只读，成本 O(页数)；物理页按写操作逐页惰性复制。对 fork+exec 场景，绝大多数页根本不会被写，复制成本趋近于零。

Q4：子进程退出后父进程没 wait 会怎样？

子进程变成**僵尸进程**（Z），task_struct 仍保留以供父进程读取退出状态；父进程也退出后由 init/systemd（1 号进程）收养并收割。

Q5：一句话总结 Linux 进程创建？

`copy_process()` 复制 task_struct 并以 COW 方式共享内存 + 调度器让子进程从 `ret_from_fork` 以返回值 0 醒来；新程序由 `exec()` 装载；线程只是 clone 时多给几个 `CLONE_*` 标志的进程。

延伸阅读 内核源码：`kernel/fork.c`（`kernel_clone()` / `copy_process()` / `dup_task_struct()`）； 内存部分：`mm/memory.c`（`copy_page_range()`、缺页处理 `do_wp_page()`）。 Android 感兴趣的同学可以继续看工作区里的 `zygote-systemserver-study-notes.html`—— Zygote 预加载资源后 fork 出所有应用进程，正是 fork + COW 机制在 Android 上的最佳工程实践。
{% endraw %}
