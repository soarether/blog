---
title: "Linux cgroup 与容器隔离"
date: 2026-12-23 08:27:00 +0800
layout: post
toc: true
description: "Docker/K8s 没有魔法——容器就是 Linux 内核的三件套：namespace 管\"看得见什么\"，cgroup 管\"能用多少\"，overlayfs 管\"文件从哪来\"。本篇…"
categories: [Linux]
tags: [Knowledge, Linux]
permalink: /kb/linux/linux-cgroup-container/
---
{% raw %}

# Linux cgroup 与容器隔离

Docker/K8s 没有魔法——容器就是 Linux 内核的三件套：namespace 管"看得见什么"，cgroup 管"能用多少"，overlayfs 管"文件从哪来"。本篇从零拼装一个容器，并打通系列前作的 CPU 配额、OOM、PID 耗尽等所有伏笔。

## 📑 目录

01. [容器 = 三件套](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/8ff7e181e6f1224b53331674420177ef-13d0592d7a584aeda036a2113b0bfd2b.html?t=6afd532e&sign=4fffab097930feffc5089c5ed117d3a7af43b6cb#s1)
02. [namespace：看得见什么](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/8ff7e181e6f1224b53331674420177ef-13d0592d7a584aeda036a21
13b0bfd2b.html?t=6afd532e&sign=4fffab097930feffc5089c5ed117d3a7af43b6cb#s2)
03. [cgroup v1 vs v2](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/8ff7e181e6f1224b53331674420177ef-13d0592d7a584aeda036a2113b0bfd2b.html?t=6afd532e&sign=4fffab097930feffc5089c5ed117d3a7af43b6cb#s3)
04. [CPU 控制器：max 与 weight](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/8ff7e181e6f1224b53331674420177ef-13d0592d7a584aeda036a2113b0bfd2b.html?t=6afd532e&sign=4fffab097930feffc5089c5ed117d3a7af43b6cb#s4)

05. [memory 控制器：上限与 OOM](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/8ff7e181e6f1224b53331674420177ef-13d0592d7a584aeda036a2113b0bfd2b.html?t=6afd532e&sign=4fffab097930feffc5089c5ed117d3a7af43b6cb#s5)
06. [其他控制器速览](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/8ff7e181e6f1224b53331674420177ef-13d0592d7a584aeda036a2113b0bfd2b.html?t=6afd532e&sign=4fffab097930feffc5089c5ed117d3a7af43b6cb#s6)
07. [动手拼一个容器](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/8ff7e181e6f1224b53331674420177ef-13d0592d7a584aeda036a2113b0bfd2b.html?t=6afd532e&sign=4fffab097930feffc5089c5ed117d3a7af43b6cb#s7)
08. [overlayfs：镜像分层](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/8ff7e181e6f1224b53331674420177ef-13d0592d7a584aeda036a2113b0bfd2b.html?t=6afd532e&sign=4fffab097930feffc5089c5ed117d3a7af43b6cb#s8)

09. [安全边界：capabilities/seccomp](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/8ff7e181e6f1224b53331674420177ef-13d0592d7a584aeda036a2113b0bfd2b.html?t=6afd532e&sign=4fffab097930feffc5089c5ed117d3a7af43b6cb#s9)
10. [容器经典事故排障](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/8ff7e181e6f1224b53331674420177ef-13d0592d7a584aeda036a2113b0bfd2b.html?t=6afd532e&sign=4fffab097930feffc5089c5ed117d3a7af43b6cb#s10)
11. [实战工具箱](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/8ff7e181e6f1224b53331674420177ef-13d0592d7a584aeda036a2113b0bfd2b.html?t=6afd532e&sign=4fffab097930feffc5089c5ed117d3a7af43b6cb#s11)

12. [全图总结](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/8ff7e181e6f1224b53331674420177ef-13d0592d7a584aeda036a2113b0bfd2b.html?t=6afd532e&sign=4fffab097930feffc5089c5ed117d3a7af43b6cb#s12)

## 01 容器 = 三件套 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/8ff7e181e6f1224b53331674420177ef-13d0592d7a584aeda036a2113b0bfd2b.html?t=6afd532e&sign=4fffab097930feffc5089c5ed117d3a7af43b6cb#top)

#### namespace：视图隔离

让进程"以为"自己独占系统：自己的 PID 空间、网卡、挂载表、主机名。管的是**看得见什么**。

#### cgroup：资源配额

限定一组进程能用多少 CPU、多少内存、多少 IO。管的是**能用多少**。

#### overlayfs：镜像分层

多个只读目录叠加出一个根文件系统。管的是**文件从哪来**。

**📌 没有虚拟机**容器不是虚拟机：没有 Guest 内核，容器里的进程就是宿主机上的普通进程（ps 在宿主机能直接看到）。所谓"隔离"只是内核给的视图与配额——这也解释了容器的轻量与内核漏洞的越狱风险同源。

## 02 namespace：看得见什么 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/8ff7e181e6f1224b53331674420177ef-13d0592d7a584aeda036a2113b0bfd2b.html?t=6afd532e&sign=4fffab097930feffc5089c5ed117d3a7af43b6cb#top)

| namespace | 隔离内容                    | 容器里的效果                             |
|-----------|-------------------------|------------------------------------|
| PID       | 进程号空间                   | 容器内自己是 1 号进程                       |
| NET       | 网络栈                     | 独立网卡（veth）、独立端口空间、独立 iptables      |
| MNT       | 挂载点                     | 独立的文件系统视图（overlay 挂成 /）            |
| UTS       | 主机名/域名                  | 容器有自己的 hostname                    |
| IPC       | System V IPC、POSIX 消息队列 | 容器间共享内存不互通                         |
| USER      | UID/GID 映射              | 容器内 root ≠ 宿主机 root（rootless 容器基石） |
| CGROUP    | cgroup 根视图              | 容器内看到自己是 cgroup 根                  |
| TIME      | （较新）时钟偏移                | 可对容器偏移系统时钟（沙箱/checkpoint 用）        |

```bash

# 查看进程属于哪些 namespace（相同 inode = 同一空间）

$ ls -l /proc/$$/ns/
lrwxrwxrwx ... net -> net:[4026531840]
lrwxrwxrwx ... pid -> pid:[4026531836]

# 亲手体验：unshare 新建 UTS namespace 改主机名，宿主机不受影响

$ sudo unshare -u bash -c "hostname box-a; hostname"
box-a
```

## 03 cgroup v1 vs v2 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/8ff7e181e6f1224b53331674420177ef-13d0592d7a584aeda036a2113b0bfd2b.html?t=6afd532e&sign=4fffab097930feffc5089c5ed117d3a7af43b6cb#top)

|      | v1（旧）                             | v2（统一层级，现行默认）                         |
|------|-----------------------------------|---------------------------------------|
| 层级结构 | 每个控制器一棵独立树                        | **一棵统一树**，所有控制器共用                     |
| 挂载   | /sys/fs/cgroup/cpu, memory... 多目录 | /sys/fs/cgroup 单挂载点                   |
| 规则   | 灵活但混乱，可进程在多组                      | 进程只能属于一个 cgroup；无内部进程约束               |
| 接口   | cpu.shares, memory.limit_in_bytes | **cpu.max / cpu.weight / memory.max** |

```bash

# v2 手动创建一个资源组

$ cd /sys/fs/cgroup && sudo mkdir demo
$ echo "+cpu +memory" > cgroup.subtree_control   # 启用控制器
$ echo "200000 100000" > demo/cpu.max            # 最多 2 个核
$ echo "512M" > demo/memory.max                  # 内存上限 512M
$ echo $$ > demo/cgroup.procs                    # 把当前 shell 放进去
```

## 04 CPU 控制器：max 与 weight [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/8ff7e181e6f1224b53331674420177ef-13d0592d7a584aeda036a2113b0bfd2b.html?t=6afd532e&sign=4fffab097930feffc5089c5ed117d3a7af43b6cb#top)

调度器篇的伏笔在此兑现——cgroup 有两个正交的 CPU 旋钮：

| 接口                           | 语义                                                  | 与调度器的关系                    |
|------------------------------|-----------------------------------------------------|----------------------------|
| `cpu.max` = "$quota $period" | **硬限**：每 period 时间最多跑 quota。超了被 throttle（整组冻结到下个周期） | 独立的带宽控制层，与 CFS/EEVDF 公平性正交 |
| `cpu.weight`（1-10000）        | **软份**：竞争时按比例分（组调度的 shares）                         | 直接映射为调度实体的权重（类似 nice）      |
| `cpuset.cpus`                | **绑核**：只允许在指定核上运行                                   | 改变调度域；核隔离的地基               |

**⚠️ throttle 是延迟杀手（重申）**多线程应用在 period 内瞬间把 quota 用完 → 全组线程冻结到下个周期 → P99 出现几十毫秒毛刺。`cpu.stat` 的 `nr_throttled/throttled_usec` 是铁证。缓解：调大 quota、拉长 period、或改用 weight。

## 05 memory 控制器：上限与 OOM [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/8ff7e181e6f1224b53331674420177ef-13d0592d7a584aeda036a2113b0bfd2b.html?t=6afd532e&sign=4fffab097930feffc5089c5ed117d3a7af43b6cb#top)

| 接口                 | 含义                                       |
|--------------------|------------------------------------------|
| `memory.max`       | 硬上限（匿名页+页缓存+内核内存合计）。触顶时先回收，回收不动 → 组内 OOM |
| `memory.high`      | 软限：触顶后强烈回收+节流分配（限速而非杀死）                  |
| `memory.swap.max`  | Swap 配额；容器通常设 0 = 禁 swap                 |
| `memory.oom.group` | 组内任一进程 OOM 时**团灭**整组（避免漏杀半死的进程组）         |
| `memory.events`    | oom_kill / oom / high 计数——排障第一入口         |

**📌 衔接 OOM Killer**容器的 `memory.max` 触顶触发的 OOM **只杀本组进程**（按组内 oom_score 选），与宿主机全局 OOM 是两回事。K8s 里 Pod 状态 `OOMKilled(137)` 就是它干的：137 = 128 + SIGKILL(9)（生命周期篇的退出码公式在此闭环）。

## 06 其他控制器速览 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/8ff7e181e6f1224b53331674420177ef-13d0592d7a584aeda036a2113b0bfd2b.html?t=6afd532e&sign=4fffab097930feffc5089c5ed117d3a7af43b6cb#top)

| 控制器     | 关键接口               | 用途                                        |
|---------|--------------------|-------------------------------------------|
| pids    | `pids.max`         | 限进程/线程数——防 fork 炸弹与 PID 耗尽（生命周期篇的僵尸风暴保险丝） |
| io      | `io.max`（iops/bps） | 磁盘带宽限速；慢盘上的"吵闹邻居"治理                       |
| cpuset  | `cpuset.cpus/mems` | 绑核 + NUMA 节点绑定（中断篇核隔离的落点）                 |
| hugetlb | `hugetlb.2MB.max`  | 大页配额（内存管理篇的 HugePages 组级控制）               |

## 07 动手拼一个容器 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/8ff7e181e6f1224b53331674420177ef-13d0592d7a584aeda036a2113b0bfd2b.html?t=6afd532e&sign=4fffab097930feffc5089c5ed117d3a7af43b6cb#top)

```bash
#!/bin/bash -x

# 50 行拼装"迷你 Docker"：视图 + 配额 + 根文件系统

NAME=demo
cgcreate -t $(whoami) -a $(whoami) -g cpu,memory,pids:/mini_$NAME
echo "100000 100000" > /sys/fs/cgroup/mini_$NAME/cpu.max      # 1 核
echo "256M"       > /sys/fs/cgroup/mini_$NAME/memory.max     # 256M
echo "64"         > /sys/fs/cgroup/mini_$NAME/pids.max

mkdir -p /tmp/miniroot/{bin,lib,lib64,proc,sys,dev}

# 拷 busybox 作为 init（多镜像的做法是解包 rootfs）

cp /usr/bin/busybox /tmp/miniroot/bin/

# 六重 namespace + chroot 进 rootfs，然后登记进 cgroup

unshare --pid --fork --mount-proc --net --uts --ipc \
  bash -c "
    mount -t proc proc /proc &&
    echo \$$ > /sys/fs/cgroup/mini_$NAME/cgroup.procs &&
    chroot /tmp/miniroot /bin/busybox sh

  "
```

跑起来后容器内 `ps` 只看得到自己（PID ns）、`hostname` 独立（UTS）、CPU/内存/PID 被封顶（cgroup）——**Docker 的本质就是这条流水线的工业级封装**（加上 overlayfs 镜像和 seccomp 安全带）。

## 08 overlayfs：镜像分层 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/8ff7e181e6f1224b53331674420177ef-13d0592d7a584aeda036a2113b0bfd2b.html?t=6afd532e&sign=4fffab097930feffc5089c5ed117d3a7af43b6cb#top)

merged（容器看到的 /）— 实时联合视图upperdir（可写层）容器独有workdir（写时复制的暂存）lowerdir（只读镜像层 3 / 2 / 1 …由下往上叠加）读：从上往下找首个命中 · 写：copy-up 到 upper 再改（原 lower 永不变）· 删：whiteout 遮罩

图 8-1：overlayfs 三层结构——镜像只读共享、容器写时复制

- **镜像为何能共享**：100 个容器共用同一份只读层，磁盘与内存（Page Cache）只存一份；
- **写时复制（copy-up）**：改 lower 层文件时先整份拷到 upper 再改——大文件首次写慢是容器经典冷知识；
- 删除 lower 文件生成 `whiteout` 字符设备占位；容器废弃 = 删掉 upper，镜像零损耗。

## 09 安全边界：capabilities / seccomp [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/8ff7e181e6f1224b53331674420177ef-13d0592d7a584aeda036a2113b0bfd2b.html?t=6afd532e&sign=4fffab097930feffc5089c5ed117d3a7af43b6cb#top)

- **capabilities 切分 root 权力**：root 的全能被拆成 40+ 项（CAP_NET_ADMIN、CAP_SYS_TIME…）。容器默认丢弃大部分——所以容器内 `root` 不能 mount、不能改时间。越权操作报 `Operation not permitted` 先查这里；
- **seccomp 过滤系统调用**：容器默认禁用几十个危险 syscall（如 kexec、ptrace）。Docker 用白名单模式：只放行 ~300 个常用调用；
- **user namespace（rootless）**：容器内 UID 0 映射为宿主机 UID 100000——内核漏洞提权也只提权到" nobody"。K8s rootless 模式的基石。

**⚠️ namespace ≠ 安全边界**视图隔离挡不住内核漏洞：容器与宿主机共享内核，一个内核 0day（如 Dirty Pipe）可穿透一切。强安全需求要配 gVisor（用户态内核）或 Kata（轻量虚机）。

## 10 容器经典事故排障 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/8ff7e181e6f1224b53331674420177ef-13d0592d7a584aeda036a2113b0bfd2b.html?t=6afd532e&sign=4fffab097930feffc5089c5ed117d3a7af43b6cb#top)

| 症状               | 根因                         | 定位与处理                                                                         |
|------------------|----------------------------|-------------------------------------------------------------------------------|
| Pod 反复重启，退出码 137 | memory.max 触顶 → cgroup OOM | `kubectl describe` 看 OOMKilled；组内 `memory.events` 的 oom_kill 计数；调大 limit 或查泄漏 |
| 容器内创建线程报错        | `pids.max` 耗尽              | `cat cgroup/pids.current` vs `pids.max`                                       |
| CPU 用不满却周期性卡顿    | cpu.max throttle（调度器篇详述）   | `cpu.stat` 的 nr_throttled                                                     |
| 容器里改时间/挂载失败      | capabilities 被裁剪           | 按需加 `--cap-add`，不要 --privileged 一把梭                                           |
| 僵尸进程堆积           | PID 1 不收尸（生命周期篇）           | tini/dumb-init 或 --init 选项                                                    |
| 首次写大文件很慢         | overlayfs copy-up          | 写时复制整文件；数据落 emptyDir/volume 避开 overlay                                        |

## 11 实战工具箱 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/8ff7e181e6f1224b53331674420177ef-13d0592d7a584aeda036a2113b0bfd2b.html?t=6afd532e&sign=4fffab097930feffc5089c5ed117d3a7af43b6cb#top)

| 工具                                          | 用途                                  |
|---------------------------------------------|-------------------------------------|
| `lsns`                                      | 列出系统全部 namespace 及驻留进程              |
| `nsenter -t PID -n -m cmd`                  | 钻进别的进程的 namespace 执行命令（容器调试神器）      |
| `docker stats / cgtop`                      | 实时看各 cgroup 资源消耗                    |
| `systemd-run --scope -p MemoryMax=512M cmd` | 一行给任意命令套 cgroup（systemd 是 v2 的日常入口） |
| `cat /proc/PID/cgroup`                      | 看进程落在哪个 cgroup 层级                   |
| `dive / ctr image export`                   | 分析镜像分层构成                            |

**💡 systemd 视角**现代发行版上，**systemd 才是 cgroup v2 的管理者**：每个 service 自动一个 cgroup（slice→scope/unit 层级）。写 service 时 `MemoryMax= / CPUQuota= / TasksMax=` 就是 cgroup 接口的 friendly 皮——不装 Docker 也能"容器化"资源管理。

## 12 全图总结 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/8ff7e181e6f1224b53331674420177ef-13d0592d7a584aeda036a2113b0bfd2b.html?t=6afd532e&sign=4fffab097930feffc5089c5ed117d3a7af43b6cb#top)

<div class="dg-card dg-pano"><div class="dg-pano-body">namespace：视图隔离PID / NET / MNT / UTS / IPC / USERunshare 创建 · nsenter 进入 · clone 标志位cgroup v2：资源配额cpu.max / memory.max / pids.maxsystemd 管理 · 触顶 throttle / OOMoverlayfs：lower 只读镜像层 + upper 可写层 = merged 视图写时复制 copy-up · whiteout 删除 · 镜像层多容器共享安全带：capabilities（拆分 root）+ seccomp（白名单 syscall）+ user ns（rootless）</div></div>

图 12-1：容器四件套全景

### 一句话记忆

- **容器三问**：看得见什么（namespace）、能用多少（cgroup）、文件哪来（overlayfs）；
- **v2 一棵树**：cpu.max 硬限（throttle 杀手）、cpu.weight 软份、memory.max 硬顶（OOMKilled 137）；
- **PID 1 老问题**：容器里你的应用就是 init，不收尸就僵尸堆积——tini 兜底；
- **overlayfs**：读向下找、写向上拷（copy-up）、删用遮罩；镜像共享省磁盘省内存；
- **隔离不是沙箱**：共享内核，强安全上 gVisor/Kata；
- **systemd 就是轻容器**：MemoryMax/CPUQuota 一写，服务自动被 cgroup 管起来。
{% endraw %}
