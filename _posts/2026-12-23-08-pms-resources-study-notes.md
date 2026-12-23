---
title: "PMS 与资源体系源码走读"
date: 2026-12-23 08:09:00 +0800
layout: post
toc: true
description: "APK 安装：PackageInstaller → PackageManagerService → Settings · 资源加载：Resources → ResourcesImp…"
categories: [Framework]
tags: [Knowledge, Android, Framework]
permalink: /kb/framework/08-pms-resources-study-notes/
---
{% raw %}

# PMS 与资源体系源码走读

APK 安装：PackageInstaller → PackageManagerService → Settings　·　资源加载：Resources → ResourcesImpl → AssetManager2（native）　·　基于 AOSP `main` 分支（2026-11 快照），代码有删减、行号以实际源码为准

相对老博客认知的主要变化（2026-11 main 分支） ① `PackageParser` 已废弃：manifest 解析迁到 `android.content.pm.parsing`（APK 快捷解析 `ApkLite`），系统进程内解析走 `com.android.internal.pm.parsing.PackageParser2`，数据模型是 `AndroidPackage / PackageImpl`。
② PMS 大拆分：`PackageManagerService.java` 本体仍有 8000+ 行，但安装逻辑已拆到 `InstallPackageHelper`、`InstallingSession`、`VerifyingSession`、`InitAppsHelper`、`AppDataHelper` 等类——老博客里的 `PMS.installStage()`、`scanPackageTRUN LI`、`PMS.installPackagesLI` 名字都要换成新主人。
③ 资源侧 Java 层稳定：`ResourcesManager（单例）→ ResourcesImpl → AssetManager`，真正的查找在 native `AssetManager2`（frameworks/native `libs/androidfw`），JNI 入口在 base 仓库的 `android_util_AssetManager.cpp`。
④ `AssetManager.addAssetPath()` 已标 `@Deprecated`，推荐 `ApkAssets.loadFromPath()` + `setApkAssets()`；overlay 用 `ApkAssets.loadOverlayFromPath()`（内部走 idmap）。

## 00 全链路鸟瞰

一句话 **安装**是把一个 APK 经"会话暂存 → 校验 → 扫描注册 → dexopt → 落 Settings"变成系统认知的包；**资源加载**是把 base.apk / split / overlay 等 `ApkAssets` 挂到 `AssetManager2` 上，对每个 `resId` 按"包→类型→条目 + 配置匹配"从 mmap 的 `resources.arsc` 里选出一条 `TypedValue`——安装链决定了"系统知道哪些包"，资源链决定了"这个包里的一个 id 到底解析成什么值"。

上半场 · 安装链（system_server 内）APK 文件下载/adb pushPackageInstallercreateSession / writePackageInstallerSessioncommit → markAsSealedInstallingSessioncopyApk → 目标目录VerifyingSession签名 / verifier 广播InstallPackageHelperscan → reconcile → commitPackageDexOptimizerdex2oat → odex/vdexSettingswriteLPr → packages.xmlinstalld / Launcher建数据目录 / 广播校验通过后下半场 · 资源链（App 进程内）Context / AppgetString(R.x.y)ResourcesgetValue()ResourcesImpl缓存/兼容层AssetManagergetResourceValueJNInativeGetResourceValueAssetManager2FindEntryApkAssets 池（进程共享）base.apk + split-*.apk+ overlay（RRO，经 idmap）resources.arsc（mmap）Package → Type → Entry+ 各配置的 Value 常量池挂载/读取两段链路的交点：安装链把 APK 解析后的元数据写进 Settings/packages.xml，并在扫描阶段把每个 APK 变成可被 资源链挂载的路径；资源链的 ApkAssets 池里"第一个 cookie"默认是 frameworks-res（安装链开机扫描 /system/framework/framework-res.apk 的产物）。读源码时始终带着这个问题：这个结构是"每 App 一份"还是"进程共享一份"？——答案决定了缓存、overlay 更新和换肤方案的边界。

图 0 · 安装链与资源链总览：上半场在 system_server，下半场在每个 App 进程

### 角色表

| 角色                          | 所属进程          | 一句话职责                                                            |
|-----------------------------|---------------|------------------------------------------------------------------|
| `PackageInstaller`          | 调用方 App       | 客户端 API：`createSession()` / `Session.write()` / `commit()`       |
| `PackageInstallerService`   | system_server | 会话的创建与登记、seal 时同步落盘 Settings、管理 mSessions                        |
| `PackageInstallerSession`   | system_server | 单个安装会话：流式写入、封印、多包编排、驱动整个安装状态机                                    |
| `InstallingSession`         | system_server | "搬运工"：决定安装位置、把 APK 从 staging 目录拷到最终路径                            |
| `VerifyingSession`          | system_server | "安检员"：版本核对、向 verifier 广播、rollback 使能，通过后触发 install               |
| `InstallPackageHelper`      | system_server | 安装核心五步：prepare → scan → reconcile → rename → commit（含 dexopt 触发） |
| `InitAppsHelper`            | system_server | 开机扫描 /system /vendor /product 等分区的所有预置 APK                       |
| `Settings`                  | system_server | packages.xml 的读写：签名、权限授予、安装状态等持久化                                |
| `ResourcesManager`          | 每个进程          | 单例；按 ResourcesKey 缓存/复用 ResourcesImpl 与 ApkAssets                |
| `Resources / ResourcesImpl` | 每个进程          | 门面与实现对：Resources 面向 App，Impl 持有 AssetManager + Configuration     |
| `AssetManager / ApkAssets`  | 每个进程          | Java 侧资源管理器与"一个已打开 APK"的封装（含 overlay）                            |
| `AssetManager2`（native）     | 每个进程          | 真正的查找引擎：GetResource / FindEntry，配置匹配、引用解析                        |

## 01 安装①：Session 与两阶段提交

一次 `pm install` 或应用商店下载安装，客户端拿到的是 `PackageInstaller`（framework 侧的门面）， Binder 对端是 system_server 里的 `PackageInstallerService`。整个安装被拆成**两个阶段**：

- **阶段一（write）**：`createSession()` 创建一个会话，调用方把 APK 流式写进 `/data/app/vmdl*.tmp` 这样的 staging 目录——写一半断网都没关系，系统里只有一个"未完成会话"。
- **阶段二（commit）**：调用方声明"写完了"，session 被**封印（seal）**后进入 PMS 的校验-安装状态机。

services/core/java/com/android/server/pm/PackageInstallerService.java

```java

// 阶段一：Binder 线程上创建会话（删减）
int createSessionInternal(SessionParams params, String installerPackageName,
        String installerAttributionTag, int callingUid, int userId) throws IOException {
    final Computer snapshot = mPm.snapshotComputer();
    snapshot.enforceCrossUserPermission(callingUid, userId, true, true, "createSession");

    if (mPm.isUserRestricted(userId, UserManager.DISALLOW_INSTALL_APPS)) {
        throw new SecurityException("User restriction prevents installing");   // 用户限制直接拒绝
    }
    ..
.
    if (PackageManagerServiceUtils.isRootOrShell(callingUid) || ...) {
        params.installFlags |= PackageManager.INSTALL_FROM_ADB;               // adb 安装通道
        installerPackageName = SHELL_PACKAGE_NAME;
    } else {
        if (callingUid != SYSTEM_UID) {
            mAppOps.checkPackage(callingUid, installerPackageName);            // 安装者身份核验
        }
        ...  // 普通应用没有 INSTALL_PACKAGES 时，会强制走用户确认弹窗
    }
    ... // 创建 staging 目录、new PackageInstallerSession(...)、登记进 mSessions 并返回 sessionId
}

```

services/core/java/com/android/server/pm/PackageInstallerSession.java

```java
// 阶段二：commit（删减，源码约 :2182）
public void commit(@NonNull IntentSender statusReceiver, boolean forTransfer) {
    assertNotChild("commit");
    ...
    if (!markAsSealed(statusReceiver, forTransfer)) {   // 封印：此后 session 只读
        return;
    }
    if (isMultiPackage()) {
        synchronized (mLock) {
            ... // 子 session 全部 seal，任何一个失败整体失败
        }
    }
    ...
    dispatchSessionSealed();   // → 回调 PackageInstallerService → 进入 installStage
}

private void dispatchSessionSealed() {
    ...
    mCallback.onSessionSealedBlocking(this);   // IPS 里同步执行 mSettingsWriteRequest.runNow()
    // 封印状态必须先持久化，防止 seal 之后系统重启产生"半写"的 session
    dispatchStreamVerifyAndCommit();            // 异步：流式校验 → InstallingSession.installStage()
}

```

为什么拆成 session / 两阶段？ ① **原子性**：写与装分离，commit 之后目录内容不变（seal 后只读），校验失败直接销毁 staging 目录，系统里永远不会出现"装了一半的包"；
② **流式与大包**：几 GB 的 APK 可以分多次 `Session.write()` 传入，甚至由 DataLoader/Incremental 按需拉数据；
③ **多包事务**：ApkSplits、多 APK 集群安装共用一个 parent session，`commit()` 时把所有子 session 一起 seal，全成或全败；
④ **用户确认与 staged 安装**：commit 后可以停在"等用户点确认"、"等重启窗口（staged install，配合 OTA）"等状态，状态本身是可持久化的（`onSessionSealedBlocking` 里 `runNow()` 写 Settings）。

services/core/java/com/android/server/pm/InstallingSession.java

```java
// installStage：封印后由 PackageInstallerService/Session 驱动，进入 PMS 安装线程（删减）
public void installStage() {
    setTraceMethod("installStage").setTraceCookie(System.identityHashCode(this));
    Trace.asyncTraceBegin(TRACE_TAG_PACKAGE_MANAGER, "installStage", ...);
    mPm.mHandler.post(this::start);          // 异步切到 PMS 的 mHandler 串行执行
}

private void start() {
    InstallRequest installRequest = new InstallRequest(this);
    handleStartCopy(installRequest);          // 决定安装位置 / 空间不足先清缓存
    handleReturnCode(installRequest);         // → processPendingInstall → 校验阶段
}

private void handleStartCopy(InstallRequest request) {
    PackageInfoLite pkgLite = PackageManagerServiceUtils.getMinimalPackageInfo(...);
    if (!mOriginInfo.mStaged && pkgLite.recommendedInstallLocation
            == InstallLocationUtils.RECOMMEND_FAILED_INSUFFICIENT_STORAGE) {
        pkgLite.recommendedInstallLocation =
                mPm.freeCacheForInstallation(...);     // 空间不足：先删可清除缓存
    }
    mRet = overrideInstallLocation(...);      // 内部存储 / external 的最终裁决
}

private void processPendingInstall(InstallRequest installRequest) {
    if (mRet == PackageManager.INSTALL_SUCCEEDED) {
        mRet = copyApk(installRequest);        // staging 临时目录 → 最终安装路径
    }
    ...
    mPm.mHandler.post(() -> processInstallRequests(
            mRet == PackageManager.INSTALL_SUCCEEDED, ...));  // 交给 VerifyingSession
}

```

### 时序图①：createSession → write → commit → installStage

安装方 AppPackageInstallerPackageInstallerServiceInstallerSession / ISPMS阶段一 · writecreateSession(params)createSessionInternal（Binder）建 staging 目录 vmdl*.tmp，登记 mSessionssessionIdsession.write(apk, 0, len, fd)流式写 staging 目录，可分多次/断点阶段二 · commitcommit(statusReceiver)PackageInstallerSession.commit()markAsSealed：封印，目录只读onSessionSealedBlocking → Settings.runNow()（seal 状态落盘）installNonStaged → new InstallingSession → installStage()mPm.mHandler.post(start)handleStartCopy → copyApkstaging 目录 → /data/app/... 最终路径processInstallRequests→ new VerifyingSession().verifyStage()（下一章）StatusReceiver 回调：INSTALL_SUCCEEDED / 各种 INSTALL_FAILED_*注：需用户确认时 commit 后先停在「等待确认」状态（sendPendingUserActionIntent），staged install 则挂在 StagingManager，等重启窗口再继续。

图 1 · 两阶段提交：write 阶段只碰 staging 目录，commit 封印后才由 InstallingSession 搬运并进入校验

## 02 安装②：校验、扫描与 dexopt、packages.xml

搬运完成后，安装链进入"安检 + 注册"阶段。这一段的主角是两个：`VerifyingSession` 负责**校验**，`InstallPackageHelper` 负责**扫描注册与提交**。

services/core/java/com/android/server/pm/VerifyingSession.java

```java
// 校验入口：verifyStage() 把自己 post 到 PMS.mHandler（删减，源码约 :175 / :770 / :780）
public void verifyStage() {
    Trace.asyncTraceBegin(TRACE_TAG_PACKAGE_MANAGER, "queueVerify", ...);
    mPm.mHandler.post(this::start);
}

private void start() {
    ...
    handleStartVerify();
    handleReturnCode();                    // 校验齐了 → onVerificationComplete → install()
}

public void handleStartVerify() {
    PackageInfoLite pkgLite = PackageManagerServiceUtils.getMinimalPackageInfo(...);
    Pair<Integer, String> ret = mPm.verifyReplacingVersionCode(pkgLite, ...);
    ...
    if (!mOriginInfo.mExisting) {
        ...
        sendApkVerificationRequest(pkgLite);   // 广播给 verifier（PackageVerifier）
        if ((mInstallFlags & PackageManager.INSTALL_ENABLE_ROLLBACK) != 0) {
            sendEnableRollbackRequest();       // 请求 RollbackManager 备份旧版本
        }
    }
}

```

签名校验到底发生在哪？ APK 完整性 + 签名核验不是这个广播做的事。广播是给**可选的 verifier 应用**（比如企业 MDM、Play Protect）的准入窗口。真正的签名工作由 `android.util.apk.ApkSignatureVerifier` 在**解析阶段**完成：优先找 v3.1/v3 Signing Block（带 rotate/sdk 版本约束），退回 v2，最后才是 v1（JAR 签名）；扫描阶段的 `PackageManagerServiceUtils.verifySignatures` 再把新签名与已装版本（`PackageSetting.signatures`）比对，不一致直接 `INSTALL_FAILED_UPDATE_INCOMPATIBLE`。v2/v3 校验的是整个 APK 的摘要（含 zip 元数据），所以装完再改一个字节都会被拒。

校验通过后 `onVerificationComplete()` 调用 `install()`，最终落到安装五步曲：

services/core/java/com/android/server/pm/InstallPackageHelper.java

```java
// 安装五步曲（删减，源码约 :1017）
void installPackagesTraced(List<InstallRequest> requests) {
    Trace.traceBegin(TRACE_TAG_PACKAGE_MANAGER, "installPackages");
    ...
    try {
        if (prepareInstallPackages(requests)                       // ① 准备（ freezer 等）
                && scanInstallPackages(requests, createdAppId, versionInfos)) {  // ② 扫描解析
            List<ReconciledPackage> reconciledPackages =
                    reconcileInstallPackages(requests, versionInfos);  // ③ 调和：权限/签名/依赖核对
        if (renameAndUpdatePaths(requests)) {                 // ④ 定名：odex 里编码了路径，先改名再 dexopt
            if (commitInstallPackages(reconciledPackages)) {  // ⑤ 提交：注册 + dexopt + 数据目录
                success = true;
            }
        }
    }
    } finally {
        completeInstallProcess(requests, createdAppId, success);   // 发结果广播等收尾
        ...
    }
}

// 提交（删减，源码约 :1299 / :2761）
private boolean commitInstallPackages(List<ReconciledPackage> reconciledPackages) {
    try (PackageManagerTracedLock installLock = mPm.mInstallLock.acquireLock()) {
        synchronized (mPm.mLock) {
            commitPackagesLocked(reconciledPackages, ...);   // mPackages 注册 + Settings 记录
        }
        executePostCommitStepsLIF(reconciledPackages);       // dexopt + 数据目录
    }
    return true;
}

private void executePostCommitStepsLIF(List<ReconciledPackage> reconciledPackages) {
    for (ReconciledPackage reconciledPkg : reconciledPackages) {
        ...
        DexOptHelper.performDexoptIfNeeded(
                installRequest, mDexManager, mPm.mInstallLock.getRawLock());  // 触发 dex2oat
        mAppDataHelper.prepareAppDataAfterInstallLIF(pkg);   // installd 建数据目录
    }
}

```

dexopt（dex2oat）在哪一步 `DexOptHelper.performDexoptIfNeeded` → `PackageDexOptimizer.performDexOpt` → `dexOptPath`：按 `compilerFilter`（speed / speed-profile / verify …）调起 `dex2oat` 生成 `odex/vdex/art`。注意两点：① install 默认 filter 是 `speed-profile`——先只有校验 + 索引，等 profile 攒够再全量编译；② `renameAndUpdatePaths` 特意排在 dexopt *之前*，因为 art 会把最终路径编码进 odex/vdex 文件头。

注册进内存后，持久化的动作由 `Settings` 完成——这就是所有"装机清单"的来源：

services/core/java/com/android/server/pm/Settings.java

```java
// packages.xml 的写入（删减，源码约 :717 / :2802）
mSettingsFilename = new File(mSystemDir, "packages.xml");              // /data/system/packages.xml
mSettingsReserveCopyFilename = new File(mSystemDir, "packages.xml.reservecopy");

void writeLPr(@NonNull Computer computer, boolean sync) {
    invalidatePackageCache();
    ...
    try (ResilientAtomicFile atomicFile = getSettingsFile()) {
        FileOutputStream str = null;
        try {
            str = atomicFile.startWrite();     // ResilientAtomicFile：先写副本再原子替换
            ... // 每个包：签名、权限授予、enabled 状态、user 状态、keyset 等全量落盘
        }
    }
}

```

安装链与开机链共用同一套扫描代码：系统开机时 `InitAppsHelper` 按分区顺序扫全部预置 APK，走的就是安装链第②步的 `scanPackageTraced`：

services/core/java/com/android/server/pm/InitAppsHelper.java

```java
// 开机扫描（删减，源码约 :325 / :368）
for (int i = 0, size = mDirsToScanAsSystem.size(); i < size; i++) {
    final ScanPartition partition = mDirsToScanAsSystem.get(i);
    if (partition.getOverlayFolder() != null) {          // ① 各分区的 overlay/ 目录
        scanDirTracedLI(partition.getOverlayFolder(), ..., partition.apexInfo);
    }
}
scanDirTracedLI(frameworkDir, mSystemParseFlags,
        mSystemScanFlags | SCAN_NO_DEX | SCAN_AS_PRIVILEGED, packageParser, ...);
        // ② /system/framework：framework-res.apk 必须最先，否则直接抛 IllegalStateException
for (...) {
    if (partition.getPrivAppFolder() != null) {          // ③ priv-app
        scanDirTracedLI(partition.getPrivAppFolder(),
                mSystemParseFlags, mSystemScanFlags | SCAN_AS_PRIVILEGED | partition.scanFlag, ...);
    }
    scanDirTracedLI(partition.getAppFolder(), ...);        // ④ 普通系统 app
}

private void scanDirTracedLI(File scanDir, int parseFlags, int scanFlags, ...) {
    Trace.traceBegin(TRACE_TAG_PACKAGE_MANAGER, "scanDir [" + scanDir.getAbsolutePath() + "]");
    try {
        mInstallPackageHelper.installPackagesFromDir(scanDir, parseFlags,
                scanFlags, packageParser, executorService, apexInfo);   // 并行解析目录下所有 APK
    } finally {
        Trace.traceEnd(TRACE_TAG_PACKAGE_MANAGER);
    }
}

```

### 时序图②：verify → scan → reconcile → dexopt → Settings

<div class="dg-card dg-seq">
<ol class="dg-steps">
<li><span class="dg-num">01</span><div class="dg-text">prepare</div></li>
<li><span class="dg-num">02</span><div class="dg-text">scan（scanPackageTraced 解析 manifest/signature）</div></li>
<li><span class="dg-num">03</span><div class="dg-text">reconcile（权限/签名/共享库核对）</div></li>
<li><span class="dg-num">04</span><div class="dg-text">renameAndUpdatePathscommitPackagesLocked：注册进 mPackagesSettings.writeLPr → packages.xml 原子写（先副本后替换）executePostCommitStepsLIF → DexOptHelper.performDexoptIfNeededperformDexOpt → dexOptPathfork dex2oat按 compilerFilter 生成 odex/vdexprepareAppDataAfterInstallLIF → 建目录、CE/DE 加密目录createdAppId / 数据目录就绪completeInstallProcess → handlePackagePostInstall发 ACTION_PACKAGE_ADDED/REPLACED 广播、通知 Launchersession.</div></li>
</ol></div>
dispatchSessionFinished(INSTALL_SUCCEEDED)扫描这一步与开机共用：InitAppsHelper.scanDirTracedLI 同样会走到 scanPackageTraced，只是 parseFlags/scanFlags 不同（SCAN_AS_SYSTEM / SCAN_AS_PRIVILEGED / SCAN_NO_DEX …）。

图 2 · 校验到提交：verifier 广播是"准入窗口"，签名/权限核对在 scan/reconcile，dexopt 与数据目录在 post-commit

## 03 资源①：ResourcesManager、ApkAssets 与"跨进程共享"

进入下半场。每个进程里 `Resources` 体系的总管家是 `ResourcesManager`——注意它是**每个进程各一个**的单例（system_server 里也有一个，管理的是 system 自身的资源）：

core/java/android/app/ResourcesManager.java

```java
// 每进程单例（删减，源码约 :81 / :406）
private static volatile ResourcesManager sResourcesManager;

@UnsupportedAppUsage
public static ResourcesManager getInstance() {
    var rm = sResourcesManager;
    if (rm == null) {
        synchronized (ResourcesManager.class) {
            rm = sResourcesManager;
            if (rm == null) {
                sResourcesManager = rm = new ResourcesManager();
            }
        }
    }
    return rm;
}

// ResourcesImpl 的创建与缓存（删减，源码约 :796 / :820）
private ResourcesImpl createResourcesImpl(@NonNull ResourcesKey key,
        @Nullable ApkAssetsSupplier apkSupplier) {
    final AssetManager assets = createAssetManager(key, apkSupplier);  // 挂载 ApkAssets
    ...
    final Configuration config = generateConfig(key);
    final DisplayMetrics displayMetrics = getDisplayMetrics(generateDisplayId(key), daj);
    final ResourcesImpl impl = new ResourcesImpl(assets, displayMetrics, config, daj, true);
    return impl;
}

// 相同 key 直接复用缓存（删减）
private ResourcesImpl findResourcesImplForKeyLocked(@NonNull ResourcesKey key) {
    WeakReference<ResourcesImpl> weakImplRef = mResourceImpls.get(key);
    ResourcesImpl impl = weakImplRef != null ? weakImplRef.get() : null;
    if (impl != null && impl.getAssets().isUpToDate()) {   // 缓存有效才复用
        return impl;
    }
    return null;
}

```

`ResourcesKey`（resDir + splitDirs + overlayDirs + libDirs + 配置）相同的多个 `Resources` 对象共享同一个 `ResourcesImpl`；`ApkAssets` 又在 `ResourcesManager` 范围内做进程级缓存：

core/java/android/app/ResourcesManager.java · loadApkAssets

```java
// ApkAssets 进程级缓存（删减，源码约 :590）
public @NonNull ApkAssets loadApkAssets(@NonNull final ApkKey key) throws IOException {
    ApkAssets apkAssets;
    // ① 先查 mCachedApkAssets：同一路径只 open 一次 native 资源
    synchronized (mCachedApkAssets) {
        apkAssetsRef = mCachedApkAssets.get(key);
        .
..
    }
    int flags = 0;
    if (key.sharedLib) { flags |= ApkAssets.PROPERTY_DYNAMIC; }
    if (key.overlay) {
        // ② overlay（RRO）要经过 idmap2 预翻译：overlay 的 resId → 目标包 resId 映射表
        apkAssets = ApkAssets.loadOverlayFromPath(overlayPathToIdmapPath(key.path), flags);
    } else {
        apkAssets = ApkAssets.loadFromPath(key.path, flags);   // 普通 APK：mmap 打开
    }
    synchronized (mCachedApkAssets) {
        mCachedApkAssets.put(key, new WeakReference<>(apkAssets));
    }
    return apkAssets;
}

```

"Resources 跨进程共享"到底共享什么？ 严格说 **Resources / ResourcesImpl 对象从不跨进程**。共享的是三层更底下的东西：
① **zygote 预加载**：zygote 启动时就把 `framework-res.apk`（含系统主题属性、动画、drawable）的 ApkAssets 加载进地址空间，fork 出来的所有 App/system_server 天然带着它，且 `AssetManager` 的系统 cookie 槽位（`sSystemApkAssets`）一致；
② **mmap 的文件本身**：resources.arsc 与部分资源文件是文件映射，多进程映射同一物理页，各进程的 `AssetManager2` 只是持有不同的指针/偏移——这是"共享"的实质；
③ **同一进程内复用**：`ResourcesKey` 相同的 Activity/Service 拿到同一个 ResourcesImpl，同路径 APK 的 ApkAssets 也全局只加载一次。
所以换肤框架能"整进程生效"，而跨进程改资源（比如改 system_server 的）是做不到的——进程间只有文件这一层是共享的。

### 时序图③：一次资源查找的全链路

App 代码ResourcesResourcesImplAssetManagerJNIAssetManager2getString / getValue / getIdentifiergetValue(id, outValue, resolveRefs)getResourceValue(resId, densityDpi, outValue)nativeGetResourceValue(ptr, resId, ...)GetResource(resId, may_be_bag=false, density)FindEntry：拆 pkgId/typeId/entryId逐个 ApkAssets(cookie) 找类型表配置匹配选出最优 entry（含 overlay）命中：返回 cookie + Res_value（type/data）resolve_references=true 时递归 ResolveReferencecookie + valueCopyValue 填充 Java TypedValueTYPE_STRING：outValue.string =getPooledStringForCookie(cookie, data)（arsc 字符串池）found = trueoutValue 回到 App同进程重复查找同一 id：Java 层无缓存，但 native 的 ApkAssets/字符串池是常驻 mmap，多数场景等价于几次数组下标 + 配置比较；真正贵的是"名字→id"（getIdentifier）。

图 3 · Resources → ResourcesImpl → AssetManager → JNI → AssetManager2：Java 侧只是薄封装，匹配逻辑全在 native

## 04 资源②：resources.arsc 查找、overlay 换肤与 getIdentifier

### 4.1 Java 侧最后一段：AssetManager.getResourceValue

core/java/android/content/res/AssetManager.java · ResourcesImpl.java

```java
// Resources.getValue 只是一跳（源码约 :1459）
public void getValue(@AnyRes int id, TypedValue outValue, boolean resolveRefs)
        throws NotFoundException {
    mResourcesImpl.getValue(id, outValue, resolveRefs);
}

// ResourcesImpl（源码约 :279）
void getValue(@AnyRes int id, TypedValue outValue, boolean resolveRefs) {
    boolean found = mAssets.getResourceValue(id, 0, outValue, resolveRefs);
    if (found) { return; }
    throw new NotFoundException(...);
}

// AssetManager（删减）
boolean getResourceValue(@AnyRes int resId, int densityDpi,
        @NonNull TypedValue outValue, boolean resolveRefs) {
    synchronized (this) {
        ensureValidLocked();
        final int cookie = nativeGetResourceValue(      // ↓ 直接进 native
                mObject, resId, (short) densityDpi, outValue, resolveRefs);
        if (cookie <= 0) { return false; }
        ...
        if (outValue.type == TypedValue.TYPE_STRING) {
            if ((outValue.string = getPooledStringForCookie(cookie, outValue.data)) == null) {
                return false;                          // 字符串按 cookie+下标从 arsc 字符串池取
            }
        }
        return true;
    }
}

```

### 4.2 native 侧：AssetManager2.GetResource / FindEntry

native 入口在 base 仓库的 JNI 文件里（`libs/androidfw/AssetManager2.cpp` 位于 frameworks/native 仓库）：

frameworks/base/core/jni/android_util_AssetManager.cpp（base 仓库内）

```cpp
// JNI 入口（源码约 :688）
static jint NativeGetResourceValue(JNIEnv* env, jclass, jlong ptr, jint resid,
                                   jshort density, jobject typed_value,
                                   jboolean resolve_references) {
  auto assetmanager = LockAndStartAssetManager(ptr);     // 守卫锁 + tracing 起点
  ResourceTimer _timer(ResourceTimer::Counter::GetResourceValue);

  auto value = assetmanager->GetResource(static_cast<uint32_t>(resid), false /*may_be_bag*/,
                                           static_cast<uint16_t>(density));
  if (!value.has_value()) {
    return ApkAssetsCookieToJavaCookie(kInvalidCookie);   // 0 → Java 侧 NotFoundException
  }

  if (resolve_references) {
    auto result = assetmanager->ResolveReference(value.value());  // ?attr/引用 链式解析
    if (!result.has_value()) { return ApkAssetsCookieToJavaCookie(kInvalidCookie); }
  }
  return CopyValue(env, *value, typed_value);            // 填 TypedValue：type/data/cookie
}

```

`GetResource` 内部（AssetManager2.cpp）：**把 resId 拆成 packageId / typeId / entryId** → 遍历 `apk_assets_`（cookie 顺序，framework-res 最先、App 包在后、overlay 最后按 idmap 映射参与匹配）→ 在每个包的 `ResTable_type` 里用 entryId 取 entry 偏移 → 对所有候选 entry 做**配置匹配**（locale/密度/夜间模式…按 `ResTable_config` 的优先级规则打分选最优）→ 返回 `SelectedValue{cookie, Res_value, config}`。`TYPE_STRING` 的 `data` 是字符串池下标，回 Java 后按 cookie 定位到对应 ApkAssets 的字符串池取 `CharSequence`。

overlay（RRO）与运行时换肤的关系 **RRO（Runtime Resource Overlay）**是系统级"包覆盖包"：一个 overlay APK 声明 `<overlay target=... />`，系统用 `idmap2` 生成"overlay resId → target resId"映射表；`ResourcesManager.loadApkAssets` 对 overlay 调 `ApkAssets.loadOverlayFromPath(overlayPathToIdmapPath(...))`，于是 FindEntry 时 overlay 的值能"顶替"目标包同 id 的默认值。它就是原生的**运行时换肤机制**：`cmd overlay enable/disable` 即时生效（触发 AssetsProvider 重载 + onConfigurationChanged）。第三方 App 内换肤没有 RRO 权限，所以流行的方案是：① 多套资源目录（values-night）＋ recreate；② 自己 new `AssetManager` 旧 API `addAssetPath` 加皮肤包（现已废弃，改 `ResourcesProvider`/loadFromPath）；③ 拦截 LayoutLayoutInflater 换 View。RRO 与它们的分界：RRO 是**系统按包为单位替换**，应用内方案是**App 自己造 Resources 对象**。

### 4.3 getIdentifier 慢在哪

core/java/android/content/res/ResourcesImpl.java

```java
// 名字 → id（删减，源码约 :2845 附近）
int getIdentifier(String name, String defType, String defPackage) {
    if (name == null) { throw new NullPointerException("name is null"); }
    if (isIntLike(name)) {
        try { return Integer.parseInt(name); } catch (Exception e) { // 纯数字直接当 id }
    }
    return mAssets.getResourceIdentifier(name, defType, defPackage);   // 每次 native 查表
}
```

慢在 native 的 `AssetManager2.GetResourceId`：正常查找是 **int → entry**（数组下标直达），而 `getIdentifier` 是 **name → id** 的反向查询——把 "type/name" 字符串与字符串池里的条目**逐个比较**（每个包、每种类型都要试，overlay/共享库还会放大倍数），且**无任何缓存**、结果也不该缓存（overlay 更新会变）。所以：编译期已知的一律用 `R.x.y`；必须动态映射时自己用 `Map<String,Integer>` 缓存结果，或反射拿 `R$string` 的常量表（但混淆后字段名不可靠，注意 proguard keep）。

## 05 关键问答（面试高频）

Q1 · 安装为什么拆成 Session/两阶段（write → commit），直接 copy+scan 不行吗？

原子性与事务性。write 阶段只碰 `vmdl*.tmp` staging 目录，随便中断；`commit()` 里 `markAsSealed` 后目录只读、seal 状态先同步落盘（`onSessionSealedBlocking → runNow()`），之后校验失败整个目录销毁，不会污染 `/data/app`。另外 session 模型统一承载了：流式写入/DataLoader、多 APK 事务（parent+child 全 seal）、用户确认等待、staged install（等重启窗口）、迁移与继承（MODE_INHERIT_EXISTING）这些"装一次可能停好几个状态点"的场景——同步 copy+scan 无法表达中间状态。

Q2 · 签名校验在安装链路的哪一步？v2/v3 的区别？

解析阶段由 `ApkSignatureVerifier` 提取（优先 v3.1/v3 Signing Block，回退 v2、v1），scan/reconcile 阶段用 `PackageManagerServiceUtils.verifySignatures` 与已装 `PackageSetting` 比对；`VerifyingSession.sendApkVerificationRequest` 的广播只是给 verifier 应用（MDM 等）的准入窗口。区别：v1 只校验 JAR 条目（META-INF 可被加文件）；v2 校验整个 APK 摘要（覆盖 zip 元数据，不能改一个字节）；v3 在 v2 基础上加了**密钥轮换**证明链（old→new 证书链 + sdk 版本约束），v3.1 支持指定最小生效 sdk 版本。系统 11+ 对 targetSdk 30+ 强制要求 v2+。

Q3 · overlay（RRO）与运行时换肤是什么关系？

RRO 是 Android 原生的运行时换肤：overlay 包经 `idmap2` 生成 resId 映射，`ResourcesManager.loadApkAssets` 用 `ApkAssets.loadOverlayFromPath(idmapPath)` 挂载，FindEntry 配置匹配时按 cookie 顺序让 overlay 值覆盖目标包；`cmd overlay enable/disable` 即时切换，系统应用换肤（主题商店）就是这么做的。应用内换肤（无 RRO 权限）只能自己造资源环境：废弃的 `addAssetPath`、新 API `ResourcesProvider + loadEmptyOverrides`，或 values-night + recreate。一句话：RRO 以"包"为单位由系统替换，应用内方案以"进程"为单位自己替换。

Q4 · Resources 为什么能跨进程共享？共享的到底是什么？

Resources/Impl 对象不跨进程。共享的是：① zygote 预加载的 framework-res ApkAssets（fork 继承，所有进程系统资源 cookie 一致）；② mmap 的 APK/arsc 物理页——各进程 AssetManager2 只是持有映射，读的是同一份内存；③ 同进程内 ResourcesManager 按 ResourcesKey 复用 ResourcesImpl、按路径复用 ApkAssets。推论：跨进程"共享"只有只读文件层成立；谁也不能改另一个进程已经 mmap 的资源内容，overlay 更新靠的是 native 侧 `isUpToDate` 检测重建。

Q5 · getIdentifier 到底慢在哪？如何优化？

正常查找是 id→entry（packageId/typeId/entryId 三次下标直达），getIdentifier 是 name→id 反向查：native `GetResourceId` 拿 "type/name" 字符串跟每个 ApkAssets 的类型/条目字符串池**逐个 strcmp**，overlay 和共享库会成倍放大，而且没有结果缓存（overlay 更新会导致结果变化，系统不敢缓存）。优化：编译期能确定的用 R 常量；动态场景自己 HashMap 缓存 name→id；批量场景一次性反射 `R$string.class.getFields()` 建表（注意混淆 keep）。

Q6 · dexopt 什么时候发生？为什么 install 时可能不编译全部方法？

时机：开机（对系统包/preloads）、安装后 post-commit（`DexOptHelper.performDexoptIfNeeded` → `PackageDexOptimizer.performDexOpt` → `dexOptPath` fork dex2oat）、后台 `bg-dexopt-service`（IdleService 攒 profile 后重编译）。install 默认 filter 是 `speed-profile`：新装包没有 profile，只做校验+建立索引（快），后台等用户用出热点方法后按 profile 编译——省电省空间，这就是"刚装的卡一下、用一会儿变快"的原因。注意 `renameAndUpdatePaths` 排在 dexopt 前，因为 art 会把最终路径编码进 odex/vdex。

Q7 · packages.xml 是什么？能不能删？

PMS 的持久化状态库（`/data/system/packages.xml`，由 `Settings.writeLPr` 用 ResilientAtomicFile 原子写 + .reservecopy 副本）：每包的签名、权限授予、enabled/disabled、各 user 安装状态、keyset、共享库版本等。开机时 PMS 先读它恢复"状态"，再扫分区补"包体"。**不能随手删**：删了等于系统失忆——所有运行时授权、disabled 状态丢失，部分应用因签名记录消失触发 `INSTALL_FAILED_UPDATE_INCOMPATIBLE`；真正的修复手段是 `pm Path` 排查或恢复 .reservecopy，而不是删库。

Q8 · 为什么 dumpsys package 里一个包有两份路径（codePath / resourcePath）？split APK 在资源链里怎么挂？

`codePath` 是基包目录，resourcePath 由 `AndroidPackage` 的 baseApkPath + splitCodePaths 组成。App 进程启动时 `LoadedApk` 把 base + split 全部放进 `ResourcesKey.mSplitDirs`，ResourcesManager 逐个 `loadApkAssets` 挂到同一个 AssetManager——cookie 顺序是 base 最先、split 按序、overlay 最后，所以 split 里的同名资源天然覆盖 base（App Bundle 按语言/密度分发资源的机制就建立在 cookie 顺序上）。

## 06 调试与源码索引

### 常用命令

| 命令                                                                                               | 用途                                       |
|--------------------------------------------------------------------------------------------------|------------------------------------------|
| `adb shell pm list packages -f -3`                                                               | 列出第三方包及 APK 路径（-s 系统包）                   |
| `adb shell pm path com.example.app`                                                              | 查看某包 base/split APK 的实际安装路径              |
| `adb shell dumpsys package com.example.app`                                                      | 某包完整状态：签名、权限授予、versionCode、各 user 状态     |
| `adb shell pm install-create / install-write / install-commit`                                   | 手工走一遍两阶段安装，观察 session 状态流转               |
| `adb shell cmd overlay list [--user 0]`                                                          | 列出 RRO overlay 及启用状态（isStatic/isMutable） |
| `adb shell cmd overlay enable com.example.overlay`                                               | 运行时启停 overlay，验证换肤链路                     |
| `adb shell dumpsys package dexopt` / `adb shell cmd package compile -m speed -f com.example.app` | 查看/手动触发 dexopt，验证 compiler filter        |
| `aapt2 dump badging app.apk` / `aapt2 dump resources app.apk`                                    | 离线查看 manifest 与 arsc：resId、entry 名、各配置值  |
| `adb logcat -s PackageManagerDump PackageManager`                                                | 安装/扫描阶段的关键日志（scan 结果、失败原因）               |

### 源码索引（本笔记引用的文件）

| 文件                                                                                          | 看点                                                                                                                    |
|---------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| `frameworks/base/core/java/android/content/pm/PackageInstaller.java`                        | 客户端门面：createSession(:817)、Session.write(:1627)、commit(:1986)                                                          |
| `.../server/pm/PackageInstallerService.java`                                                | createSessionInternal(:675)、onSessionSealedBlocking(:2357)                                                            |
| `.../server/pm/PackageInstallerSession.java`                                                | commit(:2182)、markAsSealed、installNonStaged(:3170)、onVerificationComplete                                             |
| `.../server/pm/InstallingSession.java`                                                      | installStage(:446)、handleStartCopy、copyApk/processPendingInstall                                                      |
| `.../server/pm/VerifyingSession.java`                                                       | handleStartVerify(:175)、sendApkVerificationRequest、verifyStage(:780)                                                  |
| `.../server/pm/InstallPackageHelper.java`                                                   | installPackagesTraced(:1017)、scanInstallPackages(:1207)、commitInstallPackages(:1299)、executePostCommitStepsLIF(:2761) |
| `.../server/pm/InitAppsHelper.java`                                                         | 开机扫描顺序：overlay → framework → priv-app → app；scanDirTracedLI(:368)                                                     |
| `.../server/pm/Settings.java`                                                               | packages.xml 路径(:717)、writeLPr(:2802)                                                                                 |
| `.../server/pm/PackageDexOptimizer.java`                                                    | performDexOpt(:219)、dexOptPath(:466)、dex2oat 调用与 metrics                                                              |
| `.../content/pm/parsing/ApkLite.java`、`FrameworkParsingPackageUtils.java`                   | 轻量解析（getApkLite/签名提取），替代废弃的 PackageParser 部分职责                                                                        |
| `core/java/android/app/ResourcesManager.java`                                               | 单例(:406)、loadApkAssets(:590，overlay→idmap)、createResourcesImpl(:796)、findResourcesImplForKeyLocked                    |
| `core/java/android/content/res/Resources.java` / `ResourcesImpl.java` / `AssetManager.java` | getValue(:1459)/(:279)、getIdentifier、getResourceValue、setApkAssets/addAssetPath(已废弃)                                  |
| `core/jni/android_util_AssetManager.cpp`                                                    | NativeGetResourceValue(:688)：GetResource → ResolveReference → CopyValue                                               |
| `frameworks/native/libs/androidfw/AssetManager2.{h,cpp}`                                    | FindEntry/GetResource/ResolveReference、ApkAssets cookie、配置匹配（cs.android.com 可查）                                       |

## 07 一页速查

| 想搞清楚…          | 入口函数                                                 | 文件                                                            |
|----------------|------------------------------------------------------|---------------------------------------------------------------|
| 会话怎么创建         | `createSessionInternal()`                            | PackageInstallerService.java:675                              |
| 两阶段的"第二阶段"     | `commit()` → `markAsSealed()`                        | PackageInstallerSession.java:2182                             |
| 谁在搬运 APK       | `installStage()` → `handleStartCopy/copyApk`         | InstallingSession.java:446                                    |
| 校验/verifier 广播 | `handleStartVerify()`                                | VerifyingSession.java:175                                     |
| 安装五步曲          | `installPackagesTraced()`                            | InstallPackageHelper.java:1017                                |
| 开机扫 /system    | `scanDirTracedLI()`                                  | InitAppsHelper.java:368                                       |
| dexopt 触发      | `executePostCommitStepsLIF()` → `dexOptPath()`       | InstallPackageHelper.java:2761 / PackageDexOptimizer.java:466 |
| 装机清单落盘         | `writeLPr()`                                         | Settings.java:2802                                            |
| 资源管家           | `ResourcesManager.getInstance()` / `loadApkAssets()` | ResourcesManager.java:406 / :590                              |
| 查找的 native 入口  | `NativeGetResourceValue()` → `GetResource()`         | android_util_AssetManager.cpp:688 → AssetManager2.cpp         |
| 名字反查 id        | `getIdentifier()` → `getResourceIdentifier`          | ResourcesImpl.java（无缓存，strcmp 反查）                             |

走读结论 ① 安装链的骨架是**"会话状态机 + 五步曲"**：session（write/commit 分离）→ InstallingSession（搬运）→ VerifyingSession（安检）→ InstallPackageHelper（prepare/scan/reconcile/rename/commit）→ Settings 落盘；名字全变了，但"暂存-校验-注册-优化-持久化"的次序与老版本完全同构。
② 资源链的骨架是**"三个缓存层 + 一次 native 匹配"**：ResourcesManager 缓存 ApkAssets（进程级）与 ResourcesImpl（key 级），AssetManager2 在 mmap 的 arsc 上做 package→type→entry 三级下标 + 配置匹配；Java 层都是薄封装。
③ 两条链在三个点上咬合：framework-res 是开机扫描的第一个产物、安装时的 split/overlay 决定 ApkAssets 挂载列表、packages.xml 里的签名/权限决定一个包"是谁"。把这三个交点记住，PMS 与资源体系的面试题基本都能落到源码级答案。

参考镜像：aosp-mirror/platform_frameworks_base（main 分支，GitHub 镜像）· native AssetManager2 位于 platform/frameworks/native 仓库（libs/androidfw），建议配合 cs.android.com 交叉对照 · 行号为 2026-11 快照，随主干演进会漂移。
{% endraw %}
