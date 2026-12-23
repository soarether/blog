---
title: "Window 机制源码走读"
date: 2026-12-23 08:14:00 +0800
layout: post
toc: true
description: "addView → WMS · Activity / Dialog / Toast / PopupWindow 四种窗口 · 基于 AOSP main 分支（2026-11 快照，…"
categories: [Framework]
tags: [Knowledge, Android, Framework]
permalink: /kb/framework/13-window-mechanism-study-notes/
---
{% raw %}

# Window 机制源码走读

addView → WMS　·　Activity / Dialog / Toast / PopupWindow 四种窗口　·　基于 AOSP `main` 分支（2026-11 快照，经 aosp-mirror GitHub 镜像取证），代码有删减、行号以实际源码为准

main 分支上的关键事实（本篇均已拉源码核实） ① Java 侧 `BLASTBufferQueue` 在 main 上位于 **`android.graphics` 包**（ViewRootImpl 第 169 行 `import android.graphics.BLASTBufferQueue;`），与 BLASTSyncEngine 配合做 BLAST 同步提交，不再经过 legacy 的 SurfaceFlinger 缓冲队列。
② `WindowManagerGlobal` 持有 `mViews` / `mRoots` / `mParams` 三个 ArrayList（第 148/150/152 行）；每个窗口对应一个 `ViewRootImpl`。
③ `ViewRootImpl.setView` 通过 `mWindowSession.addToDisplayAsUser(...)`（第 1616 行）把窗口跨进程注册到 WMS；`IWindowSession` 是 App 进程与 WMS 之间的 Binder 通道。
④ WMS 侧入口是 `addWindow()`（第 1533 行）：先 `mPolicy.checkAddPermission()`，再查 WindowToken / WindowState、处理子窗口与权限，最终 `new WindowState(...)`。
⑤ **`Toast` 在 main 上位于 `android.widget` 包**（`android.app.Toast` 已不存在，GitHub raw 404 验证）；Toast 的 TYPE_TOAST 窗口由 system_server（NotificationManagerService）代为申请 token，App 自己直接 addView 一个 TYPE_TOAST 会被拒。

## 00 全链路鸟瞰

一句话概括 Window 机制：**窗口不是 View，而是一份 WindowManager.LayoutParams + 一棵挂在 DecorView/根 View 上的视图树 + 一个 ViewRootImpl；addView 最终通过 Binder 把这份"户口"注册进 system_server 的 WindowManagerService，由 WMS 统一决定层级、位置、输入分发和 insets。**

App 进程View 树DecorView / 根 ViewWindowManagerImpl每个 Context 一份WindowManagerGlobal进程单例 · 三数组ViewRootImpl每窗口一个system_server 进程Session (IWindowSession)Binder：App ↔ WMS 的会话WindowManagerService.addWindowWindowToken / WindowState · mPolicy 校验addToDisplayAsUser (Binder)addWindow

图 0 · 窗口注册全链路：App 侧四层接力，跨进程一次 Binder，WMS 落户为 WindowState

| 角色                         | 所在进程          | 职责                                                                     |
|----------------------------|---------------|------------------------------------------------------------------------|
| `WindowManagerImpl`        | App           | ViewManager 接口的实现，携带 Context / 父窗口信息，薄壳转发给 Global                      |
| `WindowManagerGlobal`      | App（进程单例）     | 登记 `mViews/mRoots/mParams`，创建 ViewRootImpl，调用 `root.setView()`         |
| `ViewRootImpl`             | App           | 窗口的"代理总管"：持有 IWindowSession、W 静态代理、BLASTBufferQueue，驱动三大绘制流程           |
| `Session` (IWindowSession) | system_server | 每个 App 进程一个会话 Binder，把 addToDisplayAsUser 转成 `WMS.addWindow`           |
| `WindowManagerService`     | system_server | 全局窗口管理者：校验权限/类型/token，创建 WindowToken、WindowState，排 z-order，分输入与 insets |

## 01 窗口是什么：View ≠ Window

概念纠偏面试常说"Activity 就是一个 Window"，更精确的说法是：**Activity 持有一个 Window（实现类是 PhoneWindow），Window 只是"一份窗口属性 + DecorView 的容器"；真正被窗口管理器登记的对象是 ViewRootImpl 代理的 IWindow（W）。**同一个 PhoneWindow 上的 View 树只对应一个顶层窗口；PopupWindow、Dialog 则各自有独立窗口。

- **Window 是抽象概念**：`android.view.Window` 是抽象类，唯一实现是 `com.android.internal.policy.PhoneWindow`。它管 DecorView、标题、背景，不管"注册"。
- **注册靠 WindowManager**：任何想显示的东西都要走 `WindowManager.addView(view, params)`。params 里的 `type`、`token`、`flags` 决定了这个窗口是谁的、能干什么、排多高。

- **一个 View 树 = 一个窗口 = 一个 ViewRootImpl**：ViewRootImpl 是 View 树的 root parent（View.getParent() 到顶就是它），三大绘制流程（measure/layout/draw）由它统一调度。

frameworks/base/core/java/android/view/Window.java

```java
// Window.java:862-882 —— Activity attach 时把系统 WindowManager 换成"带父窗口"的本地副本
public void setWindowManager(WindowManager wm, IBinder appToken, String appName,
        boolean hardwareAccelerated) {
    mAppToken = appToken;          // Activity 的 token，来自 AMS
    mAppName = appName;
    mHardwareAccelerated = hardwareAccelerated;
    if (wm == null) {
        wm = (WindowManager) mContext.getSystemService(Context.WINDOW_SERVICE);
    }
    mWindowManager = ((WindowManagerImpl) wm).createLocalWindowManager(this);
}

void adjustLayoutParamsForSubWindow(WindowManager.LayoutParams wp) {
    if (wp.type >= FIRST_SUB_WINDOW && wp.type <= LAST_SUB_WINDOW) {
        if (wp.token == null) {       // 子窗口自动补 token：取 DecorView 的 W 对象
            View decor = peekDecorView();
            if (decor != null) { wp.token = decor.getWindowToken(); }
        }
    } else if (wp.token == null) {
        wp.token = mAppToken;          // 非子窗口默认挂 Activity token
    }
    ...
}
```

为什么要 createLocalWindowManager？ `WindowManagerImpl` 本身无状态（工作都委托给进程单例 `WindowManagerGlobal`），但每个 `WindowManagerImpl` 实例携带两个关键信息：`mParentWindow`（父 Window）与 Context（决定 display / userId）。`createLocalWindowManager(this)` 复制出一个"认了爹"的实例，后续 `addView` 时会调用 `parentWindow.adjustLayoutParamsForSubWindow()` 给窗口补 token —— **Dialog 的子窗口 token 就是这样自动补上的**。

## 02 三种窗口类型与层级

Type 决定层级`WindowManager.LayoutParams.type` 是一个 1~2999 的整数，分三档。z-order 第一排序键就是 type：数值越大越靠上（同级再比添加顺序）。源码注释写得很清楚（WindowManager.java:2031-2044）。

frameworks/base/core/java/android/view/WindowManager.java（LayoutParams 内部类）

```java
// 应用窗口：1 ~ 99
public static final int FIRST_APPLICATION_WINDOW = 1;
public static final int TYPE_BASE_APPLICATION  = 1;  // Activity 的底座窗口
public static final int TYPE_APPLICATION       = 2;  // token 必须是 Activity token
public static final int TYPE_APPLICATION_STARTING = 3;
public static final int LAST_APPLICATION_WINDOW  = 99;

// 子窗口：1000 ~ 1999，必须依附于某个父窗口
public static final int FIRST_SUB_WINDOW = 1000;
public static final int TYPE_APPLICATION_PANEL = FIRST_SUB_WINDOW;          // 1000
public static final int TYPE_APPLICATION_MEDIA = FIRST_SUB_WINDOW + 1;     // 1001
public static final int TYPE_APPLICATION_ATTACHED_DIALOG = FIRST_SUB_WINDOW + 3;

// 系统窗口：2000 ~ 2999，需要特殊权限或系统身份
public static final int FIRST_SYSTEM_WINDOW = 2000;
public static final int TYPE_STATUS_BAR = FIRST_SYSTEM_WINDOW;              // 2000
public static final int TYPE_INPUT_METHOD = FIRST_SYSTEM_WINDOW + 11;      // 2011
public static final int TYPE_TOAST = FIRST_SYSTEM_WINDOW + 5;              // 2005
public static final int TYPE_APPLICATION_OVERLAY = 2038; // 应用悬浮窗（需 SYSTEM_ALERT_WINDOW）
// LAST_SYSTEM_WINDOW = 2999；TYPE_PHONE/TYPE_SYSTEM_ALERT 等已 @deprecated → 改用 2038

```

| 档位       | type 区间       | 典型成员                                                                          | token 要求                                          | 权限要求                                                            |
|----------|---------------|-------------------------------------------------------------------------------|---------------------------------------------------|-----------------------------------------------------------------|
| **应用窗口** | `1 ~ 99`      | `TYPE_BASE_APPLICATION`、`TYPE_APPLICATION`、`TYPE_APPLICATION_STARTING`        | Activity token（AMS 发的 IBinder）                    | 无                                                               |
| **子窗口**  | `1000 ~ 1999` | `TYPE_APPLICATION_PANEL`、`TYPE_APPLICATION_MEDIA`、PopupWindow 用的 panel 类      | 父窗口的 `IWindow`（W 的 Binder）                        | 父窗口存在即可                                                         |
| **系统窗口** | `2000 ~ 2999` | `TYPE_STATUS_BAR`、`TYPE_INPUT_METHOD`、`TYPE_TOAST`、`TYPE_APPLICATION_OVERLAY` | 多数要求系统 token；`TYPE_APPLICATION_OVERLAY` 可以无 token | `INTERNAL_SYSTEM_WINDOW`（签名级）或 `SYSTEM_ALERT_WINDOW`（悬浮窗 appop） |

z-order 排序规则（简化版） WMS 给窗口分层时按 **type 值优先**：2038 的悬浮窗必然盖住 1 的 Activity；type 相同再按窗口添加顺序（后加的在上）；同一 token 内子窗口跟随父窗口。所以"悬浮窗盖不住状态栏（2000）"——不对，2000 < 2038，是悬浮窗能盖住状态栏之下的窗口，但 SystemUI 的部分高优先级窗口（如 notification shade）仍在它之上。搞不清时 `adb shell dumpsys window windows` 直接看 mBaseLayer / mSubLayer。

## 03 addView 链路：WindowManagerImpl → WindowManagerGlobal → ViewRootImpl

整条链路是**三层薄壳接力**：Impl 补 token → Global 登记 + 建 ViewRootImpl → ViewRootImpl.setView 跨进程。

### 3.1 WindowManagerImpl：补 token 后直接转发

frameworks/base/core/java/android/view/WindowManagerImpl.java

```java
// WindowManagerImpl.java:92 —— 工作全在进程单例里
private final WindowManagerGlobal mGlobal = WindowManagerGlobal.getInstance();

// WindowManagerImpl.java:156-160
@Override
public void addView(@NonNull View view, @NonNull ViewGroup.LayoutParams params) {
    applyTokens(params);   // 没有 token 时补 mDefaultToken / WindowContext token
    mGlobal.addView(view, params, mContext.getDisplayNoVerify(), mParentWindow,
            mContext.getUserId());
}

```

### 3.2 WindowManagerGlobal：登记三数组，创建 ViewRootImpl

`WindowManagerGlobal` 是每个 App 进程一个的注册中心，三份并行的 ArrayList 构成窗口登记簿：

frameworks/base/core/java/android/view/WindowManagerGlobal.java

```java
// WindowManagerGlobal.java:148-152 —— 进程内窗口登记簿（三数组按下标一一对应）
private final ArrayList<View> mViews = new ArrayList<View>();
private final ArrayList<ViewRootImpl> mRoots = new ArrayList<ViewRootImpl>();
private final ArrayList<WindowManager.LayoutParams> mParams = new ArrayList<>();

// WindowManagerGlobal.java:350-456（节选）
public void addView(View view, ViewGroup.LayoutParams params,
        Display display, Window parentWindow, int userId) {
    ...
    final WindowManager.LayoutParams wparams = (WindowManager.LayoutParams) params;
    final Context context = view.getContext();
    if (parentWindow != null) {
        parentWindow.adjustLayoutParamsForSubWindow(wparams);  // 子窗口补 token
    } else {

        // 无父窗口：硬件加速开关取应用全局设置
        if (context != null && (context.getApplicationInfo().flags
                & ApplicationInfo.FLAG_HARDWARE_ACCELERATED) != 0) {
            wparams.flags |= WindowManager.LayoutParams.FLAG_HARDWARE_ACCELERATED;
        }
    }
    ...
    synchronized (mLock) {
        int index = findViewLocked(view, false);
        if (index >= 0) {          // 同一个 View 重复 addView 直接炸
            if (mDyingViews.contains(view)) {
                mRoots.get(index).doDie();
            } else {
                throw new IllegalStateException("View ... has already been added");
            }
        }

        // 子窗口：找 token 对应的父窗口的 View，作为 panelParent 传给 WMS
        if (wparams.type >= FIRST_SUB_WINDOW && wparams.type <= LAST_SUB_WINDOW) {
            ... panelParentView = mViews.get(i);
        }
        root = new ViewRootImpl(view.getContext(), display);   // :440
        view.setLayoutParams(wparams);
        mViews.add(view); mRoots.add(root); mParams.add(wparams); // :448-450
        try {
            root.setView(view, wparams, panelParentView, userId); // :454 真正跨进程
        } catch (RuntimeException e) {
            // BadTokenException / InvalidDisplayException：回滚登记簿
            final int viewIndex = (index >= 0) ? index : (mViews.size() - 1);
            if (viewIndex >= 0) { removeViewLocked(viewIndex, true); }
            throw e;
        }
    }
}
```

细节：IWindowSession 是进程级共享的 `ViewRootImpl` 构造时通过 `WindowManagerGlobal.getWindowSession()`（WindowManagerGlobal.java:230）拿到 **IWindowSession Binder 代理——同一进程所有窗口共用一个 Session**，WMS 侧每个 App 进程对应一个 `Session` 对象。因此 WMS 能据此快速判断"这批窗口来自哪个进程、哪个 uid"。

## 04 ViewRootImpl.setView 与 IWindowSession 跨进程

`setView` 是窗口从"App 私有对象"变成"系统可见窗口"的分水岭。它做四件事：① 持有根 View、复制窗口属性；② **先** `requestLayout()` 排一次遍历（注释明确说要在注册 WMS 之前做首帧）；③ 创建输入通道，Binder 调 `addToDisplayAsUser`；④ 按返回码决定正常收尾还是抛 `BadTokenException`。

frameworks/base/core/java/android/view/ViewRootImpl.java

```java
// ViewRootImpl.java:1489-1690（节选）
public void setView(View view, WindowManager.LayoutParams attrs,
        View panelParentView, int userId) {
    synchronized (this) {
        if (mView == null) {
            mView = view;
            mWindowAttributes.copyFrom(attrs);
            mClientWindowLayoutFlags = attrs.flags;
            ...
            mAdded = true;
            int res;
            // 先排第一次遍历——确保 relayout 发生在收到系统其它事件之前
            requestLayout();
            InputChannel inputChannel = null;
            if ((mWindowAttributes.inputFeatures
                    & INPUT_FEATURE_NO_INPUT_CHANNEL) == 0) {
                inputChannel = new InputChannel();  // 输入通道，WMS 侧填充另一端
            }

            ...
            try {
                mOrigWindowType = mWindowAttributes.type;
                collectViewAttributes();
                adjustLayoutParamsForCompatibility(mWindowAttributes, ...);
                res = mWindowSession.addToDisplayAsUser(mWindow, mWindowAttributes,
                        getHostVisibility(), mDisplay.getDisplayId(), userId,
                        mInsetsController.getRequestedVisibleTypes(), inputChannel,
                        mTempInsets, mTempControls, attachedFrame, compatScale); // :1616
                ...
            } catch (RemoteException | RuntimeException e) {
                mAdded = false; mView = null;
                throw new RuntimeException("Adding window failed", e);
            } finally { ... }

            // 注册结果分流：非 ADD_OKAY 全部翻成异常
            if (res < WindowManagerGlobal.ADD_OKAY) {
                mAdded = false; ...
                switch (res) {
                    case WindowManagerGlobal.ADD_BAD_APP_TOKEN:
                    case WindowManagerGlobal.ADD_BAD_SUBWINDOW_TOKEN:
                        throw new WindowManager.BadTokenException("Unable to add window -- token "
                                + attrs.token + " is not valid; is your activity running?");
                    case WindowManagerGlobal.ADD_PERMISSION_DENIED:
                        throw new WindowManager.BadTokenException("... permission denied for type "
                                + mWindowAttributes.type);
                    case WindowManagerGlobal.ADD_INVALID_DISPLAY:
                        throw new WindowManager.InvalidDisplayException(...);
                    ...
                }
            }

            // 成功：开始监听输入事件
            if (inputChannel != null) { ... mInputEventReceiver = new WindowInputEventReceiver(...); }
            view.assignParent(this);   // View 树的父节点设为 ViewRootImpl
            ...
        }
    }
}
```

注意 `mWindow`（内部类 `W extends IWindow.Stub`）也一并传过去了——它是 **WMS 回调 App 的通道**：WMS 之后要 resized / focusChanged / insets 变更，都通过 W 反向 Binder 打回来，落到 `ViewRootImpl` 的消息队列触发 `relayout`。

BLAST 提交（main 分支） main 上 `ViewRootImpl` 第 169 行 `import android.graphics.BLASTBufferQueue;`，第 835 行持有 `mBlastBufferQueue`，在建立 Surface 时创建（:2772 附近）。渲染线程产出的 buffer 不再走 SF 的旧队列，而是由 **BLASTBufferQueue + BLASTSyncEngine 在客户端侧攒齐一帧后同步事务提交**给 SurfaceFlinger，避免掉帧不同步。走读时看到 `android.graphics.BLASTBufferQueue` 别惊讶，它就是从 android.view 搬过去的。

WindowManagerGlobalViewRootImplSession (Binder)WMS.addWindowroot.setView(view, wparams, ...)mView=view; copyFrom(attrs); mAdded=truerequestLayout() ← 先排首帧遍历addToDisplayAsUser(window, attrs, inputChannel, ...)IWindowSession · 一次性把 W、LayoutParams、insets 请求都带上addWindow(session, client, attrs, ...)mPolicy.checkAddPermission → token/type/权限校验new WindowToken / new WindowState → 排层res = ADD_OKAY（填充 inputChannel 另一端 + InsetsState）return resres<0 ? 抛 BadTokenException : assignParent(this) + 收输入事件setView 抛异常 → Global 回滚三数组并 rethrow之后：performTraversals() → relayoutWindow（再次 Binder）→ BLASTBufferQueue 提交 buffer → WMS 合成

图 4 · addView 跨进程时序：Global → ViewRootImpl.setView → IWindowSession.addToDisplayAsUser → WMS.addWindow，失败路径回滚登记簿并抛 BadTokenException

## 05 WMS addWindow 核心校验流程

WMS 收到 `addWindow` 后是一条**严格的漏斗式校验链**，任何一环不过就返回错误码（App 侧翻译成 BadTokenException / InvalidDisplayException）：

frameworks/base/services/core/java/com/android/server/wm/WindowManagerService.java

```java
// WindowManagerService.java:1533-1755（节选，漏斗从上到下）

public int addWindow(Session session, IWindow client, LayoutParams attrs, ...) {
    ① int res = mPolicy.checkAddPermission(attrs.type, isRoundedCornerOverlay,
           attrs.packageName, appOp, displayId);
       if (res != ADD_OKAY) { return res; }   // 权限第一关，未持锁执行

    synchronized (mGlobalLock) {
        ② if (session.isClientDead()) { return ADD_APP_EXITING; }

        ③ 子窗口必须有父窗口，且父窗口不能也是子窗口：
        if (type >= FIRST_SUB_WINDOW && type <= LAST_SUB_WINDOW) {
            parentWindow = windowForClientLocked(null, attrs.token, false);
            if (parentWindow == null) { return ADD_BAD_SUBWINDOW_TOKEN; }
            if (parentWindow.mAttrs.type >= FIRST_SUB_WINDOW
                    && parentWindow.mAttrs.type <= LAST_SUB_WINDOW) {
                return ADD_BAD_SUBWINDOW_TOKEN;  // 不允许"子窗口再生子窗口"
            }
        }

        ④ display 可访问性 + 重复注册检查：
        if (!displayContent.hasAccess(session.mUid)) { return ADD_INVALID_DISPLAY; }
        if (mWindowMap.containsKey(client.asBinder())) { return ADD_DUPLICATE_ADD; }

        ⑤ 应用窗口：token 必须是 ActivityRecord / WindowProcessController 级别的有效 token；
           Toast 窗口：token 必须由 NotificationManagerService 代为创建（WMS:1728 处校验，
           不过直接返回 ADD_BAD_APP_TOKEN —— 这就是 App 私自 addView TYPE_TOAST 失败的原因）：
        if (type == TYPE_TOAST) {
            if (token == null || !token.isOwnerCanManageAppTokens(session) ...) {
                return ADD_BAD_APP_TOKEN;
            }
        }

        ⑥ 系统窗口拿了应用 token：作废旧 token，按窗口自身类型新建：
        token = new WindowToken.Builder(this, client.asBinder(), type)
                .setDisplayContent(displayContent)
                .setOwnerCanManageAppTokens(session.mCanAddInternalSystemWindow)
                .build();

        ⑦ 落户：建 WindowState、DisplayPolicy 微调 attrs、防 slippery flag 被滥用：
        final WindowState win = new WindowState(this, session, client, token,
                parentWindow, appOp[0], attrs, viewVisibility, session.mUid, userId, ...);
        ...
        win.mToken.addWindow(win);   // :1845 挂到 token 的窗口列表，参与排层
    }
}

```

### 5.1 checkAddPermission：type 档位 + appop 双保险

frameworks/base/services/core/java/com/android/server/policy/PhoneWindowManager.java

```java
// PhoneWindowManager.java:3150-3230（节选）
public int checkAddPermission(int type, boolean isRoundedCornerOverlay,
        String packageName, int[] outAppOp, int displayId) {

    // 1. type 必须落在三档区间内，否则直接 ADD_INVALID_TYPE
    if (!((type >= FIRST_APPLICATION_WINDOW && type <= LAST_APPLICATION_WINDOW)

            || (type >= FIRST_SUB_WINDOW && type <= LAST_SUB_WINDOW)
            || (type >= FIRST_SYSTEM_WINDOW && type <= LAST_SYSTEM_WINDOW))) {

        return WindowManagerGlobal.ADD_INVALID_TYPE;
    }
    // 2. 应用/子窗口不需要权限；系统窗口走下面分支
    if (type < FIRST_SYSTEM_WINDOW || type > LAST_SYSTEM_WINDOW) { return ADD_OKAY; }

    if (!isSystemAlertWindowType(type)) {
        switch (type) {
            case TYPE_TOAST:
                // O 之后必须有 token（token 由通知系统发），appop 记 OP_TOAST_WINDOW
                outAppOp[0] = AppOpsManager.OP_TOAST_WINDOW;
                return ADD_OKAY;
            case TYPE_INPUT_METHOD: case TYPE_WALLPAPER: ...
                return ADD_OKAY;   // 这些交给 WMS 再查身份
        }
        return (mContext.checkCallingOrSelfPermission(INTERNAL_SYSTEM_WINDOW)
                == PERMISSION_GRANTED) ? ADD_OKAY : ADD_PERMISSION_DENIED;
    }

    // 3. 悬浮窗类（alert window）：appop = OP_SYSTEM_ALERT_WINDOW
    outAppOp[0] = AppOpsManager.OP_SYSTEM_ALERT_WINDOW;
    ...
    // targetSdkVersion >= O 的应用只能用 TYPE_APPLICATION_OVERLAY，
    // 其余 alert 类型需要 INTERNAL_SYSTEM_WINDOW（系统签名）
    if (appInfo == null || (type != TYPE_APPLICATION_OVERLAY
            && appInfo.targetSdkVersion >= O)) {
        ...  // 查 INTERNAL_SYSTEM_WINDOW，没有则 PERMISSION_DENIED
    }
```

为什么 TYPE_SYSTEM_OVERLAY / TYPE_PHONE 早就不能用了 上面的代码就是答案：`TYPE_PHONE(2002)`、`TYPE_SYSTEM_ALERT(2003)` 都属于 alert window 类，targetSdk ≥ 26 的应用用它们会先撞上"需要 INTERNAL_SYSTEM_WINDOW"这堵墙，然后退路只剩 `TYPE_APPLICATION_OVERLAY(2038)` + **SYSTEM_ALERT_WINDOW 悬浮窗权限**（Settings 里"显示在其他应用上层"那个开关，本质是 AppOps）。这就是 Android 8.0 悬浮窗新政的源码落点。

## 06 四种窗口实战对比

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">ActivityTYPE_BASE_APPLICATIONtoken = Activity tokenattach(): PhoneWindowsetWindowManager() AMS 发的 appToken✓ 全功能窗口✓ 可收输入/可获焦✗ 不可脱离生命周期由 system_server 的ActivityStarter 代管DialogTYPE_APPLICATION（默认）token = 宿主 Activityctor: new PhoneWindow()show(): addView(DecorView) 借宿主 mAppToken✓ 可获焦、可交互✗ 宿主未启动/已销毁</div>
<div class="dg-down">↓</div>
<div class="dg-node">BadTokenException传 Application Context没有 token 就会翻车ToastTYPE_TOAST (2005)token = NMS 代发show(): enqueueToast</div>
<div class="dg-down">↓</div>
<div class="dg-node">NMS 排队并批准</div>
<div class="dg-down">↓</div>
<div class="dg-node">TN.show(windowToken)✓ 不需要 appop/权限✗ FLAG_NOT_TOUCHABLE✗ Android 11+ 自定义 Toast 后台不显示App 不直接 addView，窗口由 NMS 批 tokenPopupWindowpanel 类子窗口token = anchor 的窗口showAsDropDown(): createPopupLayoutParams</div>
<div class="dg-down">↓</div>
<div class="dg-node">invokePopup</div>
<div class="dg-down">↓</div>
<div class="dg-node">addView✓ 可定制交互/获焦✗ 依赖 anchor 存活✗ 依附窗口隐藏则消失默认 FLAG_NOT_FOCUSABLEsetFocusable(true) 可改</div>
</div>
</div>

图 6 · 四种窗口的 type / token / 权限 / 限制速览：关键差异全部在"token 从哪来"

### 6.1 Activity：窗口随生命周期由 AMS 体系全托管

- `ActivityThread.performLaunchActivity → activity.attach()` 里创建 `PhoneWindow` 并调 `window.setWindowManager(wm, mToken, ...)`，token 是 AMS 在启动 Activity 时就发好的 ActivityRecord token。
- 开发者从不手动 `addView`：Activity 可见时由 `ActivityThread.handleResumeActivity` 调 `wm.addView(decor, ...)`，销毁时 remove。token 有效期与 Activity 生命周期严格同步，所以"token 正在退出"会直接 ADD_APP_EXITING。

### 6.2 Dialog：借宿主 token 的应用窗口

frameworks/base/core/java/android/app/Dialog.java

```java
// Dialog.java:206-208 —— 构造时就拿到了上下文的 WindowManager
mWindowManager = (WindowManager) context.getSystemService(Context.WINDOW_SERVICE);
...
final Window w = new PhoneWindow(mContext);

// Dialog.java:311-367 show()（节选）
public void show() {
    if (mShowing) { ... return; }
    if (!mCreated) { dispatchOnCreate(null); }
    onStart();
    mDecor = mWindow.getDecorView();
    ...
    WindowManager.LayoutParams l = mWindow.getAttributes();
    ...
    mWindowManager.addView(mDecor, l);   // 走标准 addView 链路，token 借宿主
    mShowing = true;
    sendShowMessage();
}

```

BadTokenException 经典现场 用 `Application Context` 创建 Dialog（没有 Activity token），或者在 `finish()` 之后、异步回调里 `dialog.show()`——`adjustLayoutParamsForSubWindow` 补不到有效 token 或 token 已失效，WMS 返回 `ADD_BAD_APP_TOKEN`，ViewRootImpl 翻译成 `"Unable to add window -- token ... is not valid; is your activity running?"`。解法：永远用当前 Activity 做 Dialog 的 context，show 前判断 `isFinishing()` / `isDestroyed()`。

### 6.3 Toast：token 由通知系统代发，App 不亲手 addView

Toast 是四种里唯一"窗口注册由 system_server 主导"的：`Toast.show()` 只是向 `NotificationManagerService` 排队申请；NMS 批准后**自己创建 Toast 窗口的 token 并回调 App**，App 的 TN 收到 token 才去 addView。

frameworks/base/core/java/android/widget/Toast.java（main 分支，android.app.Toast 已 404）

```java
// Toast.java:198-247 show()（节选）
public void show() {
    ...
    INotificationManager service = getService();
    String pkg = mContext.getOpPackageName();
    TN tn = mTN;
    ...
    if (mNextView != null) {
        // 自定义 view Toast → enqueueToast
        wasEnqueued = service.enqueueToast(pkg, mToken, tn, mDuration, isUiContext, displayId);
    } else {
        // 文本 Toast → enqueueTextToast（系统直接渲染，不出 App 进程）
        wasEnqueued = service.enqueueTextToast(pkg, mToken, mText, mDuration, ...);
    }
    ...
}

// Toast.java:632  TN 是 ITransientNotification.Stub —— NMS 回调 App 的接口
public static class TN extends ITransientNotification.Stub { ... }

// Toast.java:739-754 —— NMS 批了 token 之后才回调过来
public void show(IBinder windowToken) {
    mHandler.obtainMessage(SHOW, windowToken).sendToTarget();
}
public void handleShow(IBinder windowToken) { ... }
```

frameworks/base/core/java/android/widget/ToastPresenter.java

```java
// ToastPresenter.java:148 —— TN.handleShow 里由 presenter 设 type 并 addView
params.type = WindowManager.LayoutParams.TYPE_TOAST;
params.token = windowToken;   // NMS 发的 token，App 自造无效
...
mWindowManager.addView(mView, mParams);
```

Android 11 (R) 之后的 Toast 悬浮限制 targetSdk ≥ 31 的应用在**后台**时 `setView()` 的自定义 Toast 会被系统丢弃（只显示文本占位或完全不显示）；且所有 Toast 都是 `FLAG_NOT_TOUCHABLE`，不能收点击。想后台弹"类 Toast"的悬浮内容，只能走 `TYPE_APPLICATION_OVERLAY` + 悬浮窗权限。另外 WMS 侧（上文 ⑤）会校验 TYPE_TOAST 的 token 必须由 NMS 发放，App 亲手 addView 一个 TYPE_TOAST 在新系统上就是 `ADD_BAD_APP_TOKEN`。

### 6.3.1 PopupWindow：依附 anchor 的子窗口（panel）

frameworks/base/core/java/android/widget/PopupWindow.java

```java
// PopupWindow.java:1614-1624 createPopupLayoutParams（节选）
protected final WindowManager.LayoutParams createPopupLayoutParams(IBinder token) {
    final WindowManager.LayoutParams p = new WindowManager.LayoutParams();
    p.type = mWindowLayoutType;   // 默认 TYPE_APPLICATION_PANEL（子窗口档）
    p.token = token;              // anchor.getApplicationWindowToken()
    ...
}

// PopupWindow.java:1570-1580 invokePopup
private void invokePopup(WindowManager.LayoutParams p) {
    ...
    mWindowManager.addView(decorView, p);   // 同一条 addView 链路
}
```

PopupWindow 传的 token 是 **anchor View 的 application window token**，type 落在子窗口档（1000~1999），所以它天然受宿主窗口约束：宿主不可见它就没了。默认 `FLAG_NOT_FOCUSABLE`；`setFocusable(true)` 后才能收按键事件（同时会吃掉返回键，需要自己处理 dismiss）。

| 维度         | Activity                   | Dialog                   | Toast                     | PopupWindow                          |
|------------|----------------------------|--------------------------|---------------------------|--------------------------------------|
| 窗口类型       | `TYPE_BASE_APPLICATION(1)` | `TYPE_APPLICATION`（应用档）  | `TYPE_TOAST(2005)`        | `TYPE_APPLICATION_PANEL(1000)` 等子窗口档 |
| token 来源   | AMS 的 Activity token       | 宿主 Activity 的 mAppToken  | **NMS 代发**                | anchor View 的 window token           |
| 谁调 addView | ActivityThread（托管）         | Dialog.show()            | TN.handleShow（NMS 批准后）    | PopupWindow.invokePopup()            |
| 能否收输入      | 能，可获焦                      | 能（除非 FLAG_NOT_FOCUSABLE） | 不能（NOT_TOUCHABLE）         | setFocusable(true) 后能                |
| 权限         | 无                          | 无（靠 token）               | 无（appop: OP_TOAST_WINDOW） | 无（靠 anchor）                          |
| 典型崩溃       | —                          | BadTokenException        | R+ 后台自定义 Toast 不显示        | WindowLeaked（没 dismiss 就退页面）         |

## 07 WindowInsets 传递概览

Android 11+ 的 insets 体系是"声明式"的：**App 在 addView/relayout 时把"我想看到哪些 insets"（`requestedVisibleTypes`）随参数一起报给 WMS，WMS 把最新的 `InsetsState` 和 `InsetsSourceControl` 随 relayout 回执下发**，App 侧的 `InsetsController` 据此做动画和消费。

- **上行**：`addToDisplayAsUser(..., mInsetsController.getRequestedVisibleTypes(), ..., mTempInsets, mTempControls, ...)`——注意入参里就带了 insets 相关字段；后续变化走 `relayoutWindow` 同一通道。
- **下行**：WMS 侧每个窗口保存 `InsetsState`；状态栏/导航栏/IME 都是 `InsetsSourceProvider`。变化时通过 `IWindow` 回调 `insetsChanged` → App `ViewRootImpl.handleInsetsControlChanged` → 分发到 View 树（`OnApplyWindowInsetsListener`）。
- **兼容开关**：`adjustLayoutParamsForCompatibility`（setView 内调用）会按 targetSdk 自动处理 fitsSystemWindows / systemBars 行为；`ViewRootImpl` 里 `controlInsetsForCompatibility` 保证老代码不崩。

与 BLAST 的关系 insets 状态随 relayout 回执走 Binder，buffer 提交走 BLASTBufferQueue 的 SurfaceFlinger 事务，两条通道分开。所以 App 侧看到 insets 变化到真正"无黑边"的画面，中间隔着一次 relayout + 一次 BLAST 同步提交——分析"键盘弹起闪一下"时要两条线一起抓。

## 08 面试问答

Q1：View 和 Window 的关系？一个 View 树一定是一个窗口吗？

不一定。**窗口 = 通过 WindowManager.addView 注册过的一个顶层视图树 + LayoutParams**。Activity 的整棵 DecorView 树是一个窗口；PopupWindow 的 popupContent 是另一个窗口。View 要显示必须"入籍"某个窗口：View.getParent() 一路向上到 ViewRootImpl，ViewRootImpl 就是窗口在 App 侧的化身。反过来，没有 WindowManager.addView 的 View 只能作为子 View 挂在别的窗口里。

Q2：为什么 Dialog 用 Application Context 会崩，PopupWindow 不会？

Dialog 默认 type 是应用窗口，需要 **Activity token**；Application Context 没有挂任何 Window，`mAppToken` 为空，WMS 返回 ADD_BAD_APP_TOKEN → BadTokenException。PopupWindow 走子窗口档，token 可以取 anchor View 的 application window token（`anchor.getApplicationWindowToken()`），跟创建时用的 Context 是不是 Activity 关系不大——但 anchor 所在窗口必须有效。

Q3：addView 一定要在主线程吗？为什么？

ViewRootImpl 构造时记录 `mThread`，setView 之后的 checkThread() 校验只有创建线程能改 View 树。addView 本身是加在 WindowManagerGlobal 锁上的，技术上其他线程也能调，但后续 requestLayout → performTraversals 会在创建线程跑，混用会破坏 View 树一致性，所以约定主线程。Toast 的 TN 特意自带 Handler 切线程也是同理。

Q4：BadTokenException 有哪些触发码？分别对应什么场景？

ViewRootImpl.setView 里 switch 的六个典型：`ADD_BAD_APP_TOKEN`（token 无效/不匹配，如 Dialog 用 Application Context、Activity 未启动、App 私造 TYPE_TOAST token）、`ADD_BAD_SUBWINDOW_TOKEN`（父窗口不存在或父也是子窗口）、`ADD_NOT_APP_TOKEN`（token 不是应用级）、`ADD_APP_EXITING`（token 对应 Activity 正在退出）、`ADD_DUPLICATE_ADD`（同一 W 重复注册）、`ADD_PERMISSION_DENIED`（type 权限不够，如非法 alert 窗口）。

Q5：为什么 Activity 切后台后弹 Dialog 容易崩？系统怎么缓解？

后台 Activity 可能已被 stop 甚至销毁，token 对应的 ActivityRecord 进入退出流程，WMS addWindow 返回 ADD_APP_EXITING。缓解：Dialog.show() 前判 `isFinishing()/isDestroyed()`；或用 `DialogFragment`（生命周期绑定，重建自动恢复）；framework 侧 WindowManagerGlobal.addView 的 catch 会回滚三数组，避免留下半初始化的 ViewRootImpl。

Q6：Toast 在 Android 11+ 有什么限制？App 能不能自己 addView 一个 TYPE_TOAST？

不能。WMS.addWindow 对 TYPE_TOAST 校验 token 必须由通知系统（NMS）发放（PhoneWindowManager.checkAddPermission 里 O 之后要求 toast 必须带 token，appop 记 OP_TOAST_WINDOW；WMS 侧 token 校验不过直接 ADD_BAD_APP_TOKEN）。Android 11 起限制再加码：targetSdk ≥ 31 的应用在后台时自定义 view Toast 被丢弃；Toast 窗口始终 FLAG_NOT_TOUCHABLE，不能交互。

Q7：应用悬浮窗正确的打开方式？z-order 谁大？

必须 `TYPE_APPLICATION_OVERLAY(2038)` + `Settings.canDrawOverlays()`（SYSTEM_ALERT_WINDOW appop）授权，FLAG_NOT_FOCUSABLE 起步。2038 > 所有应用窗口 type，所以能盖在 Activity/Dialog 上；但盖不过 2000 档里更靠后的系统关键窗口（如输入法 2011、某些 SystemUI 面板——注意 2038 大于 2011，悬浮窗实际能盖过输入法，但会被状态栏扩展面板等高优先级窗口盖住，以 dumpsys 实测为准）。

Q8：IWindowSession 和 IWindow（W）各是什么？为什么有两个 Binder？

方向不同：**IWindowSession 是 App → WMS 的会话通道**（每进程一个，addWindow/relayout/remove 都走它）；**IWindow(W) 是 WMS → App 的窗口句柄**（每窗口一个，收 resized/focusChanged/insetsChanged 回调）。一进一出，避免 WMS 主动找 App 时还要遍历会话；同时 Session 携带 uid/pid，WMS 的权限检查直接用得上。

## 09 调试索引

### 9.1 dumpsys 三板斧

```bash

# 所有窗口全景：type / token / 层级 / frame 一网打尽

adb shell dumpsys window windows

# 按应用过滤（找自己窗口的 mToken、mAttrs、mBaseLayer）

adb shell dumpsys window windows | grep -E "Window #|mOwnerUid|package"

# insets 状态与 IME 源

adb shell dumpsys window | grep -A 20 "InsetsState"

# Toast 队列（NMS 侧）

adb shell dumpsys notification --noredact | grep -i toast
```

### 9.2 App 进程内自查：WindowManagerGlobal.getInstance()

```java
// 进程内所有窗口的登记簿直接可读，Debug 还原现场利器
WindowManagerGlobal global = WindowManagerGlobal.getInstance();
for (int i = 0; i < global.getInstanceCount(); i++) {
    Log.d("WM", "view=" + global.getRootViews().get(i)
            + " params=" + global.getViewRootNames()[i]);
}
```

- `WindowManagerGlobal.getInstance().getRootViews()`：拿进程内全部根 View，常用于自动化测试/悬浮窗泄漏排查。
- `adb shell dumpsys activity top`：看当前 Activity 的 View 层级，和 window windows 的 token 对着看。
- 触发 BadTokenException 时，看异常 message 里的 token 字符串，去 `dumpsys window windows` / `dumpsys activity activities` 里搜这个 hash——搜不到就是 token 已销毁。

## 10 一页速查

| 考点               | 一句话答案                                                                                                                                                                 |
|------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| View vs Window   | 窗口是"注册进 WMS 的视图树+LayoutParams"；View 树入籍才有 Window，代理者是 ViewRootImpl                                                                                                    |
| addView 链路       | `WindowManagerImpl.addView`（补 token）→ `WindowManagerGlobal.addView`（三数组登记 + new ViewRootImpl）→ `ViewRootImpl.setView` → Binder `addToDisplayAsUser` → `WMS.addWindow` |
| 窗口三档             | 应用 1~99（Activity token）；子窗口 1000~1999（父窗口 token）；系统 2000~2999（权限/系统 token）；z-order 首要按 type                                                                           |
| Session vs W     | IWindowSession：App→WMS 会话（每进程一个）；IWindow(W)：WMS→App 回调句柄（每窗口一个）                                                                                                       |
| WMS.addWindow 校验 | checkAddPermission → client 未死 → 子窗口父链 → display 访问 → 重复注册 → token/type 匹配 → new WindowState                                                                          |
| Activity 窗口      | attach 创建 PhoneWindow，token 来自 AMS，ActivityThread 托管 addView/removeView                                                                                               |
| Dialog           | show() 里 addView(DecorView)，借宿主 token；Application Context / 宿主退出 → BadTokenException                                                                                  |
| Toast            | show() 只向 NMS 排队；NMS 发 token 后回调 TN.show(IBinder)；type=TYPE_TOAST；R+ 后台自定义 Toast 不显示、不可触摸                                                                             |
| PopupWindow      | token=anchor 的 window token，type 子窗口档，invokePopup → addView；依赖宿主窗口存活                                                                                                  |
| 悬浮窗              | TYPE_APPLICATION_OVERLAY(2038) + SYSTEM_ALERT_WINDOW appop；TYPE_PHONE/TYPE_SYSTEM_ALERT 自 26 起对三方失效                                                                   |
| insets 通道        | 上行 requestedVisibleTypes（随 addView/relayout），下行 InsetsState/Control（随 relayout 回执 + IWindow 回调）                                                                       |
| 调试               | `adb shell dumpsys window windows`（token/层级/frame）、`WindowManagerGlobal.getInstance()`（进程内登记簿）、异常里 token hash 反查                                                      |

延伸阅读（本系列） 下一篇可衔接：WMS 窗口容器树（DisplayContent → WindowToken → WindowState）与输入分发（InputDispatcher 按窗口焦点路由）——理解了本篇的 WindowToken/WindowState，容器树只是"按 type 再分桶"。
{% endraw %}
