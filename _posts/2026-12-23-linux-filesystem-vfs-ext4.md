---
title: "Linux 文件系统：VFS 与 ext4"
date: 2026-12-23 08:29:00 +0800
layout: post
toc: true
description: "从\"一切皆文件\"的抽象开始，拆解 VFS 的四大核心对象（superblock / inode / dentry / file），深入 ext4 的磁盘布局、extent 与日志机…"
categories: [Linux]
tags: [Knowledge, Linux]
permalink: /kb/linux/linux-filesystem-vfs-ext4/
---
{% raw %}

# Linux 文件系统：VFS 与 ext4

从"一切皆文件"的抽象开始，拆解 VFS 的四大核心对象（superblock / inode / dentry / file），深入 ext4 的磁盘布局、extent 与日志机制，最后打通文件读写与 Page Cache 的完整路径——文件系统篇与内存管理篇在此交汇。

## 📑 目录

01. [一切皆文件：VFS 的使命](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/ddda274aa44e94b69c8db7caf441a399-2a947cdca3484d9481eac39bc19b3034.html?t=6afd505d&sign=2771189a639c89fa1a9cfe77df3882d6b13c8bba#s1)
02. [VFS 四大核心对象](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/ddda274aa44e94b69c8db7caf441a399-2a947cdca3484d948
1eac39bc19b3034.html?t=6afd505d&sign=2771189a639c89fa1a9cfe77df3882d6b13c8bba#s2)
03. [inode：文件的本质](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/ddda274aa44e94b69c8db7caf441a399-2a947cdca3484d9481eac39bc19b3034.html?t=6afd505d&sign=2771189a639c89fa1a9cfe77df3882d6b13c8bba#s3)
04. [dentry 与 dcache：路径解析](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/ddda274aa44e94b69c8db7caf441a399-2a947cdca3484d9481eac39bc19b3034.html?t=6afd505d&sign=2771189a639c89fa1a9cfe77df3882d6b13c8bba#s4)

05. [挂载：文件系统的大一统](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/ddda274aa44e94b69c8db7caf441a399-2a947cdca3484d9481eac39bc19b3034.html?t=6afd505d&sign=2771189a639c89fa1a9cfe77df3882d6b13c8bba#s5)
06. [ext4 磁盘布局与 extent](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/ddda274aa44e94b69c8db7caf441a399-2a947cdca3484d9481eac39bc19b3034.html?t=6afd505d&sign=2771189a639c89fa1a9cfe77df3882d6b13c8bba#s6)
07. [日志（journal）与崩溃恢复](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/ddda274aa44e94b69c8db7caf441a399-2a947cdca3484d9481eac39bc19b3034.html?t=6afd505d&sign=2771189a639c89fa1a9cfe77df3882d6b13c8bba#s7)
08. [硬链接 vs 软链接](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/ddda274aa44e94b69c8db7caf441a399-2a947cdca3484d9481eac39bc19b3034.html?t=6afd505d&sign=2771189a639c89fa1a9cfe77df3882d6b13c8bba#s8)

09. [删除文件的真相](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/ddda274aa44e94b69c8db7caf441a399-2a947cdca3484d9481eac39bc19b3034.html?t=6afd505d&sign=2771189a639c89fa1a9cfe77df3882d6b13c8bba#s9)
10. [文件读写的完整路径](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/ddda274aa44e94b69c8db7caf441a399-2a947cdca3484d9481eac39bc19b3034.html?t=6afd505d&sign=2771189a639c89fa1a9cfe77df3882d6b13c8bba#s10)

11. [实战工具箱](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/ddda274aa44e94b69c8db7caf441a399-2a947cdca3484d9481eac39bc19b3034.html?t=6afd505d&sign=2771189a639c89fa1a9cfe77df3882d6b13c8bba#s11)
12. [全图总结](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/ddda274aa44e94b69c8db7caf441a399-2a947cdca3484d9481eac39bc19b3034.html?t=6afd505d&sign=2771189a639c89fa1a9cfe77df3882d6b13c8bba#s12)

## 01 一切皆文件：VFS 的使命 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/ddda274aa44e94b69c8db7caf441a399-2a947cdca3484d9481eac39bc19b3034.html?t=6afd505d&sign=2771189a639c89fa1a9cfe77df3882d6b13c8bba#top)

Unix 最伟大的抽象之一：**几乎所有资源都以文件的形式暴露，用同一套系统调用（open/read/write/close）访问**。普通文件、目录、设备、管道、socket、进程信息（/proc）、内核参数（/sys）——全部如此。

🧩

#### 问题

ext4、XFS、NFS、procfs、tmpfs 的实现天差地别，磁盘文件与内存数据的存取逻辑毫无相似之处。应用岂不是要为每种文件写一套代码？

🏛️

#### 方案：VFS

虚拟文件系统（Virtual File System）在系统调用与具体实现之间插入统一抽象层：定义一套接口约定，各文件系统"填表"实现。应用只见 VFS，不见差异。

🔌

#### 效果

`cat /etc/hosts` 读磁盘、`cat /proc/meminfo` 读内核内存、`cat /dev/null` 什么也不做——同一条 read() 调用，分发到完全不同的实现。

**📌 与前作的联系**VFS 之于文件系统，正如调度类之于调度器、调度类靠"填函数表"分层。内核大量机制都是这个模式：**定义接口 + 多实现注册**。读懂 VFS，就读懂了半个内核的设计哲学。

## 02 VFS 四大核心对象 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/ddda274aa44e94b69c8db7caf441a399-2a947cdca3484d9481eac39bc19b3034.html?t=6afd505d&sign=2771189a639c89fa1a9cfe77df3882d6b13c8bba#top)

VFS 用四个结构体定义了文件世界的全部角色，所有具体文件系统都要实现它们的操作函数表：

<div class="dg-card dg-pano"><div class="dg-pano-body">superblock（超级块）一个已挂载文件系统的全局信息：块大小 / 总容量 / 空闲 inode 数操作表 super_operations: write_inode 等inode（索引节点）一个文件的全部元数据：大小 / 权限 / 时间戳 / 数据块位置操作表 inode_operations: create, mkdir, lookupdentry（目录项）路径的一个组成部件：文件名 <span class="dg-arrow">→</span> inode 的映射，构成目录树dcache 缓存加速路径解析file（打开的文件）进程打开文件后的会话状态：当前偏移量 offset / 打开模式操作表 file_operations: read, write, mmap指向路径解析产生open 时绑定</div></div>

图 2-1：VFS 四大对象——挂载产生 superblock，解析路径用 dentry 找到 inode，open 生成 file

| 对象         | 生命周期            | 关键理解                                |
|------------|-----------------|-------------------------------------|
| superblock | 挂载到卸载           | "这个文件系统是谁"，全局仅一份元数据镜像               |
| inode      | 文件存在即存在（磁盘持久）   | **文件的身份证**，不含文件名！                   |
| dentry     | 纯内存对象，dcache 管理 | 名字与 inode 的连接件，磁盘上没有一一对应实体          |
| file       | open 到 close    | 两个进程打开同一文件 → 两个 file 结构、两个独立 offset |

**⚠️ 最易混的一对**inode 与 file 完全不同：inode 是文件本身（全局唯一），file 是"某次打开"的句柄状态。同一 inode 可对应无数个 file（各自独立偏移量）；fd 是进程眼里 file 的整数编号。三层关系：**fd → file → inode**。

## 03 inode：文件的本质 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/ddda274aa44e94b69c8db7caf441a399-2a947cdca3484d9481eac39bc19b3034.html?t=6afd505d&sign=2771189a639c89fa1a9cfe77df3882d6b13c8bba#top)

文件在 Linux 眼里 = **一个 inode（元数据 + 数据块指针）+ N 个指向它的目录项（名字）**。文件名根本不是文件属性！

```bash
$ stat report.txt
  File: report.txt
  Size: 48213      Blocks: 96        IO Block: 4096   regular file
Device: 8,1   Inode: 1458922   Links: 1       # ← inode 编号 + 链接数
Access: (0644/-rw-r--r--)  Uid: (1000)   Gid: (1000)
Modify: 2026-11-17 09:30:00
  # Size 是逻辑大小；Blocks×512 是实际占用的磁盘空间
```

### inode 里有什么、没有什么

| ✅ 有                       | ❌ 没有                    |
|---------------------------|-------------------------|
| 文件类型与权限 rwx、UID/GID       | **文件名**（名字在目录里！）        |
| 大小、时间戳（atime/mtime/ctime） | 目录路径                    |
| 硬链接计数 links、数据块位置         | 打开它的进程信息（那是 file/fd 的事） |

### 目录的真面目

目录本身也是一个文件（一个 inode），它的数据是一张**（文件名 → inode 编号）映射表**。所谓"在目录里创建文件"，本质是在这个映射表中添加一行；"删除文件"是删掉那一行并把 inode 的链接数减一。

```bash

# 亲眼看目录的"数据"：-i 显示 inode 号

$ ls -ali /tmp/testdir
1458930 drwxr-xr-x 2 user user 4096 Nov 17 ./
1458922 -rw-r--r-- 1 user user 48213 Nov 17 report.txt

#    ↑ inode 号        ↑ links=2：目录 links = 子目录数 + 2（自身 + 父目录中的条目）

```

**📌 mv 的两种成本**同一文件系统内 mv = 只改目录映射表的一个条目（重命名/移动，瞬间完成，数据不动）；跨文件系统 mv = 复制全部数据 + 删除原文件（慢且失败不可回滚）。`rename()` 系统调用原子性的适用范围也仅限同一文件系统。

## 04 dentry 与 dcache：路径解析 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/ddda274aa44e94b69c8db7caf441a399-2a947cdca3484d9481eac39bc19b3034.html?t=6afd505d&sign=2771189a639c89fa1a9cfe77df3882d6b13c8bba#top)

打开 `/usr/bin/gcc` 意味着内核要逐级解析 4 个组成部分，每级都要做一次"目录文件查找"——如果每次都去读磁盘，性能不可接受。解决方案：**dcache（目录项缓存）**。

① dcache 命中（绝大多数情况）：内存哈希表直接拿到 dentry → inode热路径零磁盘访问，纳秒级完成② dcache 未命中：真实查找（lookup）读父目录文件的数据块 → 在映射表中找名字 → 找到 inode 号→ 从磁盘读 inode → 新建 dentry 挂入 dcache → 下次就快了这就是"冷启动慢、热运行快"的根源之一

图 4-1：路径解析的两条路——dcache 命中走内存，未命中才碰磁盘

- **三种 dentry 状态**：已缓存命中（cached）/ 未命中（none）/ 负缓存（negative——查过且确认不存在的名字也缓存，防止对不存在文件的反复查找攻击）；
- **inode cache**：inode 本身也有独立缓存（icache），两者配合让 `ls` 大目录第二遍飞快；
- `vfs_cache_pressure`（内存管理篇出现过）就是控制这两类缓存 vs 匿名页的回收比例。

**💡 排查应用**容器内路径解析经过 overlayfs 多层，冷启动比裸机慢是正常现象；海量小文件场景（如百万文件目录）瓶颈往往就在 dcache/inode cache 与目录查找，`slabtop` 里 dentry/inode_cache 异常大是直接证据。

## 05 挂载：文件系统的大一统 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/ddda274aa44e94b69c8db7caf441a399-2a947cdca3484d9481eac39bc19b3034.html?t=6afd505d&sign=2771189a639c89fa1a9cfe77df3882d6b13c8bba#top)

Windows 用盘符（C:、D:）划分文件系统，Linux 用**挂载（mount）**把任意文件系统嫁接到一棵全局目录树上——根统一，类型自由。

| 文件系统               | 类型     | 数据在哪                           |
|--------------------|--------|--------------------------------|
| ext4 / XFS / btrfs | 磁盘文件系统 | 块设备（SSD/HDD）                   |
| tmpfs              | 内存文件系统 | 纯内存+swap，重启消失（/dev/shm）        |
| procfs / sysfs     | 伪文件系统  | 内核内存的实时视图（/proc /sys），读它=调内核函数 |
| NFS / CIFS         | 网络文件系统 | 远端服务器                          |
| overlayfs          | 联合文件系统 | 多层目录叠加（容器镜像的基石）                |

```bash

# 全局目录树上挂着哪些文件系统

$ findmnt
TARGET  SOURCE    FSTYPE  OPTIONS
/       /dev/nvme0n1p2 ext4   rw,relatime
├─/boot /dev/nvme0n1p1 vfat   rw
├─/home /dev/nvme0n1p3 xfs    rw
├─/proc proc      proc    rw
├─/dev/shm tmpfs   tmpfs   rw
└─/var/lib/docker overlay overlay  # 容器层

# 同一磁盘分区可挂到多个位置（硬链接的跨分区限制由此而来）

$ sudo mount /dev/sdb1 /mnt/backup
```

**📌 VFS 的粘合术**挂载点本质是 dentry 树上的一个" graft 标记"：解析路径经过挂载点 dentry 时，VFS 把查找切换到新文件系统的 superblock 继续——上层应用完全无感。

## 06 ext4 磁盘布局与 extent [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/ddda274aa44e94b69c8db7caf441a399-2a947cdca3484d9481eac39bc19b3034.html?t=6afd505d&sign=2771189a639c89fa1a9cfe77df3882d6b13c8bba#top)

ext4 把块设备划分为等大的**块组（block group）**，每个块组自治管理一段范围内的 inode 和数据块——让相关数据物理上相邻，磁头少跑路。

一个块组（Block Group）的内部结构超级块副本superblock组描述符group desc数据块位图哪些块被占用inode 位图哪些 inode 被占inode 表inode 结构体数组数据块区文件真实内容…… 块组 0 ｜ 块组 1 ｜ … ｜ 块组 N（各自独立记账，位图小而快）extent（区段）：ext4 取代"间接块"的杀手锏记录"起始块 + 连续长度"而非逐块指针 —— 一个 4GB 连续文件只需一个 extent 树节点

图 6-1：ext4 块组布局与 extent 思想

### ext2 → ext4 的演进逻辑

- **ext2/3 的间接块**：大文件要经过一二三级间接指针逐块映射，1GB 文件需要管理 26 万个 4KB 块的指针——元数据爆炸；
- **ext4 的 extent**：连续区域只记"起点+长度"，顺序大文件元数据缩小千倍，且天然利于预分配；
- **延迟分配（delayed allocation）**：写入时先只在内存记账，等凑够一批再选最优位置落盘——减少碎片、提高吞吐（代价：写盘时机推迟，见下一章日志）；
- 其他增强：多块分配、纳秒时间戳、无限子目录、校验和（journal checksum）。

## 07 日志（journal）与崩溃恢复 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/ddda274aa44e94b69c8db7caf441a399-2a947cdca3484d9481eac39bc19b3034.html?t=6afd505d&sign=2771189a639c89fa1a9cfe77df3882d6b13c8bba#top)

一次"创建文件"实际要改多处：inode 位图、数据块位图、inode 表、父目录数据。写到一半断电，磁盘就处于**不一致状态**（位图说占用、inode 表却是空的）。**日志文件系统**的解法：先把要做的修改写入日志，再正式落盘；崩溃后重放/回滚日志即可恢复一致。

| 挂载模式               | 日志内容               | 性能 | 崩溃后                |
|--------------------|--------------------|----|--------------------|
| `data=journal`     | 元数据 + 文件数据全记日志     | 最慢 | 数据也保证一致            |
| `data=ordered`（默认） | 只记元数据；但保证数据先于元数据落盘 | 折中 | 元数据一致，文件内容可能是旧数据/零 |
| `data=writeback`   | 只记元数据，数据顺序不管       | 最快 | 崩溃后可能读到"垃圾数据"      |

```bash

# 查看与调整日志模式

$ sudo dumpe2fs /dev/nvme0n1p2 | grep -i "journal mode"
Data block size, journal mode: ordered
$ sudo tune2fs -o journal_data_ordered /dev/nvme0n1p2

# fsck 崩溃后修复：本质就是检查/重放 journal + 全量位图核对

$ sudo fsck.ext4 -f /dev/sdb1
```

**⚠️ 数据库为什么要绕过文件系统**MySQL/PG 常关闭 fs 缓冲或用 O_DIRECT + 自带 redo log：文件系统日志只保证"文件系统结构一致"，不保证"应用数据语义一致"。ordered 模式下崩溃后，文件大小和元数据是对的，内容却可能是半新半旧——对数据库是不可接受的风险。

## 08 硬链接 vs 软链接 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/ddda274aa44e94b69c8db7caf441a399-2a947cdca3484d9481eac39bc19b3034.html?t=6afd505d&sign=2771189a639c89fa1a9cfe77df3882d6b13c8bba#top)

硬链接 hard link（ln）a.txtb.txtinode 1458922两个完全对等的名字，links=2删任何一个，数据都还在软链接 symbolic link（ln -s）b_link存路径字符串a.txt独立 inode，内容是路径文本原文件删除 → 悬空链接（dangling）

图 8-1：硬链接是同一 inode 的多个名字；软链接是存着路径的独立小文件

|        | 硬链接 `ln`                    | 软链接 `ln -s`                 |
|--------|-----------------------------|-----------------------------|
| 本质     | 目录映射表中新增一行指向同一 inode        | 独立 inode，数据内容 = 目标路径字符串     |
| 跨文件系统  | ❌ inode 号只在分区内有意义           | ✅ 只是路径字符串，随便指               |
| 链接目录   | ❌（防环，仅 root 可对目录）           | ✅（内核解析时有循环深度限制）             |
| 原文件删除后 | 数据完好，links 减一，最后一个名字消失才真正释放 | 悬空，访问报 No such file         |
| 典型用途   | 备份快照、防误删、git 对象库            | /etc/alternatives、版本切换、快捷方式 |

```bash
$ ln report.txt report_hard.txt      # links 变 2
$ ln -s /etc/nginx/nginx.conf ~/ng   # 软链，ls -l 显示 l 类型 + 箭头
$ ls -l ~/ng
lrwxrwxrwx 1 user user 22 Nov 17 ng -> /etc/nginx/nginx.conf
```

## 09 删除文件的真相 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/ddda274aa44e94b69c8db7caf441a399-2a947cdca3484d9481eac39bc19b3034.html?t=6afd505d&sign=2771189a639c89fa1a9cfe77df3882d6b13c8bba#top)

`rm` 到底做了什么？两步：**① 从父目录的映射表中删掉文件名那一行（该 dentry 作废）；② inode 的链接计数减一**。当且仅当 links 降到 0 **且**没有任何进程打开着它，内核才真正释放数据块与 inode。

rm 删除名字dentry 摘除 + links--还有进程打开？links=0 但 file 结构引用着 inode数据依然存活进程可继续读写close()此刻才真正释放数据块归还空闲池

图 9-1：删除 = 摘名字；最后一个引用（链接或打开句柄）消失才释放空间

### 两个经典后果

1. **磁盘满了，rm 完还是满**：某大日志文件被 rm，但 nginx 还开着它 → 空间没释放。定位：`lsof | grep deleted`。解法：重启服务，或 `: > /proc/<pid>/fd/N` 清空句柄内容（不 rm 直接 truncate 是更稳的运维习惯，即日志轮转用 copytruncate 的原因）；
2. **"误删找回"为何不可靠**：数据块一归还空闲池就可能被新文件覆盖。ext4 上比 ext3 更难恢复（extent + 延迟分配把旧结构抹得更干净）。真正可靠的"删除保护"是快照/备份，不是恢复工具。

**📌 衔接内存管理篇**"打开的已删除文件依然存活"正是 Page Cache 的引用机制在起作用：inode 只要被 file 结构引用，其缓存页就保留在内存，进程的 read/write 走的还是原数据。

## 10 文件读写的完整路径 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/ddda274aa44e94b69c8db7caf441a399-2a947cdca3484d9481eac39bc19b3034.html?t=6afd505d&sign=2771189a639c89fa1a9cfe77df3882d6b13c8bba#top)

把本篇与《内存管理》篇的 Page Cache 章节正式接通——一次 `read()` 的完整旅程：

应用层：read(fd, buf, len) → VFS 查 dcache/inode → 定位文件偏移对应的数据块号Page Cache：数据块对应的缓存页在内存中吗？命中 → 直接拷贝返回热数据：微秒级，零磁盘 IO（ mmap 连这次拷贝都省掉）未命中 → 块层读磁盘（主缺页）IO 调度 → 驱动 → DMA 搬入缓存页同时触发预读（readahead）写路径同理：写 Page Cache 即返回（异步），脏页由内核回写线程刷盘 —— fsync 强制同步

图 10-1：read() 全路径——VFS 定位 → Page Cache 命中判断 → 块层 IO / 直接返回

| 写入方式              | 语义                                 | 代价             |
|-------------------|------------------------------------|----------------|
| write() 后不 fsync  | 进入 Page Cache 即返回，内核异步回写（约 30s 级别） | 快；断电丢最近写入      |
| write() + fsync() | 强制脏页落盘后才返回                         | 慢；持久性保证（数据库路径） |
| O_DIRECT 直写       | 绕过 Page Cache 直接磁盘                 | 数据库自建缓存的标配     |
| mmap 写            | 映射缓存页，msync 落盘                     | 随机访问友好，省一次拷贝   |

## 11 实战工具箱 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/ddda274aa44e94b69c8db7caf441a399-2a947cdca3484d9481eac39bc19b3034.html?t=6afd505d&sign=2771189a639c89fa1a9cfe77df3882d6b13c8bba#top)

| 工具                    | 用途                                           |
|-----------------------|----------------------------------------------|
| `df -h / df -i`       | 看容量与 **inode 余量**——"磁盘没满却创建文件失败"多半是 inode 耗尽 |
| `du -sh * \| sort -h`  | 找大目录；注意 du 与 df 差值 = 被打开未释放的已删除文件            |
| `stat / ls -li`       | 看 inode 号、链接数、三种时间戳                          |
| `lsof \| grep deleted` | 揪出"删了但没释放"的空间元凶                              |
| `debugfs`             | ext4 底层手术刀：lsdel、stat、dump 单个 inode 数据       |
| `dumpe2fs / tune2fs`  | 查看/修改超级块参数、日志模式、保留块比例                        |
| `iostat -x 1`         | 磁盘利用率 %util 与 await——文件 IO 慢时先看这里            |
| `filefrag -v`         | 看文件碎片程度（extent 分布）                           |

### 经典排障：磁盘"隐形占满"

```bash
$ df -h /        # 100%？
$ du -sh /var/*  # 但加起来只有 60%……
$ lsof +L1 /var  # 找 links<1（已删除仍打开）的文件
COMMAND  PID USER  FD  SIZE/OFF  NODE NAME
nginx   812  root  4w  42G       2331 /var/log/nginx/access.log (deleted)
$ kill -USR1 812     # 或 truncate 句柄 / 重启服务 → 空间立刻归还
```

## 12 全图总结 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/ddda274aa44e94b69c8db7caf441a399-2a947cdca3484d9481eac39bc19b3034.html?t=6afd505d&sign=2771189a639c89fa1a9cfe77df3882d6b13c8bba#top)

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">应用：open / read / write / stat —— 只面对统一的系统调用fd</div>
<div class="dg-down">↓</div>
<div class="dg-node">file</div>
<div class="dg-down">↓</div>
<div class="dg-node">inode 的三层映射VFS：superblock ｜ dentry(树+dcache) ｜ inode ｜ file路径解析、权限检查、挂载点切换全在这一层具体文件系统：ext4 / XFS / NFS …extent 映射 + journal 日志Page Cache（内存管理篇的主角）读写先走缓存，脏页异步回写块层：IO 调度</div>
<div class="dg-down">↓</div>
<div class="dg-node">驱动</div>
<div class="dg-down">↓</div>
<div class="dg-node">NVMe/HDD（DMA 搬运）虚线伴随：内存管理篇的缺页异常在文件映射（mmap）时同样走这条路一句话：名字在目录里，本质在 inode 里，快慢在 Page Cache 里，可靠在 journal 里</div>
</div>
</div>

图 12-1：文件系统全景——从系统调用到磁盘的完整栈

### 一句话记忆

- **VFS**：四个对象填四张函数表，"一切皆文件"才不只是口号；
- **inode**：文件的本质，但文件名不在它身上——名字只是目录里的一行映射；
- **dentry/dcache**：路径解析的加速器，负缓存连"不存在"都记住了；
- **ext4**：块组分工 + extent 取代逐块指针 + 延迟分配减少碎片；
- **journal**：先记小抄再干活，崩溃后按小抄恢复一致；但只保证结构不保证数据语义；
- **硬链接 vs 软链接**：一个是"多个名字共享身份证"，一个是"存着地址的便签"；
- **rm 的真相**：摘名字而已，最后一个引用（链接/句柄）消失，空间才真正归还。

**🔗 系列衔接**文件系统篇打通了"数据从哪来到哪去"。下一篇推荐《Linux I/O 栈与零拷贝：从 read 到 io_uring》——本篇 read 路径的"两次拷贝"如何被 sendfile/splice/io_uring 消灭，以及为什么 nginx 用 sendfile、数据库用 O_DIRECT。
{% endraw %}
