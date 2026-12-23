---
title: "Linux 启动流程 与 systemd"
date: 2026-12-23 08:26:00 +0800
layout: post
toc: true
description: "系列收官篇。从按下电源到登录提示符：UEFI 交棒 GRUB，initramfs 解\"鸡生蛋\"死结，内核 start_kernel 点燃一切，systemd 以依赖图并行拉起全部服…"
categories: [Linux]
tags: [Knowledge, Linux]
permalink: /kb/linux/linux-boot-systemd/
---
{% raw %}

# Linux 启动流程 与 systemd

系列收官篇。从按下电源到登录提示符：UEFI 交棒 GRUB，initramfs 解"鸡生蛋"死结，内核 start_kernel 点燃一切，systemd 以依赖图并行拉起全部服务。读懂这条链，开机慢、服务起不来、日志在哪、cron 怎么被取代——全部有答案。

## 📑 目录

01. [全流程总览](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e427ae53e8a20c7a8273e91d0420fedd-b09a93fbe11a46b9a16d94ba9921beb4.html?t=6afd53bb&sign=7b7aa4b9063bf26a490a911bb0ca381d9bbfd3ad#s1)
02. [固件阶段：UEFI 与 Secure Boot](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e427ae53e8a20c7a8273e91d0420fedd-b09a93fbe11a46b9a16d94ba9921beb4.html?t=6afd53bb&sign=7b7aa4b9063bf26a490a911bb0ca381d9bbfd3ad#s2)

03. [引导阶段：GRUB](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e427ae53e8a20c7a8273e91d0420fedd-b09a93fbe11a46b9a16d94ba9921beb4.html?t=6afd53bb&sign=7b7aa4b9063bf26a490a911bb0ca381d9bbfd3ad#s3)
04. [initramfs：鸡生蛋死结](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e427ae53e8a20c7a8273e91d0420fedd-b09a93fbe11a46b9a16d94ba9921beb4.html?t=6afd53bb&sign=7b7aa4b9063bf26a490a911bb0ca381d9bbfd3ad#s4)

05. [内核启动：start_kernel](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e427ae53e8a20c7a8273e91d0420fedd-b09a93fbe11a46b9a16d94ba9921beb4.html?t=6afd53bb&sign=7b7aa4b9063bf26a490a911bb0ca381d9bbfd3ad#s5)
06. [systemd：PID 1 与 target](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e427ae53e8a20c7a8273e91d0420fedd-b09a93fbe11a46b9a16d94ba9921beb4.html?t=6afd53bb&sign=7b7aa4b9063bf26a490a911bb0ca381d9bbfd3ad#s6)
07. [unit 类型与依赖图](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e427ae53e8a20c7a8273e91d0420fedd-b09a93fbe11a46b9a16d94ba9921beb4.html?t=6afd53bb&sign=7b7aa4b9063bf26a490a911bb0ca381d9bbfd3ad#s7)

08. [service unit 编写实战](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e427ae53e8a20c7a8273e91d0420fedd-b09a93fbe11a46b9a16d94ba9921beb4.html?t=6afd53bb&sign=7b7aa4b9063bf26a490a911bb0ca381d9bbfd3ad#s8)
09. [日志：journald](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e427ae53e8a20c7a8273e91d0420fedd-b09a93fbe11a46b9a16d94ba9921beb4.html?t=6afd53bb&sign=7b7aa4b9063bf26a490a911bb0ca381d9bbfd3ad#s9)

10. [开机慢排查](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e427ae53e8a20c7a8273e91d0420fedd-b09a93fbe11a46b9a16d94ba9921beb4.html?t=6afd53bb&sign=7b7aa4b9063bf26a490a911bb0ca381d9bbfd3ad#s10)
11. [timer：cron 的替代品](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e427ae53e8a20c7a8273e91d0420fedd-b09a93fbe11a46b9a16d94ba9921beb4.html?t=6afd53bb&sign=7b7aa4b9063bf26a490a911bb0ca381d9bbfd3ad#s11)

12. [全图总结（系列大结局）](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e427ae53e8a20c7a8273e91d0420fedd-b09a93fbe11a46b9a16d94ba9921beb4.html?t=6afd53bb&sign=7b7aa4b9063bf26a490a911bb0ca381d9bbfd3ad#s12)

## 01 全流程总览 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e427ae53e8a20c7a8273e91d0420fedd-b09a93fbe11a46b9a16d94ba9921beb4.html?t=6afd53bb&sign=7b7aa4b9063bf26a490a911bb0ca381d9bbfd3ad#top)

UEFI固件自检 · 找启动项GRUB选内核 · 传 cmdline内核解压initramfs 先行start_kernel初始化子系统systemd (PID 1)并行拉起服务前三段（固件+GRUB+内核）通常各占几百毫秒；慢的重灾区几乎都在最后一段

图 1-1：五段接力，一棒都不能断

## 02 固件阶段：UEFI 与 Secure Boot [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e427ae53e8a20c7a8273e91d0420fedd-b09a93fbe11a46b9a16d94ba9921beb4.html?t=6afd53bb&sign=7b7aa4b9063bf26a490a911bb0ca381d9bbfd3ad#top)

- **UEFI** 取代 BIOS：直接读 FAT 分区（ESP，EFI System Partition）里的 `.efi` 程序，不再依赖 MBR 扇区魔法数；GPT 大盘标配；
- **Secure Boot**：固件用密钥签名链校验 GRUB→内核，防 Bootkit。Linux 靠 shim（微软签名的跳板）接入签名链；
- 自制内核/驱动被 Secure Boot 拦截时的自签思路：MOK（Machine Owner Key）登记。

```bash

# 查看启动模式（uefi/bios）与启动项

$ [ -d /sys/firmware/efi ] && echo UEFI || echo BIOS
$ efibootmgr -v          # 启动顺序与 ESP 路径
```

## 03 引导阶段：GRUB [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e427ae53e8a20c7a8273e91d0420fedd-b09a93fbe11a46b9a16d94ba9921beb4.html?t=6afd53bb&sign=7b7aa4b9063bf26a490a911bb0ca381d9bbfd3ad#top)

- GRUB 两阶段：先被 UEFI 加载（读懂文件系统），再加载 `/boot/vmlinuz-* + initramfs-*`；
- **内核命令行（cmdline）**在此定型：`root=/dev/nvme0n1p2 ro quiet`、调试用 `systemd.unit=rescue.target`、内存排查用 `mem=4G`；
- 改配置在 `/etc/default/grub`（GRUB_CMDLINE_LINUX），改完必须 `grub2-mkconfig -o` 重新生成——**直接改 grub.cfg 会被覆盖**，经典坑。

**💡 救援通道**GRUB 菜单按 `e` 临时编辑 cmdline（如加 `init=/bin/bash` 直接进 shell 改密码/修 fstab），Ctrl+X 启动——不改盘上配置，重启即恢复。

## 04 initramfs：鸡生蛋死结 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e427ae53e8a20c7a8273e91d0420fedd-b09a93fbe11a46b9a16d94ba9921beb4.html?t=6afd53bb&sign=7b7aa4b9063bf26a490a911bb0ca381d9bbfd3ad#top)

死结：根文件系统在 LVM/加密卷/网络盘（NFS/iSCSI）上 → 挂根需要驱动和工具 → 但驱动和工具都在根文件系统里。**initramfs** 打开这个结：

- 一块 gzip 压缩的 cpio 归档，被内核解包到内存当**临时根**，装着挂真根所需的全部最小集（存储驱动、LVM、dm-crypt、网络栈）；
- 其中 init 脚本找到真根设备、挂载、`switch_root` 切过去——之后真正的 init（systemd）登场；
- 精简版（dracut hostonly）只含本机需要的驱动：initramfs 太大/太杂正是部分发行版开机慢的一环。

```bash
$ lsinitrd | head -20          # dracut 系查看内容
$ sudo dracut -f               # 内核更新后重建（驱动变更也重建）
```

## 05 内核启动：start_kernel [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e427ae53e8a20c7a8273e91d0420fedd-b09a93fbe11a46b9a16d94ba9921beb4.html?t=6afd53bb&sign=7b7aa4b9063bf26a490a911bb0ca381d9bbfd3ad#top)

系列前面各篇的主人公此刻全部登场：`start_kernel()` 依次初始化内存管理（伙伴系统/Slub 建池）、调度器（每核 rq）、中断体系（IDT/APIC）、文件系统（VFS 注册）、网络栈——随后内核线程（kthreadd、ksoftirqd、kworker）就位，最后拉起第一个用户态进程：

- **PID 1 的特殊性**（生命周期篇的领养者）：内核找不到 init → 内核 panic；
- cmdline 的 `init=/bin/bash` 就是此处被解析——绕过 systemd 直接接管 PID 1；
- 开机 `dmesg` 里每一行 `[ 0.123456]` 都是本阶段的流水账，时间戳即启动起算秒数。

## 06 systemd：PID 1 与 target [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e427ae53e8a20c7a8273e91d0420fedd-b09a93fbe11a46b9a16d94ba9921beb4.html?t=6afd53bb&sign=7b7aa4b9063bf26a490a911bb0ca381d9bbfd3ad#top)

systemd 不只是"启动器"：它是 PID 1（收养孤儿——生命周期篇）、cgroup 管理者（容器篇）、journald 日志中枢、timer 定时器、resolv 解析管理……核心模型是**unit 依赖图 + 事务并行执行**：

| 常见 target         | 含义             | 对应旧 runlevel |
|-------------------|----------------|--------------|
| multi-user.target | 多用户文本模式（服务器默认） | 3            |
| graphical.target  | 多用户 + 图形界面     | 5            |
| rescue.target     | 单用户救援          | 1            |
| emergency.target  | 最小应急（只挂 / 只读）  | —            |

```bash
$ systemctl get-default / set-default multi-user.target
$ systemctl isolate rescue.target      # 立即切目标（相当于切换 runlevel）
```

## 07 unit 类型与依赖图 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e427ae53e8a20c7a8273e91d0420fedd-b09a93fbe11a46b9a16d94ba9921beb4.html?t=6afd53bb&sign=7b7aa4b9063bf26a490a911bb0ca381d9bbfd3ad#top)

| 类型                  | 管什么                    | 例子                        |
|---------------------|------------------------|---------------------------|
| .service            | 守护进程                   | nginx.service             |
| .mount / .automount | 挂载点（fstab 的 systemd 化） | /etc/fstab 自动生成           |
| .socket             | 套接字激活：连接到达才拉起服务        | sshd.socket——冷服务秒级省内存     |
| .timer              | 定时触发（cron 替代）          | logrotate.timer           |
| .path               | 文件变化触发                 | 监控目录自动导入                  |
| .slice              | cgroup 分组（容器篇的层级）      | system.slice / user.slice |

依赖三要素：`Requires=`（强依赖，失败则不启）、`Wants=`（弱依赖，常用）、`After=`（只管顺序）。systemd 把无依赖的 unit **全部并行启动**——这是比 SysV 串行脚本快一个数量级的根本原因。

## 08 service unit 编写实战 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e427ae53e8a20c7a8273e91d0420fedd-b09a93fbe11a46b9a16d94ba9921beb4.html?t=6afd53bb&sign=7b7aa4b9063bf26a490a911bb0ca381d9bbfd3ad#top)

```bash

# /etc/systemd/system/myapp.service

[Unit]
Description=My App
After=network-online.target
Wants=network-online.target

[Service]
Type=exec                       # exec: execv 成功即算启动 / notify: 调 sd_notify 才算
User=appuser
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/bin/server --port 8080
Restart=on-failure              # 非零退出才拉起
RestartSec=2

# 资源与安全（容器篇的 cgroup/capabilities 落点）：

MemoryMax=1G
CPUQuota=200%
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/var/lib/myapp

[Install]
WantedBy=multi-user.target
```

```bash
$ sudo systemctl daemon-reload && sudo systemctl enable --now myapp
$ systemctl status myapp | cat
$ journalctl -u myapp -f
```

**📌 正确性铁律**服务进程应**前台运行、写日志到 stdout/stderr**（journald 接管），fork 到后台的旧式 daemon 反而让 Type=forking 状态跟踪变脆弱。这与容器篇"PID 1 前台运行"是同一条现代哲学。

## 09 日志：journald [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e427ae53e8a20c7a8273e91d0420fedd-b09a93fbe11a46b9a16d94ba9921beb4.html?t=6afd53bb&sign=7b7aa4b9063bf26a490a911bb0ca381d9bbfd3ad#top)

```bash
$ journalctl -b                    # 本次开机以来的全部日志
$ journalctl -b -1 -p err          # 上次开机的错误级日志（排查上次崩溃）
$ journalctl -u nginx --since "1 hour ago"
$ journalctl -k                    # 只看内核日志（= dmesg 的持久版）
$ journalctl _PID=1234 _UID=0
```

- 二进制索引存储，按 unit/优先级/PID/时间任意过滤，比翻文本快得多；
- 默认在 /run（内存），掉电即失——持久化要 `mkdir /var/log/journal`；
- 与传统 syslog 共存：journald 收口后转发给 rsyslog 的架构很常见。

## 10 开机慢排查 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e427ae53e8a20c7a8273e91d0420fedd-b09a93fbe11a46b9a16d94ba9921beb4.html?t=6afd53bb&sign=7b7aa4b9063bf26a490a911bb0ca381d9bbfd3ad#top)

```bash
$ systemd-analyze                       # 总耗时：固件+loader+内核+userspace
Startup finished in 2.1s (firmware) + 1.4s (loader) + 1.8s (kernel) + 11.2s (userspace)
$ systemd-analyze blame | head          # 每个 unit 花了多久（并行所以只是参考）
$ systemd-analyze critical-chain        # 关键路径：真正拖慢全局的链条
$ systemd-analyze plot > boot.svg       # 可视化时间线图
```

- **blame 大 ≠ 元凶**：并行启动下要看 `critical-chain`——挡在关键路径上的才值得优化；
- 常见惯犯：网络等待 DHCP 超时（改 `NetworkManager-wait-online` 或忽略挂网服务）、swap 慢、udev 等设备、大 initramfs；
- 配 `systemd-analyze verify myapp.service` 在提交前校验 unit 语法。

## 11 timer：cron 的替代品 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e427ae53e8a20c7a8273e91d0420fedd-b09a93fbe11a46b9a16d94ba9921beb4.html?t=6afd53bb&sign=7b7aa4b9063bf26a490a911bb0ca381d9bbfd3ad#top)

```bash

# /etc/systemd/system/backup.timer

[Timer]
OnCalendar=*-*-* 03:00:00        # 每天 3 点（比 cron 语法更可读）
Persistent=true                  # 错过了开机后补跑 —— cron 做不到
RandomizedDelaySec=300           # 打散负载

# 对应的服务单元 backup.service：OnCalendar 触发的就是它

```

- 优势：日志进 journal（`journalctl -u backup`）、依赖网络/挂载、错过后补跑、资源可限（MemoryMax）；
- `systemctl list-timers` 查看全部定时器与下次触发时间——这也是很多"神秘自动任务"（logrotate/fstrim/mlocate）的藏身处。

## 12 全图总结（系列大结局） [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/e427ae53e8a20c7a8273e91d0420fedd-b09a93fbe11a46b9a16d94ba9921beb4.html?t=6afd53bb&sign=7b7aa4b9063bf26a490a911bb0ca381d9bbfd3ad#top)

UEFI/GRUB内核+initramfssystemd PID1依赖图并行拉起九篇系列知识在开机后的每一秒都在协作：内存管理建池 → 调度器跑起每核队列 → 中断体系待命 → 文件系统挂载→ 网络栈初始化 → 服务进程 fork/生命周期 → cgroup 配额生效 → 锁保护一切共享排查开机问题的万能三连：systemd-analyze critical-chain（谁拖慢）｜ journalctl -b -1（上次怎么死的）｜ dmesg（内核说了什么）

图 12-1：启动链路与系列知识全景闭环

### 一句话记忆

- **五段接力**：UEFI → GRUB → initramfs → start_kernel → systemd，断一棒即无法启动；
- **initramfs 解鸡生蛋**：内存里的临时根，装着挂真根的钥匙；
- **systemd 三重身份**：PID 1（收孤儿）、cgroup 管家（配资源）、journald 中枢（收日志）；
- **unit 依赖图并行**：After/Requires/Wants 画图，无依赖全并行——快过串行脚本一个量级；
- **critical-chain 而非 blame**：挡在关键路径上的服务才值得优化；
- **timer > cron**：可持久补跑、可限资源、日志现成。

**🎓 系列大结局**九篇知识环环相扣：内存管理是地基，进程三部曲是主语，文件系统与 I/O 栈是数据通道，中断是神经系统，锁是交通规则，cgroup 是法律，启动流程是把这一切点燃的火柴。至此你已具备读懂内核主线、定位系统级疑难的完整地图——下一步推荐动手方向：eBPF 观测（把九篇知识变成实时可视化）、读 1-2 个真实模块源码（如 NAPI 驱动）、或 PREEMPT_RT 实时化实践。
{% endraw %}
