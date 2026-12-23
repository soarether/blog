---
title: "Android init 进程启动源码走读"
date: 2026-12-23 08:03:00 +0800
layout: post
toc: true
description: "kernel_init → FirstStageMain → SetupSelinux → SecondStageMain → init.rc → zygote · 基于 AOSP…"
categories: [Framework]
tags: [Knowledge, Android, Framework]
permalink: /kb/framework/01-android-init-process-study-notes/
---
{% raw %}

# Android init 进程启动源码走读

kernel_init → FirstStageMain → SetupSelinux → SecondStageMain → init.rc → zygote　·　基于 AOSP `main` 分支（2026-11 快照 / `system/core/init`），内核侧参考 Linux `init/main.c`；代码均为节选删减版，行号以实际源码为准

相对 Android 12 的主要变化（2026-11 main 分支） ① 一阶段新增 `clearenv()`、`bootconfig` 读取、`LoadKernelModules()`（内核模块加载挪进一阶段、支持并行）与 `MaybeResumeFromHibernation()`；CHECKCALL 从"失败立即 FATAL"改为收集后统一上报。
② SELinux 阶段重构为 `LoadSelinuxPolicyAndroid()` / `LoadSelinuxPolicyMicrodroid()`（Microdroid 虚拟化支持），并在最后一次 exec 前新增 `SetupOverlays()` —— 存在 overlayfs overlay 时会先 exec `overlay_remounter` 再 exec 回 second_stage，相当于多绕一跳。
③ 二阶段属性服务拆成**两条线程 + 两个 socket**（system 专用 0660 + 普通 0666），并可选 `PersistWriteThread` 异步写 persist 属性；epoll 用 `SetFirstCallback()` 保证每轮事件先收尸。
④ rc 解析入口不变，但排队的 builtin action 变多：`SetKptrRestrict`、`TestPerfEventSelinux`、`ConnectEarlyStageSnapuserd`、`SetMmapRndBits`、`KeychordInit`、`OpenAndSaveStaticKallsymsFd` 等；init.rc 的 late-init 链新增 `load-bpf-programs` / `bpf-progs-loaded`。

先记住一句话 init 是 Android 用户空间的 **PID 1**，它把同一个二进制 `/system/bin/init` 用 `execv` 连续启动了三次（无参 / `selinux_setup` / `second_stage`），依次完成「挂载 → 装载 SELinux → 解析 rc」，最后进入一个永不退出的 `epoll` 循环，靠 Action 队列把所有守护进程（包括 zygote）拉起来，并终身负责它们的重启与属性服务。

## 00 全链路鸟瞰

整个启动过程可以拆成 **内核交接 → 三个阶段自我重生 → rc 脚本驱动 → 常驻守护** 四段。关键是理解 **exec 只换进程映像、不换 PID**：从内核 fork 出 1 号进程开始，到解析 rc、拉起 zygote、再到设备关机，一直是同一个 PID 1。

<div class="dg-card dg-seq">
<div class="dg-head">Linux 内核kernel_init()</div>
<ol class="dg-steps">
<li><span class="dg-num">01</span><div class="dg-text">FirstStageMainramdisk /init · 挂载</div></li>
<li><span class="dg-num">02</span><div class="dg-text">SetupSelinux策略 + 域切换</div></li>
<li><span class="dg-num">03</span><div class="dg-text">SecondStageMain属性 / epoll / rc服务与 Java 世界ueventd · servicemanager · zygoteexecvexecvfork+execv同一个 PID 1：argv[1] = 空 → "selinux_setup" → "second_stage"三次进入 main()，但进程号、父进程（PID 0 / swapper）、/proc/1 从未改变；第三次之后永不返回</div></li>
</ol></div>

图 0 · init 的三阶段与交接关系（绿色粗箭头 = exec 重生，蓝色箭头 = 创建子进程）

| 阶段              | 入口 / 参数                                       | 核心职责                                                           | 结束时状态                         |
|-----------------|-----------------------------------------------|----------------------------------------------------------------|-------------------------------|
| 内核交接            | `kernel_init()` → `run_init_process("/init")` | 创建 1 号进程，执行 ramdisk 里的 `/init`                                 | 用户空间开始，此时还没有 /system          |
| ① First stage   | `FirstStageMain(argc, argv)`                  | mount `/dev /proc /sys`、early mount 分区（fstab/DT）、切根            | `/system/bin/init` 可用         |
| ② SELinux setup | `SetupSelinux(argv)`                          | 读取/编译 sepolicy、装载进内核、设 enforcing、restorecon `/system/bin/init` | 下一次 exec 自动进入 `u:r:init:s0` 域 |
| ③ Second stage  | `SecondStageMain(argc, argv)`                 | 属性系统、signalfd、epoll、property service、解析所有 .rc、排队 trigger、主循环   | 常驻，直到关机                       |

配套阅读：[Zygote 启动链路源码走读](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/02-zygote-systemserver-study-notes.html)（本文的终点正是它的起点）、[Linux 进程创建与 fork 详解](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/linux-fork-process-creation.html)（`fork + execv` 的内核语义）、[Android Framework 主教程](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/android-framework-tutorial.html)。

## 01 内核侧：`/init` 从哪来

Linux 内核完成 `start_kernel()` 后，`rest_init()` 用 `kernel_clone()` 起 `kernel_init` 线程（这就是后来的 PID 1），并起 `kthreadd`（PID 2）。`kernel_init_freeable()` 里完成设备初始化、驱动 probe、挂载 rootfs；然后 `kernel_init()` 按顺序尝试若干用户态程序，Android 的关键在于第一个：**ramdisk 中的 `/init`** 。

kernel/common/init/main.c（Linux 主线，AOSP common kernel 结构相同）

```cpp
// rest_init(): 用 kernel_clone 起 kernel_init，即 1 号进程
struct kernel_clone_args init_args = {
    .flags = (CLONE_VM | CLONE_UNTRACED),
    .fn = kernel_init,  .fn_arg = NULL,
};
pid = kernel_clone(&init_args);

static int __ref kernel_init(void *unused) {
    kernel_init_freeable();        // do_basic_setup() / 驱动初始化 / 准备 ramdisk
    async_synchronize_full();
    free_initmem();                // 释放 __init 段，之后不再回头
    system_state = SYSTEM_RUNNING;

    if (ramdisk_execute_command) {          // Android：默认 "/init"（可由 rdinit= 覆盖）
        ret = run_init_process(ramdisk_execute_command);
        if (!ret) return 0;               // exec 成功永不返回
    }
    if (execute_command) {                 // 内核 cmdline 的 init= 参数
        ret = run_init_process(execute_command);
        if (!ret) return 0;
        panic("Requested init %s failed", execute_command);
    }
    if (!try_to_run_init_process("/sbin/init") ||
        !try_to_run_init_process("/etc/init")  ||
        !try_to_run_init_process("/bin/init")  ||
        !try_to_run_init_process("/bin/sh"))
        return 0;
    panic("No working init found. Try passing init= option to kernel.");
}

```

两个容易混淆的点 ① `run_init_process()` 内部走 `kernel_execve`，**成功就不返回**，所以「kernel_init 继续执行后面的 fallback」等价于「/init 不存在或 exec 失败」。
② Android 的 `/init` 来自 **boot.img 里的 ramdisk**（通用 ramdisk + vendor ramdisk），是个静态链接的 C++ 可执行；而 `/system/bin/init` 在 system 分区，一阶段必须先把它挂出来，才有后面两次 exec。

## 02 `main.cpp`：一个二进制、四张脸

整个 `system/core/init` 被编成**一个**可执行文件，通过 `argv[0]` 的 basename 和 `argv[1]` 分派到完全不同的入口。这解释了为什么 `ps` 里看不到多个 init 二进制，也解释了 `/system/bin/ueventd` 其实只是 init 的一个符号链接。

system/core/init/main.cpp

```cpp
int main(int argc, char** argv) {
    setpriority(PRIO_PROCESS, 0, -20);       // 启动期间提优先级，主循环前恢复为 0

    if (!strcmp(basename(argv[0]), "ueventd")) {
        return ueventd_main(argc, argv);        // /system/bin/ueventd → init
    }

    if (argc > 1) {
        if (!strcmp(argv[1], "subcontext")) {   // vendor 侧 rc 命令的子进程
            android::base::InitLogging(argv, &android::base::KernelLogger);
            const BuiltinFunctionMap& function_map = GetBuiltinFunctionMap();
            return SubcontextMain(argc, argv, &function_map);
        }
        if (!strcmp(argv[1], "selinux_setup")) {
            return SetupSelinux(argv);          // ② 第二阶段（SELinux）
        }
        if (!strcmp(argv[1], "second_stage")) {
            return SecondStageMain(argc, argv);  // ③ 主阶段，永不返回
        }
    }
    return FirstStageMain(argc, argv);        // ① 默认入口（ramdisk /init）
}
```

| argv[0] / argv[1]                | 入口                | 身份                                   |
|----------------------------------|-------------------|--------------------------------------|
| `/init`（无参数）                     | `FirstStageMain`  | ramdisk 中的第一阶段，运行在 kernel domain     |
| `/system/bin/init selinux_setup` | `SetupSelinux`    | 装载 SELinux 策略，随后 exec 切到 init domain |
| `/system/bin/init second_stage`  | `SecondStageMain` | 正式的 PID 1 守护进程                       |
| `ueventd`（软链）                    | `ueventd_main`    | 被 init.rc `start ueventd` 拉起的独立进程    |
| `... subcontext`                 | `SubcontextMain`  | vendor 分区 .rc 命令的执行沙箱（子进程）           |

版本差异提醒 网上大量笔记写的是 `init.cpp` 里的 `property_init()` / `selinux_initialize()` / 「init 分两阶段」，那是 Android 7~9 时代的老代码。AOSP 10 之后把挂载拆到 `first_stage_init.cpp`、SELinux 独立成 `SetupSelinux()`，并用 `main.cpp` 统一分派——这套「一个二进制、四张脸」的骨架直到 main 分支（2026-11）依然没变，变的是各阶段内部的细节：一阶段加了内核模块加载与休眠恢复，SELinux 阶段拆出 Microdroid 路径并新增 `SetupOverlays()`，二阶段属性服务拆成双线程。看源码一定要先确认分支。

### 时序图①：PID 1 的三次 exec 重生

下面这张图把「谁调用谁」和「时间顺序」放在一起看：整列生命线属于**同一个进程**，绿色粗箭头是 `execv` 的映像替换，不是 fork。

<div class="dg-card dg-seq">
<div class="dg-head">Linux 内核kernel_init / PID 0/init（ramdisk）FirstStageMain/system/bin/initSetupSelinux/system/bin/initSecondStageMain</div>
<ol class="dg-steps">
<li><span class="dg-num">01</span><div class="dg-text">run_init_process("/init")PID 1 诞生</div></li>
<li><span class="dg-num">02</span><div class="dg-text">mount /dev /proc /sys /sys/fs/selinux</div></li>
<li><span class="dg-num">03</span><div class="dg-text">DoFirstStageMount() → /system /vendor 就绪</div></li>
<li><span class="dg-num">04</span><div class="dg-text">execv("/system/bin/init", "selinux_setup")换映像不换 PID</div></li>
<li><span class="dg-num">05</span><div class="dg-text">ReadPolicy() → LoadSelinuxPolicy(policy)</div></li>
<li><span class="dg-num">06</span><div class="dg-text">SelinuxSetEnforcement(); restorecon(init)</div></li>
<li><span class="dg-num">07</span><div class="dg-text">execv("/system/bin/init", "second_stage")kernel domain → u:r:init:s008PropertyInit(); SelinuxRestoreContext()09epoll.Open() + signalfd + property_service10LoadBootScripts() → Actions / Services11QueueEventTrigger("early-init"/"init"/"late-init")12while(true) ExecuteOneCommand() + epoll.Wait()三次进入 main()，argv[1] 依次为空 → "selinux_setup" → "second_stage"PID 恒为 1；exec 保留 PID / 打开的文件 / 环境变量，替换为新的进程映像与安全域</div></li>
</ol></div>

图 1 · 三次 exec 重生时序（绿色粗箭头是 execv，紫色回环是本阶段内部调用）

## 03 FirstStageMain：最小根文件系统

此时整个系统只有 ramdisk，连 `/system` 都还没挂。第一阶段的目标只有一个：**造出能让 `/system/bin/init` 跑起来的最小环境**。源码 `system/core/init/README.md` 的原话是："First stage init is responsible for setting up the bare minimum requirements to load the rest of the system."

system/core/init/first_stage_init.
cpp（节选、有删减）

```cpp
int FirstStageMain(int argc, char** argv) {
    if (REBOOT_BOOTLOADER_ON_PANIC) { InstallRebootSignalHandlers(); }

    std::vector<std::pair<std::string, int>> errors;
    // CHECKCALL 不再"失败立即 FATAL"：收集进 errors，挂好 kmsg 日志后统一上报
    umask(0);
    CHECKCALL(clearenv());                       // ① 清空环境变量，只保留 PATH
    CHECKCALL(setenv("PATH", _PATH_DEFPATH, 1));
    CHECKCALL(mount("tmpfs", "/dev", "tmpfs", MS_NOSUID, "mode=0755"));
    CHECKCALL(mkdir("/dev/pts", 0755));
    CHECKCALL(mkdir("/dev/socket", 0755));
    CHECKCALL(mkdir("/dev/dm-user", 0755));
    CHECKCALL(mount("devpts", "/dev/pts", "devpts", 0, NULL));
    CHECKCALL(mount("proc", "/proc", "proc", 0, "hidepid=2,gid=AID_READPROC"));
    CHECKCALL(chmod("/proc/cmdline", 0440));    // 不让非特权进程读 cmdline / bootconfig

    CHECKCALL(mount("sysfs", "/sys", "sysfs", 0, NULL));
    CHECKCALL(mount("selinuxfs", "/sys/fs/selinux", "selinuxfs", 0, NULL));
    CHECKCALL(mknod("/dev/kmsg", ...)); CHECKCALL(mknod("/dev/random", ...));
    CHECKCALL(mount("tmpfs", "/mnt", ...));      // /mnt/vendor /mnt/product /debug_ramdisk /second_stage_resources

    SetStdioToDevNull(argv);
    InitKernelLogging(argv);       // 日志写 /dev/kmsg（此时没有 logd）
    if (!errors.empty()) { ...; LOG(FATAL) << "Init encountered errors starting first stage"; }

    // ② 加载内核模块（可按 bootconfig 并行）、休眠恢复——Android 12 后挪进一阶段
    LoadKernelModules(boot_mode, want_console, want_parallel, module_count);
    MaybeResumeFromHibernation(bootconfig);

    // ③ early mount：CreateFirstStageMount() → DoCreateDevices() → DoFirstStageMount()
    auto fsm = CreateFirstStageMount(cmdline);       // ReadFirstStageFstab(): DT → 默认 fstab
    fsm->DoCreateDevices();                          // 冷启动建块设备节点 / dm-verity
    if (!fsm->DoFirstStageMount()) LOG(FATAL) << "Failed to mount required partitions early";

    // /force_debuggable 存在时，把 adb_debug.prop 和 userdebug_plat_sepolicy.cil 拷给二阶段（解锁设备 adb root）
    if (access("/force_debuggable", F_OK) == 0) { ...; setenv("INIT_FORCE_DEBUGGABLE", "true", 1); }

    if (ForceNormalBoot(cmdline, bootconfig)) {
        mkdir("/first_stage_ramdisk", 0755);
        PrepareSwitchRoot();
        mount("/first_stage_ramdisk", "/first_stage_ramdisk", nullptr, MS_BIND, nullptr);
        SwitchRoot("/first_stage_ramdisk");   // 部分设备需要切根
    }

    // ④ 重生为第二阶段；execv 前把 stdout/stderr 也 dup2 到 /dev/kmsg
    const char* path = "/system/bin/init";
    const char* args[] = {path, "selinux_setup", nullptr};
    auto fd = open("/dev/kmsg", O_WRONLY | O_CLOEXEC);
    dup2(fd, STDOUT_FILENO); dup2(fd, STDERR_FILENO); close(fd);
    execv(path, const_cast<char**>(args));
    // execv() only returns if an error happened ...
    PLOG(FATAL) << "execv(...) failed";
    return 1;
}

```

| 挂载点                                        | 类型           | 为什么必须最早                                                    |
|--------------------------------------------|--------------|------------------------------------------------------------|
| `/dev`                                     | tmpfs        | 设备节点、socket（`/dev/socket/`）、`/dev/__properties__` 的宿主      |
| `/proc`、`/sys`                             | proc / sysfs | 读 cmdline、写 `/proc/1/oom_score_adj`、uevent 与驱动交互           |
| `/sys/fs/selinux`                          | selinuxfs    | 下一阶段 `LoadSelinuxPolicy()` / `security_setenforce()` 要往这里写 |
| `/debug_ramdisk`、`/second_stage_resources` | tmpfs        | 放二阶段所需资源与 `prop.default`，用完由第二阶段卸载                         |
| `/system` / `/vendor` / `/product` ...     | fstab / DT   | 由 `DoFirstStageMount()` 完成，SELinux 策略与各分区 rc 都依赖它          |

### DoFirstStageMount：先有分区，再有策略

system/core/init/first_stage_mount.cpp（精简调用链）

```cpp
// FirstStageMain 里：auto fsm = CreateFirstStageMount(cmdline);
if (IsRecoveryMode()) { /* 跳过挂载 */ }
fsm->DoCreateDevices();          // 冷启动建块设备节点 / dm-verity（可与挂载解耦，支持失败控制台）
fsm->DoFirstStageMount();        // InitDevices() → MountPartitions()
// FirstStageMountVBootV1 / VBootV2：AVB、dm-verity、logical partition(super)、snapshot 的处理都在这里
```

注意顺序上的"鸡蛋问题"：SELinux 策略文件在 `/system/etc/selinux` 和 `/vendor/etc/selinux`，所以**必须先挂分区才能加载策略**；而挂载又要靠 `/sys/fs/selinux` 之外的内核能力完成。这就是内核官方 README 把流程拆成三阶段的根本原因。

## 04 SetupSelinux：装载策略并切域

这一阶段活在 `system/core/init/selinux.cpp`，文件头注释就把目的写清楚了：启动时**系统里还没有 sepolicy，init 运行在 kernel domain**；init 从文件系统读策略、restorecon 自己，然后 `exec()` 自己，从而以正确的 `u:r:init:s0` 域重新运行。

system/core/init/selinux.cpp（SetupSelinux，节选）

```cpp
int SetupSelinux(char** argv) {
    SetStdioToDevNull(argv);
    InitKernelLogging(argv);
    if (REBOOT_BOOTLOADER_ON_PANIC) { InstallRebootSignalHandlers(); }   // panic 时重启到 bootloader
    boot_clock::time_point start_time = boot_clock::now();

    SelinuxSetupKernelLogging();          // libselinux 回调 → /dev/kmsg / audit netlink
    LOG(INFO) << "Opening SELinux policy";

    // 按运行环境分派：Microdroid（虚拟机）有独立的策略装载路径
    if (IsMicrodroid()) {
        LoadSelinuxPolicyMicrodroid();
    } else {
        LoadSelinuxPolicyAndroid();       // 内部：MountMissingSystemPartitions() → ReadPolicy() → LoadSelinuxPolicy()
    }

    SelinuxSetEnforcement();              // security_setenforce()，受 androidboot.selinux 控制

    // 关键：给自己打回正确的 label，下一次 exec 才会进入 init domain
    if (selinux_android_restorecon("/system/bin/init", 0) == -1) {
        PLOG(FATAL) << "restorecon failed of /system/bin/init";
    }
    setenv(kEnvSelinuxStartedAt, ..., 1);   // 供 bootstat 记录阶段耗时

    // 新增：存在 overlayfs overlay（adb remount 过）时，exec overlay_remounter，
    // 由它卸载/重挂 r/o 卷后再 exec 回 second_stage init —— 等于多绕一跳 exec
    SetupOverlays();

    const char* path = "/system/bin/init";
    const char* args[] = {path, "second_stage", nullptr};
    execv(path, const_cast<char**>(args));
    // execv() only returns on error → panic
    return 1;
}

```

为什么要再 exec 一次？ SELinux 的域转换（domain transition）发生在 `execve` 时：内核根据「当前域 + 可执行文件 label + 策略规则」计算新域。仅仅把策略装进内核、给自己 restorecon，**不会改变当前进程的域**。所以必须重新 exec 一次 `/system/bin/init`，让 PID 1 以 `u:r:init:s0` 重启自己的第二段人生。

另外 `SelinuxRestoreContext()` 在第三阶段还会被调用一次，把 `/dev`、`/dev/socket`、`/dev/__properties__`、`/apex` 等目录的 label 补齐——因为一阶段创建这些文件时系统还没有标签概念。

## 05 SecondStageMain：初始化全家桶

这是最重的一段，位于 `system/core/init/init.cpp`。按职责可切成 5 组：**进程自身环境 → 属性系统 → 内核对象（epoll/signalfd）→ 属性服务 → rc 解析与 trigger 排队 → 主循环**。下面先看时序，再看源码。

### 时序图②：SecondStageMain 初始化时序

<div class="dg-card dg-seq">
<div class="dg-head">SecondStageMain主线程 / PID 1属性系统propertiesSELinux / 内核selabel / signalfdEpoll / 线程epoll + prop threadrc / AM / ServiceListParser + ActionManager</div>
<ol class="dg-steps">
<li><span class="dg-num">01</span><div class="dg-text">PropertyInit()</div></li>
<li><span class="dg-num">02</span><div class="dg-text">CreateSerializedPropertyInfo() + __system_property_area_init()</div></li>
<li><span class="dg-num">03</span><div class="dg-text">ProcessKernelCmdline() → PropertyLoadBootDefaults()</div></li>
<li><span class="dg-num">04</span><div class="dg-text">SelabelInitialize() + SelinuxRestoreContext()</div></li>
<li><span class="dg-num">05</span><div class="dg-text">Epoll epoll; epoll.Open()</div></li>
<li><span class="dg-num">06</span><div class="dg-text">InstallSignalFdHandler(epoll) → signalfd(SIGCHLD)</div></li>
<li><span class="dg-num">07</span><div class="dg-text">InstallInitNotifier(epoll) → eventfd 唤醒主线程</div></li>
<li><span class="dg-num">08</span><div class="dg-text">StartPropertyService(property_fd)</div></li>
<li><span class="dg-num">09</span><div class="dg-text">socketpair ×2 + CreateSocket + listen + 2×std::thread（system 专用 + 普通）</div></li>
<li><span class="dg-num">10</span><div class="dg-text">SetupMountNamespaces(); InitializeSubcontext()</div></li>
<li><span class="dg-num">11</span><div class="dg-text">LoadBootScripts(am, sm) → CreateParser(service / on / import)</div></li>
<li><span class="dg-num">12</span><div class="dg-text">ParseConfig(/system/etc/init/hw/init.rc) + 递归 import</div></li>
<li><span class="dg-num">13</span><div class="dg-text">ParseConfigDir(/system/etc/init, /vendor/etc/init, ...)</div></li>
<li><span class="dg-num">14</span><div class="dg-text">ActionManager::AddAction / ServiceList::AddService</div></li>
<li><span class="dg-num">15</span><div class="dg-text">QueueBuiltinAction(SetupCgroups / SetKptrRestrict / Snapuserd / KeychordInit ...) + QueueEventTrigger</div></li>
<li><span class="dg-num">16</span><div class="dg-text">setpriority(0, 0); while (true) { ... }注意：到这一步为止，只「排队」了 trigger，一条 rc 命令都还没执行所有 command 都要等主循环里的 am.ExecuteOneCommand() 逐条驱动</div></li>
</ol></div>


图 2 · SecondStageMain 初始化时序（属性服务在独立线程，rc 命令始终在主线程）

### 关键源码片段

system/core/init/property_service.cpp · PropertyInit()

```cpp
void PropertyInit() {
    selinux_callback cb;
    cb.func_audit = PropertyAuditCallback;
    selinux_set_callback(SELINUX_CB_AUDIT, cb);
    mkdir("/dev/__properties__", S_IRWXU | S_IXGRP | S_IXOTH);
    CreateSerializedPropertyInfo();          // 从 property_contexts 生成属性 SELabel 信息
    if (__system_property_area_init()) LOG(FATAL) << "Failed to initialize property area";
    if (!property_info_area.LoadDefaultPath()) LOG(FATAL) << "Failed to load ...";

    // DT 优先级 > cmdline；把内核参数变成 ro.boot.* 属性
    ProcessKernelDt();
    ProcessKernelCmdline();               // androidboot.xxx → ro.boot.xxx
    ProcessBootconfig();
    ExportKernelBootProps();              // ro.boot.serialno / ro.bootmode ...
    PropertyLoadBootDefaults();           // 依次读各分区 build.prop
}

```

system/core/init/property_service.cpp · 属性加载顺序与服务启动

```cpp
// PropertyLoadBootDefaults()：越"产品相关"的分区优先级越高，顺序不能乱
load_properties_from_file("/system/build.prop", ...);
load_properties_from_partition("system_ext", ...);
load_properties_from_file("/vendor/default.prop", ...);
load_properties_from_file("/vendor/build.prop", ...);
load_properties_from_partition("odm", ...);
load_properties_from_partition("product", ...);
...

void StartPropertyService(int* epoll_socket) {
    InitPropertySet("ro.property_service.version", "2");
    socketpair(AF_UNIX, SOCK_SEQPACKET | SOCK_CLOEXEC, 0, sockets);  // init 主线程 ↔ 属性线程（eventfd 之前的通道）
    *epoll_socket = from_init_socket = sockets[0];
    init_socket = sockets[1];
    // 两条监听线程 + 两个 socket：system 专用（0660, AID_SYSTEM）+ 普通（0666）
    StartThread(PROP_SERVICE_FOR_SYSTEM_NAME, 0660, AID_SYSTEM, property_service_for_system_thread, true);
    StartThread(PROP_SERVICE_NAME, 0666, 0, property_service_thread, false);
    // 可选：persist 属性异步写线程（ro.property_service.async_persist_writes），写盘不持锁
    if (GetBoolProperty("ro.property_service.async_persist_writes", false)) {
        persist_write_thread = std::make_unique<PersistWriteThread>();
    }
}

// PropertyServiceThread() 里：epoll.RegisterHandler(property_set_fd, handle_property_set_fd)
//                            epoll.RegisterHandler(init_socket, HandleInitSocket)
```

system/core/init/init.cpp · 内核对象与主循环起点

```cpp
static void InstallSignalFdHandler(Epoll* epoll) {
    const struct sigaction act { .sa_handler = SIG_DFL, .sa_flags = SA_NOCLDSTOP };
    sigaction(SIGCHLD, &act, nullptr);
    sigset_t mask; sigemptyset(&mask); sigaddset(&mask, SIGCHLD);
    sigprocmask(SIG_BLOCK, &mask, nullptr);
    pthread_atfork(nullptr, nullptr, &UnblockSignals);   // 子进程里恢复默认信号处理
    signal_fd = signalfd(-1, &mask, SFD_CLOEXEC);
    epoll->RegisterHandler(signal_fd, HandleSignalFd);
}

static void HandleSignalFd() {
    read(signal_fd, &siginfo, sizeof(siginfo));
    switch (siginfo.ssi_signo) {
      case SIGCHLD: ReapAnyOutstandingChildren(); break;
      case SIGTERM: HandleSigtermSignal(siginfo); break;
    }
}

Epoll epoll;  epoll.Open();
epoll.SetFirstCallback(ReapAnyOutstandingChildren);  // 每轮事件先收尸，防止 ctl.start 竞态
InstallSignalFdHandler(&epoll);
InstallInitNotifier(&epoll);       // eventfd：属性变化时唤醒主线程
StartPropertyService(&property_fd);
...
SetupMountNamespaces(); InitializeSubcontext();
ActionManager& am = ActionManager::GetInstance();
ServiceList& sm = ServiceList::GetInstance();
LoadBootScripts(am, sm);
...
Service::OpenAndSaveStaticKallsymsFd();  // 趁 kptr_restrict 抬高前打开 /proc/kallsyms 存 fd

am.QueueBuiltinAction(SetupCgroupsAction, "SetupCgroups");
am.QueueBuiltinAction(SetKptrRestrictAction, "SetKptrRestrict");
am.QueueBuiltinAction(TestPerfEventSelinuxAction, "TestPerfEventSelinux");
am.QueueEventTrigger("early-init");
am.QueueBuiltinAction(ConnectEarlyStageSnapuserdAction, "ConnectEarlyStageSnapuserd");
am.QueueBuiltinAction(wait_for_coldboot_done_action, "wait_for_coldboot_done");
am.QueueBuiltinAction(SetMmapRndBitsAction, "SetMmapRndBits");
am.QueueBuiltinAction(KeychordInit...);              // keychords 注册到 epoll
am.QueueEventTrigger("init");
am.QueueEventTrigger(bootmode == "charger" ? "charger" : "late-init");
am.QueueBuiltinAction(queue_property_triggers_action, "queue_property_triggers");
setpriority(PRIO_PROCESS, 0, 0);        // 把 -20 还回去
while (true) { ...
 }                  // 见第 9 节
```

为什么属性服务要单独开线程？ 源码注释写得很直白：早期用「阻塞 socket」把属性变更传给主线程，socket 容易被写满导致**死锁**。现在的实现是在属性线程里直接持锁处理 `PropertySet`，只通过一个 `eventfd`（+ socketpair）通知主线程「有变化该跑 action了」——事件可以合并，不需要传递内容。main 分支上进一步拆成**两条监听线程**：`/dev/socket/property_service_for_system`（0660，仅 system 可写）与 `/dev/socket/property_service`（0666），把特权请求和普通请求隔离；持久化属性的落盘还可以交给 `PersistWriteThread` 异步完成。

## 06.rc 解析：Parser 与两个容器

init 自己不写死任何服务的启动顺序，全部交给 `.rc`。`LoadBootScripts()` 只做两件事：决定解析哪些路径、把文本变成 `Action` 和 `Service` 对象塞进两个单例容器。

system/core/init/init.cpp · LoadBootScripts() / CreateParser()

```cpp
Parser CreateParser(ActionManager& am, ServiceList& sl) {
    Parser parser;
    parser.AddSectionParser("service", std::make_unique<ServiceParser>(...));
    parser.AddSectionParser("on",      std::make_unique<ActionParser>(...));
    parser.AddSectionParser("import",  std::make_unique<ImportParser>(&parser));
    return parser;
}

static void LoadBootScripts(ActionManager& am, ServiceList& sl) {
    Parser parser = CreateParser(am, sl);
    std::string bootscript = GetProperty("ro.boot.init_rc", "");
    if (bootscript.empty()) {
        parser.ParseConfig("/system/etc/init/hw/init.rc");          // 主 rc，内部 import
        if (!parser.ParseConfig("/system/etc/init")) late_import_paths.emplace_back(...);
        parser.ParseConfig("/system_ext/etc/init");
        parser.ParseConfig("/vendor/etc/init");                     // vendor 侧命令走 subcontext
        parser.ParseConfig("/odm/etc/init");
        parser.ParseConfig("/product/etc/init");
    } else {
        parser.ParseConfig(bootscript);        // 内核 cmdline 指定 init_rc 时只解析它（测试用）
    }
}

```

system/core/init/parser.cpp · ParseData() 状态机（节选）

```cpp
void Parser::ParseData(const std::string& filename, std::string* data) {
    // 按 next_token() 逐行切词：T_TEXT 累积参数，T_NEWLINE 结束一行，T_EOF 收尾
    for (;;) {
      switch (next_token(&state)) {
        case T_EOF:
          end_section();                       // → SectionParser::EndSection()
          for (auto& [name, p] : section_parsers_) p->EndFile();
          return;
        case T_NEWLINE:
          if (section_parsers_.count(args[0])) {     // on / service / import 开新段
              end_section();
              section_parser = section_parsers_[args[0]].get();
              section_parser->ParseSection(args, filename, state.line);
          } else if (section_parser) {
              section_parser->ParseLineSection(args, state.line);  // 段内命令/选项
          }
          args.clear();
          break;
        case T_TEXT: args.emplace_back(state.text); break;
      }
    }
}

// ParseConfig(path)：是目录就 ParseConfigDir()（文件名排序后逐个解析），否则 ParseConfigFile()
```

| 段关键字                           | 解析器             | 产物                                    | 例子                                                   |
|--------------------------------|-----------------|---------------------------------------|------------------------------------------------------|
| `on <trigger>`                 | `ActionParser`  | `Action`（触发器 + 命令列表）→ `ActionManager` | `on early-init` / `on property:sys.boot_completed=1` |
| `service <name> <path> [args]` | `ServiceParser` | `Service` 对象 → `ServiceList`          | `service zygote /system/bin/app_process64 ...`       |
| `import <path>`                | `ImportParser`  | 递归解析另一个 .rc 文件 / 目录                   | `import /system/etc/init/hw/init.${ro.zygote}.rc`    |

每条命令并不是字符串解释执行，而是通过 `GetBuiltinFunctionMap()` 映射到 C++ 函数；`Action::set_function_map(&function_map)` 在解析前注入。

system/core/init/builtins.
cpp · 命令 → 函数映射（部分）

```cpp
{"class_start",      {1, 1,    {false, do_class_start}}},
{"start",            {1, 1,    {false, do_start}}},
{"trigger",          {1, 1,    {false, do_trigger}}},
{"exec_start",       {1, 1,    {false, do_exec_start}}},
{"mount_all",        {0, kMax, {false, do_mount_all}}},
{"setprop",          {2, 2,    {true,  do_setprop}}},
{"wait_for_prop",    {2, 2,    {false, do_wait_for_prop}}},
{"mkdir",            {1, 6,    {true,  do_mkdir}}},
{"write",            {2, 2,    {true,  do_write}}
},
{"restorecon",       {1, kMax, {true,  do_restorecon}}},

static Result<void> do_start(const BuiltinArguments& args) {
    Service* svc = ServiceList::GetInstance().FindService(args[1]);
    if (!svc) return Error() << "service " << args[1] << " not found";
    return svc->Start();
}
// do_class_start：遍历 ServiceList，对 classnames 命中的服务调 StartIfNotDisabled()
```

映射表第二列里的 `true/false` 是「该命令是否必须在 subcontext 中执行」——vendor 分区的 rc 里若有 `mkdir`、`write` 这类命令，init 会通过 `SubcontextMain` 子进程代跑，避免 vendor 代码拿到 init 的全部权限。

## 07 Trigger 排队与执行

**最容易误解的一点**：`trigger late-init` 不会立刻执行 late-init 的所有命令，`QueueEventTrigger()` 只是往 `event_queue_` 里压一个事件。真正的执行发生在主循环里，每次只推进一步。

system/core/init/action_manager.cpp

```cpp
void ActionManager::QueueEventTrigger(const std::string& trigger) {
    auto lock = std::lock_guard{event_queue_lock_};
    event_queue_.emplace(trigger);
}
void ActionManager::QueuePropertyChange(name, value) {
    event_queue_.emplace(std::make_pair(name, value));       // 属性 trigger
}
void ActionManager::QueueBuiltinAction(BuiltinFunction func, name) {
    auto action = std::make_unique<Action>(true, ..., "<Builtin Action>", 0, name, ...);
    action->AddCommand(std::move(func), {name}, 0);
    event_queue_.emplace(action.get());
    actions_.emplace_back(std::move(action));
}

void ActionManager::ExecuteOneCommand() {
    // ① 事件队列 → 当前执行队列：遍历所有 Action，CheckEvent() 命中的入队
    while (current_executing_actions_.empty() && !event_queue_.empty()) {
        for (const auto& action : actions_)
            if (std::visit(..., event_queue_.front())) current_executing_actions_.emplace(action.get());
        event_queue_.pop();
    }
    if (current_executing_actions_.empty()) return;

    // ② 只执行当前 Action 的一条 command
    auto action = current_executing_actions_.front();
    action->ExecuteOneCommand(current_command_);
    ++current_command_;
    if (current_command_ == action->NumCommands()) {
        current_executing_actions_.pop();  current_command_ = 0;
        if (action->oneshot()) actions_.erase(...);   // builtin action 只跑一次
    }
}

```

### init.rc 里的 trigger 链（原文节选）

system/core/rootdir/init.rc

```text
import /init.environ.rc
import /system/etc/init/hw/init.usb.rc
import /init.${ro.hardware}.rc
import /vendor/etc/init/hw/init.${ro.hardware}.rc    // 厂商硬件 rc 也从 hw 目录 import
import /system/etc/init/hw/init.usb.configfs.rc
import /system/etc/init/hw/init.${ro.zygote}.
rc       // ← zygote 的 service 定义在这里

on early-init
    write /proc/sys/kernel/modprobe \n              // 关闭内核模块自动加载
    ...
    start ueventd
    mount tracefs tracefs /sys/kernel/tracing gid=3012
    exec_start apexd-bootstrap                       // APEX 关键库先就位
    perform_apex_config --bootstrap
    ...
on init
    ...
    start logd
    start lmkd
    start servicemanager
    start hwservicemanager
    start vndservicemanager

on late-init
    trigger early-fs
    trigger fs
    trigger post-fs
    trigger
 late-fs
    trigger post-fs-data            // 挂 /data、mkdir、restorecon、apexd、keystore
    trigger load-bpf-programs       // BPF 程序加载拆成两段 trigger
    trigger bpf-progs-loaded
    trigger zygote-start            // ← zygote 在这里启动（不再按加密状态拆三个 action）
    trigger firmware_mounts_complete
    trigger early-boot
    trigger boot

on zygote-start
    wait_for_prop odsign.verification.done 1
    exec_start update_verifier                // A/B 更新校验
    start statsd
    start zygote
    start zygote_secondary

on boot

    ...
    class_start hal
    class_start core
on nonencrypted
    class_start main
    class_start late_start
```

early-init*→*init*→*late-init*→*early-fs*→*fs*→*post-fs*→*late-fs*→*post-fs-data*→*load-bpf-programs*→*bpf-progs-loaded*→*zygote-start*→*firmware_mounts_complete*→*early-boot*→*boot

两个常被背错的细节 ① `class_start main` 并不在 `on boot` 里，而在 `on nonencrypted`；加密设备要等 `vold.decrypt=trigger_restart_framework` 之后才 `class_start main`。
② 顺序由「文件解析顺序 + 文件内先后顺序」决定（`README.md`：Actions are executed in the order that they are parsed），而不是 trigger 名字的字典序；`/system/etc/init/hw/init.rc` 里的 `post-fs-data` 永远先于 vendor 的同名 action。

### 时序图③：从 trigger 排队到服务进程启动

<div class="dg-card dg-seq">
<div class="dg-head">init 主循环while(true)ActionManagerevent_queue_.rc Actionson &lt;trigger&gt;ServiceList / Servicedo_start / Start()子进程ueventd / zygote / ...</div>
<ol class="dg-steps">
<li><span class="dg-num">01</span><div class="dg-text">ExecuteOneCommand() 每轮一条</div></li>
<li><span class="dg-num">02</span><div class="dg-text">pop event → CheckEvent() → 命中 Action 入队</div></li>
<li><span class="dg-num">03</span><div class="dg-text">"early-init"：write / mkdir / ...</div></li>
<li><span class="dg-num">04</span><div class="dg-text">start ueventd / exec_start apexd-bootstrap</div></li>
<li><span class="dg-num">05</span><div class="dg-text">fork() → execv("/system/bin/ueventd")</div></li>
<li><span class="dg-num">06</span><div class="dg-text">pid_ = pid; init.svc.ueventd = running</div></li>
<li><span class="dg-num">07</span><div class="dg-text">wait_for_coldboot_done_action</div></li>
<li><span class="dg-num">08</span><div class="dg-text">ueventd 完成 /dev 冷启动 → setprop → PropertyChanged() → WakeMainInitThread()</div></li>
<li><span class="dg-num">09</span><div class="dg-text">"init"：start logd / servicemanager / ...</div></li>
<li><span class="dg-num">10</span><div class="dg-text">"late-init" → trigger 一串子事件</div></li>
<li><span class="dg-num">11</span><div class="dg-text">early-fs → fs → post-fs → late-fs → post-fs-data</div></li>
<li><span class="dg-num">12</span><div class="dg-text">on zygote-start：start statsd / netd / zygote</div></li>
<li><span class="dg-num">13</span><div class="dg-text">fork + exec app_process64 -Xzygote</div></li>
<li><span class="dg-num">14</span><div class="dg-text">ZygoteInit.main() → forkSystemServer()</div></li>
<li><span class="dg-num">15</span><div class="dg-text">on boot：class_start hal / core；main 在 nonencrypted</div></li>
<li><span class="dg-num">16</span><div class="dg-text">StartIfNotDisabled() → Start() × Ntrigger 只入队，不立即执行；exec / wait_for_prop 会让主循环暂停推进队列至此 init 把接力棒交给 zygote：Java 世界从 ZygoteInit.</div></li>
</ol></div>
main() 开始

图 3 · trigger → action → service → 子进程的完整时序

## 08 Service::Start：`fork` + `execv` 的落地点

所有 `start` / `class_start` / `ctl.start` / `restart` 最终都汇到 `Service::Start()`。它是 Android 用户空间最典型的 `fork + exec` 现场：父进程继续做 PID 1，子进程设置好 uid/gid/capabilities/SELinux label 后变成目标守护进程。

system/core/init/service.cpp（节选，删减了命名空间、cgroup 与 LMKD 部分）

```cpp
Result<void> Service::Start() {
    if (flags_ & SVC_RUNNING) { ... return {}; }       // 已运行直接返回

    pid_t pid = -1;
    if (namespaces_.flags) pid = clone(nullptr, nullptr, namespaces_.flags | SIGCHLD, nullptr);
    else                    pid = fork();

    if (pid == 0) {                                     // ===== 子进程 =====
        umask(077);
        EnterNamespaces(namespaces_, name_, ...);
        for (auto& [key, value] : environment_vars_) setenv(key, value, 1);
        for (const auto& descrip
tor : descriptors) descriptor.Publish();   // 创建 /dev/socket/xxx
        WritePidToFiles(&writepid_files_);
        SetProcessAttributesAndCaps();           // uid / gid / seclabel(setexeccon) / capabilities
        if (!ExpandArgsAndExecv(args_, sigstop_)) {   // ${prop} 展开后 execv()
            PLOG(ERROR) << "cannot execv(...) See 'Debugging init' ...";
        }
        _exit(127);                                  // 只有失败才走到这里
    }

    if (pid < 0) { pid_ = 0; return ErrnoError() << "Failed to fork"; }

    // ===== 父进程（init 自己）=====
    time_started_ = boot_clock::now();
    pid_ = pid;
    flags_ |= SVC_RUNNING;
    ...                                              // createProcessGroup / task_profiles / LmkdRegister
    NotifyStateChange("running");           // → init.svc.<name> = running（唤醒 ctl.* 等待者）
}

```

system/core/rootdir/init.zygote64.rc（init.zygote64_32.rc 现在 import 它，并补一个 32 位 zygote_secondary）

```text
service zygote /system/bin/app_process64 -Xzygote /system/bin --zygote \
        --start-system-server --socket-name=zygote
    class main
    priority -20
    user root
    group root readproc reserved_disk
    socket zygote stream 660 root system
    socket usap_pool_primary stream 660 root system
    onrestart exec_background - system system -- /system/bin/vdc volume abort_fuse
    onrestart write /sys/power/state on
    onrestart write /sys/power/wake_lock zygote_kwl      // 与 SystemSuspend.
cpp 里的 wakelock 名对应
    onrestart restart audioserver
    onrestart restart cameraserver
    onrestart restart media
    onrestart restart --only-if-running media.tuner
    onrestart restart netd
    onrestart restart wificond
    task_profiles ProcessCapacityHigh MaxPerformance
    critical window=${zygote.critical_window.minute:-off} target=zygote-fatal

// init.zygote64_32.rc：
import /system/etc/init/hw/init.zygote64.rc
service zygote_secondary /system/bin/app_process32 ... --enable-lazy-preload
    ...
    onrestart restart zygote      // 新增：32 位 zygote 挂了会连带拉起 64 位主 zygote
```

链路闭环 `on late-init → trigger zygote-start → start zygote → Service::Start() → fork+execv(app_process64)`，然后进入 `ZygoteInit.main()` → 预加载 → `forkSystemServer()` → `SystemServer.run()`。本文终点即 [Zygote 笔记](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/02-zygote-systemserver-study-notes.html) 的起点；`onrestart` 也解释了为什么 zygote 崩溃时一串 native 服务要一起重启。

## 09 常驻主循环与守护职责

启动完成后 init 并不退出，它变成整个系统的**事件中枢**：`epoll.Wait()` 上挂着 signalfd（SIGCHLD）、eventfd（属性变化）、property socket（属性线程）、keychord、mount 事件等。主循环每一轮做四件事：处理关机请求 → 执行一条 rc 命令 → 处理服务重启定时 → epoll 等待并响应事件。

system/core/init/init.cpp · SecondStageMain() 的 while(true)

```cpp
while (true) {
    // far_future = boot_clock::max()；next_action_time 决定本轮睡多久
    auto next_action_time = boot_clock::time_point::max();

    auto shutdown_command = shutdown_state.CheckShutdown();
    if (shutdown_command) HandlePowerctlMessage(*shutdown_command);   // sys.powerctl

    if (!(prop_waiter_state.MightBeWaiting() || Service::is_exec_service_running())) {
        am.ExecuteOneCommand();                          // 每轮只推进一条 command
        if (am.HasMoreCommands()) next_action_time = boot_clock::now();  // 队列没空就别睡
    }
    if (!IsShuttingDown()) {
        auto next = HandleProcessActions();               // 服务超时 / SVC_RESTARTING 到期重启
        if (next) next_action_time = min(next_action_time, *next);
    }

    std::optional<std::chrono::milliseconds> epoll_timeout;
    if (next_action_time != far_future) epoll_timeout = ceil(next_action_time - now);

    auto epoll_result = epoll.Wait(epoll_timeout);
    // 收尸已注册为 epoll 的 SetFirstCallback(ReapAnyOutstandingChildren)，
    // Epoll::Wait() 内部保证它先于其他回调执行 —— 避免 ctl.start 竞态
    if (!IsShuttingDown()) {
        HandleControlMessages();                           // ctl.start / ctl.stop / ctl.restart
        SetUsbController();
    }
}

```

三条最常走的回调链：

| 事件源         | 回调链                                                                                                                        | 结果                                                             |
|-------------|----------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------|
| 子进程退出       | `signalfd(SIGCHLD)` → `HandleSignalFd()` → `ReapAnyOutstandingChildren()` → `ReapOneProcess()` → `Service::Reap(siginfo)`  | 杀进程组、执行 `onrestart`、置 `SVC_RESTARTING`、`init.svc.*=restarting` |
| 设置属性        | 属性线程 `HandlePropertySet()` → `PropertySet()` → `PropertyChanged()` → `QueuePropertyChange()` + `WakeMainInitThread()`      | 唤醒主循环，执行 `on property:xxx=yyy` 动作                              |
| `ctl.start` | `SendControlMessage()` → `QueueControlMessage()` → 主循环 `HandleControlMessages()` → `DoControlStart()` → `Service::Start()` | 启动/停止/重启指定服务，并给请求方回 `PROP_SUCCESS`                             |

system/core/init/sigchld_handler.cpp / init.cpp（片段）

```cpp
static pid_t ReapOneProcess() {
    waitid(P_ALL, 0, &siginfo, WEXITED | WNOHANG | WNOWAIT);  // 先看不收
    auto reaper = make_scope_guard([pid] { waitpid(pid, nullptr, WNOHANG); });  // 离开时真正回收
    Service* service = ServiceList::GetInstance().FindService(pid, &Service::pid);
    if (!service) return pid;                  // Untracked pid
    service->Reap(siginfo);                    // KillProcessGroup + onrestart + SVC_RESTARTING
}
void ReapAnyOutstandingChildren() { while (ReapOneProcess() != 0) {} }

static void HandleControlMessages() {
    // 每轮主循环只处理一条控制消息，防止饿死其它 action
    auto msg = pending_control_messages.front(); pending_control_messages.pop();
    bool success = HandleControlMessage(msg.message, msg.name, msg.pid);
    send(msg.fd, success ? PROP_SUCCESS : PROP_ERROR_HANDLE_CONTROL_MESSAGE, ...);
}

// GetControlMessageMap(): {"start", DoControlStart} → Service::Start()
// HandleProcessActions(): SVC_RESTARTING 到期 → s->Start()，并返回下次唤醒时间
```

init 挂了会怎样？ PID 1 在 Linux 里具有特殊地位：它退出会直接触发内核 panic（`find_child_reaper` 里的 panic），设备重启。`Reap()` 里对 `critical` 服务还有专门保护：连续崩溃 4 次（`++crash_count_ > 4`）就 `LOG(FATAL)` 触发重启到指定 target，zygote 的 rc 里就配了 `critical ... target=zygote-fatal`。

### 时序图④：运行期的四类消息时序

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">外部进程adb / system_server属性服务线程property_serviceinit 主循环epoll.Wait()Service / AMStart / Reap / Actions子进程（服务）被守护对象01setprop ctl.start foo / sys.foo=102HandlePropertySet()</div>
<div class="dg-down">↓</div>
<div class="dg-node">QueueControlMessage() + eventfd03epoll.Wait() 返回</div>
<div class="dg-down">↓</div>
<div class="dg-node">ReapAnyOutstandingChildren()04HandleControlMessages()</div>
<div class="dg-down">↓</div>
<div class="dg-node">DoControlStart()</div>
<div class="dg-down">↓</div>
<div class="dg-node">Start()05fork + execv（foo 启动）06PropertyChanged()</div>
<div class="dg-down">↓</div>
<div class="dg-node">QueuePropertyChange(name, value)07ExecuteOneCommand()</div>
<div class="dg-down">↓</div>
<div class="dg-node">on property:xxx=yyy08进程退出</div>
<div class="dg-down">↓</div>
<div class="dg-node">SIGCHLD</div>
<div class="dg-down">↓</div>
<div class="dg-node">signalfd 可读09HandleSignalFd()</div>
<div class="dg-down">↓</div>
<div class="dg-node">Service::Reap()</div>
<div class="dg-down">↓</div>
<div class="dg-node">SVC_RESTARTING10HandleProcessActions() 到期</div>
<div class="dg-down">↓</div>
<div class="dg-node">s-&gt;Start() 重启11critical 连崩 4 次</div>
<div class="dg-down">↓</div>
<div class="dg-node">LOG(FATAL) 触发重启init 永不退出：epoll 的超时时间由「最近一次服务重启时间」决定队列非空</div>
<div class="dg-down">↓</div>
<div class="dg-node">timeout=0ms 立即再跑一轮；空闲</div>
<div class="dg-down">↓</div>
<div class="dg-node">无限等待，直到事件把它叫醒</div>
</div>
</div>

图 4 · 运行期消息时序：属性、控制消息、SIGCHLD 与自动重启

## 10 面试高频问答

Q1　为什么 init 要 exec 自己三次，不能直接在一个函数里做完？

因为存在**依赖顺序 + 安全域切换**两个硬约束：① ramdisk 里的 `/init` 是静态链接的最小程序，此时 `/system` 还没挂，而 SELinux 策略与各分区 rc 都在 system/vendor 里；② SELinux 域转换只在 `execve` 时生效，装完策略必须重新 exec 才能让 PID 1 从 kernel domain 进入 `u:r:init:s0`。三次 exec 换来的是「同一 PID 1 逐步获得越来越多的能力」，同时对 system-only OTA 友好（ramdisk 里的旧 init 只需把 system 挂起来，后续逻辑都来自新的 system 分区）。

Q2　init 的 PID 为什么一直是 1？三次 exec 会不会变成三个进程？

不会。`execv()` 替换的是**进程映像**（代码段、数据段、堆栈），保留 PID、父进程、已打开 fd、环境变量；源码里也写明 "execv() only returns if an error happened"。真正产生新进程的是后面 `Service::Start()` 的 `fork()` / `clone()`。所以 `ps -A | grep init` 看到的是一个 PID 1，外加若干以 init 为父进程的守护进程。

Q3　init.rc 的 trigger 是"事件"还是"回调"？`trigger late-init` 之后会立刻执行吗？

是**入队**。`do_trigger()` → `QueueEventTrigger()` → `event_queue_.emplace(trigger)`；`ExecuteOneCommand()` 每次循环只把一个事件展开成命中的 Action 队列、再执行其中**一条**命令。这样设计是为了让 `epoll` 事件（SIGCHLD、属性变化）能及时插进来，不至于被上百条 mkdir/chmod 长时间饿死。

Q4　属性服务为什么放在独立线程？`eventfd` 起了什么作用？

老实现把属性变更通过阻塞 socket 传给主线程，socket 容易被填满造成死锁。新实现在属性线程里直接持锁完成 `PropertySet()`，只用一个 `eventfd`（`InstallInitNotifier`）通知主线程「该跑 action 了」；事件可合并，不需传内容。main 分支上属性监听进一步拆成两条线程、两个 socket（`property_service_for_system` 0660 给 system 进程专用，`property_service` 0666 给普通进程），互不抢锁；`persist.` 属性的落盘还可交给 `PersistWriteThread` 异步。`PropertyChanged()` 同时做三件事：`sys.powerctl` 特判、`QueuePropertyChange()` 入队、`prop_waiter_state.CheckAndResetWait()` 解除 `wait_for_prop` 阻塞。

Q5　zygote 到底由谁、在什么时候启动？和 init 的分工是什么？

init 解析 `import /system/etc/init/hw/init.${ro.zygote}.rc` 得到 `service zygote` 定义；`on late-init` 里 `trigger zygote-start`，在 `on zygote-start`（按加密状态分三个 action）里 `start zygote` → `Service::Start()` → `fork + execv(app_process64)`。分工：**init 管 native 服务、属性、文件系统、SELinux 与进程守护；zygote 管 Java 世界的孵化**。zygote 崩溃时 init 通过 SIGCHLD 感知，执行 rc 里的 `onrestart` 重启一批服务，必要时 `critical` 触发整机重启。

Q6　`start` 与 `class_start`、`ctl.start` 有什么区别？

`start <name>`：`do_start` → `FindService(name)` → `Start()`；`class_start <class>`：遍历 ServiceList，对 `classnames` 命中的服务调 `StartIfNotDisabled()`（跳过 `disabled`）；`ctl.start`：任何进程通过 property socket 发控制消息，经属性线程 → `QueueControlMessage()` → 主循环 `HandleControlMessages()` → `DoControlStart()` → 同一个 `Start()`，并回一个应答码。三条路殊途同归。

Q7　服务异常退出后 init 怎么知道，又怎么重启？

`InstallSignalFdHandler()` 把 SIGCHLD 屏蔽并转成 signalfd 事件；`HandleSignalFd()` → `ReapAnyOutstandingChildren()` → `waitid(WNOWAIT)` 先查后收 → `Service::Reap()` 杀进程组、执行 `onrestart`、置 `SVC_RESTARTING`；主循环 `HandleProcessActions()` 计算 `time_started_ + restart_period()`，到期调用 `s->Start()`，并把这个时间作为下一轮 `epoll.Wait()` 的超时。

Q8　为什么要 `wait_for_coldboot_done_action`？

`early-init` 里刚 `start ueventd`，此时 `/dev` 下的设备节点还没建全，后续 action（如需要块设备、binderfs 的命令）不能马上跑。`PropWaiterState::StartWaiting(kColdBootDoneProp, "true")` 让主循环暂停 `ExecuteOneCommand()`；ueventd 冷启动完成后 setprop，`CheckAndResetWait()` 唤醒主线程并把等待耗时写进 `ro.boottime.init.cold_boot_wait`。

## 11 调试与源码索引

### 常用调试手段

| 目的             | 命令 / 位置                                                                                                                 |
|----------------|-------------------------------------------------------------------------------------------------------------------------|
| 确认 PID 1 与命令行  | `adb shell ps -A \| grep init`；`adb shell cat /proc/1/cmdline`（second_stage 时为 `/system/bin/init second_stage`）          |
| 看内核阶段日志        | `adb shell dmesg` / `cat /dev/kmsg`，过滤 `init`、`selinux`、`avc:`；前三阶段没有 logd，日志只在 kmsg                                    |
| 看服务运行状态        | `adb shell getprop \| grep init.svc`；例如 `init.svc.zygote=running`，重启中为 `restarting`                                      |
| 手动控制服务         | `adb shell setprop ctl.start <name>` / `ctl.stop` / `ctl.restart`（对应 `HandleControlMessages()`）                         |
| 验证 trigger 与耗时 | `getprop ro.boottime.*`、`ro.boottime.init.cold_boot_wait`、`bootstat` / bootchart                                        |
| SELinux 问题     | `adb shell getenforce`；`androidboot.selinux=permissive` 临时验证；看 `avc: denied` 是否出在 restorecon 之前                         |
| 确认 rc 实际内容     | `adb shell cat /system/etc/init/hw/init.rc`；`ls /vendor/etc/init /product/etc/init`；改 rc 后需重打包镜像（SELinux 会校验文件 context） |

### 源码文件索引（AOSP main 分支，2026-11 快照）

| 文件                                                                         | 本文用到的关键符号                                                                                                                 |
|----------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| `system/core/init/main.cpp`                                                | `main()` 四路分派                                                                                                             |
| `system/core/init/first_stage_init.cpp`                                    | `FirstStageMain()`、CHECKCALL mount 序列、`SwitchRoot()`                                                                      |
| `system/core/init/first_stage_mount.cpp`                                   | `DoFirstStageMount()`、`ReadFirstStageFstab()`、VBootV1/V2、`MountPartitions()`                                              |
| `system/core/init/selinux.cpp`                                             | `SetupSelinux()`、`ReadPolicy()`、`LoadSelinuxPolicy()`、`SelinuxSetEnforcement()`、`SelinuxRestoreContext()`                 |
| `system/core/init/init.cpp`                                                | `SecondStageMain()`、`LoadBootScripts()`、`InstallSignalFdHandler()`、`HandleControlMessages()`、`HandleProcessActions()`、主循环 |
| `system/core/init/property_service.cpp`                                    | `PropertyInit()`、`ProcessKernelCmdline()`、`PropertyLoadBootDefaults()`、`StartPropertyService()`、`HandlePropertySet()`     |
| `system/core/init/parser.cpp` / `action_parser.cpp` / `service_parser.cpp` | `ParseData()`、`ParseConfig()`、`ParseSection()`                                                                            |
| `system/core/init/action_manager.cpp` / `action.cpp`                       | `QueueEventTrigger()`、`ExecuteOneCommand()`、`CheckEvent()`                                                                |
| `system/core/init/service.cpp` / `service_list.cpp`                        | `Service::Start()`、`Service::Reap()`、`NotifyStateChange()`                                                                |
| `system/core/init/builtins.cpp`                                            | `GetBuiltinFunctionMap()`、`do_start` / `do_class_start` / `do_trigger`                                                    |
| `system/core/init/sigchld_handler.cpp`                                     | `ReapAnyOutstandingChildren()`、`ReapOneProcess()`                                                                         |
| `system/core/init/subcontext.cpp` / `ueventd.cpp`                          | `SubcontextMain()`、`ueventd_main()`                                                                                       |
| `system/core/rootdir/init.rc` / `init.zygote64_32.rc`                      | early-init / init / late-init / boot、`service zygote`                                                                     |
| `system/core/init/README.md`                                               | 官方对三阶段、rc 语法、trigger 排序规则的说明（本文多处引用）                                                                                      |

## 12 一页速查

| 问题         | 答案（一句话）                                                                                                                                                                               |
|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 入口         | 内核 `kernel_init()` → `run_init_process("/init")` → `main.cpp:main()`                                                                                                                  |
| 三阶段参数      | `""` → `selinux_setup` → `second_stage`，都是同一个 PID 1                                                                                                                                   |
| 一阶段产物      | `/dev /proc /sys /sys/fs/selinux` + /system 等 early mount 分区；内核模块加载、休眠恢复也在这段完成                                                                                                        |
| 二阶段产物      | sepolicy 装载 + enforcing + `/system/bin/init` 打标，为切域做准备（有 overlay 时先绕道 overlay_remounter）                                                                                              |
| 三阶段初始化     | `PropertyInit` → `SelinuxRestoreContext` → `Epoll`(SetFirstCallback 收尸) → `signalfd` → `eventfd` → `StartPropertyService`(双线程) → `LoadBootScripts` → 排 trigger                        |
| rc 解析顺序    | `ro.boot.init_rc`（若设置）否则 `init.rc` → `/system/etc/init` → `system_ext` → `vendor` → `odm` → `product`                                                                                 |
| trigger 主链 | early-init → init → late-init → early-fs → fs → post-fs → late-fs → post-fs-data → load-bpf-programs → bpf-progs-loaded → zygote-start → firmware_mounts_complete → early-boot → boot |
| 服务启动       | `start/class_start/ctl.start` → `Service::Start()` → `fork()` → 子 `execv()`，父记 pid + `init.svc.*`                                                                                     |
| 常驻职责       | `epoll.Wait()` + `ExecuteOneCommand()` + SIGCHLD 收尸 + 服务重启 + 属性/控制消息 + `sys.powerctl` 关机                                                                                              |
| 交给下一棒      | `on zygote-start → start zygote` → `app_process64` → `ZygoteInit.main()` → `SystemServer.run()`                                                                                       |

走读结论 init 的代码看着像「一堆初始化函数调用」，其实是一条很清晰的**能力递增链**：内核只给它一个 PID 和 ramdisk → 它挂出文件系统 → 用文件系统里的策略给自己换上安全域 → 再解析文件系统里的脚本，把整个用户空间按声明式顺序构建出来 → 最后退化成一个事件循环，终身守护这些进程。读懂这条链，再看 `init.rc`、属性、SELinux、Zygote 就不再是零散知识点了。
{% endraw %}
