---
title: "Android 权限系统源码走读"
date: 2026-12-23 08:20:00 +0800
layout: post
toc: true
description: "运行时权限（Runtime Permission）与 AppOps：声明 → 安装授予 → 运行时请求 → 审计 · 基于 AOSP main 分支（2026-11 快照，经 ao…"
categories: [Framework]
tags: [Knowledge, Android, Framework]
permalink: /kb/framework/19-permission-appops-study-notes/
---
{% raw %}

# Android 权限系统源码走读

运行时权限（Runtime Permission）与 AppOps：声明 → 安装授予 → 运行时请求 → 审计　·　基于 AOSP `main` 分支（2026-11 快照，经 aosp-mirror GitHub 镜像取证），代码有删减、行号以实际源码为准

读前必知：2026-11 main 分支权限子系统的三个关键形态 ① `PermissionManagerService` 已瘦身为 Binder 外壳（约 1700 行），真正的实现挪进 **同包的 `PermissionManagerServiceImpl`** （约 5400 行）；旧的 `PermissionsState.java` 已被 `UidPermissionState.java` + `PermissionState` 取代（404 验证过）。
② **runtime permissions 的持久化职责已移交 PermissionController APK**：PMS 侧只剩 `backupRuntimePermissions()` 经 `PermissionControllerManager` 桥接（PMImpl.java:1999-2003），历史上直接写 `/data/system/runtime-permissions.xml` 的代码已不在 PMS。
③ AppOps 的**模式存储**拆成了 `AppOpsCheckingServiceImpl`（uid/package 模式，落盘 `appops.xml`），而**访问记录**（note/start 产生的时间戳）留在 AppOpsService 内存 + `appops_access.xml`。

## 00 全链路鸟瞰

一句话概括：**权限解决"这个 App 能不能做这件事"——装的时候算一次基线（normal/signature 直接给），危险权限要用户点一次对话框；AppOps 解决"这个 App 现在实际做了什么、要不要软限制它"——每次敏感操作都要 note/start 一笔，可被系统随时静默降级。**两套机制由 system_server 里的两个服务分别承载。

<div class="dg-card dg-pano"><div class="dg-pano-body">PermissionManagerServicegrant/revoke/check 权限状态AppOpsServicenoteOp/startOp 行为审计与软限制PermissionController APK权限对话框 UI + 授权策略 + 持久化App（App 进程内）Context / Activity APIframework API 层PermissionManager / AppOpsManagerrequestPermissions UIcheckSelfPermission / noteOpgrantRuntimePermissionnoteOperation / startOperation</div></div>

图 0 · 权限子系统的四个角色：两个 system_server 服务 + 一个策略 APK，App 只碰框架 API 层

## 01 权限模型总览

### 1.1 protectionLevel 三层（其实是四层）

模型AndroidManifest 里 `<uses-permission>` 声明的每个权限，都由声明它的 APK（平台或三方）标注 `android:protectionLevel`。安装期与运行期的行为完全由这一位决定：

| protectionLevel                   | 何时授予                                                                                                               | 典型例子                            | 源码判定入口                                                                            |
|-----------------------------------|--------------------------------------------------------------------------------------------------------------------|---------------------------------|-----------------------------------------------------------------------------------|
| `normal`                          | **install 时直接 grant**，用户无感知                                                                                        | `INTERNET`、`VIBRATE`            | `restorePermissionState()` 里 `bp.isRuntime()==false` 分支                           |
| `signature`                       | **install 时**校验签名一致才 grant（ Platforms signature 豁免列表另算）                                                            | `WRITE_SECURE_SETTINGS`         | `shouldGrantPermissionBySignature()` / `shouldGrantPermissionByProtectionFlags()` |
| `runtime`（原 dangerous）            | **必须动态请求**：用户在对话框里点"允许"后经 `grantRuntimePermission` 落地；**例外**：targetSdk ≤ 22 的"遗留 App"按 install 权限处理（一次性的权限 review） | `CAMERA`、`ACCESS_FINE_LOCATION` | `bp.isRuntime()` 为 true，初始 ungrant + flag 记录                                      |
| `signature\|development` 等 flag 组合 | 按 flag 语义叠加（development 可 `pm grant`）                                                                              | `DUMP` 等                        | `bp.isDevelopment()` / `bp.isRole()` 分支                                           |

targetSdk 决定 dangerous 的宿命 `restorePermissionState()` 的头注释把规则写得明明白白（PMImpl.java:2518-2527）：**targetSdk ≤ Lollipop MR1（22）的 App，dangerous 权限退化为 install 权限**（装上就有，首次运行补一次"权限回顾"对话框）；targetSdk ≥ 23 起才是真正的 runtime 权限。这就是大量老 App"装完就有定位权"的根源。

### 1.2 两个服务的分工

|        | PermissionManagerService（+ServiceImpl）                                                                | AppOpsService                                                                                         |
|--------|-------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| 回答的问题  | **"能不能给"**——静态授权状态                                                                                    | **"现在让不让做 / 做了没有"**——运行期行为                                                                            |
| 状态存储   | 内存 `UidPermissionState`（per user/per appId）+ PermissionController 持久化                                 | uid/package 模式 → `appops.xml`；访问记录 → 内存 + `appops_access.xml`                                         |
| 典型 API | `checkPermission` / `grantRuntimePermission` / `revokeRuntimePermission`                              | `checkOperation` / `noteOperation` / `startOperation`                                                 |
| 谁能改状态  | PermissionController（对话框）、shell（`pm grant`，持 `GRANT_RUNTIME_PERMISSIONS`）                             | 系统服务、shell（`cmd appops set`）、用户在设置里切换模式                                                               |
| 关联     | runtime 权限被 grant 时，AppOpsService 会联动把对应 op 的 uid state 升到前台可允许；权限 revoke 后 AppOps 记录仍在（用于"上次访问时间"展示） | runtime 权限被 grant 时，AppOpsService 会联动把对应 op 的 uid state 升到前台可允许；权限 revoke 后 AppOps 记录仍在（用于"上次访问时间"展示） |

为什么需要两套？ 权限的粒度是**布尔型 + 一次性用户决策**；但系统需要表达更细的策略：`VIBRATE` 不该要权限却想统计/可禁；后台定位要"前台允许、后台拒绝"；某 App 调相机"静默失败但不崩溃"。这些用权限模型表达不了，于是有了 op + mode + 访问记录的三件套。

## 02 权限声明与安装期授予

安装期旧 `PackageParser` 已删除，包解析由 `com.android.content.pm.parsing.ParsingPackageUtils` 完成（把 manifest 解析成 `ParsingPackage`），权限相关的"计算授予"则全部集中在 `PermissionManagerServiceImpl.restorePermissionState()`。PMS 在包安装/更新/用户创建时回调它。

services/core/java/com/android/server/pm/permission/PermissionManagerServiceImpl.java:2515

```java
/* IMPORTANT: There are two types of permissions: install and runtime.
   * Install time permissions are granted when the app is installed to
   * all device users and users added in the future. Runtime permissions
   * are granted at runtime explicitly to specific users. Normal and signature
   * protected permissions are install time permissions. Dangerous permissions
   * are install permissions if the app's target SDK is Lollipop MR1 or older ...
 */
private void restorePermissionState(AndroidPackage pkg, boolean replace,
        String changingPackageName, PermissionCallback callback, int filterUserId) {
    // 第一轮：把"签名可授 / 特权白名单可授"的权限先归集
    for (final String permissionName : pkg.getRequestedPermissions()) {
        final Permission permission = mRegistry.getPermission(permissionName);
        if (permission == null) { continue; }
        if (permission.isSignature() && shouldGrantPermissionBySignature(pkg, permission) ...) {
            shouldGrantSignaturePermission.add(permissionName);
        }
    }

    // 第二轮：per user，取（或建）该 appId 的 UidPermissionState
    for (final int userId : userIds) {
        UserPermissionState userState = mState.getOrCreateUserState(userId);
        UidPermissionState uidState = userState.getOrCreateUidState(ps.getAppId());
```

核心逻辑是**遍历 `requestedPermissions`，按 protectionLevel 逐个决策**：

- **normal / internal**：直接 `uidState.grantPermission(bp)`。
- **signature**：签名匹配（或 `protectionFlags` 里含 `ROLE`/`PRIVILEGED` 等豁免路径）才 grant，并把 `FLAG_PERMISSION_GRANTED_BY_ROLE` 之类的 flag 记上。
- **runtime（targetSdk ≥ 23）**：先确保权限状态存在（put 一份 granted=false 的 state），grant 与否留给运行时。系统预装/白名单场景可经 default-permission 策略预先 grant。
- **runtime（targetSdk ≤ 22）**：走"遗留 App"分支，dangerous 权限按 install 授予，但置 `FLAG_PERMISSION_REVIEW_REQUIRED`，首次启动由 PermissionController 强制回顾。

### 2.1 permission tree 与 split permission

- **permission tree**：三方 App 可持 `<permission-tree>`，动态往 `mRegistry` 里 add 动态权限（`addPermission`）。名字必须以 tree 名为前缀，protectionLevel 只能是 `signature` 以下级别；这类权限装进 registry 后对其它包的解析同样生效。
- **split permission**：平台在 `SystemConfig`（`split-permission-name` 等）里维护"旧权限 → 新权限"映射，例如 targetSdk 低时把 `READ_EXTERNAL_STORAGE` 隐式拆成 `READ_MEDIA_IMAGES/VIDEO/AUDIO`。restore 过程会把 split 出来的权限**隐式追加**进 `uidImplicitPermissions` 参与决策（PMImpl.java:2590-2594），保证旧 App 语义不变。
- **隐式权限**：如请求 `ACCESS_FINE_LOCATION` 就隐含 `ACCESS_COARSE_LOCATION`，同理参与隐式集合。

special runtime permissions 三类特殊 runtime 权限不在普通对话框流程里：**①** `ACCESS_BACKGROUND_LOCATION` —— 独立的 runtime 权限，但 grant 它要求 `ACCESS_FINE/COARSE_LOCATION` 已 grant，UI 上是"始终允许"，`SoftRestrictedPermissionPolicy`/`isHardRestricted` 控制可授予性；**②** `MANAGE_EXTERNAL_STORAGE`（"所有文件访问"，设置页开关）；**③** `WRITE_EXTERNAL_STORAGE/READ_EXTERNAL_STORAGE` —— Android 11+ scoped storage 下对 targetSdk ≥ 30 的 App 已无实际效果（声明 `requestLegacyExternalStorage` 可续命到 29），媒体读取改走 `READ_MEDIA_*` 三件套。它们 grant 时都要过 `isHardRestricted / isSoftRestricted` 检查（见 §5）。

## 03 checkPermission 源码链：Context → PermissionManager → PMSImpl → UidPermissionState

读路径一次 `Context.checkPermission()` 要穿四层。逐层看真实代码：

### 3.1 Java 侧：PermissionManager 本地缓存优先

core/java/android/permission/PermissionManager.java:2025

```java
public int checkPermission(String permissionName, String packageName,
        String persistentDeviceId) {
    return sPackageNamePermissionCache.query(
            new PackageNamePermissionQuery(permissionName, packageName,
                    persistentDeviceId, mContext.getUserId()));
}
```

- **进程内缓存**：App 进程里高频 check（每次 start camera 都会查），所以框架用 `sPackageNamePermissionCache` / uid 级缓存挡住绝大多数 binder 调用；权限变更时 system_server 会通过 `onPermissionsChanged` 回调使各进程缓存失效。
- `checkPermissionForDataDelivery / ForPreflight` 系列是 Android 11+ 的 attribution 扩展：不仅问"有没有权限"，还问"这次数据交付（data delivery）是否合规"，底层同样落到 PMS。

### 3.2 服务端：Impl 的 checkPermission / checkUidPermission

services/core/java/com/android/server/pm/permission/PermissionManagerServiceImpl.java:935

```java
public int checkPermission(String pkgName, String permName, String deviceId, int userId) {
    if (!mUserManagerInt.exists(userId)) {
        return PackageManager.PERMISSION_DENIED;
    }
    final AndroidPackage pkg = mPackageManagerInt.getPackage(pkgName);
    if (pkg == null) {
        return PackageManager.PERMISSION_DENIED;
    }
    return checkPermissionInternal(pkg, true, permName, userId);
}

private int checkPermissionInternal(AndroidPackage pkg, boolean isPackageExplicit,
        String permissionName, int userId) {
    final int callingUid = Binder.getCallingUid();
    // ① filterAppAccess：对调用者不可见的包，一律 DENIED（防包名探测）
    if (mPackageManagerInt.filterAppAccess(pkg.getPackageName(), callingUid, userId, ...)) {
        return PackageManager.PERMISSION_DENIED;
    }
    final int uid = UserHandle.getUid(userId, pkg.getUid());
    final boolean isInstantApp = mPackageManagerInt.getInstantAppPackageName(uid) != null;
    synchronized (mLock) {
        final UidPermissionState uidState = getUidStateLocked(pkg, userId);
        // ② 内存态 per-uid 权限表，纯查询，O(1)
        if (checkSinglePermissionInternalLocked(uidState, permissionName, isInstantApp)) {
            return PackageManager.PERMISSION_GRANTED;
        }

        // ③ fuller permission：如只有 ACCESS_FINE_LOCATION 也算过了 COARSE
        final String fuller = FULLER_PERMISSION_MAP.get(permissionName);
        if (fuller != null && checkSinglePermissionInternalLocked(uidState, fuller, isInstantApp)) {
            return PackageManager.PERMISSION_GRANTED;
        }
    }
    return PackageManager.PERMISSION_DENIED;
}
```

三个源码级要点：

- **permission "内存就是一张表"**：`UidPermissionState.isPermissionGranted(name)`（UidPermissionState.java:199）只是查 `Map<String, PermissionState>`，`checkPermission` 全程**没有磁盘 IO**——所有授权状态在启动/安装时就恢复进了内存。
- **FULLER_PERMISSION_MAP**：细粒度权限可被粗粒度"覆盖"。只有 fine 也视为拥有 coarse。
- **checkUidPermission**（PMImpl.java:1006-1057）：按 uid 而非包名查；包查不到时退化为查 `mSystemPermissions.get(uid)` —— 这是 `SystemConfig` 里 `<permission name=... >/<group gid=.../>` 给系统进程静态分配的权限表。

checkPermission 只回答"权限状态"，不回答"现在能不能用" 权限 granted ≠ 本次操作放行。Camera framework 在 open 前会再走 `AppOpsManager.noteOp(OP_CAMERA)`——权限给了、但用户在设置里把"相机访问"关成 MODE_IGNORED，照样拿不到。这正是 §7 的主题。

## 04 requestPermissions 与权限对话框

写路径·入口App 调 `Activity.requestPermissions()` 后，权限对话框并不由 system_server 直接画——**UI 和策略都在 PermissionController APK（mainline 模块）里**，system_server 只负责把请求路由过去并把结果写回。

core/java/android/app/Activity.java:5701 / 5771

```java
public final void requestPermissions(@NonNull String[] permissions, int requestCode) {
    requestPermissions(permissions, requestCode, getDeviceId());
}

public final void requestPermissions(String[] permissions, int requestCode, int deviceId) {
    if (requestCode < 0) { throw new IllegalArgumentException(...); }
    if (mHasCurrentPermissionsRequest) {
        Log.w(TAG, "Can request only one set of permissions at a time");
        // 并发第二次请求 = 直接回取消（空数组回调）
        onRequestPermissionsResult(requestCode, new String[0], new int[0], deviceId);
        return;
    }
    ...
}

```

流程拆解（代码主要位于 `Activity.requestPermissions()` 尾段 → `ActivityThread / AMS` → PermissionController）：

1. **预处理**：已 granted 的直接填 `PERMISSION_GRANTED`；未 granted 且未在 manifest 声明的直接回 DENIED（不在 manifest 里 `<uses-permission>` 声明的权限，requestPermissions 永远拿不到）。
2. **起对话框**：剩下需要用户决策的，走 `Instrumentation.execStartActivity` 拉起 PermissionController 里的 `GrantPermissionsActivity`（action `android.permission.controller.REQUEST_PERMISSIONS`）。system_server 里由 `PermissionManagerService` 侧的 `onRequestPermissionsFragmentResult`/ATMS 协作调度。
3. **用户点选**：GrantPermissionsActivity 按"权限组"合并展示（location 组一次问 fine+coarse），决定后调 `PermissionManager.grantRuntimePermission / revokeRuntimePermission`（经 `IPermissionManager` binder）。
4. **结果回传**：经 `onActivityResult` 链路回到发起方，触发 `onRequestPermissionsResult()`（Activity.java:5818）。Activity 被 noHistory 标记时收不到结果——源码注释明确点名了这个坑。

#### shouldShowRequestPermissionRationale 的真实语义

`Activity.java:5859` 只是转发到 `PermissionManager.shouldShowRequestPermissionRationale()`。返回 true 的条件在 PermissionController/PMS 侧按 flag 组合计算，速记：

| 状态                                     | 返回值      | 建议动作         |
|----------------------------------------|----------|--------------|
| 从未请求过                                  | false    | 直接请求         |
| 请求过且被拒（未选"不再询问"）                       | **true** | 先解释为何需要，再请求  |
| 选了"不再询问"（`FLAG_PERMISSION_USER_FIXED`） | false    | 对话框不再弹，引导去设置 |
| 已被 grant                               | false    | 无需请求         |

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">App 进程PermissionControllerPermissionManagerServiceAppOpsServiceActivity.requestPermissions()</div>
<div class="dg-down">↓</div>
<div class="dg-node">IPermissionManager过滤已 granted / 未声明，剩余的进入 UI 流程路由到 GrantPermissionsActivity（对话框）用户点「允许」grantRuntimePermission(pkg, perm, userId)grantRuntimePermissionInternalenforce GRANT_RUNTIME_PERMISSIONSSYSTEM_FIXED / POLICY_FIXED / restricted 检查UidPermissionState.grantPermission()内存授权位翻转 + flags 更新onPermissionGranted 回调</div>
<div class="dg-down">↓</div>
<div class="dg-node">PermissionController 持久化onActivityResult</div>
<div class="dg-down">↓</div>
<div class="dg-node">onRequestPermissionsResult()后续第一次真正用相机/定位：noteOp(OP_CAMERA / OP_FINE_LOCATION)AppOps 记录访问时间；若模式非 ALLOWED</div>
<div class="dg-down">↓</div>
<div class="dg-node">静默失败</div>
</div>
</div>

图 1 · 运行时权限授予时序：system_server 只做状态机与校验，UI/策略/持久化都在 PermissionController

## 05 grantRuntimePermission 源码细节

写路径·核心这是整个权限系统的"落锤"函数。去掉重复取 Permission 的冗余后，主干校验序列如下（全部真实代码）：

PermissionManagerServiceImpl.java:1343（有删减）

```java
private void grantRuntimePermissionInternal(String packageName, String permName,
        boolean overridePolicy, int callingUid, final int userId, PermissionCallback callback) {
    // ① 权限门禁：调用者必须持 GRANT_RUNTIME_PERMISSIONS（系统/PermissionController/shell）
    mContext.enforceCallingOrSelfPermission(
            android.Manifest.permission.GRANT_RUNTIME_PERMISSIONS, "grantRuntimePermission");
    enforceCrossUserPermission(callingUid, userId, true, true, "grantRuntimePermission");

    synchronized (mLock) {
        final Permission bp = mRegistry.getPermission(permName);
        // ② 只能 grant runtime / development / role 型权限
        if (bp.isRuntime() || bp.isDevelopment()) {
            // Good.
        } else if (bp.isRole()) { ... else {
            throw new SecurityException("... is not a changeable permission type");
        }

        final UidPermissionState uidState = getUidStateLocked(pkg, userId);
        // ③ 必须在 manifest 里请求过
        if (!(uidState.hasPermissionState(permName)

                || pkg.getRequestedPermissions().contains(permName))) {

            throw new SecurityException("Package ... has not requested permission ...");
        }
        // ④ 遗留 App（targetSdk < 23）：runtime 权限不可动态 grant，直接 return
        if (pkg.getTargetSdkVersion() < Build.VERSION_CODES.M && bp.isRuntime()) {
            return;
        }

        // ⑤ 三个"不可覆盖"的 flag 检查
        final int flags = uidState.getPermissionFlags(permName);
        if ((flags & PackageManager.FLAG_PERMISSION_SYSTEM_FIXED) != 0) { return; }
        if (!overridePolicy && (flags & PackageManager.FLAG_PERMISSION_POLICY_FIXED) != 0) { return; }
        // ⑥ hard restricted 且无豁免 → 拒绝（如未豁免的后台定位）
        if (bp.isHardRestricted() &&
                (flags & PackageManager.FLAGS_PERMISSION_RESTRICTION_ANY_EXEMPT) == 0) { return; }
        // ⑦ soft restricted 还要过 SoftRestrictedPermissionPolicy（如 legacy storage 的对齐检查）
        ...
        // ⑧ 翻转授权位
        uidState.grantPermission(bp);
    }
    if (isRuntimePermission) {
        logPermission(MetricsProto.MetricsEvent.ACTION_PERMISSION_GRANTED, permName, packageName);
    }
    // ⑨ 通知回调：杀进程重挂 gid / 持久化 / 通知监听者
    if (callback != null) {
        callback.onPermissionGranted(uid, userId);
        if (permissionHasGids) { callback.onGidsChanged(UserHandle.getAppId(pkg.getUid()), userId); }
    }
}

```

#### 要点拆解

- **overridePolicy**：入口处（PMImpl.java:1334-1337）先探测调用者是否持 `ADJUST_RUNTIME_PERMISSIONS_POLICY`——持有者（如 DevicePolicyManager、设置 App）可越过 `POLICY_FIXED`。普通系统组件不行。
- **SYSTEM_FIXED**：平台预授予、用户不可改的（如拨号器权限）。对 SYSTEM_FIXED 权限连系统自己都不能 revoke——这就是有些权限在设置里是灰色的原因。
- **hard/soft restricted**：Android 11 引入的"限制权限"标记。`ACCESS_BACKGROUND_LOCATION` 是 soft restricted（可授但要过 policy），未使用的 App 安装后后台定位默认 hard restricted 不可授。
- **callback.onPermissionGranted**：最终走到 `PermissionManagerService` 外壳层的 `PermissionCallback` 实现——**杀 App 重启**（让新 gid 生效）、通知 `PermissionControllerManager` 持久化、广播权限变更使各进程缓存失效。

#### revokeRuntimePermission 的对称性

`revokeRuntimePermissionInternal`（PMImpl.java:1538）走同一套 flag 校验，然后 `uidState.revokePermission(bp)`。额外差异：revoke 后 AppOps 侧会收到联动（把已开始的 op 强制 finish），并且 revoke 掉 access-in-background 类权限时系统会 kill 对应 App 进程以保证状态一致（有 `overrideKill` 参数旁路）。

## 06 持久化：runtime-permissions.xml 的今昔

存储老资格读者熟悉的 `/data/system/users/0/runtime-permissions.xml` 依然存在，但**写它的人换了**：

| 时代                     | 持久化执行者                                              | 触发时机                                                             |
|------------------------|-----------------------------------------------------|------------------------------------------------------------------|
| Android 11 及以前         | PMS 内置 `RuntimePermissionPersistence`（handler 延迟写盘） | 每次 grant/revoke 后异步 fdatasync                                    |
| Android 12+（main 分支现状） | **PermissionController APK**（mainline，可独立升级）        | PMS 经 `PermissionControllerManager` 回调，PermissionController 自己写盘 |

main 分支 PMS 侧只保留 backup/restore 桥接（PMImpl.
java:1999-2003）：

```java
public byte[] backupRuntimePermissions(int userId) {
    CompletableFuture<byte[]> backup = new CompletableFuture<>();
    mPermissionControllerManager.getRuntimePermissionBackup(UserHandle.of(userId),
            PermissionThread.getExecutor(), backup::complete);
    return backup.get(BACKUP_TIMEOUT_MILLIS, TimeUnit.MILLISECONDS);
}
```

文件格式（逻辑上仍是）：`<permissions> → <package name=...> → <permission name=... granted="true" flags="...">`，flag 用 `USER_SET / USER_FIXED / REVIEW_REQUIRED / GRANTED_BY_DEFAULT ...` 的位或十进制值记录。开机时反向 restore：**读文件 → put 回 `UidPermissionState`** ，未出现在文件里的 runtime 权限保持 ungrant。

为什么持久化要搬去 mainline？ 权限策略（哪些默认给、哪些强制回收）是 OEM/Google 高频迭代的逻辑，固化在 system_server 里就意味着策略变化必须升级整个平台。搬进 PermissionController 后，策略和持久化可以随 Mainline 更新——代价是 PMS 与 PermissionController 之间多了一层 IPC 协议（`PermissionControllerManager`）。

## 07 AppOps 架构：noteOp / startOp 与四种 mode

审计AppOps 的核心抽象是 **op（操作码）+ mode（模式）+ 记录（access event）**。op 由平台预定义（`OP_CAMERA = AppOpEnums.APP_OP_CAMERA`，AppOpsManager.java:1001；`OP_VIBRATE`、`OP_FINE_LOCATION` 等百余个），mode 决定放不放行，记录决定"设置里能不能显示 xx 于 yy 访问过相机"。

### 7.1 四种（+1 特殊）mode

core/java/android/app/AppOpsManager.java:412-485

```java
public static final int MODE_ALLOWED  = 0; // 放行
public static final int MODE_IGNORED  = 1; // 静默失败：调用方应"当作成功但拿不到数据"，不崩溃
public static final int MODE_ERRORED  = 2; // 失败且应抛异常（SecurityException）
public static final int MODE_DEFAULT  = 3; // 回退到 op 的默认策略（appop-permission 场景）
public static final int MODE_FOREGROUND = 4; // 仅前台允许：unsafeCheckOp 返回 ALLOWED，
                                          // noteOp/startOp 实际按前台与否翻译成 ALLOWED/IGNORED
public static final String[] MODE_NAMES = { "allow", "ignore", "deny", "default", "foreground" };
```

### 7.2 服务端实现

`AppOpsService` 的公开入口几乎都是薄封装，真正逻辑在 `noteOperationImpl → noteOperationUnchecked`：

services/core/java/com/android/server/appop/AppOpsService.java:3241 / 3282（有删减）

```java
private SyncNotedAppOp noteOperationImpl(int code, int uid, String packageName, ...) {
    // 校验 uid/package 归属、virtualDeviceId 合法性，非法直接 IGNORED/ERRORED
    return noteOperationUnchecked(code, uid, resolvedPackageName, attributionTag, ...,
            AppOpsManager.OP_FLAG_SELF, ...);
}

private SyncNotedAppOp noteOperationUnchecked(...) {
    synchronized (this) {
        final Ops ops = getOpsLocked(uid, packageName, attributionTag, ..., "edit": true);
        final Op op = getOpLocked(ops, code, uid, true);
        final AttributedOp attributedOp = op.getOrCreateAttribution(op, attributionTag, ...);
        // (a) 设备级限制（如 frozen/受限 profile）→ 记一笔 rejected，返回 IGNORED
        if (isOpRestrictedLocked(uid, code, packageName, ...)) {
            attributedOp.rejected(uidState.getState(), flags);
            return new SyncNotedAppOp(AppOpsManager.MODE_IGNORED, code, ...);
        }

        // (b) 先看 uid 级 mode，再看 package 级 mode（opToSwitch 折叠到"父 op"）
        } else if (mAppOpsCheckingService.getUidMode(uidState.uid, ..., switchCode)
                != AppOpsManager.opToDefaultMode(switchCode)) {
            final int uidMode = uidState.evalMode(code,
                    mAppOpsCheckingService.getUidMode(uidState.uid, ..., switchCode));
            if (uidMode != AppOpsManager.MODE_ALLOWED) {
                attributedOp.rejected(uidState.getState(), flags);  // 审计：记拒绝时间
                return new SyncNotedAppOp(uidMode, code, ...);
            }
        } else {
            // (c) package 级 mode 判定 + attributedOp.accessed() 记录访问事件
            ...
        }
    }
}

```

- **noteOp vs startOp**：一次性动作（读一次位置）用 `noteOp`——记一条"accessed"事件；**持续占用**（打开摄像头、持续录音）用 `startOp`/`finishOp`——维护 `mInProgressEvents`（源码 3318 行还能看到"上次 start 没 finish"的警告逻辑），设置页的"使用中"绿点由它驱动。CameraService、AudioService、location provider 内部全是这一对。
- **mode 判定顺序**：uid mode（如"后台 op 全局禁"）优先于 package mode；`opToSwitch` 把子 op 折叠到父 op（如 `OP_ACCESS_MEDIA` 系列折到存储开关）。
- **noteProxyOperation**：代理场景（App A 替 App B 访问数据）双记一笔——proxy 与 proxied 各留痕。
- **CheckOpsDelegate**：所有 note/check 入口先经 `mCheckOpsDelegateDispatcher`，允许系统组件注入自定义判定（如 DevicePolicyManager 拦截托管用户的相机）。

### 7.4 uid state 与 attribution：记录为什么比权限细

AppOpsService 内部有三级对象层级，正好解释了它的表达能力从哪来：

| 层级          | 对象             | 承载什么                                                                                                                                                           |
|-------------|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| uid         | `UidState`     | uid 级 mode、`UID_STATE_PERSISTENT / TOP / FOREGROUND_SERVICE / FOREGROUND` 等进程状态（AppOpsManager.java:489-495），mode 判定时用 `uidState.evalMode()` 把 FOREGROUND 语义翻译掉 |
| package/op  | `Ops / Op`     | 包 + 操作码的 mode 与统计（`getOpsLocked/getOpLocked`）                                                                                                                  |
| attribution | `AttributedOp` | Android 11+ 的 `android:attributionTag`：同一 App 内不同模块（如"广告 SDK"）的访问分别记 `accessed/rejected/started` 事件                                                            |

这也回答了"为什么设置页能显示'某某 SDK 前台访问了位置'"——权限模型里只有一个 granted 位，根本放不下这些维度。

### 7.5 持久化：两个 xml

| 文件                               | 内容                                            | 写入者                                                                                                        |
|----------------------------------|-----------------------------------------------|------------------------------------------------------------------------------------------------------------|
| `/data/system/appops.xml`        | uid modes / package modes（用户或系统改过的 mode），带版本号 | `AppOpsCheckingServiceImpl.writeState()`（:389），启动时 `readState()`（:506），无文件时（`mVersionAtBoot` 哨兵值）全按默认 mode |
| `/data/system/appops_access.xml` | 近期访问事件时间戳（设置页"最近访问"来源）                        | AppOpsService 内存收集 + 延迟落盘（`scheduleWriteLocked`，:4968）                                                     |

记录事件的三元组：`attributedOp.accessed / rejected / started-finished`，各带 `UID_STATE_*`（PERSISTENT / TOP / FOREGROUND_SERVICE ...
）与 flags，足以还原"它是在前台还是后台动的手"。

App 发起敏感操作runtime 权限checkPermission == GRANTED ?否SecurityExceptionframework 直接拒绝是有对应 op 吗？(OP_CAMERA / OP_FINE_LOCATION / OP_VIBRATE ...)无仅权限判定无审计记录有 → noteOp / startOpAppOps mode？uid mode → package mode → 默认MODE_FOREGROUND 按前后台翻译IGNORED / ERRORED静默失败（返回空数据）记 rejected 事件放行 + 记 accessed/started 事件

图 2 · 一次敏感操作的判定分流：权限是第一道门，AppOps 是第二道（含审计）；两道门都过才真正放行

## 08 权限 vs AppOps 对比与典型坑

### 8.1 对照表

| 维度    | Permission（runtime）                                    | AppOps                           |
|-------|--------------------------------------------------------|----------------------------------|
| 粒度    | 授权 = 布尔，一次用户决策                                         | mode 可细到 uid/package/op 三级 + 前后台 |
| 失败表现  | `SecurityException` 或 API 明确返回 DENIED                  | 默认 IGNORED——**静默失败**，返回空/假数据     |
| 用户可见性 | 安装时/对话框（强提示）                                           | 设置 → 应用 → 权限用法（被动发现）             |
| 审计    | 只有 grant/revoke 的 metrics                              | 每次 note/start 都有时间戳 + 前后台状态      |
| 关联方式  | 权限 ↔ op 通过 `AppOp*Permission` 映射（如 CAMERA ↔ OP_CAMERA） | 权限 revoke 时联动收紧对应 op 的 uid state |

### 8.3 常见权限 ↔ op 映射（读框架代码常遇到）

| runtime 权限                    | 对应 op                                                | 谁在 note/start                                           |
|-------------------------------|------------------------------------------------------|---------------------------------------------------------|
| `CAMERA`                      | `OP_CAMERA`                                          | CameraService open camera 时 `startOp`，close 时 finish    |
| `RECORD_AUDIO`                | `OP_RECORD_AUDIO`                                    | AudioService 录音 track 生命周期 start/finish                 |
| `ACCESS_FINE/COARSE_LOCATION` | `OP_FINE_LOCATION / OP_COARSE_LOCATION`              | LocationManager/各 provider 每次取位置 noteOp；后台判定看 uid state |
| `READ_CONTACTS` 等             | `OP_READ_CONTACTS ...`                               | ContentProvider 查询路径 noteOp                             |
| （无权限）                         | `OP_VIBRATE`、`OP_WRITE_SETTINGS`、`OP_TURN_SCREEN_ON` | 不需要权限也要能被审计/软限制——这正是 AppOps 存在的理由之一                     |
| （special）                     | `OP_MANAGE_EXTERNAL_STORAGE`                         | "所有文件访问"开关，mode 即开关状态                                   |

映射关系不是硬编码在 AppOps 里，而是分散在各系统服务（Camera/Audio/Location/StorageProvider）的调用点——**权限在 framework 的 API 入口检查，op 在服务实现深处检查**，两层天然解耦。

### 8.4 典型坑

- **坑①：权限给了，功能还是"没反应"**——多半是 op 被置为 `MODE_IGNORED`。常见来源：用户在设置里关了"相机/麦克风访问"、省电策略、设备策略管理器。排查：`adb shell cmd appops get <pkg> CAMERA`。App 侧要用 `noteOpNoThrow` 的返回值区分 `MODE_IGNORED`（静默降级）与 `MODE_ERRORED`（抛异常）。
- **坑②：后台定位拿不到**——Android 10+ 把"始终允许"拆成独立的 `ACCESS_BACKGROUND_LOCATION`。只请求了 fine location 的 App 在后台调 `noteOp(OP_FINE_LOCATION, ...)` 时命中 MODE_FOREGROUND 语义 → 后台被翻译成 IGNORED。App 要显式额外请求 background 权限；系统侧则受 hard/soft restricted 双重约束。
- **坑③：startOp 没 finishOp**——持续 op 泄漏。下次 note 时源码直接 `Slog.w("Noting op not finished...")`（AppOpsService.java:3319），设置页的"使用中"状态会僵死。Camera/Audio 的 client 生命周期必须与 start/finish 严格配对。

- **坑④：targetSdk 升级后老逻辑失效**——targetSdk 从 22 → 23，dangerous 权限从"装了就有"变"要请求"；从 29 → 30，`WRITE_EXTERNAL_STORAGE` 失效。restorePermissionState 对升级场景有专门转换代码（install ↔ runtime 互转），但 App 代码必须补 `requestPermissions`。
- **坑⑤：read phone state 等权限跨 uid 共享**——`sharedUserId`（同 uid）下权限取并集，一个包 revoke 不影响同 uid 其它包的状态，排查时要用 `checkUidPermission` 视角。

一句话区分面试速答 **权限是"给没给钥匙"，AppOps 是"门禁系统每次都看一眼、还记监控"**。钥匙给了门禁照样能把人拦下来，而且拦的时候不吱声（MODE_IGNORED）。

## 09 面试问答（高频）

Q1 · App 安装时 normal 权限是怎么变成 granted 的？谁执行？

PMS 安装/更新/建用户时回调 `PermissionManagerServiceImpl.restorePermissionState()`。它遍历 `requestedPermissions`，对 `protectionLevel=normal` 的权限直接 `uidState.grantPermission(bp)` 翻授权位；signature 的先验签（`shouldGrantPermissionBySignature`）；targetSdk ≥ 23 的 runtime 权限只建 state（granted=false），留给运行时。全程在 system_server 内存态完成，PMS 只发回调不写 UI。

Q2 · checkSelfPermission 到最终的 GRANTED/DENIED，中间经过哪几层？为什么很快？

Context → PermissionManager（App 进程内 `sPackageNamePermissionCache` 本地缓存）→ 命中缓存不 binder；未命中走 `IPermissionManager.checkPermission` → PermissionManagerServiceImpl（filterAppAccess 防探测 → `UidPermissionState.isPermissionGranted` 纯内存 Map 查询 → FULLER_PERMISSION_MAP 粗细粒度回退）。授权状态开机/安装时已全部恢复进内存，所以判定是 O(1) 内存读。

Q3 · 为什么 Android 要把"始终允许定位"单独拆成 ACCESS_BACKGROUND_LOCATION？系统侧怎么配合？

缩小授权半径：用户可以只给"仅使用期间允许"。系统侧三件配合：① 它是 soft restricted 的独立 runtime 权限，grant 时要求前台定位权限已 grant 并过 `SoftRestrictedPermissionPolicy.mayGrantPermission()`；② 后台访问经 AppOps 的 `MODE_FOREGROUND` 语义在 noteOp 时按 uid 前后台状态翻译成 ALLOWED/IGNORED；③ 新装未用 App 默认 hard restricted，无豁免时 `grantRuntimePermissionInternal` 直接拒绝。

Q4 · 权限已经 granted，为什么相机还是打不开？怎么排查？

因为放行要过两道门：权限 + AppOps。op 的 mode 可能是 IGNORED（用户在设置关了相机访问、企业策略、省电限制）。CameraService 在 open 前会 `startOp(OP_CAMERA)`，IGNORED 时静默失败。排查链：`adb shell cmd appops get <pkg>` 看 CAMERA 的 mode；`adb shell dumpsys package <pkg> | grep -A20 "runtime permissions"` 看权限侧；两者交叉定位是哪道门拦的。

Q5 · MODE_IGNORED 和 MODE_ERRORED 的区别是什么？框架如何决定用哪个？

语义区别：IGNORED 要求调用方"当作成功但拿不到数据"（如返回空列表/黑帧），不崩溃；ERRORED 要求抛 SecurityException（经 `*NoThrow` 变体）。来源区别：入参不合法（包无效/virtualDeviceId 非法）走 ERRORED；策略性拒绝（用户设置、前后台限制、frozen）走 IGNORED——源码里 `isOpRestrictedLocked` 命中就 return IGNORED 并记 rejected 事件。

Q6 · noteOp 和 startOp 分别什么场景用？记了哪些数据？

noteOp 用于一次性访问（读一次剪贴板、取一次位置），在 `AttributedOp` 上记 accessed 事件；startOp/finishOp 用于持续占用（相机预览、录音），维护 mInProgressEvents，驱动设置页"使用中"指示。事件带时间戳、`UID_STATE_*`（前台/后台/前台服务）与 flags，落 `appops_access.xml`，这是设置里"xx App 于昨晚 23:41 前台访问了位置"的数据源。

Q7 · runtime permissions 授权结果存在哪？重启后怎么恢复？

现在的 main 分支：授权状态（含 flags）先落 system_server 内存（UidPermissionState），持久化由 PermissionController APK 负责（文件 `/data/system/users/<user>/runtime-permissions.xml`），PMS 经 `PermissionControllerManager` 桥接，backup/restore 走 `backupRuntimePermissions()` 字节流协议。开机恢复：读 xml → 按 package/user 把 granted 位与 flags put 回 UidPermissionState；文件里没有的 runtime 权限保持 ungrant。

Q8 · 系统怎么防止 App 不声明就 requestPermissions 拿权限？grant 阶段又拦了一道什么？

两道拦截：① request 阶段，未在 manifest 声明的权限直接回调 DENIED，不会弹对话框；② grant 阶段，`grantRuntimePermissionInternal` 校验 `hasPermissionState || requestedPermissions.contains`，不满足抛 SecurityException。另外即便 grant 成功，check 时 Instant App 还要求权限本身 `isInstant()`，说明"声明了"只是必要条件之一。

## 10 调试索引

### 10.1 常用命令

```bash

# 手动 grant / revoke runtime 权限（shell 持 GRANT_RUNTIME_PERMISSIONS）

adb shell pm grant com.example.app android.permission.CAMERA
adb shell pm revoke com.example.app android.permission.ACCESS_FINE_LOCATION

# 看一个包的完整权限状态（runtime grants + flags + install permissions）

adb shell dumpsys package com.example.app | grep -A 20 "runtime permissions"
adb shell dumpsys package com.example.app | grep -A 8 "CAMERA"

# AppOps：查/改 op 模式（等价于设置页里的开关）

adb shell cmd appops get com.example.app
adb shell cmd appops get com.example.app CAMERA
adb shell cmd appops set com.example.app CAMERA ignore     # 复现"静默拒绝"
adb shell cmd appops set com.example.app VIBRATE deny

# 权限审计与 op 记录

adb shell dumpsys appops --op CAMERA          # 谁访问过相机、前台还是后台
adb shell dumpsys activity permission         # AMS 视角的权限相关状态

# 遗留 App 的权限回顾 / 权限自动回收观察

adb shell appops get com.
example.app ACCESS_BACKGROUND_LOCATION
```

### 10.2 源码阅读入口

| 想看什么        | 文件 / 符号                                                                                                                     |
|-------------|-----------------------------------------------------------------------------------------------------------------------------|
| Binder 外壳   | `PermissionManagerService.java`（`IPermissionManager.Stub`，checkPermission 转发 Impl）                                          |
| 授权状态机       | `PermissionManagerServiceImpl.java`：`checkPermissionInternal` / `grantRuntimePermissionInternal` / `restorePermissionState` |
| 单权限状态       | `UidPermissionState.java`（grant/revoke/isPermissionGranted）                                                                 |
| AppOps 判定   | `AppOpsService.java`：`noteOperationUnchecked` / `startOperationImpl` / `checkOperation`                                     |
| AppOps 模式存储 | `AppOpsCheckingServiceImpl.java`：`readState/writeState`（appops.xml）                                                         |
| op 常量与 mode | `AppOpsManager.java`：MODE_*（:412-451）、OP_*（:916 起）                                                                          |
| App 侧入口     | `Activity.java`：requestPermissions（:5701）/ onRequestPermissionsResult（:5818）/ shouldShowRequestPermissionRationale（:5859）   |

## 11 一页速查

| 考点                 | 一句话答案                                                                                       |
|--------------------|---------------------------------------------------------------------------------------------|
| normal/signature   | install 时 `restorePermissionState` 直接 grant（signature 需验签）                                  |
| runtime（dangerous） | targetSdk ≥ 23 需 `requestPermissions` → PermissionController 对话框 → `grantRuntimePermission` |
| targetSdk ≤ 22     | dangerous 退化为 install 权限 + 首启权限回顾（REVIEW_REQUIRED）                                          |
| checkPermission 核心 | 内存 `UidPermissionState` 查询 + FULLER_PERMISSION_MAP 回退，无磁盘 IO，App 进程有本地缓存                    |
| grant 的硬约束         | 必须声明过；SYSTEM_FIXED / POLICY_FIXED / hard-restricted 拦截；遗留 App 直接 return                     |
| 持久化                | Android 12+ 由 PermissionController 写 `runtime-permissions.xml`；PMS 只留 backup 桥接             |
| AppOps mode        | ALLOWED(0) / IGNORED(1，静默失败) / ERRORED(2，抛异常) / DEFAULT(3) / FOREGROUND(4，按前后台翻译)           |
| noteOp vs startOp  | 一次性访问 vs 持续占用（需 finishOp 配对）；都产生时间戳审计事件                                                     |
| AppOps 落盘          | mode → `appops.xml`（AppOpsCheckingServiceImpl）；访问记录 → `appops_access.xml`                   |
| 两套机制关系             | 权限 = 钥匙（静态布尔）；AppOps = 门禁 + 监控（动态 mode + 审计），都过才放行                                          |
| 后台定位               | 独立权限 ACCESS_BACKGROUND_LOCATION + MODE_FOREGROUND 语义，后台 noteOp 被翻译成 IGNORED                 |
| scoped storage     | Android 11+ 旧 storage 权限失效，媒体走 READ_MEDIA_*；全盘访问用 MANAGE_EXTERNAL_STORAGE（special）          |
| 调试三板斧              | `pm grant/revoke` · `dumpsys package \| grep -A20 runtime` · `cmd appops get/set`            |

下一篇预告 建议续读 `packages/modules/Permission`（PermissionController 源码）：对话框 UX 决策、默认授权策略、自动回收（hibernation）都在那边——system_server 这套只是"状态机"，真正"动脑子"的是 mainline 里的策略层。

取证说明 本笔记全部代码引用来自 aosp-mirror GitHub 镜像 `main` 分支 2026-11 快照，逐文件 HTTP 200 验证：PermissionManagerService.java（1751 行）、PermissionManagerServiceImpl.java（5368 行）、UidPermissionState.java（354 行）、AppOpsService.java（7770 行）、AppOpsCheckingServiceImpl.java、AppOpsManager.java（11384 行）、PermissionManager.java（2162 行）、Activity.java（10019 行）。历史上同路径的 `PermissionsState.java`、`RuntimePermissionPersistence.java` 已确认 404（被 §1、§6 所述重构取代），笔记未引用其内容。
{% endraw %}
