---
title: "通知与 SystemUI 源码走读"
date: 2026-12-23 08:18:00 +0800
layout: post
toc: true
description: "NotificationManager.notify → NMS.enqueue → 渠道/重要性 → buzzBeepBlink → SystemUI 状态栏 · 基于 AOSP…"
categories: [Framework]
tags: [Knowledge, Android, Framework]
permalink: /kb/framework/17-notification-systemui-study-notes/
---
{% raw %}

# 通知与 SystemUI 源码走读

NotificationManager.notify → NMS.enqueue → 渠道/重要性 → buzzBeepBlink → SystemUI 状态栏　·　基于 AOSP `main` 分支（2026-11 快照，经 aosp-mirror GitHub 镜像取证），代码有删减；WebFetch 截断处不注行号

相对老资料（Android 8/9 时代博客）的主要修正（main 分支现状） ① **老的 `IStatusBar.addNotification()` 链路已不存在**：通知本体不再经 `StatusBarManagerService → CommandQueue` 下发，而是 NMS 直接回调 SystemUI 以系统 listener 身份注册的 `NotificationListener`（走 `INotificationListener`）。`CommandQueue`（`IStatusBar.Stub`）现在只承载 disable、展开面板、icon、Toast 等约 80 条指令类消息。
② `buzzBeepBlink` 已从 `NotificationManagerService` 内部方法演进为独立类 `NotificationAttentionHelper` 的方法 `buzzBeepBlinkLocked(record, signals)`，NMS 中持有为 `mAttentionHelper`。
③ 渠道持久化不在 system/settings，而在 NMS 自己的 `mPolicyFile`（`/data/system/notification_policy.xml`），由 `PreferencesHelper`（历史名 `RankingHelper`）读写，`XML_VERSION = 4`。
④ main 分支 enqueue 内部经历了 Coordinator 类重构，方法名与 Android 12 及之前不同，本笔记按**行为**走读并标注已证实的方法名。

## 00 全链路鸟瞰

一句话概括：**App 调 `NotificationManager.notify()`，经一次 Binder（oneway）把通知塞进 system_server 里的 NotificationManagerService（NMS）；NMS 做准入判定（渠道、开关、限流、DND）、ranker 打重要性、播放"蜂鸣+振动+呼吸灯"三连，然后把结果推给 SystemUI 进程；SystemUI 的 NotifPipeline 决定它是上状态栏、弹横幅（Heads-Up）还是只挂角标。**

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">App 进程NotificationManagersystem_serverNotificationManagerService + StatusBarManagerServiceSystemUI 进程NotificationListener</div>
<div class="dg-down">↓</div>
<div class="dg-node">NotifPipelinenotify()</div>
<div class="dg-down">↓</div>
<div class="dg-node">enqueueNotificationWithTag()【Binder oneway】WorkerHandler 上执行：准入判定：开关/渠道/限流ranker 线程：assistant 调整NotificationRecord 排序buzzBeepBlinkLocked()INotificationListener.onNotificationPosted()SystemUI 主线程：NotifPipeline 构建/排序HeadsUpCoordinator 判定横幅 / 面板 / 角标IStatusBar 指令：disable / animateExpandNotificationsPanel / showToast …（经 StatusBarManagerService.mBar</div>
<div class="dg-down">↓</div>
<div class="dg-node">CommandQueue；通知本体不走此链）用户点击</div>
<div class="dg-down">↓</div>
<div class="dg-node">IStatusBarService.onNotificationClick()</div>
<div class="dg-down">↓</div>
<div class="dg-node">NMS mNotificationDelegate蓝=App 请求 · 橙=system_server 内部/指令 · 绿=通知下发 · 红=用户操作回传</div>
</div>
</div>

图 1 · 通知跨进程全链路时序：notify 一次 Binder 进 NMS，NMS 在自己的 Handler 上判定/排序/提醒，再经 NotificationListener 下发 SystemUI

## 01 架构总览：App / system_server / SystemUI 三个进程

| 角色                                       | 所在进程                                         | 职责                                                                                                     |
|------------------------------------------|----------------------------------------------|--------------------------------------------------------------------------------------------------------|
| `NotificationManager`                    | 调用方 App 进程                                   | SDK 门面：`notify()` 做参数修补（`fixNotification`）与客户端节流，然后 Binder 调 NMS                                       |
| `NotificationManagerService`（NMS）        | **system_server**（Binder 名 `"notification"`） | 唯一真相源：渠道/重要性持久化、准入判定、排序、声音振动灯、归档、通知监听器与 assistant 管理                                                   |
| `StatusBarManagerService`                | system_server                                | 状态栏的服务端：注册 SystemUI 回传的 `IStatusBar`（`mBar`），暴露 `IStatusBarService`，并持有 NMS 注入的 `NotificationDelegate` |
| `NotificationListener` / `NotifPipeline` | **SystemUI 进程**                              | 以系统通知监听器身份收 `onNotificationPosted`，走管线决定横幅/面板/角标                                                       |
| `CommandQueue`                           | SystemUI 进程                                  | `IStatusBar.Stub` 实现：把 Binder 线程来的指令 post 到主线程并合并幂等消息                                                  |

### 1.1 SystemUI 是一个"常驻的普通 APK"

易混点SystemUI **不是 system_server 里的一段代码**。它是一个 uid 为 `android.uid.system`（uid 1000）的独立 APK 进程，签名是平台签名，由 SystemServer 启动：

```java
// SystemUI 启动链（startSystemUi 因 SystemServer.java 超万行被 WebFetch 截断，机制未变）
SystemServer.startOtherServices()
  └─ startSystemUi(context, windowManagerService)
       └─ context.startServiceAsUser(
            new Intent().setComponent(new ComponentName(
                "com.android.systemui", "com.android.systemui.SystemUIService")),
            UserHandle.SYSTEM);          // uid 1000 的独立进程

// SystemUIService.onCreate()（已逐行取证）：
public void onCreate() {
    super.onCreate();
    ((SystemUIApplication) getApplication()).startSystemUserServicesIfNeeded();  // 拉起所有 CoreStartable
    mLogBufferFreezer.attach(mBroadcastDispatcher);
    ...
    startServiceAsUser(new Intent(getApplicationContext(), SystemUIAuxiliaryDumpService.class), UserHandle.SYSTEM);
}

```

- `SystemServer.startOtherServices()` 末段调用 `startSystemUi()`，内容是 `startServiceAsUser` 拉起 `com.android.systemui/.SystemUIService`（UserHandle.SYSTEM）。该文件超万行、本次 WebFetch 被截断未逐行复核行号，但该机制在 main 分支未变。
- `SystemUIService.onCreate()`（已逐行取证）核心一行：`((SystemUIApplication) getApplication()).startSystemUserServicesIfNeeded()` —— 遍历 Dagger 图里所有 `CoreStartable`，逐个 `start()`。
- `CentralSurfaces`（旧 `StatusBar` 的继任接口）就是其中一个 `CoreStartable`：`public interface CentralSurfaces extends Dumpable, LifecycleOwner, CoreStartable`，负责状态栏、通知面板、Keyguard 相关表面。

为什么 SystemUI 必须独立进程？ ① 它直接做 Window/View 渲染和动画，崩了不能拖死 system_server（SystemServer 崩溃会触发整机重启）；② 它需要独立的应用组件模型（Service/Activity/Receiver + APK 资源与主题），system_server 里没有这套东西；③ uid 1000 + 平台签名给它足够特权（`STATUS_BAR_SERVICE` 权限、直接 Binder 回注册），又保留可更新边界。

### 1.2 两条跨进程通道

| 通道      | 接口                                                                                   | 方向                   | 承载内容                                                  |
|---------|--------------------------------------------------------------------------------------|----------------------|-------------------------------------------------------|
| 通知数据通道  | `INotificationManager` / `INotificationListener`                                     | App→NMS、NMS→SystemUI | 通知本体（`StatusBarNotification`）与 `RankingMap`           |
| 状态栏指令通道 | `IStatusBarService`（服务端 `StatusBarManagerService`）+ `IStatusBar`（服务端 `CommandQueue`） | 双向                   | disable 标志、面板展开/收起、icon、Toast、biometric 等（**不含通知本体**） |

## 02 NotificationManager.notify 源码走读

frameworks/base/core/java/android/app/NotificationManager.java

`notify()` 一层层只是转发，真正干活的是 `notifyAsUser()`：

```java
// notify(int, Notification) → notify(String, int, Notification) → notifyAsUser(...)
public void notify(String tag, int id, Notification notification) {
    notifyAsUser(tag, id, notification, mContext.getUser());
}

public void notifyAsUser(String tag, int id, Notification notification, UserHandle user) {
    // main 分支新增：客户端预节流（flags.nmBinderPerfThrottleNotify 时按
    // MAX_NOTIFICATION_ENQUEUE_RATE = 5f 限频），以及系统保留渠道 id 的丢弃判定
    if (discardNotify(tag, id, notification)) return;

    INotificationManager service = service();  // ServiceManager.getService("notification")
    service.enqueueNotificationWithTag(pkg, mContext.getOpPackageName(), tag, id,
            fixNotification(notification), user.getIdentifier());   // 一次 Binder 调用，异常 rethrowFromSystemServer()
}

```

### 2.1 fixNotification：客户端最后一道修补

- **补全上下文字段**（`when`、`contentIntent` 的 creator 等），canonical 化 sound URI。
- **修复 legacy small icon**；`targetSdk > LOLLIPOP_MR1` 时**必须有 `smallIcon`** ，否则抛 `IllegalArgumentException`。
- `reduceImageSizes()`：按系统配置压缩 LargeIcon / BigPicture，防止单条通知塞几 MB 图把 Binder 缓冲区打爆。

### 2.2 notifyAsPackage：代发通道

```java
// 一个包替另一个包发通知（已取证）：
public void notifyAsPackage(String targetPackage, String tag, int id, Notification notification) {
    service().enqueueNotificationWithTag(targetPackage, sender, tag, id,
            fixNotification(notification), mContext.getUser().getIdentifier());
}
// 权限校验在服务端：targetPackage 必须先通过 setNotificationDelegate(String)
// 把代发权授予当前调用方，否则 NMS 直接拒绝。客户端不抛 SecurityException。
```

取证结论 `notify` 系列方法**都不在客户端抛 SecurityException**；权限校验（含"代发"场景 `notifyAsPackage` 需要目标包通过 `setNotificationDelegate()` 授权）全部发生在 NMS 服务端。所有 `RemoteException` 统一 `throw e.rethrowFromSystemServer()`。

## 03 NMS enqueue 主流程

frameworks/base/services/core/java/com/android/server/notification/NotificationManagerService.java

### 3.1 线程模型：锁 + 两个 Handler

| 执行体                               | 名字                              | 干什么                                                                                                                                                                                       |
|-----------------------------------|---------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| WorkerHandler（`mHandler`）         | NMS 工作线程                        | enqueue 的准入与发布阶段（`mHandler.post(new EnqueueNotificationRunnable(userId, r, ...))`）、ranking 更新回灌、`MESSAGE_DURATION_REACHED=2`、`MESSAGE_SEND_RANKING_UPDATE=4` 等消息                          |
| RankingHandler（`mRankingHandler`） | HandlerThread `"ranker"`（后台优先级） | `MESSAGE_RECONSIDER_RANKING=1000`：跑 signal extractor、请求 NotificationAssistantService（NAS）调整，`MESSAGE_RANKING_SORT=1001` 排序                                                                |
| 锁                                 | `mNotificationLock`             | 保护 `mNotificationList`、`mEnqueuedNotifications`、`mNotificationsByKey`、`mSummaryByGroupKey`、`mAutobundledSummaries` 等核心数据结构；`NotificationRecord` 的注释明确要求"修改必须在 mNotificationLock 上同步并重新排序" |

### 3.2 enqueue 阶段（行为走读）

main 分支的 enqueue 内部经过 Coordinator 重构，方法名与旧版差异较大，但行为链稳定：

```java
// 简化后的 enqueue 行为链（已证实入口：enqueueNotificationWithTag → mHandler.post(EnqueueNotificationRunnable)）
synchronized (mNotificationLock) {
    ① 每个 App 挂起通知上限：MAX_PACKAGE_NOTIFICATIONS = 50；
       enqueue 限频：mMaxPackageEnqueueRate 默认 5f 条/秒，超限丢新留旧
    ② 准入判定：app 通知总开关（areNotificationsEnabled）→
       渠道存在性与屏蔽（targetSdk<O 落默认渠道 "miscellaneous"）→
       包 suspended / appops / 用户切换等

    ③ 通过则放入 mEnqueuedNotifications，交 ranker 线程 reconsider：
       signal extractors → mAssistants（NAS）→ record.applyAdjustments()
       （DELAY_FOR_ASSISTANT_TIME = 200ms 给 assistant 留窗口）
    ④ 发布阶段回到 mHandler：按 key 去重合并旧通知 → 移入 mNotificationList
       → mAttentionHelper.buzzBeepBlinkLocked(record, signals)
       → notifyListeners() 把 StatusBarNotification+RankingMap 推给所有 listener
}
```

为什么"低重要性静默"不是拦截 `IMPORTANCE_MIN/LOW` 的通知不会在 ④ 被丢弃，而是照常进入列表与 RankingMap，只是 `buzzBeepBlink` 因 `importance < IMPORTANCE_DEFAULT` 判 `aboveThreshold == false` 不出声不出横幅——SystemUI 拿到 `Ranking.importance` 后也只会把它放进"静默区"（面板底部 + 小角标）。**屏蔽（blocked）和静默（silent）是两件事。**

### 3.3 NMS 关键成员速览（已取证）

```java
// NotificationManagerService 成员（节选，全部与 enqueue 链路相关）
final Object mNotificationLock;                // 唯一大锁
ArrayList<NotificationRecord> mNotificationList;  // 现存通知
ArrayMap<String, NotificationRecord> mEnqueuedNotifications; // enqueue→post 之间的暂存
ArrayMap<String, NotificationRecord> mNotificationsByKey;    // 按 key 索引
ArrayMap<String, NotificationRecord> mSummaryByGroupKey;     // 群组摘要
ArrayMap<String, NotificationRecord> mAutobundledSummaries;  // 自动归包摘要
Archive mArchive;                              // 内存环形归档（划掉的通知可查）
AtomicFile mPolicyFile;                        // /data/system/notification_policy.xml
RankingHelper mRankingHelper;                  // @VisibleForTesting 别名 = mPreferencesHelper

ManagedServices mListeners;                    // NotificationListenerService 生态
ManagedServices mAssistants;                   // NotificationAssistantService（NAS）
ManagedServices mConditionProviders;           // DND 自动结束条件
protected ZenModeHelper mZenModeHelper;        // 勿扰核心
protected NotificationAttentionHelper mAttentionHelper;  // buzzBeepBlink 所在
StatusBarManagerInternal mStatusBar;           // wear 上可为 null
```

### 3.4 通知也有"遗嘱"：Archive 与 TTL

取证到的常量：`NOTIFICATION_TTL = 3 天`、`NOTIFICATION_MAX_AGE_AT_POST = 14 天`（发通知时 `when` 过旧直接拒绝）、`FINISH_TOKEN_TIMEOUT = 11s`；被用户划掉的通知先进 `mArchive`（内存环形归档）供 `dumpsys` 查询。Toast 也归 NMS 管：`MAX_PACKAGE_TOASTS = 5`，限流 `TOAST_RATE_LIMITS`（3 次/20s、5 次/42s、6 次/68s）。

## 04 通知渠道与重要性（Android 8.0+）

### 4.1 importance 到底几档？

纠偏很多资料说"8 档"，实际 **importance 常量只有 5 档（0~4）+ 一个哨兵值**，且定义在 `NotificationManager` 里（`NotificationChannel` 只通过 `@Importance` 注解引用），`NotificationChannel.DEFAULT_IMPORTANCE = IMPORTANCE_UNSPECIFIED`：

| 常量                       | 值     | 行为                             | 典型场景                      |
|--------------------------|-------|--------------------------------|---------------------------|
| `IMPORTANCE_UNSPECIFIED` | -1000 | 哨兵：未指定，由系统按声音/振动是否预设推断         | app 创建渠道未显式 setImportance |
| `IMPORTANCE_NONE`        | 0     | 不显示、不提示（用户可从设置里翻历史）            | 用户完全屏蔽某渠道                 |
| `IMPORTANCE_MIN`         | 1     | 不显示在状态栏图标，收进面板底部静默区            | 云同步完成、推广类                 |
| `IMPORTANCE_LOW`         | 2     | 正常显示、无声音无横幅，可亮角标               | 聊天里的低优频道                  |
| `IMPORTANCE_DEFAULT`     | 3     | 正常显示 + 声音/振动，不弹横幅              | 一般消息                      |
| `IMPORTANCE_HIGH`        | 4     | 声音/振动 + 横幅（Heads-Up 候选），优先排序靠前 | 来电、正在进行的通话、IM 新消息         |

targetSdk < 26 的老应用没有渠道概念，走"legacy 通道"：系统建默认渠道，`NotificationRecord.calculateInitialImportance()` 里做补偿——**无声音/振动的老通知强制压到 `IMPORTANCE_LOW`（防老 app 用 high priority 刷横幅），带 `fullScreenIntent` 或 `FLAG_HIGH_PRIORITY` 的提为 `HIGH`** 。

### 4.2 持久化在哪？不是 system/settings，是 NMS 自己的 XML

渠道设置持久化在 `/data/system/notification_policy.xml`：NMS 持有 `AtomicFile mPolicyFile`，入口是 `loadPolicyFile()` / `readPolicyXml()` / `writePolicyXml()`，实际读写由 `mRankingHelper / mPreferencesHelper` 的 `readXml()` / `writeXml()` 完成（`XML_VERSION = 4`），变更后走 `handleSavePolicyFile()` 异步落盘。每个 app+user 一条记录，渠道按 id 存 map，附带 `getUserLockedFields()` 位掩码（如 `USER_LOCKED_IMPORTANCE = 0x4`）记录用户锁定了哪些字段。

### 4.3 创建之后还能改吗？（源码规则）

frameworks/base/services/core/java/com/android/server/notification/PreferencesHelper.java

```java
// createNotificationChannel 更新已存在渠道的分支（已取证，有删减）：
NotificationChannel existing = r.channels.get(channel.getId());
if (existing != null && fromTargetApp) {
    // Apps are allowed to downgrade channel importance if the user has not
    // changed any fields on this channel yet.
    if (existing.getUserLockedFields() == 0 && channel.getImportance() < existing.getImportance()) {
        existing
.setImportance(channel.getImportance());   // 只允许【降级】且【用户从未改过】
        needsPolicyFileChange = true;
    }
}
```

- **App 只能降级，不能升级**；用户一旦手动改过渠道任何字段（`userLockedFields != 0`），app 连降级也不行了。
- **升级重要性的唯一途径是用户**（Settings 或通知长按的等级按钮）。NAS（assistant）可以提"建议重要性"（`KEY_IMPORTANCE`，钳制在 `[UNSPECIFIED, HIGH]`），但 `NotificationRecord.calculateImportance()` 的优先级是：**用户设置 > 系统覆盖 > assistant 覆盖 > 渠道初始值**，且用户未设置时才采纳 assistant。
- `NotificationChannel.setImportance()` 的注释同样限定：**只能提交给 `createNotificationChannel()` 之前修改**（首次创建时生效）。

### 4.4 删除是软删除（tombstone，30 天）

```java
// deleteNotificationChannelLocked（已取证）：标记删除而非移除
if (!channel.isDeleted()) {
    channel.setDeleted(true);
    channel.setDeletedTimeMs(System.currentTimeMillis());  // 30 天保留窗口
}
// app 用同 id 重新创建 → 复活：setDeleted(false)，用户此前设置全部保留
// isDeletionOk()：超过 NOTIFICATION_CHANNEL_DELETION_RETENTION_DAYS=30 天的墓碑不再恢复
// permanentlyDeleteNotificationChannel()：真正从 map remove（用户清除数据等场景）
```

设计意图 软删除防的是**渠道逃逸**：app 删掉被用户屏蔽的渠道、换个 id 重建"洗白"设置。同 id 复活时用户设置原样回来，屏蔽继续生效；顺带还能给用户留 30 天反悔期。

### 4.5 NotificationRecord.calculateImportance：重要性最终裁决（已取证）

frameworks/base/services/core/java/com/android/server/notification/NotificationRecord.java

```java
protected void calculateImportance() {
    // 第一层：渠道初始值（calculateInitialImportance：渠道 importance / legacy 补偿 / fullScreenIntent）
    mImportance = calculateInitialImportance();
    mImportanceExplanationCode = mInitialImportanceExplanationCode;

    // 第二层：NAS（assistant）提案 —— 仅用户未手动设置、非 UNSPECIFIED、非 fixed 时采纳
    if (!getChannel().hasUserSetImportance() && mAssistantImportance != IMPORTANCE_UNSPECIFIED
            && !mImportanceFixed) {
        mImportance = mAssistantImportance;
        mImportanceExplanationCode = MetricsEvent.IMPORTANCE_EXPLANATION_ASST;
    }

    // 第三层：系统覆盖，优先级最高（system wins）
    if (mSystemImportance != IMPORTANCE_UNSPECIFIED) {
        mImportance = mSystemImportance;
        mImportanceExplanationCode = MetricsEvent.IMPORTANCE_EXPLANATION_SYSTEM;
    }
}
// 解释字符串四种来源（getImportanceExplanation）："app" / "user" / "asst" / "system"
// applyAdjustments() 消费 NAS 的 Adjustment：KEY_IMPORTANCE 钳制在 [UNSPECIFIED, HIGH]；
// KEY_USER_SENTIMENT 仅在 (userLockedFields & USER_LOCKED_IMPORTANCE)==0 时生效
```

该类注释还明确两条纪律：**NotificationRecord 的修改必须在 `NotificationManagerService#mNotificationLock` 上同步，且改完要重新排序通知列表**；它可被 `NotificationComparator` 排序，排序时间戳取 `mRankingTimeMs`（buzz/beep 会 `resetRankingTime()` 把新提醒顶上去）。

通知到达 NMS enqueueapp 通知总开关开启？areNotificationsEnabled丢弃，client 无法感知渠道存在？targetSdk<O → 默认渠道 miscellaneoustargetSdk≥O：直接拒绝（NotificationService 日志报错）渠道 importance？NONE(0) / MIN(1) / LOW(2) / DEFAULT(3) / HIGH(4)NONE：不展示不提醒MIN/LOW：入静默区+角标DND 拦截？（isIntercepted）豁免：渠道 canBypassDnd / 星标联系人importance ≥ DEFAULT(3)？是 → buzzBeepBlink + HUN 候选；否 → 静默SystemUI HeadsUpManager结合屏幕/锁屏/通话状态决定横幅否是不存在存在NONE / MIN / LOW≥DEFAULT拦截且无豁免 → 抑制提醒放行 / 豁免HUN 候选注：上述顺序为行为链；实现分散在 EnqueueNotificationRunnable、NotificationRecord.calculateImportance、NotificationAttentionHelper、ZenModeHelper

图 2 · importance / 渠道 / DND 决策树：屏蔽 → 静默 → 提醒三级分档，NONE 与 MIN/LOW 的差别是"存在但安静"

## 05 buzzBeepBlink 三连（声音/振动/灯）

frameworks/base/services/core/java/com/android/server/notification/NotificationAttentionHelper.java

NMS 持有 `protected NotificationAttentionHelper mAttentionHelper`，发布阶段调用 `buzzBeepBlinkLocked(record, signals)`（带 `Locked` 后缀 = 调用方持 `mNotificationLock`）。返回值是一个 bitfield：

```java
// 返回值含义（已取证）：
(buzz ? 1 : 0) | (beep ? 2 : 0) | (blink ? 4 : 0) | polite(8) | muted(16) | MUTE_REASON_*（1<<5 起）
```

### 5.1 主流程（取证到的分支顺序）

1. **车机短路**：`mIsAutomotive && !mNotificationEffectsEnabledForAutomotive` → 直接返回 0。
2. **aboveThreshold**：普通设备 = `importance >= IMPORTANCE_DEFAULT`（车机是 `>`）。
3. **无障碍事件**：新通知且 importance > MIN 且未被 DND 抑制时发 `TYPE_NOTIFICATION_STATE_CHANGED`。

4. **声音**（beep）：`soundUri = record.getSound()`（渠道的 sound 在 NMS 层已解析好，本方法不回退 default）；`isInCall()` 时走 `playInCallNotification()`，否则 `playSound()`（内部处理 audio focus）。
5. **振动**（buzz）：静音铃且音量 0 但有声音时的**降级兜底**——`mVibratorHelper.createFallbackVibration()`；`delayVibForSound` 时延迟振动等声音焦点爬坡。

6. **灯**（blink）：`canShowLightsLocked()` 通过则进 `mLights`（列表末位持有者拥有硬件）+ 可选 `mAttentionLight.pulse()`。
7. **埋点收尾**：`record.setInterruptive(true)`、`MetricsLogger` + EventLog 写 `notification_alert`（含 politeness 与 mute reason），politeness 策略（`mStrategy`：PerApp / Avalanche 冷却）记录最近提醒时间。

### 5.2 shouldMuteNotificationLocked：静音检查的固定次序

| #  | 检查                        | 说明                                                 |
|----|---------------------------|----------------------------------------------------|
| 1  | `NOT_AUDIBLE`             | 声音振动都无效，没得播                                        |
| 2  | `SILENT_UPDATE`           | 更新类通知带 `FLAG_ONLY_ALERT_ONCE`                      |
| 3  | `POST_SILENTLY`           | listener 提示"发但别响"                                  |
| 4  | `LISTENER_HINT`           | `HINT_HOST_DISABLE_EFFECTS` 等                      |
| 5  | `DND`                     | `record.isIntercepted()`（勿扰命中）                     |
| 6  | `GROUP_ALERT`             | 群组摘要统一提醒，子项抑制                                      |
| 7  | `FLAG_SILENT`             | 通知自带静音标志                                           |
| 8  | `RATE_LIMIT`              | `mUsageStats.isAlertRateLimited(pkg)`（用户连续划掉触发的冷却） |
| 9  | `OTHER_INSISTENT_PLAYING` | 已有 `FLAG_INSISTENT` 循环铃声在播                         |
| 10 | `COOLDOWN`                | politeness 策略冷却（防"通知轰炸"）                           |

LED 的 `canShowLightsLocked()` 同样有一串前置：`mSystemReady → mHasLight → mNotificationPulseEnabled → record.getLight()!=null → aboveThreshold → DND 未抑制 SUPPRESSED_EFFECT_LIGHTS → 非静默更新 → 非群组抑制 → 不在通话 → 当前用户`。

### 5.3 LED 的闸门：canShowLightsLocked（已取证次序）

```text
// 依次通过才允许闪灯：
mSystemReady                      // 服务就绪
→ mHasLight                       // 设备有 LED
→ mNotificationPulseEnabled       // Settings 的 notification_light_pulse 开
→ record.getLight() != null       // 渠道声明了 lightColor
→ aboveThreshold                  // importance >= DEFAULT
→ DND：getSuppressedVisualEffects() & SUPPRESSED_EFFECT_LIGHTS == 0
→ 非静默更新 / 非群组抑制 / 不在通话中 / 属于当前用户
```

为什么这一坨在 system_server 而不是 SystemUI 声音/振动/灯是**全局单点资源**（同时只有一条通知在响、一盏灯在闪），且需要
uid 1000 特权查询通话状态、铃声模式、无障碍设置。放在 NMS 里用一把 `mNotificationLock` 串行化，SystemUI 只负责视觉呈现。

## 06 NMS → StatusBarManagerService → SystemUI 的 Binder 链

### 6.1 先纠正一条流传极广的旧链路

已过时的说法 "NMS 调 `IStatusBarService.addNotification()` → StatusBarManagerService 转给 `CommandQueue` 的 `MSG_ADD_NOTIFICATION` → StatusBar 显示"。这是 Android 8.x 及之前的实现。**本次取证确认：main 分支的 `IStatusBar.aidl` 与 `CommandQueue.java` 中已完全没有 addNotification/updateNotification/removeNotification/setHeadsUp。**通知本体改走通知监听器通道（见 6.3），StatusBarManagerService 只剩"指令+用户操作回传"。

### 6.2 IStatusBar.aidl 现存方法抽样（已取证，oneway 接口）

frameworks/base/core/java/com/android/internal/statusbar/IStatusBar.aidl

```aidl
/** @hide */ oneway interface IStatusBar {
    void setIcon(String slot, in StatusBarIcon icon);
    void removeIcon(String slot);
    void disable(int displayId, int state1, int state2);
    void animateExpandNotificationsPanel();      // 只是指令：展开面板，不是发通知
    void animateCollapsePanels();
    void toggleNotificationsPanel();
    void showToast(int uid, String packageName, IBinder token, CharSequence text, ...);
    void hideToast(String packageName, IBinder token);
    void showAuthenticationDialog(in PromptInfo promptInfo, ...);   // 指纹/密码对话框
    void appTransitionStarting(int displayId, long statusBarAnimationsStartTime, long statusBarAnimationsDuration);
    void passThroughShellCommand(in String[] args, in ParcelFileDescriptor pfd);  // cmd statusbar 透传
    ...
}

// 全文检索确认：无 addNotification / updateNotification / removeNotification / setHeadsUp
```

### 6.3 StatusBarManagerService：双向注册的枢纽

frameworks/base/services/core/java/com/android/server/statusbar/StatusBarManagerService.java

- **SystemUI 方向**：SystemUI 启动时调用 `IStatusBarService.registerStatusBar(IStatusBar bar)`（多屏版本 `registerStatusBarForAllDisplays`），服务端 `private volatile IStatusBar mBar = bar` 存下 SystemUI 的 `CommandQueue` Binder，配 `DeathRecipient` 监听死亡置空；权限校验 `enforceStatusBarService()`（`STATUS_BAR_SERVICE` 权限）。返回 `RegisterStatusBarResult`（初始 icons、disable 标志、IME 状态）。

- **NMS 方向**：NMS 在 systemReady 时调 `mInternalService.setNotificationDelegate(delegate)`，把自己实现的 `NotificationDelegate` 注入 StatusBarManagerService。之后 SystemUI 侧的 `onPanelRevealed / onNotificationClick / onNotificationClear / onNotificationVisibilityChanged / onNotificationDirectReplied / clearNotificationEffects` 等 `IStatusBarService` 方法全部转给这个 delegate —— **即 SystemUI 的用户操作绕过服务间转发直达 NMS**。
- **指令下行**：NMS 持有 `StatusBarManagerInternal mStatusBar`（wear 上可为 null），用于 `disable()` 聚合、`setIcon`、collapsePanels 之类的系统内部请求；disable 由 `DisableRecord`（每请求一个，绑 token）按 displayId 聚合成 net flags，再 `bar.disable(displayId, state1, state2)` 推给 SystemUI。

### 6.4 通知本体的现代链路：SystemUI 是一个"系统通知监听器"

frameworks/base/packages/SystemUI/src/com/android/systemui/statusbar/NotificationListener.java

```java
// SystemUI 侧（已逐行取证，有删减）
public class NotificationListener extends NotificationListenerWithPlugins implements PipelineDumpable {

    public void registerAsSystemService() {
        registerAsSystemService(mContext,
                new ComponentName(mContext.getPackageName(), getClass().getCanonicalName()),
                UserHandle.USER_ALL);   // 以系统 listener 身份绑定到 NMS 的 mListeners
    }

    @Override
    public void onNotificationPosted(final StatusBarNotification sbn, final RankingMap rankingMap) {
        mMainExecutor.execute(() -> {
            for (NotificationHandler handler : mNotificationHandlers) {
                handler.onNotificationPosted(sbn, rankingMap);   // 切主线程分发给 NotifPipeline
            }
        });
    }
}

```

- `registerAsSystemService` 使 SystemUI 进入 NMS 的 `ManagedServices` 体系（`mListeners`），拿到**系统级**监听权限：可见所有用户的完整通知（普通 app 的 `NotificationListenerService` 需要用户授权且默认脱敏）。
- **Ranking 合并**：`onNotificationRankingUpdate` 把 `RankingMap` 压进 `mRankingMapQueue`（`ConcurrentLinkedDeque`），主线程 runnable 只消费队头；若队列积压，500ms 内（`MAX_RANKING_DELAY_MILLIS = 500L`）的中间态直接跳过——保证 RankingMap 与 add/remove 事件一致的同时压平风暴。
- **连接竞态**：`onListenerConnected` 里 `getActiveNotifications()` 与 `getCurrentRanking()` 之间有竞态，代码对缺失 ranking 用 stub 兜底（源码注释指向 b/146011844）。

## 07 SystemUI 内部：CommandQueue → CentralSurfaces → Heads-Up

### 7.1 CommandQueue：指令中转与合并

frameworks/base/packages/SystemUI/src/com/android/systemui/statusbar/CommandQueue.java

类注释原文要点：*"takes the functions from IStatusBar that come in on binder pool threads and posts messages to get them onto the main thread … also takes care of coalescing these calls so they don't stack up. For the calls that are coalesced, they are all idempotent."
*

- `class CommandQueue extends IStatusBar.Stub implements CallbackController<Callbacks>` —— 它就是 6.2 节里注册给 StatusBarManagerService 的那个 `mBar`。
- Binder 线程收到调用 → 封装成 Message 交给内部 `H` Handler（主线程）→ 分发给 `Callbacks`（`CentralSurfaces`、Recents、GlobalActions 等注册）。约 80 个 `MSG_*`：`MSG_ICON`（`OP_SET_ICON/OP_REMOVE_ICON`）、`MSG_DISABLE`、`MSG_EXPAND_NOTIFICATIONS`、`MSG_COLLAPSE_PANELS`、`MSG_SHOW_TOAST/HIDE_TOAST`、`MSG_TOGGLE_TASKBAR`、`MSG_ENTER_DESKTOP` 等。
- 可合并的消息（如 `disable`、windowState）做了 coalescing——后到的覆盖先到的，因为它们幂等；disable 按显示器用 `SparseArray<Pair<Integer,Integer>> mDisplayDisabled` 存两代标志（state1/state2）。

### 7.2 CommandQueue 消息分发的形状（已取证）

```java
// CommandQueue 的 H Handler 消息抽样（全文约 80 个 MSG_*）
case MSG_ICON:            // OP_SET_ICON / OP_REMOVE_ICON，状态栏图标
case MSG_DISABLE:         // disable1/disable2 两代标志，按 displayId 存 mDisplayDisabled
case MSG_EXPAND_NOTIFICATIONS:   // SystemServer/cmd statusbar 请求展开通知面板
case MSG_COLLAPSE_PANELS:
case MSG_SHOW_TOAST / MSG_HIDE_TOAST:   // NMS 的 Toast 也经这里进 SystemUI 窗口
case MSG_TOGGLE_TASKBAR / MSG_ENTER_DESKTOP:  // 桌面模式时代新增
...
// 合并（coalesce）规则：可合并的消息都是幂等的，后到覆盖先到；
// 新 Callback 注册时会立即回放当前所有 display 的 disable 状态。
```

### 7.4 CentralSurfaces：状态栏表面

frameworks/base/packages/SystemUI/src/com/android/systemui/statusbar/phone/CentralSurfaces.java

已取证：它是一个接口 `interface CentralSurfaces extends Dumpable, LifecycleOwner, CoreStartable`（2022 年从 `StatusBar` 类拆出、实现类改名 `CentralSurfacesImpl`），方法覆盖 Keyguard 生命周期（`showKeyguard/hideKeyguard/keyguardGoingAway`）、面板（`getCommandQueuePanelsEnabled/updateNotificationPanelTouchState`）、气泡（`updateBubblesVisibility`）、系统栏模式（`checkBarModes`）等。通知的"内容层"已不在它身上，它更多是表面与交互的壳。

### 7.5 通知到横幅：NotifPipeline 与 Heads-Up

取证说明Heads-Up 相关类在 main 分支的 SystemUI 中随 shade 重构多次搬家（`policy/HeadsUpManager`、`phone/HeadsUpManagerPhone`、`headsup/HeadsUpCoordinator` 等历史路径本次镜像均 404），以下按稳定的架构行为描述、不注行号：

- **NotifPipeline**（`notification.collection`）：把 `onNotificationPosted` 的 `StatusBarNotification` 包装成 `NotificationEntry`，经过 PluggableFilter/Sorter/Stabilizer 组成的管线，产出最终列表给 Shade 与锁屏渲染。

- **Heads-Up 判定**：入口信号是 `Ranking.importance >= IMPORTANCE_HIGH`（或 `isBubble`、进行中通话等），再叠加设备状态——亮屏与否、是否在通话、用户是否刚手动收起（pin/unpin、sticky、`shouldHeadsUpGoAway` 一类状态机）。命中则在屏幕顶部 pin 一条横幅，超时或展开后 unpin。
- **锁屏**：锁屏通知走同一个管线，敏感度来自 `Ranking.visibilityOverride` / `SENSITIVE_CONTENT`（渠道的 `lockscreenVisibility` 在 NMS 层已归一，app 传 `VISIBILITY_PUBLIC` 会被重置为 `VISIBILITY_NO_OVERRIDE`），由 Keyguard/ shade 决定 redacted 形态。

串一下 07 节的完整顺序 NMS `notifyPosted` → `NotificationListener.onNotificationPosted`（Binder 线程）→ `mMainExecutor` 切主线程 → NotifPipeline 入队/排序 → 渲染进 Shade；若 importance 达到 HIGH，HeadsUpManager pin 横幅；用户下拉面板/点击通知 → `CentralSurfaces` → `CommandQueue`/`IStatusBarService.onPanelRevealed·onNotificationClick` → StatusBarManagerService → `mNotificationDelegate` → NMS 记录统计、执行点击 PendingIntent。

## 08 DND / ZenMode 概览

勿扰（Do Not Disturb）的核心在 system_server 的 `ZenModeHelper`（NMS 持有 `protected mZenModeHelper`）+ `mConditionProviders`（ ManagedServices 体系，承接"直到闹钟/日历事件结束"这类自动结束条件）。

| 概念        | 要点                                                                                                                                                                 |
|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ZenMode` | Settings.Global 里的整数（OFF/PRIORITY/ALARMS/NONE），ZenModeHelper 维护当前值与规则（自动规则按时间/事件切换）                                                                                |
| 判定落点      | NMS 对每条通知调 ZenModeHelper 得到 `record.isIntercepted()` + `suppressedVisualEffects`（`SUPPRESSED_EFFECT_LIGHTS / STATUS_BAR / PEEK / AMBIENT …`），存进 NotificationRecord |
| 豁免        | 渠道级 `canBypassDnd()`（仅 DND policy 权限的 app 能设置，见 NotificationChannel 注释）、星标/常用联系人、重复来电、闹钟媒体；"重要会话"渠道（`isImportantConversation`）可穿透                                  |
| 效果分层      | 被拦截 ≠ 不可见：PRIORITY 模式下多数通知仍进面板（不打扰），但 `buzzBeepBlink` 在 `shouldMuteNotificationLocked` 第 5 步因 DND 静音，LED 也被 `SUPPRESSED_EFFECT_LIGHTS` 压住                          |

```java
// NotificationRecord 中 DND 的两个字段如何被下游消费（行为链）
record.isIntercepted()                    // true = DND 命中
   ├─ NotificationAttentionHelper：shouldMuteNotificationLocked 第 5 步 → 静音
   ├─ LED：canShowLightsLocked 里 SUPPRESSED_EFFECT_LIGHTS 命中 → 不闪灯
   ├─ SystemUI：Ranking.matchesInterruptionFilter=false → 不上锁屏/横幅
   └─ Settings/面板：仍可见，只是"安静地躺在列表里"
suppressedByDnd = record.isIntercepted()
    && (getSuppressedVisualEffects() & SUPPRESSED_EFFECT_STATUS_BAR) !
= 0;  // 状态栏图标也藏
```

## 09 面试问答

Q1 · 通知渠道创建之后，App 还能删掉它吗？删了用户设置还在吗？

能删，但是**软删除（tombstone）**：`deleteNotificationChannelLocked` 只置 `setDeleted(true)` 并记录时间，保留 30 天（`NOTIFICATION_CHANNEL_DELETION_RETENTION_DAYS = 30`）；期间 app 用**同 id 重新创建会复活**，用户此前对该渠道的屏蔽/重要性修改原样保留。超过 30 天的墓碑不再恢复；用户在设置里删才会走 `permanentlyDeleteNotificationChannel` 真正从 map 移除。设计目的是防止 app 删掉被屏蔽的渠道换 id"洗白"。

Q2 · NotificationManagerService 跑在哪个进程？SystemUI 呢？

NMS 在 **system_server**（Binder 名 `"notification"`，由 SystemServer.startSystemUi 之前的服务注册流程拉起）。SystemUI 是**独立进程**：uid 1000（`android:sharedUserId="android.uid.system"`）的平台签名 APK，由 `SystemServer.startSystemUi()` 通过 `startServiceAsUser` 启动 `SystemUIService`。两者通过 `INotificationManager` / `INotificationListener` / `IStatusBar` / `IStatusBarService` 四组 Binder 接口交互。

Q3 · 发一条通知为什么不卡 App 主线程？

三层缓冲：① 客户端只做 `fixNotification`（压缩图片、补 icon），然后 **Binder oneway 调用立即返回**；② NMS 的准入/发布逻辑跑在 `mHandler`（WorkerHandler）与 `"ranker"` 线程上，持 `mNotificationLock` 串行，不占任何 UI 线程；③ SystemUI 收到回调后先经 `NotificationListener` 的 `mMainExecutor` 排队，NotifPipeline 分帧构建视图。真正的重活（序列化、排序、提醒）都在 system_server 后台线程。

Q4 · RemoteViews 为什么限制那么多（只能有限的 setXxx、只能用系统布局资源）？

通知的 View 最终是在 **SystemUI 进程**里 inflate 的，跨进程传的只是"描述"（layout id + 一组 action）。SystemUI 无法加载 app 的自定义 View 类，也无法执行 app 代码，所以只能走 RemoteViews 白名单机制：预置布局 + `setTextViewText` 等反射式 setter。这也带来安全边界——`Notification.bigContentView` 等都是同进程隔离的模板渲染，恶意代码没有执行点。另外客户端 `fixNotification` 会 `reduceImageSizes()` 压图，防止超限的 Bitmap 撑爆 Binder 事务缓冲区（1MB）。

Q5 · 渠道的 importance 创建后 App 还能改吗？为什么？"8.0 后不能升级"对不对？

main 分支 `PreferencesHelper` 的规则：app 再次 `createNotificationChannel` 时，**只有当 `userLockedFields == 0`（用户从未碰过该渠道）且新值 < 现值时才接受——即只能降级不能升级**。所以"不能升级"是对的，但可以降级。升级重要性的唯一路径是用户操作；NAS 能提供建议重要性（`KEY_IMPORTANCE`），也仅在用户未锁定时被 `calculateImportance()` 采纳，且永远低于系统覆盖与用户设置的优先级。

Q6 · 老资料里 NMS 调 StatusBar 的 addNotification 显示通知，现在去哪了？

Android 9 起通知本体改走**监听器通道**：SystemUI 在启动时 `NotificationListener.registerAsSystemService()`，把自己注册成 NMS 的系统级 NotificationListenerService，NMS 完成判定/排序后直接回调 `onNotificationPosted(sbn, rankingMap)`。本次取证确认 main 分支的 `IStatusBar.aidl` 与 `CommandQueue` 已无任何通知增删方法，CommandQueue 只剩 disable、展开面板、icon、Toast 等指令。好处：SystemUI 崩溃重启时只需重放 listener 连接（`onListenerConnected` 全量拉取），不再依赖 StatusBarManagerService 做通知中转。

Q7 · buzzBeepBlink 为什么带 Locked 后缀？为什么放在 NMS 不放 SystemUI？

带 `Locked` 说明调用方必须持有 `mNotificationLock`——它要读写 `mSoundNotificationKey / mVibrateNotificationKey / mLights` 这些全局单点状态，保证"同一时刻只有一条通知在响/在闪"不出现竞态。放 system_server 是因为需要 uid 1000 特权（通话状态、铃声模式、audio focus、无障碍设置）和跨 app 的公平限流（politeness 冷却、`isAlertRateLimited`），SystemUI 只应负责视觉，不应该掌握提醒策略。

## 10 调试索引

| 命令                                                               | 用途                                                                      |
|------------------------------------------------------------------|-------------------------------------------------------------------------|
| `adb shell dumpsys notification`                                 | NMS 全量转储：listeners/assistants、ranking、每条通知的 importance 与解释、归档。默认对敏感内容打码 |
| `adb shell dumpsys notification --noredact`                      | 不打码版本（root/userdebug），可看完整 extras、完整 key                                |
| `adb shell dumpsys notification --help`                          | 列出按 `--noredact` / `pkg=` / `recent=` 过滤的用法                             |
| `adb shell cmd notification post -S bigtext -t 'Title' tag text` | 借 shell 身份发一条测试通知（验证渠道/HUN 链路神器）                                        |
| `adb shell cmd notification set_dnd priority\|alarms\|none\|off`    | 直接切 ZenMode，验证 DND 拦截路径                                                 |
| `adb shell cmd notification allow_dnd <pkg\|all>`                 | 给包授 DND 豁免（对应渠道 canBypassDnd 例外体系）；`disallow_dnd` 反向                    |
| `adb shell cmd notification allow_listener <pkg>/<cls>`          | 授权/查看通知监听器（可观察 SystemUI 之外的 listener 生态）                                |
| `adb logcat -s NotificationService`                              | enqueue 拒绝、channel 缺失、fullScreenIntent 校验失败等服务端日志                       |

读 dumpsys 的入口提示 先看 `listener/assistant` 段确认 SystemUI 已连接（`mListeners` 里有 `com.android.systemui`），再看目标包的 `ranking`：每条记录都会给出 `importance`、`importanceExplanation`（app/user/asst/system 四种来源，对应 `NotificationRecord.getImportanceExplanation()`）和 `userImpact`，能直接回答"为什么这条没响"。

## 11 一页速查

| 主题         | 核心结论                                                                                                                                                                      |
|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 进程分布       | NMS/StatusBarManagerService/ZenModeHelper 在 **system_server**；SystemUI 是 uid 1000 的独立 APK，由 `SystemServer.startSystemUi()` 拉起 `SystemUIService` → `CoreStartable.start()` |
| notify 链   | `notify() → notifyAsUser() → fixNotification() → enqueueNotificationWithTag()`（Binder oneway），客户端有 `discardNotify` 节流（5 条/秒）                                              |
| NMS 线程     | `mHandler`（WorkerHandler）跑 enqueue；`"ranker"` 线程跑 assistant/排序；一切核心数据结构在 `mNotificationLock` 之下                                                                           |
| 限额常量       | 每包通知 `50` 条；enqueue 限频 `5f`/秒；Toast 每包 `5` 条；TTL 3 天；渠道墓碑 `30` 天；listener ranking 合并延迟 `500ms`                                                                            |
| importance | `NONE(0)/MIN(1)/LOW(2)/DEFAULT(3)/HIGH(4)` + UNSPECIFIED(-1000)；≥DEFAULT 才有声光提醒；**app 只能降级且用户未锁定**；升级靠用户                                                                  |
| 渠道持久化      | `/data/system/notification_policy.xml`（NMS `mPolicyFile` + `PreferencesHelper`，XML_VERSION=4）；删除是 30 天软删除，同 id 复活                                                         |
| 提醒三连       | `buzzBeepBlinkLocked` 返回 bit（buzz1/beep2/blink4）；静音检查固定次序到 `DND → GROUP_ALERT → RATE_LIMIT → COOLDOWN`                                                                    |
| 下发链（现代）    | NMS `notifyPosted` → SystemUI `NotificationListener`（系统 listener）→ 主线程 NotifPipeline → Heads-Up/Shade；**IStatusBar 不再传通知本体**                                              |
| 指令链        | `CommandQueue(IStatusBar.Stub)` ← StatusBarManagerService.`mBar`：disable/展开面板/icon/Toast，Binder 线程→主线程 + 幂等合并                                                             |
| 用户操作回传     | SystemUI → `IStatusBarService.onNotificationClick/onPanelRevealed` → `mNotificationDelegate`（NMS 注入）                                                                      |
| DND        | `ZenModeHelper` + `ConditionProviders`；产出 `isIntercepted` 与 `SUPPRESSED_EFFECT_*`；豁免走渠道 `canBypassDnd`/联系人/重要会话                                                           |
| 常用调试       | `dumpsys notification --noredact`、`cmd notification post/set_dnd/allow_dnd/allow_listener`                                                                                |

延伸阅读建议 ① `NotifPipeline` 的 Pluggable 阶段（filter/sorter/stabilizer）——SystemUI 内部通知架构面试加分项；② `ManagedServices` 基类——理解 listener/assistant/condition 三套体系是同一模板；③ `NotificationAssistantService`（如智能排序/回复建议）如何经 `applyAdjustments` 改写重要性。
{% endraw %}
