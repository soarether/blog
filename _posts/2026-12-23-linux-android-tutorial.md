---
title: "Linux × Android 学习指南"
date: 2026-12-23 08:25:00 +0800
layout: post
toc: true
description: "骨架 + 按需展开的深度讲解"
categories: [Linux]
tags: [Knowledge, Linux]
permalink: /kb/linux/linux-android-tutorial/
---
{% raw %}

# Linux × Android 学习指南

骨架 + 按需展开的深度讲解

## Linux 快速上手与深入学习

每个章节先给**骨架**（要点速览），再配一个「📖 查看详细讲解」按钮 —— 点开是逐层深入的原理剖析，点收起保持清爽。**既能快速熟悉全貌，也能随点随学每个细节。**

[🧭 第一部分 · 入门
\
认识 Linux、搭环境、掌握文件系统与常用命令](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/332d87f0ee3e46ed375fe9d47f9e174d-af76eaac42d84f32b507a30fddef7c15.html?t=6afd0222&sign=eff123c85c8acb2a84e05e2f437b07594ba449a1#s1)

[⚙️ 第二部分 · 核心
\
进程/线程、内存管理、I/O 与 epoll —— Framework 的四大基石](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/332d87f0ee3e46ed375fe9d47f9e174d-af76eaac42d84f32b507a30fddef7c15.html?t=6afd0222&sign=eff123c85c8acb2a84e05e2f437b07594ba449a1#s6)

[🤖 第三部分 · 串联 Android
\
把 Linux 知识映射到 init / Zygote / Binder / Looper](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/332d87f0ee3e46ed375fe9d47f9e174d-af76eaac42d84f32b507a30fddef7c15.html?t=6afd0222&sign=eff123c85c8acb2a84e05e2f437b07594ba449a1#s11)

[📚 学习路线
\
后续进阶资源与动手实验建议](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/332d87f0ee3e46ed375fe9d47f9e174d-af76eaac42d84f32b507a30fddef7c15.html?t=6afd0222&sign=eff123c85c8acb2a84e05e2f437b07594ba449a1#s13)

### 01 为什么 Android 开发要学 Linux

一句话：**Android 就是一个跑在 Linux 内核上的操作系统**。你在 Framework 层看到的很多「魔法」，底层全是 Linux 的系统调用。

| 你熟悉的 Android 概念                | 底层的 Linux 机制                |
|--------------------------------|-----------------------------|
| `Looper / Handler` 消息队列的休眠与唤醒  | `epoll` + eventfd（I/O 多路复用） |
| 所有 APP 进程由 Zygote **fork** 出来  | `fork()` 系统调用、写时复制（COW）     |
| Binder 跨进程通信只需一次拷贝             | `mmap()` 内存映射               |
| 共享内存（MemoryFile / ASHMEM）      | `mmap` + 匿名共享内存             |
| `adb shell`、`dumpsys`、`logcat` | Shell、/proc、/sys 虚拟文件系统     |
| APP 的「沙箱」与权限隔离                 | Linux UID/GID 权限模型          |
| SELinux 强制访问控制                 | Linux Security Module 机制    |

#### 1.1 从历史脉络理解三者的关系

**UNIX（1969）** → 大学的 BSD 分支与商业的 System V 分支 → 1991 年 Linus Torvalds 写出**Linux 内核**（实现 UNIX 的设计思想，但代码全部重写）→ GNU 项目提供用户态工具 → 合称 GNU/Linux。

2003 年 Google 开始做 Android 时面临选型：自研内核成本极高（驱动生态是最大障碍），而 Linux 内核 GPL 开源、驱动丰富、内存管理成熟。于是 Android 采用了「**Linux 内核 + 完全自研用户态**」的架构 —— 这决定了：学懂 Linux 内核提供的能力，等于看懂了 Android 一半的地基。

#### 1.2 AOSP 的分层与 Linux 的位置

| 层                | 内容                         | 依赖的 Linux 能力            |
|------------------|----------------------------|-------------------------|
| APP 层            | Activity、Service、Jetpack…  | （间接使用一切）                |
| Framework Java 层 | AMS、WMS、PMS                | Binder IPC              |
| Native 层（C/C++）  | ART、Looper、SurfaceFlinger  | pthread、epoll、mmap、共享内存 |
| HAL 层            | 相机、音频、传感器硬件抽象              | 设备文件 /dev/*、ioctl       |
| **Linux 内核**     | 调度器、内存管理、Binder 驱动、显示/输入驱动 | —                       |

#### 1.3 什么是「系统调用」—— 一切的起点

APP 想知道自己的 PID，不会也不能直接读内核变量，而是发起 syscall：

```c
#include <unistd.h>
#include <sys/syscall.h>

pid_t pid = getpid();                    // 库函数封装
pid_t pid2 = syscall(SYS_getpid);         // 直接发起系统调用
```

执行过程：用户态把系统调用号放入寄存器 → 执行 `syscall` 指令 → CPU 切换到内核态 → 内核根据调用号查系统调用表执行对应函数 → 结果放回寄存器 → 返回用户态。Android 的 `strace` 工具（或手机上的 `simpleperf`）能看到每一次系统调用，是排查 Native 层问题的利器。

#### 1.4 学习心法：三个「对照」

- **概念对照**：Java 线程 ↔ pthread；Java 锁 ↔ futex；内存文件 ↔ ashmem。
- **现象对照**：APP 被杀 ↔ 内核 OOM Killer / LMK；ANR ↔ 主线程 epoll_wait 后处理超时。
- **工具对照**：Android Studio Profiler ↔ top / free；logcat ↔ dmesg。

**🤖 一条 instantly 可验证的事实**
`adb shell cat /proc/version` 输出的就是手机上 Linux 内核的编译信息 —— Android 和你的 Ubuntu 共享同一个内核代码库（各自打厂商补丁）。

### 02 Linux 是什么：内核与发行版

#### 2.1 内核（Kernel）

Linux 严格来说只是一个**内核**：负责进程调度、内存管理、文件系统、设备驱动、网络协议栈。应用程序不直接操作硬件，而是通过**系统调用（syscall）**请求内核代劳。

#### 2.2 发行版（Distribution）

内核 + 一套工具（shell、包管理器、库）打包起来就是发行版，如 Ubuntu、Debian、CentOS、Arch。

#### 2.1 内核的五大职责

- **进程调度（Scheduling）**：决定哪个进程用 CPU、用多久。Linux 用 CFS（完全公平调度器，基于红黑树按虚拟运行时间挑选任务），Android 新版本加入了针对手机场景的调优（如大小核调度 EAS）。
- **内存管理（MM）**：虚拟内存、页表、按需调页、页面回收、OOM 处理。
- **虚拟文件系统（VFS）**：给 ext4、f2fs、proc、sysfs 等不同文件系统提供统一接口 —— 这就是「一切皆文件」能成立的原因。
- **网络协议栈**：TCP/IP 实现在内核中，socket 只是暴露给用户的接口。
- **驱动与中断**：管理硬件，处理中断（硬件打断 CPU 要求处理）。

#### 2.2 单内核 vs 微内核 —— Android 的选型背景

Linux 是**单内核（Monolithic）**：所有服务都跑在内核态，性能高但一个驱动崩溃可能拖垮系统；MINIX/QNX 是微内核：服务跑在用户态互相隔离，但通信开销大。有意思的是，Google 后来在 Fuchsia 里转向了微内核思路的 Zircon —— 但 Android 至今仍是 Linux 单内核。

#### 2.3 用户态/内核态切换的完整过程

1. 应用调用库函数（如 `read()`）。
2. 库把参数和系统调用号放入寄存器，执行 `syscall` 指令。
3. CPU 特权级从 Ring 3 切到 Ring 0，跳转到内核入口，**保存用户态寄存器现场**。
4. 内核执行实际工作（可能睡眠等待磁盘）。
5. 恢复现场，返回用户态，返回值放在约定寄存器。

开销主要在：模式切换、现场保存恢复、缓存/TLB 影响 —— 量级约 1μs，看似小，但在循环里每秒百万次调用就非常可观。这就是为什么高性能程序都追求「**减少系统调用次数**」（epoll 的动机之一）。

#### 2.4 Bionic libc：Android 的 C 库

| 对比项 | glibc（桌面） | Bionic（Android）                     |
|-----|-----------|-------------------------------------|
| 体积  | 大（数 MB）   | 小（~200KB 级）                         |
| 线程库 | NPTL 独立库  | 内置 pthread                          |
| 特色  | 功能全       | 内置 DNS 缓存、为低内存优化、支持 `android/log.h` |

**🤖 Android 的位置（再强调）**
Android = Linux 内核 + 自研用户态（Bionic、ART、init、Zygote、System Server…）。它不用 glibc、不用 System V init，所以 Android 不是发行版，而是「基于 Linux 内核的自研用户态」。

### 03 环境搭建与第一次上手

#### 3.1 选择你的练习环境（Windows 用户）

- **WSL2（推荐）**：`wsl --install` 一条命令装好 Ubuntu，与 Windows 无缝集成。
- **虚拟机**：VirtualBox / VMware + Ubuntu 22.04 镜像。
- **Docker**：`docker run -it ubuntu bash` 适合快速实验。
- **真机体验**：有 root 的旧 Android 手机 + adb shell，Linux 命令直接可用。

#### 3.2 第一次操作

```bash
pwd                 # 当前在哪个目录
ls -la              # 详细列表（含隐藏文件）
uname -a            # 内核版本 —— Android 设备上同样有效！
ps -ef              # 进程列表
top                 # 实时监控（按 q 退出）
```

#### 3.1 WSL2 的原理与选择依据

- **WSL1**：把 Linux 系统调用翻译成 Windows NT 调用（没有真内核，某些 syscall 不支持）。
- **WSL2**：跑在一个超轻量 Hyper-V 虚拟机里的**真 Linux 内核** —— 系统编程实验（fork、epoll、mmap）行为与真机一致。**学内核知识必须用 WSL2。**
- 文件互通：Windows 访问 WSL 文件 `\\wsl$\Ubuntu\home\你`；WSL 里访问 Windows 盘在 `/mnt/c`。

#### 3.2 命令逐个拆解

**ls -la 输出解读**：

```text
drwxr-xr-x  2 user dev  4096 Nov 16 10:00  mydir
│└─权限位    │ └属主 属组   └大小(字节)  └修改时间
└类型: d=目录, -=普通文件, l=链接, c/b=字符/块设备
```

**top 输出关键行**：

- `load average: 0.5, 0.4, 0.3` —— 最近 1/5/15 分钟平均负载（可运行+不可中断进程数），经验值：超过 CPU 核数说明饱和。
- `%Cpu(s): 10 us, 3 sy, 80 id` —— 用户态/内核态/空闲 CPU 占比；**sy 高说明系统调用频繁**，us 高说明业务计算重。
- 进程区：VIRT（虚拟内存总量）、RES（实际物理内存）、SHR（共享内存）、%CPU、状态 S（R 运行 / S 睡眠 / D 磁盘等待 / Z 僵尸）。

#### 3.3 用 ADB 把手机当 Linux 学习机

```bash
adb shell uname -a          # 内核信息
adb shell cat /proc/cpuinfo # CPU 架构（多半是 aarch64）
adb shell ps -ef | findstr zygote    # Windows 下用 findstr 过滤
adb shell cat /proc/meminfo | head -5
adb shell top -m 10         # 按内存排序的前 10 个进程
```

**🤖 为什么要真机验证**
在手机上你能看到真实的 zygote/system_server 进程、/proc 结构、cgroup（`/sys/fs/cgroup` 下的 cpuset 分组，用于把前台后台进程放到不同 CPU 核）—— 这些和你在 WSL 里学的原理完全同源，只是 Android 做了移动端定制。

### 04 文件系统与常用命令

#### 4.1 一切皆文件

Linux 的核心哲学：**一切皆文件**。普通文件、目录、设备、套接字、进程信息……统一用文件接口访问。这条哲学贯穿到 epoll（第 9 章）。

#### 4.2 目录结构（FHS 标准）

| 目录      | 作用                 | Android 中的对应                  |
|---------|--------------------|-------------------------------|
| `/proc` | 内核暴露的进程/系统信息（虚拟文件） | `adb shell cat /proc/meminfo` |
| `/sys`  | 设备与驱动的信息           | 内核调试常用                        |
| `/dev`  | 设备文件               | `/dev/binder` 就在这！            |
| `/etc`  | 系统配置               | Android 无（用自己机制）              |
| `/home` | 用户主目录              | APP 数据目录 `/data/data/<pkg>`   |

#### 4.1 「一切皆文件」的底层：VFS 与 inode

文件在磁盘上的真正元数据是 **inode**（索引节点）：存大小、权限、时间戳、数据块位置，**但不存文件名**。文件名存放在目录中 —— 目录本质是「文件名→inode 号」的映射表。理解这一点，硬链接和软链接就通了：

- **硬链接** `ln a.txt b.txt`：两个名字指向**同一个 inode**，删掉一个另一个照常用（inode 有引用计数）。不能跨文件系统、不能对目录。
- **软链接** `ln -s a.txt b.txt`：一个新文件，内容是「路径字符串」，独立 inode。原文件删除后变悬空链接。

```bash
stat file.txt          # 查看 inode 号、权限、时间戳三件套
df -h                  # 各文件系统容量（注意 Type 列：ext4/f2fs）
du -sh dir/            # 目录实际占用大小
```

#### 4.2 /proc 与 /sys 的原理

它们不占磁盘空间，是内核在内存里「现做现卖」的虚拟文件：`cat /proc/meminfo` 这一刻，内核调用内存管理子系统生成内容返回。`/proc/<pid>/` 下每个进程一个目录：

| 文件        | 内容              | 实战用途                       |
|-----------|-----------------|----------------------------|
| `status`  | 状态、内存、线程数汇总     | 看 Name（进程名）、Threads、VmRSS  |
| `maps`    | 内存映射区域列表        | 排查 so 加载、看堆栈地址空间           |
| `cmdline` | 启动命令行           | 识别进程（Android 常用）           |
| `fd/`     | 所有打开的文件描述符（软链接） | `ls -l /proc/PID/fd` 看资源泄漏 |
| `wchan`   | 进程当前阻塞在哪个内核函数   | **看主线程是不是睡在 epoll_wait！**  |

**🤖 实战：亲眼看到主线程睡在 epoll 上**
`adb shell cat /proc/$(pidof com.tencent.mm)/wchan`（以微信为例）—— 主线程的 wchan 大概率显示 `ep_poll`（epoll_wait 的内核函数）。这一条命令直接验证了第 9 章的结论。

#### 4.3 高频命令的进阶用法

```bash

# find：按大小/时间/类型找，并对结果执行命令

find . -name "*.cpp" -mtime -7          # 7 天内改过的 cpp
find . -size +100M                      # 大于 100MB 的文件
find . -name "*.o" -exec rm {} \;       # 找到即删除

# grep：正则 + 上下文

grep -rn "epoll_wait" frameworks/       # 递归+行号
grep -C 3 "ANR" log.txt                 # 显示匹配行前后各 3 行
grep -E "pid|tid" x.txt                 # 扩展正则（多关键词）

# 管道的本质：内核里的一块缓冲区，前一个命令的 stdout 接到后一个的 stdin

cat trace.txt | grep binder | sort | uniq -c | sort -rn | head

# ↑ 统计 trace 里 binder 相关行出现次数 Top10 —— 日志分析万能模板

# 其他高频

ln -s /path/target link_name   # 软链接
diff -u old new                # 对比文件（patch 格式）
awk '{print $2}' file          # 按列取值
sed 's/old/new/g' file         # 批量替换
```

**💡 AOSP 源码检索组合拳**
① `grep -rn "函数名" frameworks/ --include="*.cpp"` 精确定位；② `find . -name "Looper*"` 按文件名找；③ 管道模板过滤日志。三招在手，AOSP 任何目录都能自由穿行。

### 05 用户、权限与 Shell

#### 5.1 用户与权限模型

每个文件都有三组权限（属主 / 属组 / 其他人）× 三种操作（读 r=4、写 w=2、执行 x=1）：

```text
ls -l run.sh

# -rwxr-xr--  1 user dev  1024  run.sh

#  │└─组: r-x (5)   └─其他人: r-- (4)

#  └──属主: rwx (7)          → 即 754

chmod 755 run.sh    # 数字方式设置权限
chown user:dev f     # 改属主属组
```

#### 5.1 权限检查的时机与特殊位

内核在 `open()` 时检查权限：先看是不是 root（UID=0 则直接放行），再依次比对 属主→属组→其他人（**只匹配命中的第一组**，不会叠加）。三种特殊权限位：

- **setuid（4xxx）**：执行时临时获得文件属主身份，如 `passwd`（要写 /etc/shadow 必须是 root 身份）。
- **setgid（2xxx）**：同理作用于组；目录上 setgid 使新文件继承目录的组。
- **sticky（1xxx）**：目录上使用，用户只能删自己的文件，如 `/tmp` 的 `drwxrwxrwt`。

#### 5.2 用户体系：passwd / shadow / sudo

```bash
cat /etc/passwd

# 用户名:密码占位:UID:GID:描述:主目录:shell

# root:x:0:0:root:/root:/bin/bash    ← UID 0 是超权的唯一标志

```

真正的密码哈希在 /etc/shadow（仅 root 可读）。`sudo` 允许普通用户以 root 执行命令，授权规则在 `/etc/sudoers`。

#### 5.3 Android 的 UID 分配方案

| UID 范围    | 用途     | 例子                            |
|-----------|--------|-------------------------------|
| 0         | root   | adb root 后的 adbd              |
| 1000      | system | system_server、system_app      |
| 1001–2999 | 原生守护进程 | 1001=radio，1002=bluetooth     |
| 10000+    | 普通 APP | u0_a0 = 10000，u0_a123 = 10123 |
| 99000+    | 隔离进程   | 无任何权限的 `isolated` 进程          |

「u0_a123」拆解：u0 = 第 0 个 Android 用户（多用户/工作资料），a123 = APP 序号 123。同一个 APP 的所有组件共享 UID —— 这就是「签名相同的两个 APP 可以 sharedUserId 共跑一个沙箱」的原理。

#### 5.4 SELinux：从「自主」到「强制」

传统权限（DAC）的缺陷：进程拿到 root 后为所欲为。SELinux（MAC，强制访问控制）给每个进程/文件打安全标签（如 `u:r:platform_app:s0`），任何访问都要过策略白名单，**默认拒绝**。Android 5.0 起全量启用。排查 SELinux 拒绝：

```bash
adb shell dmesg | grep "avc: denied"
```

#### 5.5 Shell 脚本要点补充

```bash
#!/bin/bash
set -e                 # 出错立即退出（写脚本必加）
set -x                 # 打印每条执行的命令（调试用）

# 变量与判断

name="world"
echo "hello $name"
if [ -f "/data/local/tmp/x" ]; then echo "exists"; fi

# 常用判断符：-f 文件存在 -d 目录存在 -z 字符串为空 -eq 数值相等

# $(cmd) 取命令输出；退出码 $? 0=成功

```

**🤖 AOSP 的 .sh 都长这样**
`envsetup.sh`、`build/soong` 的辅助脚本全是 bash —— 读懂第 5 章，AOSP 构建脚本不再天书。

### 06 进程与线程：fork 与 Zygote

#### 6.1 进程的生命周期

进程 = 程序运行起来的实例。Linux 用一个进程描述符（task_struct）管理它，状态在 就绪/运行/睡眠/僵尸 等之间切换。

#### 6.2 fork()：Linux 的进程创建方式

Linux 创建新进程的方式很特别：**复制自己**。父进程调用 `fork()`，产生一个几乎一模一样的子进程（返回值区分父子），配合 `exec()` 加载新程序：

```c
pid_t pid = fork();          // 一分为二！
if (pid == 0)  { /* 子进程：返回 0 */ }
else           { /* 父进程：返回子进程 PID */ }
```

#### 6.1 进程状态机

| 状态                        | 含义             | 何时出现                   |
|---------------------------|----------------|------------------------|
| `R` Running/Runnable      | 在 CPU 上或排队等待   | 正常执行                   |
| `S` Interruptible Sleep   | 可被信号打断的睡眠      | **等 IO、等锁、epoll_wait** |
| `D` Uninterruptible Sleep | 不可打断（通常等磁盘）    | kill -9 都杀不掉的就是它       |
| `Z` Zombie                | 已退出但父进程还没 wait | 父进程未回收子进程              |
| `T` Stopped               | 被信号暂停          | Ctrl+Z / SIGSTOP       |

#### 6.2 fork 的完整机制

1. 内核复制当前进程的 task_struct、页表、文件描述符表（**fd 也被复制！**父子共享同一个打开文件偏移量）。
2. 物理内存**不复制**：父子页表都指向同一批物理页，全部标为只读（写时复制 COW）。
3. 任何一方首次**写**某页 → 触发缺页异常 → 内核复制该页 → 各自持有副本。读操作永远共享。
4. fork 返回两次（父子各一次），靠返回值区分身份。

#### 6.3 exec 族与僵尸/孤儿进程

```cpp
// 经典 fork+exec 模式：shell 执行命令的原理
pid_t pid = fork();
if (pid == 0) {
    execlp("ls", "ls", "-l", (char*)NULL);  // 换身不换 PID
    _exit(1);   // exec 失败才会走到这
}
int status;
waitpid(pid, &status, 0);   // 父进程回收子进程，防僵尸
```

- **僵尸进程**：子进程退出后内核保留其退出码等父进程 `wait()` 来取；父进程不取就一直占着 PID。大量僵尸说明父进程有 bug。
- **孤儿进程**：父进程先死，子进程被 **init（PID 1）收养**并负责 wait —— 所以孤儿无害，僵尸有害。
- **守护进程**：脱离终端、常驻后台的进程，标准创建法是 fork 后父进程退出 + setsid。

#### 6.4 线程：Linux 的「轻量进程」

Linux 没有为线程设计独立结构 —— 线程就是**共享地址空间等资源的进程**（clone 时传 `CLONE_VM|CLONE_FILES|CLONE_SIGHAND`）。内核统一以 task_struct 调度。1:1 模型：一个 pthread 对应一个内核调度实体。

```c
#include <pthread.h>

void* worker(void* arg) {
    printf("hello from thread %ld\n", (long)arg);
    return NULL;
}
int main() {
    pthread_t t;
    pthread_create(&t, NULL, worker, (void*)1);
    pthread_join(t, NULL);    // 等待结束（类似 Java join）
}
```

- **互斥锁底层**： uncontended 时 pthread_mutex 用用户态原子操作（零开销）；竞争时陷入 `futex` 系统调用睡眠。Java 的 synchroniz
ed 升级路径同理。
- **线程安全三件套**：互斥锁、条件变量（`pthread_cond_wait` ↔ Java 的 `Condition`）、信号量。

**🤖 Zygote 的完整工作流**
① 启动时按 `zygote.rc` 配置运行（app_process），创建 ART 虚拟机；② `preload()`：预加载 ~几千个常用类、系统资源、OpenGL；③ 进入 `runSelectLoop()`：监听 socket（收 AMS 的 fork 请求）—— 有趣：Zygote 自己用的是 **select** 而非 epoll，因为它 fd 极少且要防 fork 后 fd 泄漏；④ 收到请求 → `Zygote.forkAndSpecialize()`：fork → 子进程做「特化」（设 UID/GID、改进程名、启用调试属性）→ 反射调用 ActivityThread.main()。⑤ fork 用 COW，所有 APP 共享同一份预加载内存 —— **Android 省内存的第一设计**。另外新版 Android 还有 USAP（未特化应用进程池），提前 fork 好放着，进一步缩短启动。

### 07 内存管理：虚拟内存与 mmap

#### 7.1 虚拟内存

每个进程都有独立的**虚拟地址空间**，CPU 的 MMU 把虚拟地址翻译成物理地址。好处：隔离、按需加载、共享。

#### 7.2 mmap：内存映射 I/O

`mmap` 把文件（或匿名内存）映射进进程地址空间，之后**像访问普通内存一样访问文件**：

```cpp
void* p = mmap(NULL, 4096, PROT_READ | PROT_WRITE,
               MAP_SHARED, fd, 0);   // 共享映射
munmap(p, 4096);
```

#### 7.1 进程地址空间布局（64 位简化图）

```text
高地址 ┌───────────────┐
       │   内核空间      │  ← 用户态不可访问
       ├───────────────┤
       │   栈 ↓         │  ← 局部变量、函数调用帧（默认 8MB 上限）
       │               │
       │      ...      │
       │   mmap 区 ↓↑   │  ← 动态库、mmap 映射、匿名大块内存
       │               │
       │   堆 ↑         │  ← malloc/new（brk / mmap 分配）
       ├───────────────┤
       │  BSS（未初始化全局）│
       │  Data（已初始化全局）│
       │  Text（代码，只读） │
低地址 └───────────────┘
```

malloc 的策略：小内存用 `brk` 在堆顶扩展；大块（>128KB）直接 `mmap` 匿名映射 —— 所以 malloc 大内存「免费」，首次**写入**才真正分配物理页（又一次按需分配）。

#### 7.2 页表、TLB 与缺页中断

- 内存以 **4KB 页**为单位管理；虚拟地址 = 页号 + 页内偏移。多级页表（x86-64 四级）把虚拟页号翻译为物理页帧号。
- **TLB** 缓存最近的翻译结果，命中则零成本；进程切换要换页表（TLB 刷新）—— 这也是上下文切换有开销的原因之一。
- **缺页中断（Page Fault）**：访问的页不在物理内存时 CPU 触发异常，内核决定：从磁盘读入（swap/文件页）、分配零页（首次写匿名页）、COW 复制（fork 后首次写）、或段错误（非法地址 → SIGSEGV，就是 Java NPE 底下那层崩溃）。
- **页面回收**：内存紧张时内核按 LRU 回收「干净文件页」（直接丢弃，要时再读）或把「脏页」写回磁盘。Android 没 swap，靠压缩 zram + 杀进程。

#### 7.3 mmap 参数详解

| 参数   | 取值                        | 含义                              |
|------|---------------------------|---------------------------------|
| 映射类型 | `MAP_SHARED`              | 修改同步回文件/对其他映射者可见 —— **共享内存的基础** |
| 映射类型 | `MAP_PRIVATE`             | 写时复制，改动仅自己可见（加载 so 就用它）         |
| 来源   | fd = 文件                   | 文件映射                            |
| 来源   | `MAP_ANONYMOUS`           | 匿名映射（无文件，纯内存， fd 传 -1）          |
| 保护位  | PROT_READ/WRITE/EXEC/NONE | 违反保护 → SIGSEGV                  |

#### 7.4 mmap vs read/write 的性能本质

- `read()`：磁盘 → 内核页缓存 →（拷贝①）→ 用户缓冲区。两次拷贝、两次模式切换。
- `mmap`：磁盘 → 页缓存，用户直接映射页缓存，**零拷贝**、无系统调用（访问即数据）。
- 适合大文件随机访问、跨进程共享；小文件顺序读差别不大。Java 的 `MappedByteBuffer` 就是 mmap。

#### 7.5 OOM 与 Android 的内存策略

物理内存耗尽时内核启动 **OOM Killer**：按 `oom_score`（综合内存占用与优先级）挑进程 SIGKILL。Android 用 **LMK（Low Memory Killer Driver, lmkd）** 替代：结合 oom_score_adj（由 AMS 按进程重要性设置：前台 0 → 缓存进程 900+），内存压力从低重要性进程开始杀 —— **这就是「后台 APP 被杀」的真相，一个纯 Linux 机制。**

**🤖 mmap 在 Android 的三大应用（详解）**
① **Binder 一次拷贝**：进程与 Binder 驱动通信前先 `mmap(NULL, 1MB, PROT_READ, MAP_SHARED, binder_fd, 0)`。发送方数据经一次拷贝（用户态→内核）后，驱动直接把数据写入接收方 mmap 的缓冲区 —— 接收方 **read 都不用 read**，直接访问自己的地址空间。省掉传统管道/消息队列的第二次拷贝。
② **ASHMEM / SharedMemory**：匿名共享内存子系统，跨进程共享大块数据（ContentProvider 大数据、图标缓存）。
③ **图形/日志**：SurfaceFlinger 的图形缓冲（gralloc→dmabuf）、logcat 的环形缓冲区，全是 mmap。

### 08 I/O 与文件描述符

#### 8.1 文件描述符（fd）

进程打开的一切 I/O 资源（文件、管道、socket、eventfd……）都返回一个整数 —— **文件描述符**。默认三个：0=stdin、1=stdout、2=stderr（`2>&1` = 把 fd2 重定向到 fd1 的指向）。

#### 8.2 read/write 的阻塞问题

普通 `read(fd)` 在数据没准备好时**阻塞**挂起线程。线程要同时等 100 个来源时，三种方案：

| 方案           | 做法             | 缺陷          |
|--------------|----------------|-------------|
| 阻塞 + 多线程     | 每个 fd 一个线程     | 线程数爆炸，切换开销大 |
| 轮询（非阻塞）      | 循环试探每个 fd      | CPU 空转浪费    |
| **I/O 多路复用** | **一个线程等一批 fd** | ✅ 高效，工业标准   |

#### 8.1 fd 的三层结构

进程内 fd 数组（0,1,2…）→ 内核级「打开文件表」条目（记录**偏移量**、状态标志）→ inode。fork 复制 fd 数组但共享偏移量（父子写同一文件会互相推进位置）；dup/dup2 复制 fd 指向同一表项（重定向的底层原理）。`ulimit -n` 限制进程 fd 数（Android APP 默认 32768）—— fd 泄漏（打开不关）最终会报 `Too many open files`。

#### 8.2 read() 的完整路径

1. 用户态 `read(fd, buf, n)` → 系统调用进入内核。
2. VFS 层根据 fd 找到对应文件系统/设备的具体 read 实现。
3. **页缓存（Page Cache）**：数据在缓存直接拷给用户（快）；否则触发磁盘 I/O，进程睡眠（S 状态）。
4. 数据就绪，唤醒进程，返回实际读取字节数（0 = EOF）。

关键认知：**「阻塞」不是浪费，是省 CPU 的正当睡眠** —— 问题只在于一个线程只能等一个 fd，扩展性差。

#### 8.3 四种 I/O 模型（面试高频）

| 模型                   | 等待数据阶段           | 拷贝数据阶段        | 特点                    |
|----------------------|------------------|---------------|-----------------------|
| 阻塞 I/O               | 睡眠等待             | 阻塞            | 简单，一线程一连接             |
| 非阻塞 I/O              | 轮询返回 EWOULDBLOCK | 阻塞            | CPU 空转                |
| **I/O 多路复用**         | **epoll 等一批 fd** | 阻塞（在就绪的 fd 上） | **同步 I/O，epoll 属于此类** |
| 异步 I/O（io_uring/aio） | 内核全包             | 内核全包，完成后通知    | 真正的异步，新世代方案           |

分界线：**拷贝数据时线程是否被挂起**。多路复用在「数据就绪后 read 仍会短暂阻塞拷贝」，所以属于同步 I/O。

#### 8.4 C10K 问题

2000 年代服务器面对 1 万并发连接：线程方案 = 1 万线程 × 每线程 8MB 栈 = 灾难。I/O 多路复用让「一个线程管任意多连接」成为可能 —— Nginx、Redis、Netty、以及 **Android 的 Looper** 都是这个思想的产物。

**🤖 Android 主线程为什么不会卡死**
主线程的 Looper「没有消息时在干什么」？它在 `epoll_wait()` 里**休眠** —— 不占 CPU，直到新消息/事件把它唤醒。第 9 章展开。

### 09 I/O 多路复用与 epoll 机制 ⭐

#### 9.1 从 select 到 epoll

| API         | 机制                        | 问题                     |
|-------------|---------------------------|------------------------|
| `select`    | 每次把 fd 集合**整个拷贝进内核**，线性扫描 | fd 上限 1024；两次全量遍历；O(n) |
| `poll`      | 同 select，去掉数量限制           | 仍是全量拷贝 + 线性扫描          |
| **`epoll`** | 内核维护红黑树 + 就绪链表，**事件回调驱动** | ✅ O(1)，百万连接无压力         |

#### 9.2 epoll 三个核心 API

```cpp
int epfd = epoll_create1(0);              // ① 创建实例

struct epoll_event ev = { .events = EPOLLIN, .data.fd = listen_fd };
epoll_ctl(epfd, EPOLL_CTL_ADD, listen_fd, &ev);   // ② 注册监听

int n = epoll_wait(epfd, events, 64, -1); // ③ 等事件（无则休眠）
for (int i = 0; i < n; i++) handle(events[i].data.fd);
```

#### 9.3 工作原理图解

① epoll_create

内核创建 eventpoll 对象：红黑树存监听 fd，就绪链表 rdlist 存就绪事件

② epoll_ctl ADD

fd 挂入红黑树，并在设备等待队列注册回调

③ 数据到达

设备数据就绪 → 触发回调：fd 入就绪链表，唤醒 epoll_wait 的进程

④ epoll_wait 返回

就绪链表内容拷回用户态，应用逐个处理

#### 9.1 select 为什么慢 —— 理解它才能理解 epoll 的每一步优化

1. **fd_set 是位图**（1024 位上限）：每次调用要把整个位图从用户态拷进内核，返回后再拷出。
2. **内核线性扫描全部 1024 个 fd** 检查就绪，哪怕只有 1 个活跃 —— O(n)。
3. **用户拿到后还要再线性扫描一遍** 找出就绪的。
4. select 返回后 fd_set 被内核修改（清掉未就绪位），**每次调用前都要重置**。

结论：连接数越多、活跃连接占比越低，select 越浪费 —— 大量工作花在「重新提交」和「无效扫描」上。

#### 9.2 epoll 内核数据结构

- **eventpoll 对象**：epoll_create 时创建，也是一个文件（有自己的 fd）。
- **红黑树**：存放所有被监听的 epitem（epoll 条目）。增删查 O(log n)，且**注册一次永久有效** —— 消灭「每次重拷」。
- **就绪链表 rdllist**：数据到达时由**设备回调**填入 —— 消灭「无效扫描」，epoll_wait 只处理已就绪的，O(就绪数)。
- **等待队列 + 回调 ep_poll_callback**：epoll_ctl 时在每个被监听设备的等待队列上挂回调；数据到达 → 设备唤醒等待者时顺带执行回调 → epitem 加入 rdllist → 唤醒睡在 epoll_wait 上的进程。

一句话总结：**select 是「每次问一遍所有人」，epoll 是「有事的人自己来报告」。**（由轮询模型变为事件订阅/推送模型。）

#### 9.3 LT 与 ET 的底层区别

- **LT（水平触发）**：epoll_wait 返回后，若 fd 还有数据未读完，epitem **会再次被放回 rdllist** —— 下次继续报告。编程友好，不怕漏读。
- **ET（边缘触发）**：只在状态变化瞬间（空→非空）报告**一次**，之后 epitem 不回 rdllist。必须配非阻塞 fd 循环读到 `EAGAIN`，否则残余数据永远无人处理 —— 这是 ET 的经典 bug。
- Netty/Redis 用 ET 压榨性能；业务代码、Looper 用 LT 省心。

```cpp
// ET 模式的标准读法
fcntl(fd, F_SETFL, O_NONBLOCK);        // 必须非阻塞
while (1) {
    int n = read(fd, buf, sizeof(buf));
    if (n > 0) { /* 处理数据 */ continue; }
    if (n == 0) { /* 对端关闭 */ break; }
    if (errno == EAGAIN) break;        // 读干净了，等下次事件
}
```

#### 9.4 epoll 的适用边界

- 连接多、活跃少（如长连接推送、IM、网关）→ epoll 优势巨大。
- 连接少且都活跃（如内部数据库连接）→ select/poll 甚至阻塞多线程也够用。
- epoll 不适用于磁盘文件（磁盘永远「就绪」，无意义）—— 它是为 socket/管道/eventfd 这类**真异步设备**设计的。Android Looper 只监听少量高价值 fd（eventfd、消息队列 fd），正中靶心。

#### 9.5 逐行对照 AOSP 的 Looper 源码

打开 `system/core/libutils/Looper.cpp`：

```cpp
// 构造函数（简化）—— 和第 12 章实验几乎一样！
Looper::Looper(...) {
    mEpollFd = epoll_create1(EPOLL_CLOEXEC);        // ① 建实例
    struct epoll_event eventItem;
    eventItem.events = EPOLLIN;
    eventItem.data.fd = mWakeEventFd.get();          // eventfd 作唤醒源
    epoll_ctl(mEpollFd, EPOLL_CTL_ADD, mWakeEventFd.get(), &eventItem);  // ② 注册
}

// pollInner —— Looper.loop() 的心脏（简化）
int Looper::pollInner(int timeoutMillis) {
    int eventCount = epoll_wait(mEpollFd, eventItems, EPOLL_MAX_EVENTS, timeoutMillis); // ③ 睡到被唤醒
    for (int i = 0; i < eventCount; i++) {
        if (fd == mWakeEventFd.get()) { awoken(); /* 读掉 eventfd，消化唤醒 */ }
        else { /* 分发给注册的 NativeMessageQueue/其他 fd 监听者 */ }
    }
    // ④ 回到 Java 层取 MessageQueue 中到期的 Message 执行
}
```

唤醒链条：`Handler.sendMessage` → Java MessageQueue.enqueueMessage 发现「插到了队首」→ `nativeWake()` → 向 mWakeEventFd `write(1)` → 内核回调把 fd 放入 rdllist 并唤醒主线程 → epoll_wait 返回 → awoken() 读掉数据 → 处理消息。**完整闭环，没有一个环节是魔法。**

**🤖 验证实验**
① `adb shell cat /proc/<app_pid>/wchan` → 主线程睡在 `ep_poll`；
② `adb shell ls -l /proc/<app_pid>/fd | grep eventpoll` → 能看到主线程持有的 epoll fd 和 eventfd；
③ IDE 断点停在 `Looper.loop()` 时看线程栈 → `nativePollOnce → epoll_wait`。三步实锤。

### 10 进程间通信（IPC）

Linux 提供多种 IPC，Android 的 Binder 是最特殊的一个：

| IPC 方式         | 原理                     | Android 对应          |
|----------------|------------------------|---------------------|
| 管道 pipe / FIFO | 内核缓冲区，单向字节流            | 少用                  |
| 消息队列 / 信号量     | System V / POSIX       | Android 不用          |
| 共享内存           | mmap 同一块物理内存，零拷贝       | ASHMEM、SharedMemory |
| 信号 signal      | 异步通知（如 SIGKILL）        | 杀进程、异常信号处理          |
| socket         | 网络/Unix domain 套接字     | Zygote 通信、logd      |
| **Binder**     | 自研驱动 + mmap 一次拷贝 + C/S | **Android IPC 主体**  |

#### 10.1 各 IPC 方式细节

##### 管道

`pipe(fd)` 创建两个 fd：fd[1] 写入、fd[0] 读出，内核 64KB 环形缓冲区，单向。shell 的 `|` 就是它。有名管道（FIFO）以文件名存在，无亲缘关系进程也能用。

##### 信号

| 信号               | 编号     | 含义                                   |
|------------------|--------|--------------------------------------|
| SIGKILL          | 9      | 强制杀死，**不可捕获不可忽略**                    |
| SIGSEGV          | 11     | 非法内存访问 → Native 崩溃（Java 层看到的是 crash） |
| SIGTERM / SIGINT | 15 / 2 | 请求终止 / Ctrl+C（可捕获做清理）                |
| SIGPIPE          | 13     | 向已关闭的管道写 → 默认杀进程（网络编程要忽略它）           |

信号是「异步打断」：内核在进程从内核态返回的检查点投递，进程跳去执行注册的 handler。Android 的 crash 处理器（tombstone 生成）就是捕获 SIGSEGV 等信号实现的。

##### 共享内存

最快 IPC：数据零拷贝（双方直接访问同一物理页），但**只提供共享，不提供同步** —— 必须配信号量/mutex。Linux 传统用 System V shm 或 `shm_open+mmap`；Android 用 ashmem（匿名共享内存）+ 新一代 **dmabuf**（图形缓冲区统一方案）。

#### 10.2 Binder 架构四件套

- **Binder 驱动**（/dev/binder）：真正的数据搬运工，运行在内核。
- **ServiceManager**：全局「电话簿」，服务按名字注册/查询（handle<→IBinder 映射）。
- **Client**：拿到代理对象（Proxy），调用像本地方法。
- **Server**：Binder 线程池里处理请求（默认 16 线程）。

#### 10.3 Binder 一次拷贝的完整流程

1. Server 启动时对 binder fd 执行 `mmap`（默认 1MB-8KB 接收缓冲区，映射到自己的用户空间）。
2. Client 调用 `ioctl(BINDER_WRITE_READ)`，数据从 **Client 用户态 → 内核 Binder 缓冲区（拷贝①，也是唯一一次）**。
3. 驱动根据目标 handle 找到 Server，把数据直接写入 Server mmap 出来的那块用户空间（内核与该区域共享 —— **无需第二次拷贝**），并通知 Server 线程。
4. Server 直接在自己的地址空间里读到完整数据，处理，原路返回。

对比传统管道/消息队列：用户态A → 内核 → 用户态B，共两次拷贝。Binder 借 mmap 把「内核→接收方」那段变成零成本。这依赖一个关键约束：**接收缓冲区对内核和接收方进程同时可见** —— mmap 的 MAP_SHARED 恰好提供这种能力（第 7 章知识的直接应用）。

#### 10.4 一次 AIDL 调用的完整旅程

`IXxxService.getXXX()` → Proxy 把参数打包成 Parcel（序列化）→ transact() → native 层 IPCThreadState::talkWithDriver() → ioctl 进驱动 → 驱动路由 → Server 端 Stub.onTransact() → 反序列化 → 执行真实实现 → 返回值反向走一遍。Java 层 Framework（AMS/WMS）与 APP 之间、SystemServer 内部服务之间，全走这条路。

**🤖 为什么 Android 不用现成 IPC**
① 性能：mmap 一次拷贝；② 安全：内核校验 UID/PID 无法伪造（socket 对方身份可伪造）—— Android 权限体系的根基；③ 模型：面向对象 + 线程池 + 死亡通知，天然适合 C/S。`/dev/binder`（APP）、`/dev/hwbinder`（HAL）、`/dev/vndbinder`（厂商）三节点实现供应商隔离（Treble 架构）。

### 11 Android 中的 Linux 全景图

```text
┌─────────────────────────────────────────────┐
│  APP 层（Activity / Service / ...）          │
│    ↑↓ Binder (mmap 一次拷贝)                 │
│  Framework Java 层（SystemServer / AMS / WMS）│
│    ↑↓ JNI                                   │
│  Native 层（Looper=epoll / ART / Bionic）     │
│    ↑↓ 系统调用 fork / mmap / epoll_wait ...  │
│  Linux 内核（进程调度 / 内存管理 / Binder 驱动）│
└─────────────────────────────────────────────┘
```

#### 开机流程速览

1. **Bootloader** → 加载内核。
2. **内核启动** → 启动第一个用户态进程 `init`（PID=1）。
3. **init** → 解析 `init.rc`，fork 出 zygote、各守护进程。
4. **Zygote** → 启动 ART、预加载资源，fork 出 `system_server`。
5. **system_server** → 运行 AMS/WMS 等，通过 Binder 服务所有 APP。
6. **APP 启动** → AMS 通知 Zygote → fork 出 APP 进程 → 主线程进入 `Looper.loop()`（epoll 循环）。

#### 11.1 开机流程逐步展开

##### 阶段一：Bootloader → 内核

上电 → 芯片 ROM → Bootloader（初始化内存/时钟，Android 还会校验分区签名，Verified Boot）→ 加载内核镜像与 ramdisk 到内存 → 跳转内核入口。

##### 阶段二：内核初始化

内核自解压 → 初始化内存管理、调度器、各子系统/驱动 → 挂载根文件系统 → **创建 1 号进程 init**（用户态第一个进程，所有进程的祖先；它死了内核 panic）。之后内核退居幕后，负责 syscall/中断/调度。

##### 阶段三：init 与 init.rc

Android 的 init 不是 Systemd，它做四件事：

1. 挂载 /dev、/proc、/sys，启动属性服务（`getprop/setprop` 的后端，`/dev/__properties__` 共享内存实现 —— 又见 mmap）；
2. 解析 `init.rc` 等脚本：定义 Service（如 zygote、audioserver）与触发器；
3. 启动各 Service（fork+exec）；维护子进程（死了按需重启 —— 1 号进程收养孤儿的 Android 实践）；
4. SELinux 策略加载。

```bash

# init.zygote64.rc 片段 —— zygote 就是个 init service

service zygote /system/bin/app_process64 -Xzygote /system/bin --zygote --start-system-server
    class main
    socket zygote stream 660 root system    # init 代建 unix socket，AMS 靠它请求 fork
    onrestart restart audioserver           # zygote 重启时连带重启这些服务
    onrestart restart zygote_secondary
```

##### 阶段四：Zygote → SystemServer

1. app_process 启动 → 创建 ART 虚拟机 → 注册 JNI 函数。
2. `ZygoteInit.main()`：preloadClasses（~数千个类）、preloadResources、preloadOpenGL。
3. `forkSystemServer()`：fork 出 system_server —— 它运行 AMS、WMS、PMS 等 80+ 系统服务，是 Framework Java 层的「大脑」。
4. Zygote 进入 `runSelectLoop()`，监听 zygote socket 等 fork 请求。

##### 阶段五：冷启动一个 Activity 的完整时序

1. Launcher（本身也是 APP）通过 **Binder** 调 AMS 的 `startActivity`。
2. AMS 检查目标进程不存在 → 通过 socket 通知 Zygote「fork 一个 UID=xx 的进程」。
3. Zygote **fork()**（COW 共享预加载资源）→ 子进程特化 → 反射进入 `ActivityThread.main()`。
4. `ActivityThread.main()`：创建主线程 Looper + MessageQueue → `Looper.loop()` 挂起在 **epoll_wait**。
5. APP 通过 Binder 向 AMS attachApplication 注册自己 → AMS 依次调度 Application.onCreate → Activity 生命周期。

**🤖 融会贯通**
这一个流程里用到了：init 进程模型（第 5 章）、fork+COW（第 6 章）、共享内存属性系统（第 7 章）、socket+Binder（第 10 章）、epoll 事件循环（第 9 章）。把第 11 章讲透了，等于把前 10 章串成一条线。

### 12 动手实验：epoll 最小示例

在 WSL / Linux 终端保存为 `epoll_demo.c`，编译运行，亲手感受事件驱动：

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/epoll.h>
#include <sys/eventfd.h>

int main() {
    int epfd = epoll_create1(0);      // ① epoll 实例
    int efd  = eventfd(0, EFD_NONBLOCK); // ② 唤醒源 eventfd

    struct epoll_event ev = { .events = EPOLLIN, .data.fd = efd };
    epoll_ctl(epfd, EPOLL_CTL_ADD, efd, &ev);   // ③ 注册

    if (fork() == 0) {               // ④ 子进程 3 秒后唤醒
        sleep(3);
        uint64_t one = 1;
        write(efd, &one, sizeof(one));
        return 0;
    }

    printf("主循环进入 epoll_wait，休眠中...\n");
    struct epoll_event events[8];
    int n = epoll_wait(epfd, events, 8, -1);  // ⑤ 睡到被唤醒
    printf("被唤醒！就绪 fd 数 = %d\n", n);

    uint64_t val; read(efd, &val, sizeof(val));
    printf("读完事件，将再次休眠 —— 这就是 Looper.loop()\n");
    return 0;
}

```

```bash
gcc epoll_demo.c -o demo && ./demo
```

#### 12.1 逐行深挖

##### eventfd：比管道更轻的「信号灯」

- `eventfd(0, 0)` 创建一个内核维护的 64 位计数器，暴露成一个 fd。write 加计数、read 取走计数并归零。
- 对比管道：eventfd 只占一个 fd、几乎零内存、语义纯粹（只为「通知」）。所以 Looper 选它做唤醒源。
- android 上同样有（Bionic 支持完整）—— Native 服务里到处是它。

##### fork 在本例的巧思

子进程 fork 时**继承了 efd 的 fd**（第 6 章讲过 fork 复制 fd 表）—— 所以父子操作的是**同一个 eventfd 对象**，子进程 write 的计数父进程能读到。这验证了两章知识的联动。

##### epoll_wait 的返回值语义

- 返回 n>0：events 数组里前 n 个是就绪事件（每个含 events 触发的事件类型位 + data 你注册时的数据）。
- 返回 0：timeout 到期无事件（本例 timeout=-1 不会发生）。
- 返回 -1 且 errno=EINTR：被信号打断，正常重启循环即可。

#### 12.2 观察与调试技巧

```bash

# 跑起来后另开终端观察

strace -f -e trace=epoll_create1,epoll_ctl,epoll_wait,eventfd2,write,read ./demo

# strace 逐条打印系统调用 —— 你会亲眼看到 ⑤ 处阻塞、3 秒后返回的完整过程

cat /proc/<demo_pid>/fdinfo/<epfd>   # 看这个 epoll 实例里挂了哪些被监听 fd
```

#### 12.3 进阶练习（由易到难）

1. 把 fork+sleep 换成「终端输入唤醒」：再注册 stdin（fd=0），在终端敲字唤醒。
2. 用两个 eventfd 模拟「消息优先级」：高优先级 fd 就绪时优先处理。
3. 加上 timeout：epoll_wait 的第 4 参换成 5000ms，体会 Looper 的 nextTimeout 机制（Java 层 postDelayed 的底层就是算出最近到期时间传给 epoll_wait！）。
4. 终极：用 socketpair + epoll 写一个「单线程聊天服务器」，两个客户端 fd + eventfd 一起监听。

**🤖 与 Looper 对齐的最后一块拼图**
Handler 的 `postDelayed(msg, 5000)` 为什么能「睡满 5 秒准点醒」？MessageQueue.next() 计算队首延迟消息的剩余时间，作为 `nativePollOnce(timeout)` 的参数传给 `epoll_wait` —— **定时唤醒不靠轮询、不靠 Timer 线程，就是 epoll_wait 的 timeout 参数。**现在你连这个都懂了。

### 13 学习路线与资源推荐

#### 13.1 推荐顺序

1. **第 1 周**：第 1–5 章 + WSL 里每天用命令行完成日常操作。
2. **第 2–3 周**：第 6–8 章，亲手写 fork / mmap / pthread 小程序。
3. **第 4 周**：吃透第 9 章 epoll + 第 12 章实验，再读 Looper.cpp 对照。
4. **之后**：读《Android 开发艺术探索》IPC 章节 → 进 AOSP 看 init / Zygote。

#### 13.2 书籍与资源

| 资源                                        | 定位                 |
|-------------------------------------------|--------------------|
| 《Linux 命令行与 Shell 脚本编程大全》                 | 入门命令与脚本，工具书        |
| 《Linux/UNIX 系统编程手册》（TLPI）                 | 系统编程圣经，查 API 原理必翻  |
| 《Unix 环境高级编程》（APUE）                       | 经典，进程/文件/I/O 章节    |
| 《深入理解 Linux 内核》                           | 进阶内核原理（选读）         |
| 《Android 开发艺术探索》《深入理解 Android 内核设计思想》     | Linux × Android 映射 |
| AOSP：Looper.cpp、AndroidRuntime、ZygoteInit | 最好的实战教材            |

#### 13.1 每本书怎么读（避免劝退）

- **命令书**：只读前 10 章，之后当字典。别背命令 —— 用多了自然会。
- **TLPI**：全书 1500+ 页，别通读！只读与目标相关的章节：进程（24–28 章）、信号（20–22）、线程（29–32）、IPC（43–53）。每章配 30 行小实验。
- **APUE vs TLPI**：二选一即可（内容高度重叠）。TLPI 更新更细，优先 TLPI。
- **内核书**：等框架层问题把 you 引到内核再查（如「epoll 回调怎么注册的」），带着问题读《深入理解 Linux 内核》对应章。
- **Android 侧**：《Android 开发艺术探索》第 10–12 章（IPC/消息机制/源码阅读法）衔接最好；进阶直接读源码。

#### 13.2 在线源码与实验环境

- **cs.android.com**：Google 官方 AOSP 在线源码，支持全库跳转搜索，不需要本地编译整个 AOSP。
- **elixir.bootlin.com**：Linux 内核源码在线浏览（选与手机相同的大版本，如 android14-5.15 分支）。
- 本机模拟 Android 行为：WSL 里直接写 POSIX 程序（本教程第 12 章实验即可跑）。
- 真机观察：adb + /proc + simpleperf（Android 自带的 perf）。

#### 13.3Framework 进阶主题预告（学完本教程后）

| 主题                     | 依赖的 Linux 知识                    |
|------------------------|---------------------------------|
| Binder 驱动源码（binder.c）  | mmap、ioctl、内核驱动模型               |
| ART GC 与内存             | mmap、mprotect、信号（SIGSEGV 用作写屏障） |
| cgroup 与后台管控           | /sys/fs/cgroup、进程调度             |
| ftrace / perfetto 性能分析 | 内核 trace 机制、系统调用                |
| SELinux 策略编写           | 第 5 章安全模型                       |

**⚠️ 避坑建议（最后强调）**
① 不要一上来啃内核源码或 TLPI 全书 —— 先「命令→系统调用→Android 映射」建骨架，再按需深入；
② 不要只看不练 —— 每章小代码必须亲手编译运行；
③ 遇到不理解的 Android 行为，先想「Linux 会怎么做」，往往迎刃而解。

### 14 实战复盘：三次动手实验全记录

本章是 **WSL2 环境下亲手实验的完整复盘**——把第 3~12 章的知识真正跑通的全程记录，包括踩过的坑。实验代码：`epoll_demo.c`（基础唤醒）、`epoll_demo2.c`（双事件源）、`epoll_demo3.c`（定时机制）。

| 实验                         | 验证的知识点                 | 对应 Android 机制                     |
|----------------------------|------------------------|-----------------------------------|
| demo1：epoll + eventfd 基础唤醒 | epoll 三 API、fork、fd 分配 | Looper 休眠/唤醒（nativeWake）          |
| demo2：stdin + eventfd 双事件源 | 单线程多路分发、LT 行为、事件路由     | Looper.loop() 主循环形态               |
| demo3：timeout 定时唤醒         | epoll_wait 超时机制、单调时钟   | postDelayed / MessageQueue.next() |

#### 14.1 环境实录：WSL2 + WSLg

环境：**Windows 10 22H2（19045）+ WSL 3.0.1 + WSLg 1.0.79**（`wsl --install` 一条命令装好，必须重启一次让虚拟机平台生效）。跑 GUI 桌面用 WSLg 原生支持（`startxfce4` 直接弹窗），无需 xrdp。

**踩坑记录：**

- **XFCE 通知守护进程报错**（wlr-layer-shell 不支持）—— WSLg 的 Weston 合成器不支持该协议，只影响"桌面弹通知"功能，可无视。
- **nano 粘贴中文乱码** —— 剪贴板粘贴路径的编码问题。根治：locale 设为 UTF-8（`sudo locale-gen en_US.UTF-8 && sudo update-locale LANG=en_US.UTF-8`）；更稳的方式是从 Windows 磁盘直接拷文件（`cp /mnt/d/... ~/`），完全绕开剪贴板。

#### 14.2 demo1 复盘：epoll + eventfd 基础唤醒

##### 完整源码（epoll_demo.c）

```c
#include <stdio.h>
#include <unistd.h>
#include <stdint.h>
#include <sys/epoll.h>
#include <sys/eventfd.h>

int main() {
    // 创建 epoll 实例和一个 eventfd（可读写的"事件管道"）
    int epfd = epoll_create1(0);
    int efd  = eventfd(0, EFD_NONBLOCK);

    struct epoll_event ev = { .events = EPOLLIN, .data.fd = efd };
    epoll_ctl(epfd, EPOLL_CTL_ADD, efd, &ev);

    // 模拟 3 秒后唤醒（另开一个子进程写入 eventfd）
    if (fork() == 0) {
        sleep(3);
        uint64_t one = 1;
        write(efd, &one, sizeof(one));   // 唤醒！
        return 0;
    }

    printf("主循环进入 epoll_wait，休眠中...\n");
    fflush(stdout);
    struct epoll_event events[8];
    int n = epoll_wait(epfd, events, 8, -1);
    printf("被唤醒！就绪 fd 数 = %d\n", n);

    // 读取 eventfd 清除事件
    uint64_t val; read(efd, &val, sizeof(val));
    printf("读完事件，epoll_wait 将再次休眠 —— 这就是 Looper.loop()\n");
    return 0;
}

```

##### strace 逐行解剖

用 `strace -f -e trace=epoll_create1,epoll_ctl,epoll_wait,eventfd2,write,read ./demo` 抓到完整系统调用流：

```text

# 第一行惊喜：这不是你的代码，是动态链接器在加载 libc！

read(3, "\177ELF\2\1\1\3...", 832) = 832    # \177ELF = ELF 文件魔数 7F 45 4C 46

eventfd2(0, EFD_NONBLOCK)               = 4      # eventfd 拿到 fd=4
epoll_create1(0)                        = 3      # epoll 实例拿到 fd=3
epoll_ctl(3, EPOLL_CTL_ADD, 4, ...)     = 0      # 注册：fd3 监听 fd4

[pid 4517] write(1, ...) = 42                    # 父进程：写 stdout（fd=1）
[pid 4517] epoll_wait(3 <unfinished ...>         # 父进程睡进内核（这 3 秒零 CPU）
[pid 4518] write(4, "\1\0\0\0\0\0\0\0", 8) = 8   # 子进程：往 eventfd 写数字 1（唤醒令牌！）
[pid 4517] <... epoll_wait resumed>, [{events=EPOLLIN, ...}], -1) = 1  # 被唤醒，1 个 fd 就绪
[pid 4517] read(4, "\1\0\0\0\0\0\0\0", 8) = 8    # 读走计数器 = 子进程写的那个数字
--- SIGCHLD {si_pid=4518, ...} ---               # 子进程退出，内核发信号通知父进程

```

**三个关键发现：**

1. **fd 编号从 3 开始** —— 0/1/2 被 stdin/stdout/stderr 占用，应验第 8 章。
2. **唤醒的物理本质**：eventfd 唤醒 = 子进程写入的 8 字节数字（小端序的 1）躺在内核缓冲区里，被父进程 read 走。看得见摸得着。
3. **<unfinished ...> / resumed>** 是 strace 标记"调用阻塞中→已返回"，睡眠全过程一目了然。

##### 问答一：进程编号识别错了吗？

没有。多进程 strace 输出会**交错**导致看起来错乱（加上行缓冲没刷新），按 pid 分组读就清晰了：父进程走 epoll_wait 分支，子进程只执行 fork 后的 if 块（sleep + write + return）。

##### 问答二：为什么 epoll 和 eventfd 也占 fd 编号？

这是「一切皆文件」哲学的精髓：**fd 不只是文件编号，而是内核对象的统一句柄**。内核把 eventfd（64 位计数器）、epoll 实例（eventpoll 对象）等都包装成"匿名文件"挂到 VFS 上，于是 open/read/write/close/epoll 这套接口对万物通用。epoll 之所以能监听 eventfd、socket、管道而无需任何适配代码，就是因为它们都是 fd。冷知识：epoll 实例本身也是 fd，甚至可以被另一个 epoll 监听。

#### 14.3 demo2 复盘：单线程双事件源

##### 完整源码（epoll_demo2.c）

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <stdint.h>
#include <errno.h>
#include <sys/epoll.h>
#include <sys/eventfd.h>

#define MAX_EVENTS 8
#define BUF_SIZE  256

int main() {
    int epfd = epoll_create1(0);
    if (epfd < 0) { perror("epoll_create1"); exit(1); }

    // ---- 事件源 1：eventfd（3 秒后由子进程触发）----
    int efd = eventfd(0, EFD_NONBLOCK);
    struct epoll_event ev1 = { .events = EPOLLIN, .data.fd = efd };
    epoll_ctl(epfd, EPOLL_CTL_ADD, efd, &ev1);

    // ---- 事件源 2：stdin（fd=0，终端敲字触发）----
    struct epoll_event ev2 = { .events = EPOLLIN, .data.fd = STDIN_FILENO };
    epoll_ctl(epfd, EPOLL_CTL_ADD, STDIN_FILENO, &ev2);

    // 子进程 3 秒后唤醒（模拟一次"系统通知"）
    if (fork() == 0) {
        sleep(3);
        uint64_t one = 1;
        write(efd, &one, sizeof(one));
        return 0;
    }

    printf("=== 事件循环启动 ===\n");
    printf("  1. 敲字+回车 → stdin 事件  2. 等 3 秒 → eventfd 事件  3. quit → 退出\n\n");
    fflush(stdout);

    int running = 1;
    while (running) {
        // 核心：一个线程同时等待两个 fd，谁就绪处理谁
        struct epoll_event events[MAX_EVENTS];
        int n = epoll_wait(epfd, events, MAX_EVENTS, -1);
        if (n < 0) {
            if (errno == EINTR) continue;   // 被信号打断，重启循环
            perror("epoll_wait"); break;
        }

        for (int i = 0; i < n; i++) {
            int fd = events[i].data.fd;    // 路由表：注册时塞什么，唤醒时拿回什么

            if (fd == efd) {
                // LT 模式：不读清计数器会反复触发！
                uint64_t val;
                read(efd, &val, sizeof(val));
                printf("[事件] eventfd 被唤醒（计数=%lu）—— 相当于 nativeWake()\n",
                       (unsigned long)val);
                fflush(stdout);
            } else if (fd == STDIN_FILENO) {
                char buf[BUF_SIZE];
                ssize_t len = read(STDIN_FILENO, buf, sizeof(buf) - 1);
                if (len <= 0) continue;
                buf[len] = '\0';
                if (buf[len - 1] == '\n') buf[len - 1] = '\0';

                printf("[事件] stdin 就绪，你输入了: \"%s\"  (read=%zd 字节)\n", buf, len);
                fflush(stdout);
                if (strcmp(buf, "quit") == 0) running = 0;
            }
        }
    }

    close(efd);
    close(epfd);
    return 0;
}

```

实测：终端敲字触发 stdin 事件、3 秒 eventfd 触发唤醒事件，互不干扰，输入 `quit` 优雅退出。

- **data.fd 是"事件→处理器"路由表**：注册时塞什么，唤醒时拿回什么。真实项目（包括 Looper）常用 `data.ptr` 塞对象指针。
- **LT 模式必须读清事件**：eventfd 计数器非零时每次 epoll_wait 都会继续报告——不 read 清零就死循环刷屏。
- **EINTR 要 continue 重试**：epoll_wait 被 SIGCHLD 之类信号打断返回 -1 不是错误。
- **回显先于程序输出的原因**：敲键回显由内核 tty 驱动立即完成，不经过程序；程序响应要走"唤醒→事件循环→printf"链路，两条输出路径时序不同。

##### UTF-8 字节数彩蛋

实测输入统计：`"Hello"` → read=6（5+换行）、`"quit"` → read=5、`"你好！"` → **read=10**。三个字符为什么 10 字节？UTF-8 中汉字和全角标点各占 3 字节：3+3+3=9，加换行 = 10。这就是中文乱码问题的底层根源——**字符数 ≠ 字节数**，Android 里 `String.length()` 是字符数，处理协议/文件时混淆两者是经典中文 bug。

#### 14.4 demo3 复盘：postDelayed 的真相

##### 完整源码（epoll_demo3.c，已修复 printf 参数缺失的 UB）

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <stdint.h>
#include <time.h>
#include <errno.h>
#include <sys/epoll.h>
#include <sys/eventfd.h>

#define MAX_EVENTS 4

// 取当前时间（毫秒）—— 对应 Android 的 SystemClock.uptimeMillis()
static long now_ms(void) {
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);   // 单调时钟：改系统时间不影响延时
    return (long)ts.tv_sec * 1000 + ts.tv_nsec / 1000000;
}

int main() {
    int epfd = epoll_create1(0);
    int efd  = eventfd(0, EFD_NONBLOCK);
    struct epoll_event ev = { .events = EPOLLIN, .data.fd = efd };
    epoll_ctl(epfd, EPOLL_CTL_ADD, efd, &ev);

    // 子进程：模拟"别人在 2 秒后发来一条即时消息"
    if (fork() == 0) {
        sleep(2);
        uint64_t one = 1;
        write(efd, &one, sizeof(one));   // 相当于 Handler.sendMessage()
        return 0;
    }

    // ---- 模拟消息队列：postDelayed 排一条 5 秒后执行的"定时消息" ----
    long delayed_exec_at = now_ms() + 5000;   // 对应 handler.postDelayed(msg, 5000)

    printf("[%4ld ms] postDelayed：排了一条定时消息，5 秒后执行\n", now_ms());
    printf("[%4ld ms] 主循环进入 epoll_wait(timeout=...)\n", now_ms());
    fflush(stdout);

    int running = 1;
    while (running) {
        // ===== 关键代码：MessageQueue.next() 的做法 =====
        long timeout = delayed_exec_at - now_ms();  // 队首延迟消息到期时间 - 当前时间
        if (timeout < 0) timeout = 0;              // 已到期，立即返回
        struct epoll_event events[MAX_EVENTS];
        int n = epoll_wait(epfd, events, MAX_EVENTS, (int)timeout);

        // ================================================

        if (n < 0) {
            if (errno == EINTR) continue;
            perror("epoll_wait"); break;
        }

        if (n == 0) {
            // 返回 0 = 纯超时唤醒（无事件，时间到了）→ 定时消息该执行了
            printf("[%4ld ms] ★ 超时唤醒！定时消息到期，现在执行它\n", now_ms());
            fflush(stdout);
            delayed_exec_at = 0;
            running = 0;
            continue;
        }

        for (int i = 0; i < n; i++) {
            if (events[i].data.fd == efd) {
                uint64_t val;
                read(efd, &val, sizeof(val));
                // 即时消息打断了定时睡眠：处理完重算 timeout 回去睡
                printf("[%4ld ms] [事件] 被即时消息唤醒（还剩 %ld ms 定时消息才到期）\n",
                       now_ms(), delayed_exec_at - now_ms());
                fflush(stdout);
            }
        }
    }

    printf("[%4ld ms] 主循环退出\n", now_ms());
    close(efd);
    close(epfd);
    return 0;
}

```

实测时间线（毫秒级精确）：`0ms 排队 → 2000ms 被即时消息提前唤醒 → 重算剩余 timeout=3000 → 5000ms 超时唤醒执行定时消息`。三个结论：

1. **postDelayed 没有定时器线程**：定时完全由 epoll_wait 的 timeout 参数实现，睡满即醒，零 CPU。
2. **即时消息会打断定时睡眠**：事件唤醒后处理消息、重新计算剩余时间、继续睡——与 nativeWake 打断 nativePollOnce 的行为一致。
3. **timeout 三种取值 = Looper 三种状态**：-1 无限睡（队列空）、>0 睡到事件或到期（有延迟消息）、0 立即返回（有到期消息）。

##### 意外收获：亲手抓到一个未定义行为（UB）

demo 初版输出过一个天文数字时间戳 `[102312510074896 ms]` —— 原因是 `printf("[%4ld ms] ...")` **格式串有 %ld 却没传参数**，printf 便去寄存器里乱取一个值。修法：补上参数；预防：编译永远带 `-Wall`（会警告 `format '%ld' expects a matching 'long' argument`）。这就是 UB 的真实模样：不崩溃、不报错、输出垃圾——Android Native 层诡异崩溃多源于此类问题。

#### 14.5 实验 → Android 知识映射总表

| 实验中看到的现象               | Linux 机制                | Android 对应                     |
|------------------------|-------------------------|--------------------------------|
| epoll_wait 阻塞 3 秒零 CPU | 进程睡在内核等待队列              | 主线程无消息时休眠                      |
| write(eventfd) 后立即唤醒   | 设备等待队列回调 → 就绪链表         | nativeWake() 唤醒 nativePollOnce |
| epoll_wait 超时返回 0      | 内核 timer 唤醒             | postDelayed 定时消息到期执行           |
| data.fd 路由分发           | epoll_event.data（union） | Looper 的 Request 对象分发          |
| SIGCHLD 信号             | 子进程退出通知                 | （进程管理场景大量使用）                   |
| ELF 魔数 read            | 动态链接器加载 libc            | /proc/pid/maps 里成排的 .so        |

**🤖 本章总结**
三个 demo + strace + 一次 UB 踩坑 = 把 epoll 的「注册→休眠→回调→唤醒→分发→定时」闭环从现象、原理、系统调用三个层面全部走通。接下来最有价值的一步：打开 cs.android.com 搜 Looper.cpp，用这套心智模型逐段对照 pollInner() —— 你会发现自己能看懂大半了。
{% endraw %}
