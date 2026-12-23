---
title: "Linux 进程生命周期：僵尸、孤儿与退出清理"
date: 2026-12-23 08:35:00 +0800
layout: post
toc: true
description: "承接《Linux 进程如何被创建，如何 Fork？》—— 本篇讲解进程的后半生：从 exit 到内核 do_exit 的完整清理链路，僵尸进程为什么必须存在、孤儿进程由谁领养，以及…"
categories: [Linux]
tags: [Knowledge, Linux]
permalink: /kb/linux/linux-process-lifecycle/
---
{% raw %}

# Linux 进程生命周期：僵尸、孤儿与退出清理

承接《Linux 进程如何被创建，如何 Fork？》—— 本篇讲解进程的后半生：从 `exit()` 到内核 `do_exit()` 的完整清理链路，僵尸进程为什么必须存在、孤儿进程由谁领养，以及守护进程的双 fork 技法。

## 📑 目录

01. [进程的一生：五张状态图](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/47e2a220b815df29fadc940a70346465-78d27f684aee4fe98558e876ab201766.html?t=6afd4a55&sign=06c83b4953fb4ecfe17efe21322f806d54c32568#s1)
02. [退出链路：exit() → do_exit() → 僵尸](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/47e2a220b815df29fadc940a70346465-78d27f684aee4fe98558e876
ab201766.html?t=6afd4a55&sign=06c83b4953fb4ecfe17efe21322f806d54c32568#s2)
03. [僵尸进程：为什么必须存在](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/47e2a220b815df29fadc940a70346465-78d27f684aee4fe98558e876ab201766.html?t=6afd4a55&sign=06c83b4953fb4ecfe17efe21322f806d54c32568#s3)
04. [回收：wait / waitpid / SIGCHLD](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/47e2a220b815df29fadc940a70346465-78d27f684aee4fe98558e876ab201766.html?t=6afd4a55&sign=06c83b4953fb4ecfe17efe21322f806d54c32568#s4)

05. [孤儿进程与领养机制](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/47e2a220b815df29fadc940a70346465-78d27f684aee4fe98558e876ab201766.html?t=6afd4a55&sign=06c83b4953fb4ecfe17efe21322f806d54c32568#s5)
06. [僵尸危害与排查实战](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/47e2a220b815df29fadc940a70346465-78d27f684aee4fe98558e876ab201766.html?t=6afd4a55&sign=06c83b4953fb4ecfe17efe21322f806d54c32568#s6)
07. [守护进程：双 fork 技法](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/47e2a220b815df29fadc940a70346465-78d27f684aee4fe98558e876ab201766.html?t=6afd4a55&sign=06c83b4953fb4ecfe17efe21322f806d54c32568#s7)
08. [exit vs _exit vs pthread_exit](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/47e2a220b815df29fadc940a70346465-78d27f684aee4fe98558e876ab201766.html?t=6afd4a55&sign=06c83b4953fb4ecfe17efe21322f806d54c32568#s8)

09. [异常死亡：信号终止与核心转储](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/47e2a220b815df29fadc940a70346465-78d27f684aee4fe98558e876ab201766.html?t=6afd4a55&sign=06c83b4953fb4ecfe17efe21322f806d54c32568#s9)
10. [实战工具箱](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/47e2a220b815df29fadc940a70346465-78d27f684aee4fe98558e876ab201766.html?t=6afd4a55&sign=06c83b4953fb4ecfe17efe21322f806d54c32568#s10)
11. [常见陷阱清单](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/47e2a220b815df29fadc940a70346465-78d27f684aee4fe98558e876ab201766.html?t=6afd4a55&sign=06c83b4953fb4ecfe17efe21322f806d54c32568#s11)
12. [全图总结](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/47e2a220b815df29fadc940a70346465-78d27f684aee4fe98558e876ab201766.html?t=6afd4a55&sign=06c83b4953fb4ecfe17efe21322f806d54c32568#s12)

## 01 进程的一生：五张状态图 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/47e2a220b815df29fadc940a70346465-78d27f684aee4fe98558e876ab201766.html?t=6afd4a55&sign=06c83b4953fb4ecfe17efe21322f806d54c32568#top)

fork 教程讲了进程的"出生"，本篇聚焦"死亡"。先建立全局视野——Linux 内核用 `task_struct->state` 描述进程状态，完整的状态机如下：

TASK_RUNNINGR 运行/就绪TASK_INTERRUPTIBLES 可中断睡眠TASK_UNINTERRUPTIBLED 不可中断睡眠TASK_STOPPEDT 暂停 (SIGSTOP)EXIT_ZOMBIEZ 僵尸：等父进程收尸EXIT_DEADX 彻底消亡schedule() 让出 CPU被信号/IO/超时唤醒深度 IO 等待SIGSTOPSIGCONT ↩exit() / 被信号杀死T 组进程全部退出wait() 收尸

图 1-1：Linux 进程状态机。Z（僵尸）是死亡后的"待认领"状态，X 是真正注销

| 状态  | 内核宏                   | 含义                                                     |
|-----|-----------------------|--------------------------------------------------------|
| `R` | TASK_RUNNING          | 正在 CPU 上运行，或在运行队列里等待被调度                                |
| `S` | TASK_INTERRUPTIBLE    | 睡眠中，可被信号唤醒（绝大多数 IO/锁等待）                                |
| `D` | TASK_UNINTERRUPTIBLE  | 不可中断睡眠（通常在等磁盘 IO），信号都杀不动——所以 `kill -9` 无效的进程先看是不是 D 状态 |
| `T` | TASK_STOPPED / TRACED | 被 SIGSTOP 暂停，或被调试器（ptrace）跟踪                           |
| `Z` | EXIT_ZOMBIE           | 已退出，但父进程还没 wait()，task_struct 尚未释放——**本篇主角**           |
| `X` | EXIT_DEAD             | 最终消亡，即将释放 task_struct，转瞬即逝                             |

**📌 关键认知**进程"死亡"不是一个瞬间动作，而是**三段式**：执行退出（自己动手）→ 变僵尸（内核清理完资源，留个"档案"）→ 被收尸（父进程 wait 取档案后内核才释放最后的 task_struct）。死亡的三段中，有两段需要别人参与。

## 02 退出链路：exit() → do_exit() → 僵尸 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/47e2a220b815df29fadc940a70346465-78d27f684aee4fe98558e876ab201766.html?t=6afd4a55&sign=06c83b4953fb4ecfe17efe21322f806d54c32568#top)

无论进程是自己调用 `exit()`，还是被信号杀死，最终都会汇入内核的同一条清理链路——`do_exit()`。这是《内存管理》教程里"OOM Killer 杀进程"的下半场：

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">用户态入口（四条路殊途同归）main return</div>
<div class="dg-down">↓</div>
<div class="dg-node">exit(code)　|　任意线程调 exit_group()　|　收到致命信号　|　last thread exitsdo_exit(exit_code)　— 系统调用 exit_group() 进入内核exit_mm()　释放地址空间exit_files() 关闭文件描述符exit_fs() / exit_thread()exit_sem() 等 IPC 清理exit_shm() 分离共享内存exit_signals() 脱离线程组↑ 资源全部归还（对应内存管理教程：mm 引用计数减到 0 才真正回收页表与物理页）exit_notify()</div>
<div class="dg-down">↓</div>
<div class="dg-node">发 SIGCHLD 给父进程</div>
<div class="dg-down">↓</div>
<div class="dg-node">状态置 EXIT_ZOMBIEdo_task_dead()</div>
<div class="dg-down">↓</div>
<div class="dg-node">schedule() 让出 CPU，永不返回，等待 wait() 收尸</div>
</div>
</div>

图 2-1：do_exit() 清理链——资源归还后进程不会立刻消失，而是留成僵尸

### 清理链上最重要的三个动作

1. **释放地址空间（exit_mm）**：`mm_struct` 引用计数减一；减到 0 才销毁页表、归还物理页——多线程进程中最后一个线程退出时才真正释放。
2. **关闭文件描述符（exit_files）**：进程打开的所有 fd 关闭，管道写端关闭会让读者收到 EOF，socket 关闭触发四次挥手。
3. **exit_notify()：通知父进程**：内核向父进程发送 `SIGCHLD`，把自己的退出码、终止信号、rusage 打包塞进 `task_struct`，然后进入 EXIT_ZOMBIE 状态——**僵尸不是 bug，是一份等待父进程领取的"死亡档案"**。

**⚠️ do_exit 有去无回**`do_exit()` 被标注为 `noreturn`：一旦进入，这个执行流永远不会返回用户态。exit 代码之后写的任何语句都是死代码。

## 03 僵尸进程：为什么必须存在 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/47e2a220b815df29fadc940a70346465-78d27f684aee4fe98558e876ab201766.html?t=6afd4a55&sign=06c83b4953fb4ecfe17efe21322f806d54c32568#top)

很多初学者把僵尸当成"系统的 bug"，恰恰相反——**僵尸机制是 Unix 设计中最精妙的部分之一**。核心问题：父进程通常需要知道子进程的结局（成功还是失败？退出码是多少？被哪个信号杀的？）。这个答案必须有人保存，等父进程来取。

#### 僵尸保存了什么

仅剩最小档案：PID、退出状态（退出码/终止信号）、CPU 使用统计（rusage）。进程的内存、fd、页表已全部释放。

#### 为什么不能直接消失

若内核在进程退出时立刻释放 task_struct，父进程之后的 wait() 将查无此进程，永远拿不到子进程的退出码——信息丢失。

#### 谁负责销毁档案

父进程调用 wait()/waitpid() 读取退出状态后，内核才释放最后的 task_struct，PID 归还复用池。这叫"收尸"（reap）。

### 手动观察一个僵尸的诞生与消亡

```c
/* zombie_demo.c —— 造一个 30 秒的僵尸 */
#include <stdio.h>
#include <unistd.h>

int main(void) {
    pid_t pid = fork();
    if (pid == 0) {
        printf("child %d exiting now\n", getpid());
        _exit(42);          /* 子进程立刻退出 */
    }
    sleep(30);               /* 父进程不 wait，去睡觉 */
    return 0;
}
```

```bash
$ gcc zombie_demo.c && ./a.out &
child 12345 exiting now
$ ps -o pid,ppid,stat,cmd -C a.out
    PID    PPID STAT CMD
  12344   12000 S    ./a.out            # 父进程：S 睡眠中
  12345   12344 Z    [a.out] <defunct>  # 子进程：Z 僵尸！cmd 变成 defunct

# 30 秒后父进程退出，僵尸被领养→systemd 秒收尸，Z 消失

```

**💡 三个反直觉结论**① `kill -9` 杀不死僵尸——它已经死了，信号发给谁？② 僵尸不占内存，只占一个 PID 和一小块 task_struct；③ 僵尸的责任方永远是**父进程**，不是子进程。

## 04 回收：wait / waitpid / SIGCHLD [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/47e2a220b815df29fadc940a70346465-78d27f684aee4fe98558e876ab201766.html?t=6afd4a55&sign=06c83b4953fb4ecfe17efe21322f806d54c32568#top)

### 三个层次的处理方案

| 方案   | 代码                              | 特点                        |
|------|---------------------------------|---------------------------|
| 阻塞等待 | `waitpid(pid, &status, 0)`      | 父进程停下等指定子进程结束，逻辑最简单       |
| 轮询检查 | `waitpid(-1, &status, WNOHANG)` | 非阻塞，没退出的立即返回 0，适合主循环里顺带收尸 |
| 信号驱动 | 注册 SIGCHLD handler 内 waitpid    | 事件驱动，子进程退出时才处理；注意信号不排队！   |

```cpp
/* 方案一：阻塞回收 + 解析退出状态 */
int status;
pid_t pid = waitpid(child_pid, &status, 0);
if (WIFEXITED(status))
    printf("正常退出，退出码 %d\n", WEXITSTATUS(status));
else if (WIFSIGNALED(status))
    printf("被信号 %d 杀死\n", WTERMSIG(status));

/* 方案三：SIGCHLD 事件驱动回收 —— 经典模板 */
void sigchld_handler(int sig) {
    int saved = errno;                       /* 保护 errno */
    while (waitpid(-1, NULL, WNOHANG) > 0)
        ;                                    /* 循环收尸：信号不排队，
                                                多个子进程同时退出只来一次信号 */
    errno = saved;
}
struct sigaction sa = { .sa_handler = sigchld_handler, .sa_flags = SA_RESTART };
sigaction(SIGCHLD, &sa, NULL);
```

**📌 为什么 handler 里必须用 while 而不是 if**标准信号**不排队**：处理第一个 SIGCHLD 期间若又来了 3 个，最终只投递一次。用 `if` 一次只收一个尸，剩下的永远留在僵尸状态。while 循环把队列里的僵尸一网打尽，这是生产代码的固定写法。

### 退出状态的三种结局

- `WIFEXITED`：正常退出，`WEXITSTATUS` 取 0-255 的退出码；
- `WIFSIGNALED`：被信号终止，`WTERMSIG` 取信号编号（如 11 = SIGSEGV）；
- `WIFSTOPPED`：仅在 `WUNTRACED` 下可见，作业控制用（Ctrl+Z 挂起）。

## 05 孤儿进程与领养机制 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/47e2a220b815df29fadc940a70346465-78d27f684aee4fe98558e876ab201766.html?t=6afd4a55&sign=06c83b4953fb4ecfe17efe21322f806d54c32568#top)

僵尸是"孩子先死，父亲没收尸"；孤儿正好相反——**父亲先死，孩子还活着**。孤儿的处理比僵尸优雅得多：内核自动完成领养，孤儿本身完全无害。

父进程死前：父进程 (PID 100)子进程 (PPID=100)正常亲子关系父进程退出后：父进程 EXIT_DEAD ✝内核 forget_original_parent()遍历子进程链表，逐个领养PID 1 (systemd) 收养，PPID=1子进程组/会话的领养目标：子重新父进程化时优先找同进程组的祖父或 init 代的近亲（PR_SET_CHILD_SUBREAPER 可自定义领养者）

图 5-1：孤儿进程被 PID 1（systemd）自动领养

- **领养者**：传统 Unix 是 init（PID 1）；systemd 时代是 `systemd --user` 或 PID 1，且支持 `prctl(PR_SET_CHILD_SUBREAPER)` 指定"次级养父"（容器与进程管理器常用）。
- **自动收尸**：领养者会对领养的孤儿执行等效 wait()，所以孤儿退出后**不会变僵尸**，直接安详离世。

- **什么是孤儿**：后台运行的 shell 命令、断开 SSH 后还活着的进程（配合 nohup/setsid）、daemon 化的中间进程——都是孤儿，且都是设计出来的孤儿。

**📌 容器里的 PID 1 特殊性**容器内 PID 1 通常是应用本身。传统 init 会收割孤儿，但普通应用**不会自动 wait**——容器里孤儿变僵尸堆积是经典事故（如 shell 作为 PID 1 时需 `exec tini` 之类的 init 进程兜底）。

## 06 僵尸危害与排查实战 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/47e2a220b815df29fadc940a70346465-78d27f684aee4fe98558e876ab201766.html?t=6afd4a55&sign=06c83b4953fb4ecfe17efe21322f806d54c32568#top)

### 危害到底有多大

单个僵尸只占一个 PID 和约 10KB 的 task_struct，无关痛痒。真正的风险是**僵尸风暴**：父进程有 Bug 持续 fork 且从不 wait——每秒泄漏一个 PID，直到：

- PID 空间耗尽（默认上限 `/proc/sys/kernel/pid_max`，通常 32768 或 4194304），**整个系统无法创建任何新进程**；
- `fork()` 返回 -EAGAIN，服务雪崩；
- ps/监控面板被 defunct 刷屏。

### 排查三板斧

```bash

# 1. 找僵尸：统计 + 列出

$ ps -eo pid,ppid,stat,cmd | awk '$3 ~ /^Z/'
  21001  20980 Z  [my_worker] <defunct>
  21002  20980 Z  [my_worker] <defunct>

# 2. 锁定元凶：僵尸的 PPID 就是泄漏源头（20980 从不 wait）

$ ps -p 20980 -o pid,ppid,cmd
  20980  1  /usr/bin/my_server      # ← 修它的 wait 逻辑，或重启它

# 3. 监控告警

$ watch -n 5 "ps -eo stat | grep -c '^Z'"    # 僵尸数量趋势
```

### 四种修复路径（按推荐排序）

1. **修父进程**：加 SIGCHLD handler 或 wait 循环（治本）；
2. **重启父进程**：父一死，僵尸被 PID 1 领养并立即收尸（治标，最快）；
3. **杀不掉时查线程**：若父进程是 multithreaded，确保处理 SIGCHLD 的线程没被阻塞；
4. **实在不能动**：用 `gdb -p` attach 到父进程手动调用 `(gdb) call (int)waitpid(-1, 0, WNOHANG)` 强行收尸（黑科技，运维老手最后手段）。

## 07 守护进程：双 fork 技法 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/47e2a220b815df29fadc940a70346465-78d27f684aee4fe98558e876ab201766.html?t=6afd4a55&sign=06c83b4953fb4ecfe17efe21322f806d54c32568#top)

守护进程（daemon）要在用户登出后依然常驻后台。它利用的正是本章的机制：**主动制造孤儿 + 脱离终端**。经典写法是"双 fork"：

原始进程（终端里）① fork子进程 A② setsid() 摆脱终端 + exit()A 退出（保证非组长）③ 再 fork孙进程 B = 真正的 daemonB 是孤儿 → PID 1 领养永不关联任何终端永不获得控制终端（组长才能申请）后置步骤：chdir("/") + umask(0) + 关闭/重定向 0/1/2 fd → daemon 化完成

图 7-1：双 fork 守护进程——两次退出 + 一次领养，制造一个"三无"进程

```c
/* daemon.c —— 经典双 fork 模板 */
pid_t pid = fork();
if (pid > 0) _exit(0);        /* 父进程退出 → shell 提示符立即返回 */
setsid();                     /* 子进程 A 新建会话，脱离控制终端 */
if (fork() > 0) _exit(0);     /* A 退出 → B 是孤儿，且永不再是会话组长
                                   → 不会再意外拿回控制终端 */
chdir("/");                   /* 不占用任何可卸载目录 */
umask(0);
/* 重定向 stdin/stdout/stderr 到 /dev/null，防止意外写终端 */
int fd = open("/dev/null", O_RDWR);
dup2(fd, 0); dup2(fd, 1); dup2(fd, 2);
if (fd > 2) close(fd);
```

**💡 现代实践**日常开发很少手写 daemon：`systemd` service 的 `Type=forking` 或干脆前台运行（`Type=simple/exec`）让 systemd 托管；命令行工具用 `setsid cmd &` 或 `nohup cmd &` 一行搞定。但理解双 fork 是读懂 nginx/sshd 启动代码的必修课。

## 08 exit vs _exit vs pthread_exit [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/47e2a220b815df29fadc940a70346465-78d27f684aee4fe98558e876ab201766.html?t=6afd4a55&sign=06c83b4953fb4ecfe17efe21322f806d54c32568#top)

| 函数                | 层级    | 清理动作                                         | 典型场景                     |
|-------------------|-------|----------------------------------------------|--------------------------|
| `return n`（main）  | C 运行时 | 触发 atexit 注册的函数、刷新 stdio 缓冲区，然后调 exit(n)     | 正常结束                     |
| `exit(n)`         | C 库   | atexit 链 + fflush + 关闭 stdio，再进内核 exit_group | 正常结束                     |
| `_exit(n)`        | 系统调用  | 直接进内核 do_exit，**不刷新缓冲区**，不跑 atexit           | fork 出的子进程失败路径（防止重复刷新缓冲） |
| `pthread_exit(p)` | 线程    | 只结束当前**线程**，进程继续活着                           | 工作线程自我了断                 |

**⚠️ 经典缓冲区事故**`printf("loading...")`（无换行，留在用户态缓冲区）之后 fork：父子各持有一份缓冲区副本，子进程退出若用 `exit()` 或 `return` 会再刷新一次 → 输出两遍 "loading..."。fork 后的子进程失败路径**必须用 _exit()**。

### 多线程进程的退出规则

- 任意线程调 `exit()`/`_exit()` → **整个进程**所有线程立即终止；
- 最后一个线程 `pthread_exit` 或 main return → 进程退出，退出码为 0；
- main 线程先 return / pthread_exit，其他线程继续跑——"main 不等于进程"。

## 09 异常死亡：信号终止与核心转储 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/47e2a220b815df29fadc940a70346465-78d27f684aee4fe98558e876ab201766.html?t=6afd4a55&sign=06c83b4953fb4ecfe17efe21322f806d54c32568#top)

信号是进程世界的"强制执行机制"。被信号杀死的进程同样走 do_exit 链路，但档案里记录的是"他杀"：

| 信号           | 默认动作    | 能否捕获 | 说明                                |
|--------------|---------|------|-----------------------------------|
| SIGTERM (15) | 终止      | ✅    | kill 默认信号，礼貌的"请退出"，给进程机会保存状态      |
| SIGKILL (9)  | 终止      | ❌    | 内核直接干掉，进程无感知、无清理机会（连 handler 都不跑） |
| SIGSEGV (11) | 终止+core | ✅    | 野指针访问，非法内存（衔接内存管理教程的缺页异常章节）       |
| SIGCHLD (17) | 忽略      | ✅    | 子进程状态变化通知——僵尸机制的信号面               |
| SIGSTOP (19) | 暂停      | ❌    | 与 SIGKILL 一样不可捕获，Ctrl+Z 的底层       |

### 核心转储（core dump）

SIGSEGV、SIGABRT 等信号默认会让内核把进程死亡瞬间的**完整内存镜像**写到 core 文件（受 `ulimit -c` 和 `/proc/sys/kernel/core_pattern` 控制），供事后用 gdb 验尸：

```bash
$ ulimit -c unlimited                       # 打开 core 转储
$ cat /proc/sys/kernel/core_pattern          # core 文件路径模板
/core.%e.%p
$ ./crash_app
Segmentation fault (core dumped)
$ gdb ./crash_app /core.crash_app.12345
(gdb) bt                                     # 直接看到崩溃时的调用栈
#0  0x0000000000401136 in strcpy() at crash.c:12
```

**📌 一个易混淆点**`kill -9` 后进程**不会产生 core 文件**（SIGKILL 无 core），且进程没有机会执行任何清理代码。生产环境优雅停机应该用 SIGTERM：让进程把请求处理完、刷掉缓冲、注销注册中心后再退出。

## 10 实战工具箱 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/47e2a220b815df29fadc940a70346465-78d27f684aee4fe98558e876ab201766.html?t=6afd4a55&sign=06c83b4953fb4ecfe17efe21322f806d54c32568#top)

| 命令                               | 用途                                   |
|----------------------------------|--------------------------------------|
| `ps -eo pid,ppid,stat,cmd`       | 看状态列 STAT：Z=僵尸、S=睡眠、R=运行、D=不可中断、T=暂停 |
| `pstree -p`                      | 树状展示进程父子关系，孤儿（PPID=1）一眼定位            |
| `top`（shift+Z 高亮僵尸行）             | 顶部 zombie 计数；按 STAT 排序找 defunct      |
| `cat /proc/<pid>/status`         | 看 State 字段与 PPid（被谁领养）               |
| `strace -e trace=wait4 -p <pid>` | 观察父进程是否在收尸、收尸返回值                     |
| `cat /proc/sys/kernel/pid_max`   | PID 上限——估算僵尸风暴的"引爆时间"                |

### 退出码速查（shell 侧）

```bash
$ ./myprog; echo $?        # $? 就是 waitpid 拿到的 WEXITSTATUS
0    成功
1-2, 126, 127   常见错误（127=命令不存在，126=无执行权限）
>128             被信号杀死：$? = 128 + 信号编号（如 139 = 128+11 段错误）
```

## 11 常见陷阱清单 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/47e2a220b815df29fadc940a70346465-78d27f684aee4fe98558e876ab201766.html?t=6afd4a55&sign=06c83b4953fb4ecfe17efe21322f806d54c32568#top)

#### kill -9 杀僵尸？

僵尸已死，没有可响应的执行流。唯一解法是处理它的父进程：修复 wait 逻辑，或让父进程退出触发领养。

#### SIGCHLD 用 if 不用 while

信号不排队，handler 里必须 while(waitpid(-1,NULL,WNOHANG)>0) 循环收割，否则并发子进程退出时漏收尸。

#### fork 后子进程用 exit()

stdio 缓冲区被子进程复制，exit 再刷新一次导致输出重复。fork 后的失败路径必须 _exit()。

#### 容器 PID 1 不收尸

普通应用当 PID 1 没有 wait 逻辑，孤儿僵尸无限堆积。用 tini/dumb-init 或 shell 的 exec 兜底。

#### D 状态误判为僵尸

kill -9 无效先看 STAT：D（不可中断 IO）是"活着但叫不醒"，Z 才是"已死待收尸"。两者处理方式完全不同。

#### main return 与进程退出

多线程程序中 main 提前 return 默认会终止整个进程；若想 main 退出后其他线程继续，用 pthread_exit 而非 return。

## 12 全图总结 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/47e2a220b815df29fadc940a70346465-78d27f684aee4fe98558e876ab201766.html?t=6afd4a55&sign=06c83b4953fb4ecfe17efe21322f806d54c32568#top)

fork() 出生运行 / 睡眠exit() / 致命信号Z 僵尸（档案）父进程 wait()取走档案 → 内核释放 task_structX 彻底消亡，PID 复用父进程若先死：→ 被 PID 1 领养→ 孤儿自动收尸父进程不 wait：→ 僵尸堆积→ PID 泄漏→ fork 失败

图 12-1：进程生命周期全景——出生 → 运行 → 僵尸档案 → 收尸 → 消亡，两条分支分别是孤儿与僵尸风暴

### 一句话记忆

- **僵尸**：孩子死了留档案，父亲不收尸就是泄漏——责任在父；
- **孤儿**：父亲先走孩子活，systemd 接盘自动收尸——完全无害；
- **退出三段式**：自己清理资源（do_exit）→ 留档案（Z）→ 他人收档（wait）；
- **守护进程**：双 fork 制造孤儿 + setsid 摆脱终端，"三无"常驻；
- **SIGCHLD handler**：while 循环收尸，是并发编程的肌肉记忆。

**🔗 系列衔接**本篇与《Linux 进程如何被创建，如何 Fork？》构成进程完整生命周期上下篇。下一篇推荐《进程调度器（CFS/EEVDF）》——进程活着的时候，是谁、按什么规则让它上 CPU？
{% endraw %}
