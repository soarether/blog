---
title: "SELinux 源码走读：MAC 强制访问控制"
date: 2026-12-23 08:23:00 +0800
layout: post
toc: true
description: "seapp_contexts · mac_permissions.xml · file_contexts · avc denied 排查 · 基于 AOSP main 分支（202…"
categories: [Framework]
tags: [Knowledge, Android, Framework]
permalink: /kb/framework/22-selinux-study-notes/
---
{% raw %}

# SELinux 源码走读：MAC 强制访问控制

seapp_contexts · mac_permissions.xml · file_contexts · avc denied 排查　·　基于 AOSP `main` 分支（2026-11 快照，经 GitHub 镜像取证），代码有删减

取证说明（本笔记引用的源码来源） ① `aosp-mirror/platform_system_sepolicy` 在 GitHub 上并不存在（404），`android.googlesource.com` 本机网络不可达，因此 sepolicy 与 init 侧代码统一改用 **LineageOS GitHub 镜像**（`LineageOS/android_system_sepolicy`、`android_system_core`、`android_frameworks_base`，`lineage-22.2` / `lineage-21.0` 分支）拉取，内容与 AOSP 同源（LineageOS 对 sepolicy 的改动极少）。

② 实际拉取成功的文件：`private/seapp_contexts`（226 行）、`private/file_contexts`（953 行）、`private/untrusted_app.te`（23 行）、`private/app.te`（812 行）、`private/mac_permissions.xml`（77 行）、`public/domain.te`（1310 行，lineage-21.0）、`frameworks/base/core/java/android/os/SELinux.java`（223 行）、`system/core/init/selinux.cpp`（753 行）。
③ 行号均以实际拉取文件为准，不做凭空编造。

## 01 DAC → MAC：Android 为什么非要上 SELinux

背景传统 Unix 权限模型叫 **DAC（Discretionary Access Control，自主访问控制）**：每个文件有 owner/group/other 三组 rwx 位，归属者可以随意 chmod 改权限。它有两个致命弱点，在 Android 这种"所有 App 都跑在同一个 Linux 内核上"的环境里被无限放大：

- **粒度太粗**：权限挂在"用户"上，而 Android 里每个 App 就是一个 uid。uid 一旦被攻破（例如某个系统服务被注入），攻击者就继承了该 uid 的**全部**权限——能读什么、能写什么、能碰哪个 socket，没有任何二次防线。
- **root 无敌**：DAC 里 root（uid 0）对所有文件通行无阻。只要拿到 root，整个系统就"开门揖盗"。

**MAC（Mandatory Access Control，强制访问控制）**的思路完全相反：策略由系统统一编写、编译期固化，运行时谁都不能改——哪怕你是 root，也必须遵守策略里写明的 allow 规则；策略没写的，一律默认拒绝（default deny）。Android 从 4.4 开始引入 SELinux（5.0 起全系统 enforcing），就是把这套 NSA 开源的 MAC 实现作为 LSM 挂进内核。

| 维度       | DAC（Unix 权限位）     | MAC（SELinux）               |
|----------|-------------------|----------------------------|
| 谁能改权限    | 文件 owner（`chmod`） | 只有策略作者（编译期），运行时不可改         |
| 默认语义     | 没配权限 → 看 owner 意愿 | **默认拒绝**，必须有显式 `allow`     |
| root 的地位 | root 绕过一切检查       | root 一样受策略约束（`su` 域被严格限制）  |
| 检查粒度     | 用户 / 组 / 文件       | 进程域 × 对象类型 × 类 × 权限，四元组级   |
| 典型失效方式   | 提权到 root 即全失守     | 还要伪造/切换 SELinux 上下文，另需策略放行 |

为什么"root 也守规则"很关键 Android 的攻击面大多来自漏洞提权：一个 `media_server` 或浏览器渲染进程的内存漏洞，在纯 DAC 世界里只要拿到 root 就能改 `/system`、读 `/data`、注入 zygote。有了 MAC，即使漏洞被利用成功，进程仍然只待在自己那 100 多行的 `.te` 域里——**策略没授权的操作全部被内核拒绝并打出 avc denied 日志**，攻击链被物理截断。这也是为什么 CTS/安全评审都要求 user 版必须 enforcing。

### 1.1 术语速记

| 术语        | 全称                                    | 一句话解释                                      |
|-----------|---------------------------------------|--------------------------------------------|
| SELinux   | Security-Enhanced Linux               | NSA 开源的 MAC 实现，以 LSM 模块形式进内核               |
| LSM       | Linux Security Modules                | 内核安全钩子框架，SELinux 的挂载点                      |
| TE        | Type Enforcement                      | 基于"域 × 类型"的授权模型，策略主体                       |
| sepolicy  | Security Policy                       | 全部 .te/.fc/.xml 策略源码及其编译产物                 |
| AVC       | Access Vector Cache                   | 内核里缓存判定结果的高速表，拒绝日志叫 avc denied             |
| MCS / MLS | Multi-Category / Multi-Level Security | 级别（s0）+ 类别（cNNN）构成的横向/纵向隔离                 |
| seinfo    | Security Info                         | 签名映射出的字符串，seapp_contexts 的匹配输入之一           |
| Treble    | —                                     | system/vendor 分区解耦，策略随之拆成 plat / vendor 两份 |

## 02 LSM 钩子与内核侧判定流程

内核机制SELinux 不是给系统调用打补丁，而是借助 **LSM（Linux Security Modules）框架**：内核在每个敏感操作的关键路径上预埋了钩子函数（`security_file_open`、`security_inode_permission`、`security_socket_create`、`security_binder_transfer_file`……），SELinux 作为其中一个"安全模块"注册了自己的实现。所以判定发生在**内核里、系统调用返回之前**，与 App 是 Java 还是 native 无关。

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">App 进程发起 syscallopen("/data/xxx") / socket() / binderVFS / 协议栈通用逻辑先过传统 DAC（uid/gid/权限位）LSM 钩子security_file_open() 等调用点SELinux 模块avc_has_perm(scontext, tcontext, tclass, perm)AVC 缓存（Access Vector Cache）最近判定结果的哈希表，热路径免查策略安全策略库（内核中的 sepolicy）init 第二阶段加载，加载后 sealedALLOW：写入 AVC 缓存并放行syscall 正常返回DENIED：avc_audit 打日志enforcing</div>
<div class="dg-down">↓</div>
<div class="dg-node">返回 EACCES 拒绝permissive</div>
<div class="dg-down">↓</div>
<div class="dg-node">只记日志不拦截查缓存未命中allow无 allow 规则</div>
</div>
</div>

图 1 · 内核侧判定流程：DAC 先行，LSM 钩子进入 SELinux，AVC 缓存命中则免查策略，无规则 → denied + avc 日志

### 2.1 关键细节

- **先 DAC 后 MAC**：传统权限检查在前，LSM 钩子在后。两者是"与"的关系——DAC 拒绝就不用问 SELinux；DAC 放行了 SELinux 还可以拒绝。
- **AVC（Access Vector Cache）**：每次判定结果缓存在内核里，避免热路径反复查策略库。这也解释了为什么 avc 日志由内核经 **netlink audit** 发出——init 里 `SelinuxAvcLog()` 监听 `NETLINK_AUDIT`，把内核的 AVC 消息转投到 logd/kmsg。
- **策略运行时只读**：sepolicy 在启动早期一次性 `security_load_policy` 写入内核（重载需要重启），运行期无法注入新规则，这就是"sealed"的含义。

源码锚点：init/selinux.cpp（system/core/init/） 文件头注释开宗明义："When the system boots, there is no SEPolicy present and init is running in the kernel domain. Init loads the SEPolicy from the file system, restores the context of /system/bin/init based on this SEPolicy, and finally exec()'s itself to run in the proper domain."——即**第一阶段 init 跑在 kernel 域，加载策略后 restorecon 自己并重新 exec，切进 `init` 域**。所有后续进程（包括 zygote）都由这个"换好衣服"的 init 拉起。

### 2.2 enforcing 还是 permissive：由编译期宏决定

system/core/init/selinux.cpp · 96~114 行（lineage-22.2 实拍）

```cpp
enum EnforcingStatus { SELINUX_PERMISSIVE, SELINUX_ENFORCING };

EnforcingStatus StatusFromProperty() {
    std::string value;
    // 只有内核命令行 androidboot.selinux=permissive 才可能是 permissive
    if (android::fs_mgr::GetKernelCmdline("androidboot.selinux", &value) && value == "permissive") {
        return SELINUX_PERMISSIVE;
    }
    return SELINUX_ENFORCING;
}

bool IsEnforcing() {
    if (ALLOW_PERMISSIVE_SELINUX) {          // 编译期宏：仅 userdebug/eng 为 true
        return StatusFromProperty() == SELINUX_ENFORCING;
    }
    return true;                             // user 版：无条件 enforcing
}
```

`ALLOW_PERMISSIVE_SELINUX` 在 user 变体编译时恒为 false——**user 版连"允许 permissive"这条代码路径都不存在**，`setenforce 0` 即便执行也会被内核拒绝（`security_setenforce` 需要 `mac_admin` 权限，user 版策略里没有哪个域被授予它）。配套的 `SelinuxSetEnforcement()` 在第二阶段 init 早期把状态写进 `/sys/fs/selinux/enforce`。

### 2.3 先看懂一串上下文：u:r:untrusted_app:s0:c512,c768

整篇笔记都会跟这种字符串打交道，先把解剖图钉在这里：

```text
u:r:untrusted_app:s0:c512,c768
│ │ │           │   └────── MCS categories（App 间横向隔离，见 4.3）
│ │ │           └────────── sensitivity，Android 固定用 s0
│ │ └────────────────────── domain / type（TE 规则里真正的主角）
│ └──────────────────────── role，Android 固定用 r，不用 RBAC
└────────────────────────── user，Android 固定用 u
```

前两位基本是摆设，真正参与策略匹配的是**第三位（域/类型）**与**第五位（MCS 级别）**。进程第三位是域（`u:r:`开头），文件第三位是类型（`u:object_r:`开头）——这也是肉眼区分 scontext / tcontext 的最快方法。

### 2.4 策略加载时序：两次 init，一次换装

| 阶段        | 谁在跑                              | SELinux 状态                    | 关键动作                                                                                         |
|-----------|----------------------------------|-------------------------------|----------------------------------------------------------------------------------------------|
| 第一阶段 init | `/system/bin/init`（boot ramdisk） | kernel 域（`u:r:kernel:s0`），无策略 | 挂载基础分区；selinuxfs 就绪                                                                          |
| 加载策略      | 第二阶段 init                        | 仍在 kernel 域                   | `ReadPolicy()`：优先校验并加载 `precompiled_sepolicy`，哈希不匹配则现场 secilc 合编；`security_load_policy` 写入内核 |
| init 换装   | 第二阶段 init                        | enforcing 即刻生效                | restorecon `/system/bin/init` → 重新 exec 自己 → 进入 `u:r:init:s0`                                |
| 拉起服务      | init（init 域）                     | 全局 enforcing                  | 按 rc 文件逐个起服务；`SelinuxSetEnforcement()` 保证状态位写死                                               |

理解这个时序就能解释两个现象：① 开机最早的 avc denied 常出现在 kernel/init 域，多半是策略还没换装时的过渡噪音；② 策略在 enforcing 生效前就已加载完毕——**不存在"策略没加载完所以先放过"的窗口期**。

## 03 TE 语法速成：allow / neverallow / attribute / transition

核心模型SELinux 策略的基本单元是 **TE（Type Enforcement）规则**，围绕一个四元组工作：

| 概念                 | 含义                         | Android 例子                                         |
|--------------------|----------------------------|----------------------------------------------------|
| **Subject（主体）**    | 发起访问的进程，其标签叫 **domain（域）** | `untrusted_app`、`system_server`、`zygote`           |
| **Object（客体）**     | 被访问的资源，其标签叫 **type（类型）**   | `app_data_file`、`block_device`、`surfaceflinger`    |
| **Class（类别）**      | 客体/操作的种类，决定可用权限集合          | `file`、`dir`、`binder`、`process`、`property_service` |
| **Permission（权限）** | 该 class 下的一种具体操作           | file 的 `{ read open getattr }`、binder 的 `call`     |

### 3.1 allow：唯一放行手段

```text

# 语法：allow 源域 目标类型:类别 { 权限列表 };

allow untrusted_app app_data_file:file { read write open getattr create unlink };
```

一条规则都没有 = 完全不能访问。源码里常见的 `r_file_perms` / `rw_file_perms` 是宏（定义在 `te_macros`），展开成一组常用权限。

### 3.2 neverallow：编译期"反向断言"

system/sepolicy/private/untrusted_app.te · 20~23 行（实拍）

```text
allow untrusted_app sdk_sandbox_data_file:fd use;
allow untrusted_app sdk_sandbox_data_file:file write;
neverallow untrusted_app sdk_sandbox_data_file:file { open create };
```

`neverallow` **不是运行时规则**，而是编译检查：如果任何 allow（包括各 OEM 私有 .te）与它冲突，`sepolicy-analyze`/`checkpolicy` 直接编译失败。这保证 Google 能对"某些权限永远不许下放"做出硬约束——OEM 想绕过就必须改平台策略，而那会在 CTS 中暴露。

### 3.3 attribute：把域/类型分组，便于批量授权

system/sepolicy/public/domain.te · 3~30 行（lineage-21.0 实拍）

```text

# Rules for all domains.

allow domain init:process sigchld;          // domain 是"所有域"的 attribute
allow domain self:process { fork sigchld sigkill sigstop signal getcap setcap ... };
allow domain self:fd use;
allow { domain -hwservicemanager -vndservicemanager } binder_device:chr_file rw_file_perms;
// 减号表示从 attribute 集合里排除个别域
```

`domain` 本身是个 **attribute**（属性），每个进程域声明时都会挂上去（如 `typeattribute untrusted_app coredomain;`）。写 `allow domain ...` 等于对几百个域批量授权；`appdomain`、`coredomain`、`mlstrustedsubject` 等也是 attribute。宏如 `app_domain(x)`、`net_domain(x)`（定义在 `te_macros`）负责给新域一次性挂齐这些属性和基础规则——untrusted_app.te 里那四行宏调用就是干这个的。

### 3.4 type_transition：自动换域/换标签

```text

# 进程域转换：init 执行标记为 xyz_exec 的文件后，进程进入 xyz 域

domain_auto_trans(init, xyz_exec, xyz)

# 文件类型转换：abc 域在 system_data_file 目录里新建文件，自动标为 abc_data_file

file_type_auto_trans(abc, system_data_file, abc_data_file)
```

一个容易忽略的点 TE 规则约束的是**标签**而不是路径。同一个 `/data/data/com.foo/` 路径，打上 `app_data_file` 还是 `system_data_file`，走的就是完全不同的策略分支。所以排查 SELinux 问题的第一步永远是 `ls -Z` 看清标签，而不是猜路径。

### 3.5 常用宏与权限组合速查

| 宏 / 组合                                  | 展开效果                                                              | 典型场景                                                                 |
|-----------------------------------------|-------------------------------------------------------------------|----------------------------------------------------------------------|
| `r_file_perms`                          | { getattr open read ioctl lock map }                              | 只读一个文件                                                               |
| `rw_file_perms`                         | r + { write append }                                              | 读写一个已有文件                                                             |
| `create_file_perms`                     | rw + { create rename unlink setattr }                             | 完整文件生命周期                                                             |
| `r_dir_perms` / `ra_dir_perms`          | 目录读 / 读+建目录项                                                      | 遍历、增删目录内容                                                            |
| `app_domain(x)`                         | 挂 appdomain attribute + App 基础权限（binder 调 system_server、fd use 等） | 所有 App 域的底座                                                          |
| `net_domain(x)` / `bluetooth_domain(x)` | 放行网络 / 蓝牙 socket                                                  | untrusted_app.te 实拍中的四连宏之一                                           |
| `init_daemon_domain(x)`                 | init exec 后自动 transition + 基础授权                                   | 厂商常驻服务                                                               |
| `binder_call(a, b)`                     | a 对 b 的 binder call/transfer 双向授权                                 | 服务间 IPC                                                              |
| `get_prop(x, p)`                        | 读某个 property_contexts 定义过的属性类型                                    | app.te 里大量出现                                                         |
| ``userdebug_or_eng(`...')``             | 括号内规则只在 userdebug/eng 生效                                          | 调试权限与 permissive 域                                                   |
| `dontaudit`                             | 不放行、也不再记日志                                                        | 压掉无害噪音（app.te 里 `dontaudit appdomain vendor_default_prop:file read`） |
| `auditallow`                            | 已有 allow 之上再强制记日志                                                 | 灰度观察某访问是否还在发生                                                        |

## 04 seapp_contexts：进程标签分配全链

核心文件每个进程诞生时的 SELinux 域，由 `system/sepolicy/private/seapp_contexts` 决定。匹配的输入选择器包括 `uid 的 user 名`、`seinfo`、`包名 name`、`isPrivApp`、`minTargetSdkVersion`、`fromRunAs`、`isSdkSandbox*` 等，输出则是四件套：**domain（进程域）+ type（app 数据目录标签）+ levelFrom/level（MCS 级别）**。文件头注释明确指出执行者是 libselinux 的 `seapp_context_lookup()`（`external/selinux/libselinux/src/android/android_platform.c`）。

### 4.1 主线规则（节选自实拍源码）

system/sepolicy/private/seapp_contexts · 174~226 行（实拍）

```text

# init 自己先落在 system_server_startup 域，随后再 transition 到 system_server

isSystemServer=true domain=system_server_startup

user=system  seinfo=platform domain=system_app   type=system_app_data_file
user=bluetooth seinfo=bluetooth domain=bluetooth  type=bluetooth_data_file
user=radio   seinfo=platform domain=radio         type=radio_data_file
user=nfc     seinfo=platform domain=nfc           type=nfc_data_file
user=shell   seinfo=platform domain=shell name=com.
android.shell type=shell_data_file
user=webview_zygote seinfo=webview_zygote domain=webview_zygote

user=_isolated domain=isolated_app  levelFrom=user          # isolate 进程
user=_sdksandbox domain=sdk_sandbox_34 type=sdk_sandbox_data_file levelFrom=all
user=_app seinfo=media    domain=mediaprovider type=app_data_file levelFrom=user
user=_app seinfo=platform domain=platform_app  type=app_data_file levelFrom=user
user=_app isPrivApp=true domain=priv_app        type=privapp_data_file levelFrom=user

# 普通 App 按 targetSdkVersion 分代：版本越高域越"新"、约束越严

user=_app minTargetSdkVersion=34 domain=untrusted_app     type=app_data_file levelFrom=all
user=_app minTargetSdkVersion=32 domain=untrusted_app_32   type=app_data_file levelFrom=all
user=_app minTargetSdkVersion=30 domain=untrusted_app_30   type=app_data_file levelFrom=all
user=_app minTargetSdkVersion=29 domain=untrusted_app_29   type=app_data_file levelFrom=all
user=_app minTargetSdkVersion=28 domain=untrusted_app_27   type=app_data_file levelFrom=all
user=_app domain=untrusted_app_25                          type=app_data_file levelFrom=user
user=_app fromRunAs=true domain=runas_app levelFrom=user   # Android Studio run-as 调试
```

规则表按"更具体者胜"的优先级匹配（文件头注释列出了 9 条优先级：isSystemServer > isEphemeralApp > 更具体的 user > seinfo > 更具体的 name > isPrivApp > minTargetSdkVersion > fromRunAs > system 分区先于 vendor 分区），**与书写顺序无关**。文件里还有大量 `neverallow`（如 `neverallow isSystemServer=false domain=system_server`、`neverallow user=_isolated ... domain=isolated_app` 的反向断言），在构建期校验这张表自身不会自相矛盾。

### 4.2 zygote 的特例：不走 seapp_contexts

zygote 是 init 直接拉起的 native 服务，它的域写死在 init.rc 的 service 声明里：

```text

# init.zygote64_32.rc（节选）

service zygote /system/bin/app_process64 -Xzygote /system/bin --zygote --start-system-server
    seclabel u:r:zygote:s0        # 显式指定，不参与 seapp_contexts 匹配

```

而 zygote **fork 出来的 App 子进程**才走 seapp_contexts 那套逻辑：native 层 `Zygote.cpp → SpecializeCommon()` 里调用 `SetSELinuxContext()`，最终落到 libselinux 的 `selinux_android_setcontext(uid, isSystemServer, seinfo, pkgname)` 完成域切换。AMS 在发起 `Process.start` 时已经把 uid、gids、seinfo、包名一起传下来了。

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">initdomain: u:r:init:s0zygoteseclabel u:r:zygote:s0App 子进程nativeForkAndSpecializeSpecializeCommon()SetSELinuxContext()输入三要素：uid（user=_app）· seinfo · 包名 nameselinux_android_setcontext()mac_permissions.xmlAPK 签名</div>
<div class="dg-down">↓</div>
<div class="dg-node">seinfo@PLATFORM 签名</div>
<div class="dg-down">↓</div>
<div class="dg-node">"platform"第三方签名</div>
<div class="dg-down">↓</div>
<div class="dg-node">"default"seapp_contextsuser=_app isPrivApp=true</div>
<div class="dg-down">↓</div>
<div class="dg-node">priv_appuser=_app seinfo=platform</div>
<div class="dg-down">↓</div>
<div class="dg-node">platform_appminTargetSdkVersion=34</div>
<div class="dg-down">↓</div>
<div class="dg-node">untrusted_app输出：domain + type + level(MCS)seapp_context_lookup()u:r:untrusted_app:s0:c512,c768setcon() 写 /proc/self/attr/currentApp 正式运行untrusted_app 域 · 受 TE 约束init.rc seclabelAMS: Process.start提供 seinfo返回 domain/type/level</div>
<div class="dg-down">↓</div>
<div class="dg-node">子进程切换上下文</div>
</div>
</div>

图 2 · 进程标签分配链：zygote 本身用 seclabel 定域；App 子进程由 uid/seinfo/包名 经 seapp_contexts 查表换域

### 4.3 MCS 与 c512,c768：App 之间的"横向隔离"

细看 `ps -Z` 会发现每个 App 的上下文都长这样：`u:r:untrusted_app:s0:c512,c768`。末尾的 `c512,c768` 是 **MCS（Multi-Category Security）category**，由 seapp_contexts 里的 `levelFrom=app/all` 触发 libselinux 按 uid 计算：

```text
// 设 n = uid - 10000（AID_APP），则：
category1 = c512 + ⌊n / 256⌋     // 例：uid 10000 → c512
category2 = c768 + (n % 256)     // 例：uid 10000 → c768
// uid 10000 → s0:c512,c768 ;  uid 10001 → s0:c512,c769
```

- **两个 category 组合出 65536 种级别**，保证每个 App uid 拿到独一无二的 MCS 标签。
- App 的数据文件（`type=app_data_file`）也会打上相同的 category。SELinux 的 MLS/MCS 约束规则要求：读对方数据需要"主体级别支配客体级别"——**别的 App 的域级别缺少这两个 category，即使某条 allow 规则写了 `allow untrusted_app app_data_file:file read;`，也读不到隔壁 App 的数据**。这是 DAC（每个 uid 不同）之外的第二道横向隔离，防的是"策略写宽了"的人为失误。
- `levelFrom=user` 表示 category 从 Android user id（多用户/分身 10、11…）派生，`levelFrom=all` 则两者都掺入；`isolated_app`、`shared_relro` 等特殊域用不同组合进一步隔离。

常见误解澄清 MCS category 不是给"用户数据加密"用的，它只在 **SELinux 判定**里生效；也不要把它和用户系统的 `userId 10/11` 混为一谈——后者是 Android framework 概念，前者是 SELinux 标签的一部分。

### 4.4 特殊域速查：不止 untrusted_app

seapp_contexts 里还能匹配出一批"特殊身份"，各有各的沙箱强度：

| 域                                 | 触发条件（选择器）                                | 用途 / 隔离点                                                               |
|-----------------------------------|------------------------------------------|------------------------------------------------------------------------|
| `isolated_app`                    | `user=_isolated`                         | `android:isolatedProcess="true"` 服务：独立临时 uid、几乎零权限，WebView 渲染进程的老家     |
| `isolated_compute_app`            | `isIsolatedComputeApp=true`              | 隔离计算场景的放宽版隔离域（neverallow 兜底防止混入其他域）                                    |
| `ephemeral_app`                   | `isEphemeralApp=true`                    | Instant App：即用即走，权限比 untrusted_app 更紧                                  |
| `sdk_sandbox_34 / _next / _audit` | `user=_sdksandbox`                       | SDK 沙箱进程；_next/_audit 用于提前演练下一版收紧（audit 版会额外打日志）                       |
| `app_zygote`                      | `seinfo=app_zygote`                      | App 自带的 WebView zygote（应用内二次 fork 母体）                                  |
| `webview_zygote`                  | `user=webview_zygote`                    | 系统级 WebView 渲染进程母体                                                     |
| `runas_app`                       | `fromRunAs=true`                         | Android Studio run-as 调试会话                                             |
| `traceur_app`                     | `name=com.android.traceur` + platform 签名 | 系统抓 trace 的内置 App，需要额外能力所以单独给域                                         |
| `priv_app`                        | `isPrivApp=true`                         | `/system/priv-app` 预装特权 App（注意：它比 untrusted_app 多一点能力，但远弱于 system_app） |

匹配顺序为什么重要 例如 `user=_app seinfo=platform domain=platform_app`（199 行）必须排在 `user=_app minTargetSdkVersion=34 domain=untrusted_app`（215 行）这类"兜底规则"之前才符合直觉——但源码注释明确说**匹配与书写顺序无关**，由 `seapp_context_cmp()` 按优先级排序后取第一个命中项。所以手写规则冲突时不要靠挪行数修，编译期的 neverallow 检查才是保险。

## 05 mac_permissions.xml：签名 → seinfo 映射

seapp_contexts 里的 `seinfo=` 从哪来？答案是 `system/sepolicy/private/mac_permissions.xml`：PackageManager 安装 App 时校验 APK 签名证书，按这张表把证书哈希映射成一个 seinfo 字符串。AOSP 用 `@PLATFORM`、`@BLUETOOTH` 等标签引用 `keys.conf` 里登记的平台密钥。

system/sepolicy/private/mac_permissions.xml · 49~77 行（实拍）

```xml
<!-- Platform dev key in AOSP -->
<signer signature="@PLATFORM">
  <seinfo value="platform" />
</signer>

<signer signature="@SDK_SANDBOX"> <seinfo value="sdk_sandbox" /> </signer>
<signer signature="@BLUETOOTH">  <seinfo value="bluetooth"  /> </signer>
<signer signature="@MEDIA">      <seinfo value="media"      /> </signer>
<signer signature="@NETWORK_STACK"> <seinfo value="network_stack" /> </signer>
<signer signature="@NFC">        <seinfo value="nfc"        /> </signer>

<!-- 没匹配到任何 signer 的普通三方 App → default -->
```

| App 的签名                    | 得到的 seinfo                    | seapp_contexts 匹配到的域                       |
|----------------------------|-------------------------------|--------------------------------------------|
| 平台 platform 密钥，user=system | `platform`                    | `system_app`                               |
| 平台密钥的普通 App                | `platform`                    | `platform_app`                             |
| priv-app 目录内预装（任意签名）       | 视签名而定                         | `priv_app`（isPrivApp=true 优先于 seinfo 匹配等级） |
| 蓝牙 / NFC / media 平台密钥      | `bluetooth` / `nfc` / `media` | `bluetooth` / `nfc` / `mediaprovider`      |
| 普通三方签名                     | `default`                     | `untrusted_app` 系列                         |

文件注释还写明了细则：带 `<package name="...">` 精化到单个包的 stanza 优先于 signer 级 seinfo；所有证书都匹配的多证书 `<signer>` 才生效。OEM 可以在自己的 sepolicy 目录里追加 mac_permissions.xml 片段，给自家签名系统 App 分配专属 seinfo → 专属域。

为什么这套设计很妙 域的分配不再依赖路径或 uid 手工登记，而是**由"谁的签名"自动决定**：刷在系统里的冒牌"Settings.apk"如果没有平台签名，拿到的 seinfo 就是 default，只能进 untrusted_app——冒充系统 App 在 SELinux 这一层就被识破了。

## 06 file_contexts：文件标签与数据目录

进程域靠 seapp_contexts，文件标签则靠 `file_contexts`：构建镜像时按路径把标签写进文件系统的 xattr（`security.selinux`），运行时 `restorecon` 也按它恢复。文件头注释给出三条匹配规则：**静态条目（非正则）优先；第一条命中即用；正则条目自底向上评估**。

system/sepolicy/private/file_contexts · 10~21、23~57 行（实拍）

```text

# Entries are evaluated by the following rules:

# - Static entries (not using regular expressions) are always evaluated first.

# - The first matching entry is used.

# - Entries are evaluated from the bottom to the top.

/                   u:object_r:rootfs:s0
/init               u:object_r:init_exec:s0      # init 可执行文件 → init 域的入口
/sys                u:object_r:sysfs:s0
/apex               u:object_r:apex_mnt_dir:s0
/data_mirror        u:object_r:mirror_data_file:s0
/postinstall        u:object_r:postinstall_mnt_dir:s0

```

### 6.1 App 数据目录的标签从哪来

`/data/data/<pkg>`（即 `/data/user/0/<pkg>`）这类目录**不在 file_contexts 里逐个登记**，而是在创建时由 seapp_contexts 条目的 `type=` 字段决定：`installd` 建目录时调用 `restorecon`/带上下文创建，普通 App 打成 `app_data_file`，特权 App 是 `privapp_data_file`，系统 App 是 `system_app_data_file`。再叠加 4.3 节的 MCS category，就构成了 App 数据的"类型 + 级别"双保险。

```text

# /data/data/com.example/ 的典型标签（adb 实测形态）

u:object_r:app_data_file:s0:c512,c768

# 对应进程侧：u:r:untrusted_app:s0:c512,c768 —— category 完全一致，只能互访自己

```

### 6.2 Treble 拆分

与 sepolicy 一样，file_contexts 也是分区拆分的：`system/sepolicy`（plat）管 `/system`，`device/<oem>/sepolicy/vendor` 管 `/vendor`，构建时各自生成 `*_file_contexts`，运行时由 libselinux 合并查找（注释里指向 `libselinux/src/android/android.c`）。`genfs_contexts` 则处理 /proc、/sys 这类无法打 xattr 的伪文件系统。

## 07 avc denied 日志解剖与实战排查

enforcing 模式下每次拒绝，内核都会输出一条 avc 日志（经 init 的 netlink audit 转发，最终可在 logcat/main log 与 `dmesg` 中看到）。逐字段读懂它，就能直接反推出"缺哪条 allow"。

```text

# 一条真实格式的拒绝日志

avc: denied { read } for comm="com.example.app" path="/dev/xyz" dev="tmpfs" ino=1234
    scontext=u:r:untrusted_app:s0:c512,c768
    tcontext=u:object_r:abc_device:s0
    tclass=chr_file permissive=0
```

| 字段                | 含义                                      | 排查动作                  |
|-------------------|-----------------------------------------|-----------------------|
| `denied { read }` | 被拒的具体 permission（可多个）                   | 写 allow 时原样照抄，别自作主张扩大 |
| `comm=` / `path=` | 发起者进程名 / 涉及的路径                          | 定位是哪个业务在访问哪个资源        |
| `scontext=`       | **源**上下文：谁想访问（进程域 + MCS 级别）             | allow 规则的**第一个参数**    |
| `tcontext=`       | **目标**上下文：被访问对象（object_r + 类型）          | allow 规则的**第二个参数**    |
| `tclass=`         | 客体类别：file/dir/chr_file/binder/process…  | 冒号后的 class            |
| `permissive=0`    | 0 = enforcing（真拒绝）；1 = permissive（只记不拦） | 区分"真阻塞"还是"记录性拒绝"      |

### 7.1 反推 allow 规则的三步法

1. **提 scontext 的域**：`u:r:untrusted_app:s0:c512,c768` → 域是 `untrusted_app`（MCS category 不参与 TE 规则，丢弃）。
2. **提 tcontext 的类型 + tclass**：`u:object_r:abc_device:s0` + `tclass=chr_file` → `abc_device:chr_file`。
3. **拼规则**：`allow untrusted_app abc_device:chr_file read;` —— 与日志里 `denied { read }` 一字不差。

推规则的口诀 **scontext 给域，tcontext 给类型，tclass 给类别，denied 给权限**——四样凑齐就是那条缺失的 allow。注意有些权限成对出现（open 与 read/write、search 与 getattr），一条报错修完后重跑往往又冒出下一对，audit2allow 的价值就在于一次性汇总。

### 7.2 排查路径：日志 → 工具 → 策略

```bash

# 1. 收集拒绝日志（logcat 与内核日志双保险）

adb shell dmesg | grep avc
adb logcat -b all | grep -E "avc.*denied"

# 2. 本地验证"缺的正是这条规则"（userdebug，checkSELinuxAccess 即内核判定接口）

adb shell ps -Z | grep com.example.app    # 确认进程域
adb shell ls -Z /dev/xyz                   # 确认目标标签

# 3. platform-tools 里的 audit2allow 直接从日志生成建议规则

adb shell dmesg | grep avc > avc.log
audit2allow -i avc.log
```

### 7.3 第二个实战案例：binder 类拒绝

avc 不只报文件。binder 调用、属性设置、进程信号都有对应 class，解读方式完全一样：

```text

# 案例：三方 App 直接想 set 一个系统属性

avc: denied { set } for property="persist.vendor.debug.foo" pid=8899
    comm="com.example.app"
    scontext=u:r:untrusted_app:s0:c512,c768
    tcontext=u:object_r:vendor_default_prop:s0
    tclass=property_service permissive=0

# 反推：allow untrusted_app vendor_default_prop:property_service set;  ← 千万别真加这条！

# 正确姿势：三方 App 就不该有这能力，属性读写应经由系统服务中转（@hide API / binder 服务）。

```

这个案例展示了排查的另一面：**先判断"该不该放行"**。avc denied 是防御系统在报告攻击面，不是每个 denied 都值得修——第三方 App 的 denied 通常是"系统在正常干活"。真正需要补规则的，一般是 OEM 自有服务/驱动/厂商进程。

### 7.4 常见坑位对照

| 症状                           | 根因方向                                                            |
|------------------------------|-----------------------------------------------------------------|
| 同一操作反复 denied，补了 allow 又冒新权限 | 权限不成套；用 `r_file_perms`/`rw_file_perms` 等宏或 audit2allow 一次补齐     |
| tcontext 是 `unlabeled`       | 文件没被 file_contexts 覆盖（新分区/新节点），先补标签而不是补 allow                   |
| 改了 .te 重刷仍 denied            | 规则放错分区（vendor 服务写进了 plat 策略），或撞了 neverallow 构建失败用了旧镜像           |
| 只在开机早期出现 denied              | 策略加载/换装窗口的过渡访问，确认服务启动时序，别急着加规则                                  |
| App 数据迁移后读不了自己旧文件            | MCS category 与新 uid 不匹配（levelFrom 变更、双开/克隆场景），用 restorecon 重打标签 |

## 08 OEM sepolicy 增补流程：.te 怎么写、audit2allow 的坑

Treble 之后策略分两层：**平台策略**（`system/sepolicy/`，Google 管）与 **厂商策略**（`device/<oem>/sepolicy/` 或 `vendor/<oem>/sepolicy/`，OEM 管）。厂商新增硬件/服务所需的 SELinux 规则应放进厂商层，流程如下：

### 8.1 标准步骤

1. **建类型**：厂商 .te 里 `type my_device_file;` + `file_type`（挂 attribute），文件路径在 `file_contexts`（vendor 版）里登记。
2. **写 allow**：按 7.1 节三步法补齐，如 `allow my_service my_device_file:file { open read };`
3. **入构建**：把 .te / file_contexts / (可选) genfs_contexts、mac_permissions.xml 追加进 `BOARD_SEPOLICY_DIRS` 对应目录，构建系统自动与平台策略合并编译；与平台 `neverallow` 冲突会直接编译失败。
4. **回归验证**：跑 CTS 的 SELinux 用例 + 复查新 avc 日志是否清零。

vendor/<oem>/sepolicy/vendor/my_service.te（典型产物）

```text

# 厂商自定义域：init 拉起 /vendor/bin/my_service 时进入

type my_service, domain;              # 挂 domain attribute，使其成为进程域
type my_service_exec, exec_type, vendor_file_type, file_type;

init_daemon_domain(my_service)        # 宏：exec 自动 transition + 基础权限
allow my_service my_device_file:chr_file { open read getattr };
allow my_service hal_hwservice_hwservice:hwservice_manager add;
```

### 8.2 audit2allow：能用，但要审

`audit2allow` 从 avc 日志机械生成 allow 规则，适合**起步草稿**，直接照单全收有三个经典坑：

- **过度授权**：日志只记录"失败的那一次访问"，工具可能给出 `allow my_service self:process setcurrent;` 这类危险宽权限，等于拆掉沙箱。
- **标错对象**：如果根因是**文件标签打错了**（该是私有类型却落成 `system_data_file`），正确做法是改 file_contexts 重新打标签，而不是给一大票域放行 `system_data_file`。
- **绕过 neverallow**：为过编译把规则挪进平台策略、甚至删 neverallow，属于红线操作，CTS 与 GTS 会查。

红线：不要用 permissive 域"解决"问题 `permissive my_service;` 一行就能让该域所有拒绝都变成"只记日志"，日志瞬间"干净"，但沙箱等于裸奔。Google 的做法是用 ``userdebug_or_eng(`permissive ...')`` 包住、且**禁止在 user 版生效**；正式提交的厂商策略必须是全 enforcing。同理，"全局 `setenforce 0` 跑一把看看"只适合 userdebug 环境的临时定位，绝不能当作交付状态。

### 8.3 厂商策略目录速查

| 目录（device/<oem>/ 或 vendor/<oem>/ 下） | 放什么                                     |
|-------------------------------------------------|-----------------------------------------|
| `sepolicy/vendor/*.te`                          | 厂商进程域与授权规则                              |
| `sepolicy/vendor/file_contexts`                 | vendor 分区文件/节点标签                        |
| `sepolicy/vendor/genfs_contexts`                | 厂商 /proc、/sys 节点标签                      |
| `sepolicy/vendor/hwservice_contexts`            | 厂商 HAL hwservice 注册标签                   |
| `sepolicy/public/*.te`（慎用）                      | 导出给平台策略引用的类型/attribute；Treble 下有 CTS 约束 |

## 09 关键问答（面试高频）

Q1：为什么 user 版不能 `setenforce 0`？userdebug 就可以，差在哪？

差在**编译期**。init/selinux.cpp 的 `IsEnforcing()` 里，只有 `ALLOW_PERMISSIVE_SELINUX` 为 true 时才会读 `androidboot.selinux` 内核参数决定状态；该宏仅 userdebug/eng 变体为 true，user 变体直接 `return true`——连"允许关"的代码路径都没有。另外运行时 `setenforce` 需要 `mac_admin` 权限，user 版策略里没有任何域被授予（su 域在 user 版根本不存在），所以 `adb shell setenforce 0` 会直接被拒绝。这是双层保险：代码路径 + 策略权限都封死。

Q2：neverallow 是运行时规则吗？谁来检查它？

不是。`neverallow` 只在**构建期**生效：sepolicy 编译工具链（checkpolicy / sepolicy-analyze）把所有 allow 展开后逐条比对，任何 allow 与 neverallow 交集非空就编译失败。它的价值在于"立宪"——Google 平台策略用 neverallow 圈死某些危险权限（例如 `untrusted_app` 永远不得 open/create `sdk_sandbox_data_file:file`），OEM 后续增补策略时若与之冲突会在编译期暴露，而不是带病上线。运行时内核策略里根本没有 neverallow 这个概念。

Q3：`s0:c512,c768` 里的 MCS category 是干嘛用的？删掉会怎样？

这是 **MCS 横向隔离**：libselinux 按 uid（n = uid − 10000，category1 = c512 + ⌊n/256⌋，category2 = c768 + n mod 256）给每个 App 分配唯一的 category 对，App 数据目录标签（app_data_file）带上同样 category，MLS/MCS 约束要求"主体级别支配客体级别"才能读。作用是兜住**策略写宽了**的情况：假如有人手滑写了 `allow untrusted_app app_data_file:file read;`（所有 App 互读），MCS 级别不匹配依然拒绝——App 之间不会因此互相偷数据。删掉它策略依然能跑，但这层"防呆保险丝"就没了。

Q4：SELinux 和 Android 权限系统（runtime permission）是什么关系？

两层完全独立的机制，纵向叠加。Android 权限是 **framework 层的、进程级的**：AMS/PMS 在 IPC 入口检查调用方是否声明并授权了某权限，拒绝发生在 Java 服务代码里。SELinux 是 **内核层的、操作级的**：不管进程多守法，每次 open/socket/binder 事务都要过 LSM 钩子。一个 App 拿到 `READ_CONTACTS` 只是通过了 framework 检查，内核照样只允许它读自己的 app_data_file——ContactsProvider 替它读，再以受控方式返回。两者是"门禁系统 + 全程监控"的组合，缺一不可。

Q5：App 进程的 SELinux 域是什么时候、由谁决定的？为什么 zygote 不走 seapp_contexts？

fork 出的 App 子进程在 native 层 `SpecializeCommon()` 里由 `SetSELinuxContext()` → `selinux_android_setcontext(uid, false, seinfo, pkgName)` 查 seapp_contexts 换域，输入的 seinfo 来自 PMS 按 mac_permissions.xml 匹配 APK 签名的结果。zygote 不走这张表是因为它是 init 直接拉起的常驻服务，在 init.rc 里用 `seclabel u:r:zygote:s0` 显式定域；而 seapp_contexts 专门服务于"按 uid/签名/包名动态分流"的场景——每装一个新 App 都可能出现新组合，必须运行时查表。

Q6：avc denied 里 scontext/tcontext/tclass 都有了，怎么反推该加哪条规则？

四步取值：**scontext 取域（去掉 u:r: 前缀和 s0:cNNN 级别）→ tcontext 取类型（去掉 u:object_r: 前缀）→ tclass 原样 → denied {} 里的权限原样**，拼成 `allow <域> <类型>:<类> <权限>;`。例如 `scontext=u:r:untrusted_app:s0:c512,c768 tcontext=u:object_r:abc_device:s0 tclass=chr_file denied { read }` → `allow untrusted_app abc_device:chr_file read;`。写完先自问三个问题：类型是否该有专属标签（而不是借用公共类型）？权限是否最小化？是否会撞平台 neverallow？再决定放哪个策略目录。

Q7：策略是怎么加载进内核的？"sealed"指什么？

第二阶段 init 的 `ReadPolicy()`：Treble 设备优先加载 `/vendor(或/odm)/etc/selinux/precompiled_sepolicy`（构建期预编译，附带 plat/system_ext/product 三份 sha256 哈希校验，init/selinux.cpp 里 `FindPrecompiledSplitPolicy()` 逐一比对）；哈希不匹配（OTA 半更新状态）则现场用 `secilc` 把平台/厂商/mapping 各 CIL 合编成临时策略再加载。`security_load_policy` 写入内核后即 sealed——运行期没有替换接口，改策略必须改源码重编、随镜像升级重启生效。这保证了策略在运行期间不可被任何进程篡改。

## 10 调试命令索引

| 命令                                         | 作用                                 | 备注                                               |
|--------------------------------------------|------------------------------------|--------------------------------------------------|
| `adb shell getenforce`                     | 查看全局状态：Enforcing / Permissive      | user 版应恒为 Enforcing                              |
| `adb shell su 0 setenforce 0`              | 临时切 permissive                     | **仅 userdebug/eng**；user 版无 su 且无权限，只能定位用，禁止带上量产 |
| `adb shell ls -Z <path>`                   | 查看文件/目录的 SELinux 标签                | 排查 file_contexts / 数据目录标签第一步                     |
| `adb shell ps -Z`                          | 查看进程域（含 MCS category）              | 核对 scontext 是否符合预期                               |
| `adb shell dmesg \| grep avc`               | 抓内核 avc 拒绝日志                       | 配合 `logcat -b all \| grep avc`，audit2allow 的输入    |
| `adb shell cat /proc/self/attr/current`    | 查看当前 shell 进程上下文                   | 等价于 Java 侧 `SELinux.getContext()`                |
| `adb shell ls /sys/fs/selinux/`            | SELinux 伪文件系统：enforce、policy、load… | `cat enforce` 同 getenforce                       |
| `audit2allow -i avc.log`                   | 日志 → 建议规则草稿                        | 结果必须人工审查（见第 8 节）                                 |
| `adb shell pm dump <pkg> \| grep -i seinfo` | 查看 App 的 seinfo                    | 验证 mac_permissions.xml 映射结果                      |

### Java 侧 API：android.os.SELinux

frameworks/base/core/java/android/os/SELinux.java（@hide，native 方法）

```java
// 进程上下文
public static final native String getContext();                 // 当前进程 scontext
public static final native String getPidContext(int pid);      // 任意 pid 的 scontext

// 文件上下文
public static final native String getFileContext(String path);  // 文件当前标签
public static final native String fileSelabelLookup(String path); // 按 file_contexts 查"应该"的标签
public static boolean restorecon(String pathname);              // 恢复默认标签
public static boolean restoreconRecursive(File file);

// 直接向内核提问：这条 access 会不会被放行？（走的是与真实判定同一套逻辑）
public static final native boolean checkSELinuxAccess(
        String scon, String tcon, String tclass, String perm);

// 状态查询
public static final native boolean isSELinuxEnabled();
public static final native boolean isSELinuxEnforced();
```

排查利器是 `checkSELinuxAccess`：把日志里解析出的 scon/tcontext/tclass/perm 原样传入，返回 false 即确认内核会拒绝——不用改策略重刷就能在设备上验证"补的正是这条规则"。

### 10.1 一次完整排查的操作顺序（checklist）

1. `adb shell getenforce` 确认状态（Enforcing 才会产生真阻塞）；
2. `adb logcat -b all | grep avc` / `dmesg | grep avc` 收集 denied 日志；
3. 按 7.1 节四值法解析出缺的 allow，或直接喂给 `audit2allow`；
4. `adb shell ls -Z <目标路径>`、`ps -Z` 核对标签是否符合预期——**标签错了先修标签**；
5. userdebug 上用 `SELinux.checkSELinuxAccess()` 或临时 `setenforce 0` 验证因果（仅定位用）；
6. 写正式 .te 放进 vendor sepolicy 目录，重编镜像；
7. 重刷后复查日志清零 + 跑 CTS SELinux 用例回归。

## 11 一页速查

核心心智模型 **四元组判定**：subject 域 × object 类型 : class × permission，策略没写 allow 就拒绝，root 也不例外。DAC 管 uid，SELinux 管标签；先 DAC 后 MAC，内核 LSM 钩子处判定，AVC 缓存加速，拒绝则 avc_audit。

| 文件 / 命令                                | 一句话职责                                                                       |
|----------------------------------------|-----------------------------------------------------------------------------|
| `.te`（allow/neverallow）                | 域 × 类型：class 的授权规则；neverallow 是编译期断言                                        |
| `seapp_contexts`                       | uid/seinfo/包名/isPrivApp/targetSdk → 进程域 + 数据目录类型 + MCS 级别                   |
| `mac_permissions.xml`                  | APK 签名证书 → seinfo 字符串                                                       |
| `file_contexts`                        | 路径（正则）→ 文件标签；静态条目优先、首条命中、自底向上                                               |
| `genfs_contexts` / `property_contexts` | 伪文件系统标签 / 系统属性标签                                                            |
| `te_macros`（app_domain 等）              | 批量挂 attribute + 基础规则；`domain`/`appdomain` 都是 attribute                      |
| `init/selinux.cpp`                     | 第二阶段加载/合编 sepolicy（哈希校验 precompiled_sepolicy）、设定 enforcing、转发 avc 日志        |
| `SELinux.java`                         | getContext / getFileContext / checkSELinuxAccess / restorecon（@hide native） |
| `getenforce` / `ls -Z` / `ps -Z`       | 看状态 / 看文件标签 / 看进程域                                                          |
| `dmesg \| grep avc` + `audit2allow`     | 抓拒绝日志 → 生成规则草稿（人工审查）                                                        |
| avc 字段                                    | 提取到 allow 规则的哪一位             |
|-------------------------------------------|------------------------------|
| `scontext=u:r:untrusted_app:s0:c512,c768` | 域 = `untrusted_app`（去掉前缀与级别） |
| `tcontext=u:object_r:abc_device:s0`       | 类型 = `abc_device`            |
| `tclass=chr_file`                         | 类别 = `chr_file`              |
| `denied { read }`                         | 权限 = `read`                  |
| `permissive=0`                            | 0=真拒绝 1=仅记录                  |

三条红线（背下来） ① user 版永远 enforcing，别指望 `setenforce 0`；② `permissive` 域只许 userdebug 调试用，量产策略必须全 enforcing；③ audit2allow 产出只是草稿——先确认文件标签没打错、权限是否最小、是否撞平台 neverallow，再决定放 vendor 策略目录。

一图流总结（背下来） 内核 LSM 钩子 → SELinux 判定（AVC 缓存 → 策略库，默认拒绝）→ 拒绝打 **avc denied**。
进程标签：**init.rc seclabel 定 zygote** → fork 出的子进程由 **uid + seinfo（mac_permissions.xml 签名映射）+ 包名**查 **seapp_contexts** → `untrusted_app / platform_app / priv_app / system_app…`，附加 **MCS category（c512,c768）**做 App 间隔离。文件标签：file_contexts 管路径，app 数据目录由 seapp_contexts 的 type= 决定。排查三件套：`ls -Z`、`ps -Z`、`dmesg | grep avc` → scontext/tcontext/tclass/denied 四值拼 allow → vendor sepolicy 增补，绝不 permissive 了事。
{% endraw %}
