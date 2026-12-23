---
title: "WMS 与渲染管线：一帧画面的旅程"
date: 2026-12-23 08:07:00 +0800
layout: post
toc: true
description: "VSYNC → Choreographer.doFrame → ViewRootImpl.performTraversals → RenderThread / HardwareRe…"
categories: [Framework]
tags: [Knowledge, Android, Framework]
permalink: /kb/framework/06-wms-rendering-study-notes/
---
{% raw %}

# WMS 与渲染管线：一帧画面的旅程

VSYNC → Choreographer.doFrame → ViewRootImpl.performTraversals → RenderThread / HardwareRenderer → BLASTBufferQueue → SurfaceFlinger　·　基于 AOSP `main` 分支（2026-11 快照；native 侧取自同期 LineageOS 镜像），代码有删减、行号以实际源码为准

相对 Android 11 及更早认知的主要变化（2026-11 main 分支） ① Java 侧 `BLASTBufferQueue` 已从 `android.view` 迁到 `android.graphics.BLASTBufferQueue`，蜕化为纯 JNI 壳（213 行），真正的工作全部在 `frameworks/native/libs/gui/BLASTBufferQueue.cpp` 完成。
② `SurfaceFlinger` 不再有 `onMessageReceived(INVALIDATE/REFRESH)`，主循环拆为 `commit()`（2701 行）与 `composite()`（2849 行）两个阶段，由 Scheduler 驱动，多显示器各自有 FrameTarget。
③ `ViewRootImpl.draw()` 的硬件路径统一走 `mAttachInfo.mThreadedRenderer.draw()`，软件 `mSurface.lockCanvas` 路径只剩兜底；`ThreadedRenderer` 本身已是 `HardwareRenderer` 的别名场景。
④ jank 上报出现两条新通道：`SurfaceControl.OnJankDataListener`（native jank data 回调）与 SF 的 `FrameTimeline`（perfetto 可见）。
⑤ `doFrame()` 新增 **buffer stuffing recovery**：App 侧 buffer 堵塞时可主动 OFFSET 或 DELAY_FRAME，而不是硬着头皮画。

## 00 全链路鸟瞰

一句话 **一帧 = VSYNC 唤醒 App 主线程执行 measure/layout/记录 DisplayList，RenderThread 完成绘制并由 BLASTBufferQueue 以一个原子 Transaction 把 buffer 直接提交给 SurfaceFlinger，SF 在下一个 VSYNC 选择图层合成上屏**；WMS 全程不碰像素，只管理 WindowState / SurfaceControl 的窗口元数据与 z 序。

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">App 进程ChoreographerdoFrame：5 类回调ViewRootImplperformTraversalsRenderThreadHardwareRenderer 绘制BLASTBufferQueuebuffer</div>
<div class="dg-down">↓</div>
<div class="dg-node">TransactionCALLBACK_TRAVERSALmeasure / layout / drawsync + drawDisplayEventReceiverVSYNC-sf</div>
<div class="dg-down">↓</div>
<div class="dg-node">VSYNC-appWMS / system_serverWindowState · SurfaceControl · z 序SurfaceFlingercommit</div>
<div class="dg-down">↓</div>
<div class="dg-node">compositeDisplay / HWC上屏，发下一个 VSYNConVsync（异步消息）relayout / WindowState 元数据Transaction.apply()（BLAST 直提）presenthw vsync 周期驱动</div>
</div>
</div>

图 0：一帧全链路鸟瞰 —— 主线程做布局与录制，RenderThread 做绘制，BLAST 做原子提交，SF 做合成

### 角色表

| 角色        | 进程                | 关键类 / 文件                                       | 职责一句话                       |
|-----------|-------------------|------------------------------------------------|-----------------------------|
| VSYNC 分发  | SF → App          | `DisplayEventReceiver` / `DispSyncSource`      | 把硬件 vsync 派发给 App 主线程       |
| 帧调度       | App               | `android.view.Choreographer`                   | 按 5 类回调排序执行帧任务              |
| 视图三步曲     | App               | `ViewRootImpl`                            | measure / layout / draw 编排  |
| 绘制        | App（RenderThread） | `HardwareRenderer` + libhwui                   | DisplayList sync 与 GPU 渲染   |
| buffer 提交 | App               | `android.graphics.BLASTBufferQueue`（native 实现） | buffer 打包进 Transaction 原子上送 |
| 窗口管理      | system_server     | `WindowManagerService` / `WindowState`         | 窗口生命周期、层级、 insets、输入通道      |
| 合成        | surfaceflinger    | `SurfaceFlinger::commit/composite`             | 按 z 序合成图层并送显                |

## 01 VSYNC 与 Choreographer.doFrame

App 想画一帧，第一步不是画，而是**预约下一个 VSYNC**。`View.invalidate()` / `requestLayout()` 最终都会走到 `Choreographer.postCallbackDelayedInternal()`，若开了 VSYNC（`USE_VSYNC`，真机恒为 true），则通过 `scheduleVsyncLocked()` 向 SurfaceFlinger 申请一次 app-phase VSYNC。

core/java/android/view/Choreographer.java · 回调类型定义（节选）

```java
public static final int CALLBACK_INPUT = 0;            // 输入：最先，保证响应延迟最小
public static final int CALLBACK_ANIMATION = 1;       // 动画：属性动画、Choreographer.FrameCallback
public static final int CALLBACK_INSETS_ANIMATION = 2;// insets 动画：需要"gather"所有更新
public static final int CALLBACK_TRAVERSAL = 3;       // 遍历：performTraversals 挂在这里
public static final int CALLBACK_COMMIT = 4;          // 提交：修正下一帧时间基
private static final int CALLBACK_LAST = CALLBACK_COMMIT;

```

VSYNC 到达时，native 层回调 `FrameDisplayEventReceiver.onVsync()`。注意它**并不直接执行 doFrame**，而是把消息 post 到主线程 Handler（`setAsynchronous(true)`），让 vsync 消息排在时间戳之前的普通消息之后，避免饿死消息队列：

core/java/android/view/Choreographer.java · FrameDisplayEventReceiver（节选）

```java
private final class FrameDisplayEventReceiver extends DisplayEventReceiver implements Runnable {
    @Override
    public void onVsync(long timestampNanos, long physicalDisplayId, int frame,
            VsyncEventData vsyncEventData) {
        // …若 timestamp 在未来则钳制（HAL 时间基错误告警）…
        mTimestampNanos = timestampNanos;
        mFrame = frame;
        mLastVsyncEventData.copyFrom(vsyncEventData);
        Message msg = Message.obtain(mHandler, this);
        msg.setAsynchronous(true);
        mHandler.sendMessageAtTime(msg, timestampNanos / TimeUtils.NANOS_PER_MS);
    }

    @Override
    public void run() {
        mHavePendingVsync = false;
        doFrame(mTimestampNanos, mFrame, mLastVsyncEventData);
    }
}
```

`doFrame()` 里有两件值得注意的事：一是 **jitter 重同步**——若当前时间比预期帧时间晚了超过一个周期（掉帧），会把 frameTime 对齐回最近的 VSYNC 网格（`resynced = true`），并打印经典的 "Skipped N frames! The application may be doing too much work on its main thread."；二是新版加入了 **buffer stuffing recovery**——检测 App 侧积压 buffer 过多时可以主动跳帧恢复。
之后按固定顺序执行五类回调：

core/java/android/view/Choreographer.java · doFrame() 尾段（节选）

```java
AnimationUtils.lockAnimationClock(frameTimeNanos / TimeUtils.NANOS_PER_MS,
        timeline.mExpectedPresentationTimeNanos);

mFrameInfo.markInputHandlingStart();
doCallbacks(Choreographer.CALLBACK_INPUT, frameIntervalNanos);

mFrameInfo.markAnimationsStart();
doCallbacks(Choreographer.CALLBACK_ANIMATION, frameIntervalNanos);
doCallbacks(Choreographer.CALLBACK_INSETS_ANIMATION, frameIntervalNanos);

mFrameInfo.markPerformTraversalsStart();
doCallbacks(Choreographer.CALLBACK_TRAVERSAL, frameIntervalNanos);  // → performTraversals

doCallbacks(Choreographer.CALLBACK_COMMIT, frameIntervalNanos);     // 修正 mLastFrameTimeNanos
```

为什么 COMMIT 放最后？ `doCallbacks(CALLBACK_COMMIT)` 在所有阶段跑完后检查 jitter：如果到 COMMIT 为止已经迟了 2 帧以上，就把 `mLastFrameTimeNanos` 往前修，保证下一帧的 frameTime **永远单调递增**、不会因为迟到而出现"时间倒流"，动画插值才不会抖动。TRAVSERSAL 里 `ViewRootImpl` 还可能反向注册下一帧回调，所以 COMMIT 必须收尾。

## 02 ViewRootImpl.performTraversals

`CALLBACK_TRAVERSAL` 阶段执行的正是 `ViewRootImpl.performTraversals()`（3454 行起，全文件约 900 行的方法，Android Framework 里最著名的"巨无霸"）。它的骨架是三步：

core/java/android/view/ViewRootImpl.java · performTraversals 三步（节选）

```java
// ① measure：窗口尺寸变化或首次时执行
if (!mStopped || mReportNextDraw) {
    if (mWidth != host.getMeasuredWidth() || mHeight != host.getMeasuredHeight() || …) {
        int childWidthMeasureSpec = getRootMeasureSpec(mWidth, lp.width, lp.privateFlags);
        int childHeightMeasureSpec = getRootMeasureSpec(mHeight, lp.height, lp.privateFlags);
        performMeasure(childWidthMeasureSpec, childHeightMeasureSpec);
        // lp.horizontalWeight / verticalWeight > 0 时会再 measure 一次分权重
    }
}

// ② layout：本帧请求过 layout 才执行
final boolean didLayout = layoutRequested && (!mStopped || mReportNextDraw);
if (didLayout) {
    performLayout(lp, mWidth, mHeight);
    // 透明区域收集、dispatchOnGlobalLayout 等…
}

// ③ draw：见下文 draw()；由 performDraw() 调入
```

在 measure 之前还有一段同样关键：`relayoutWindow()` —— 通过 `IWindowSession.relayout()` 走 binder 到 system_server 的 WMS，拿回窗口新尺寸、Surface 变化标志位（`RELAYOUT_RES_*`）。这是 **App 渲染链路里少数几次跨进程**（BLAST 之后跨进程的次数大幅减少，见 §4）。

### draw()：dirty 区域与硬件路径

core/java/android/view/ViewRootImpl.java · draw()（节选）

```java
private boolean draw(boolean fullRedrawNeeded, SurfaceSyncGroup activeSyncGroup, boolean syncBuffer) {
    Surface surface = mSurface;
    if (!surface.isValid()) return false;
    …
    final Rect dirty = mDirty;
    if (fullRedrawNeeded) {
        dirty.set(0, 0, (int) (mWidth * appScale + 0.5f), (int) (mHeight * appScale + 0.5f));
    }
    …
    boolean useAsyncReport = false;
    if (!dirty.isEmpty() || mIsAnimating || accessibilityFocusDirty) {
        if (isHardwareEnabled()) {
            if (invalidateRoot) mAttachInfo.mThreadedRenderer.invalidateRoot();
            dirty.setEmpty();   // 硬件加速：dirty rect 到此为止，之后整树录制
            final boolean updated = updateContentDrawBounds();
            …
            useAsyncReport = true;   // 允许 RenderThread 异步上报帧完成
            …
            mAttachInfo.mThreadedRenderer.draw(mView, mAttachInfo, this);
        } else {

            // 软件路径：mSurface.lockCanvas(...) → mView.draw(canvas) → unlockAndPost
        }
    }
    …
}
```

dirty 区域在硬件加速下的真相 `mDirty` 只用于判断"要不要画"（`!dirty.isEmpty()`）。一旦走硬件路径，立即 `dirty.setEmpty()` —— 因为 DisplayList 是**整棵 RenderNode 树重新录制**，GPU 渲染的粒度是整个 buffer，脏区优化只对软件画布（`lockCanvas`）真正生效。硬件路径的"脏区"以 **buffer damage region** 的形式随 Transaction 交给 SF，用于合成侧的优化，而不是缩小 App 的绘制范围。

## 时序图①：一帧主链路（VSYNC → 提交）

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">SF VSYNC主线程RenderThreadSurfaceFlingeronVsync</div>
<div class="dg-down">↓</div>
<div class="dg-node">post 异步消息Choreographer.doFrameINPUT</div>
<div class="dg-down">↓</div>
<div class="dg-node">ANIMATION</div>
<div class="dg-down">↓</div>
<div class="dg-node">INSETS</div>
<div class="dg-down">↓</div>
<div class="dg-node">TRAVERSAL</div>
<div class="dg-down">↓</div>
<div class="dg-node">COMMITperformTraversalsmeasurelayoutrelayoutWindow（binder，仅必要时）ThreadedRenderer.draw：sync RenderNode 树syncAndDrawFrame：GPU 渲染画进 BBQ 的 bufferBBQ：Transaction.apply(buffer+可见性)commit（latch buffers）composite（HWC / GPU 合成）present下一帧…buffer 释放回调 / TransactionCommittedCallback</div>
</div>
</div>

图 1：一帧的主链路时序 —— 主线程与 RenderThread 分工，BLAST 把"buffer + 图层状态"作为原子事务提交给 SF

## 03 RenderThread 与 HardwareRenderer.syncAndDrawFrame

`ThreadedRenderer.draw()` 内部走 `createRenderRequest().setVsyncTime(...).syncAndDraw()`，核心是两步：**sync**（把主线程录好的 RenderNode 树同步给 RenderThread，必要的阻塞）+ **draw**（RenderThread 异步执行 GPU 渲染）。Java 层一行代码收口：

graphics/java/android/graphics/HardwareRenderer.java（节选）

```java
@SyncAndDrawResult
public int syncAndDrawFrame(@NonNull FrameInfo frameInfo) {
    return nSyncAndDrawFrame(mNativeProxy, frameInfo.frameInfo, frameInfo.frameInfo.length);
}

// FrameRenderRequest.syncAndDraw() 中：
public int syncAndDraw() {
    int syncResult = syncAndDrawFrame(mFrameInfo);
    if (mWaitForPresent && (syncResult & SYNC_FRAME_DROPPED) == 0) {
        fence();  // 仅 surfaceRedrawNeeded 等场景才阻塞等 present，默认 false 保流水线
    }
    return syncResult;
}

```

libs/hwui/jni/android_graphics_HardwareRenderer.cpp（节选）

```cpp
static int android_view_ThreadedRenderer_syncAndDrawFrame(JNIEnv* env, jobject clazz,
        jlong proxyPtr, jintArray frameInfo, jint frameInfoCount) {
    HardwareRenderer* proxy = reinterpret_cast<HardwareRenderer*>(proxyPtr);
    LOAD_FRAME_INFO(env, frameInfo, frameInfo, frameInfoCount);
    const auto& integral = frame.toRaw();
    return proxy->syncAndDrawFrame();   // 进入 libhwui：sync RenderNode → DrawFrameTask
}
```

返回值是位标志：`SYNC_OK` / `SYNC_LOST_SURFACE_REWARD_IF_FOUND` / `SYNC_INVALIDATE_REQUIRED` / `SYNC_FRAME_DROPPED`。`frameInfo` 数组里带着 vsyncId、deadline 等时间戳，RenderThread 会把它们写进 **FrameTimeline**，SF 侧据此判定本帧是否"如愿在上屏 deadline 前完成"——这是 §7 jank 判定的数据源。

### 流水线节奏：VSYNC 对齐与 pipeline depth

VSYNC:T0T1T2T3主线程 UI 线程RenderThreadbuffer 传输/排队Display 显示doFrame(A)doFrame(B)render(A)render(B)queue A → SF latchqueue B → SF latchDisplay 显示 ADisplay 显示 B帧 A：T0 开始 UI 线程 → T3 才上屏 = 输入到显示约 3 帧（pipeline depth）各阶段流水并行，掉一帧即空档

图 2：三张流程图之二 —— VSYNC 对齐的三段流水线。T0 的帧在 T3 上屏：UI 线程、RenderThread、SF 各占一拍，这就是"延迟 2~3 帧"的来源

节奏要点 ① 每一拍内 UI 线程与 RenderThread **流水并行**：UI 线程在准备帧 B 时，RenderThread 在画帧 A。
② 输入 → 显示的延迟固定为约 2~3 个 VSYNC 周期；这不是 bug，是流水线深度（pipeline depth）。
③ 任一阶段超过 16.7ms（120Hz 为 8.3ms），该帧整体右移一拍 —— 表现为掉一帧、画面停顿一拍。

## 04 BLASTBufferQueue 提交 buffer（Android 12+）

`ViewRootImpl` 在 Surface 就绪时创建 BBQ，并把 `mSurface.transferFrom(blastSurface)` —— 也就是说 **App 的 View 树画进的是 BBQ 的 Surface，而不是直接持有 IGraphicBufferProducer 的旧 Surface**：

core/java/android/view/ViewRootImpl.java · updateBlastSurfaceIfNeeded()（节选）

```java
void updateBlastSurfaceIfNeeded() {
    if (!mSurfaceControl.isValid()) return;
    if (mBlastBufferQueue != null && mBlastBufferQueue.isSameSurfaceControl(mSurfaceControl)) {
        mBlastBufferQueue.update(mSurfaceControl, mSurfaceSize.x, mSurfaceSize.y,
                mWindowAttributes.format);
        return;
    }
    if (mBlastBufferQueue != null) mBlastBufferQueue.destroy();
    mBlastBufferQueue = new BLASTBufferQueue(mTag, mSurfaceControl,
            mSurfaceSize.x, mSurfaceSize.y, mWindowAttributes.format);
    mBlastBufferQueue.setTransactionHangCallback(sTransactionHangCallback);

    // 同一 VRI 的多个 BBQ 必须共用 applyToken，避免乱序提交
    mBlastBufferQueue.setApplyToken(mBbqApplyToken);
    Surface blastSurface = addSchandleToVriSurface()
            ? mBlastBufferQueue.createSurfaceWithHandle() : mBlastBufferQueue.createSurface();
    mSurface.transferFrom(blastSurface);
}
```

Java 侧的 `BLASTBufferQueue`（注意包名已是 `android.graphics`）只是 native 对象的句柄：

graphics/java/android/graphics/BLASTBufferQueue.java（节选）

```java
public final class BLASTBufferQueue {
    // Note: This field is accessed by native code.

  public long mNativeObject;  // BLASTBufferQueue*
    private static native long nativeCreate(String name, boolean updateDestinationFrame);
    private static native Surface nativeGetSurface(long ptr, boolean includeSurfaceControlHandle);
    …
    /** Merge the transaction passed in to the next transaction in BlastBufferQueue. */
    public void mergeWithNextTransaction(SurfaceControl.Transaction t, long frameNumber) {
        nativeMergeWithNextTransaction(mNativeObject, t.mNativeObject, frameNumber);
    }
}

```

native 侧才是本体：`Surface::queueBuffer`（BBQ 的 Surface）触发 `onFrameAvailable`，BBQ 把 acquire 到的 buffer 塞进一个 `SurfaceComposerClient::Transaction`，在合适时机 `apply()` 直发 SurfaceFlinger：

frameworks/native/libs/gui/BLASTBufferQueue.cpp · onFrameAvailable（节选）

```cpp
void BLASTBufferQueue::onFrameAvailable(const BufferItem& item) {
    …
    // add to shadow queue
    mNumFrameAvailable++;
    …
    if (syncTransactionSet) {
        mSyncedFrameNumbers.emplace(item.mFrameNumber);
        // acquire buffer 进 mSyncTransaction，等待可用 buffer
        while (acquireNextBufferLocked(mSyncTransaction) == BufferQueue::NO_BUFFER_AVAILABLE) {
            mCallbackCV.wait(_lock);
        }
        // 保证被 sync 的 buffer 已送达 SF 后再回调
        mSyncTransaction->addTransactionCommittedCallback(
                makeTransactionCommittedCallbackThunk(), nullptr);
        …
    } else if (!waitForTransactionCallback) {
        acquireNextBufferLocked(std::nullopt);  // 常规路径：acquire → setBuffer → apply
    }
}

```

### 时序图②：BLAST 直提 vs 旧 queueBuffer 路径

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">旧路径（≤ Android 10）：App 主线程BufferQueue(IGBP)WMS / WindowSurfaceSurfaceFlingerqueueBuffer（binder）onFrameAvailable（binder 回调）WMS 收到后再决定"何时可见"latchAndPlaceSurface / applyTransaction（binder）buffer 元数据上送 SF（二次跨进程）frame available/释放回调</div>
<div class="dg-down">↓</div>
<div class="dg-node">解锁再 dequeue痛点：buffer 与"窗口可见性/位置"分两路到达 SF，可能撕裂；多次 binder 往返BLAST 路径（Android 12+）：App 主线程BLASTBufferQueue(native)SurfaceFlingerWMS（旁观）RenderThread 完成绘制</div>
<div class="dg-down">↓</div>
<div class="dg-node">onFrameAvailableTransaction.apply()：setBuffer+尺寸+crop+z 序 一并原子提交仅层级/权限变更时才介入TransactionCommittedCallback / releaseBuffer（归还 buffer，可立即重画）收益：一帧一个原子事务，杜绝"新 buffer + 旧状态"撕裂；WMS 减负；延迟更可控</div>
</div>
</div>

图 3：旧 queueBuffer 路径 vs BLAST 直提路径 —— 事务原子性与跨进程次数的差别

为什么 App 侧直接提交（BLAST）？ 旧路径里 buffer 经 `IGraphicBufferProducer.queueBuffer` 到达 App 进程内的 BufferQueue，但**让 buffer 生效的事务**要由 WMS/system_server 决定再发给 SF —— buffer 与状态两路异步，时序错开就会出现内容与位置/尺寸不匹配的"撕裂"。BLAST（**B**uffer **LA**yer **S**treaming **T**ransactions）让 App 把 buffer 直接 `setBuffer` 进一个 `SurfaceComposerClient::Transaction` 并 `apply()` 给 SF：**一个 binder 调用、一次原子生效**，WMS 退出像素链路只管窗口策略。

## 05 SurfaceFlinger 合成上屏

main 分支上 SF 的帧循环由 Scheduler 驱动，拆成 **commit（合帧：latch 各层最新 buffer/事务）**与 **composite（合成：交给 HWC 或 GPU（client 合成）并送显）**两阶段。注意老资料里的 `onMessageReceived(INVALIDATE)` 已不复存在：

frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp · commit（节选）

```cpp
bool SurfaceFlinger::commit(PhysicalDisplayId pacesetterId,
                           const scheduler::FrameTargets& frameTargets) {
    const VsyncId vsyncId = pacesetterFrameTarget.vsyncId();
    …
    if (pacesetterFrameTarget.wouldBackpressureHwc()) {
        if (mBackpressureGpuComposition || pacesetterFrameTarget.didMissHwcFrame()) {
            …
            scheduleCommit(FrameHint::kNone, slack);  // HWC 背压：顺延到下一拍
            return false;
        }
    }
    …
    mPowerAdvisor->setCommitStart(pacesetterFrameTarget.frameBeginTime());
    mPowerAdvisor->setExpectedPresentTime(pacesetterFrameTarget.expectedPresentTime());
    …  // latch layers: 应用 pending Transaction、取新 buffer、更新可见区域
}

```

frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp · composite（节选）

```cpp
CompositeResultsPerDisplay SurfaceFlinger::composite(
        PhysicalDisplayId pacesetterId, const scheduler::FrameTargeters& frameTargeters) {
    …
    compositionengine::CompositionRefreshArgs refreshArgs;
    for (const auto& [id, targeter] : frameTargeters) {
        if (const auto display = getCompositionDisplayLocked(id)) {
            refreshArgs.outputs.push_back(display);  // 每块屏一个 Output
        }
        refreshArgs.frameTargets.try_emplace(id, &targeter->target());
    }
    …
    // → CompositionEngine::present：先让 HWC validate；不合适则 fallback GPU 合成
    mCompositionEngine->present(refreshArgs);
    …
}
```

合成判决 SF 每帧先请 HWC「validate」图层列表：能被显示控制器直接叠加的走 **Device 合成（零 GPU 负担）**，剩下的（旋转、复杂混合、超出 overlay 通道数）fallback 到 **Client 合成（GPU，离屏 RenderSurface）**。合成结果照例在下一个 VSYNC 边界 present，并回发 present fence 给 App 侧释放 buffer —— 闭环。

## 06 WMS 的角色：WindowState 与 z 序

WMS 与渲染的关系是**"管理者而非画者"**。App 调 `WindowManager.addView()` 最终经 `Session.addToDisplay` 进入 `WindowManagerService.addWindow()`：校验权限与 token，决定建不建 `WindowToken`，再构造 `WindowState` 挂进层级树：

services/core/java/com/android/server/wm/WindowManagerService.java · addWindow（节选）

```java
public int addWindow(Session session, IWindow client, LayoutParams attrs, int viewVisibility, …) {
    …
    if (token == null) {
        if (!unprivilegedAppCanCreateTokenWith(parentWindow, callingUid, type,
                rootType, attrs.token, attrs.packageName)) {
            return WindowManagerGlobal.ADD_BAD_APP_TOKEN;  // 应用窗口必须有合法 token
        }

        …
        token = new WindowToken.Builder(this, binder, type)
                .setDisplayContent(displayContent)
                .setOwnerCanManageAppTokens(session.mCanAddInternalSystemWindow)
                .build();
    } else if (rootType >= FIRST_APPLICATION_WINDOW && rootType <= LAST_APPLICATION_WINDOW) {
        activity = token.asActivityRecord();
        if (activity == null) return WindowManagerGlobal.ADD_NOT_APP_TOKEN;
        …
    }
    final WindowState win = new WindowState(this, session, client, token, parentWindow, …);
    …
    mWindowMap.put(client.asBinder(), win);   // IWindow binder → WindowState 映射
    win.mToken.addWindow(win);                // 挂入 token 的窗口列表（决定 z 序依据之一）
    …
}

```

- **WindowToken**：同一类型窗口的分组凭证。应用窗口必须携带 ActivityRecord 对应的 token；系统窗口（IME、墙纸、Toast 等）有各自类型校验（见上方 `rootType == TYPE_INPUT_METHOD / TYPE_WALLPAPER…` 分支）。
- **WindowState**：单个窗口在 WMS 的化身，持 `mSurfaceControl`（`relayout` 时经 `createSurfaceControl()` 创建/复用），负责窗口策略（ insets、焦点、z 序）与生命周期。
- **z 序**：由「层级树位置 + layer 分配（`SurfaceControl.Transaction.setLayer` / `setRelativeLayer`）」共同决定；WMS 修改完成后通过 Transaction 提交给 SF 生效——**App 的 BLAST 事务与 WMS 的策略事务在 SF 侧合流**。
- **relayout 契约**：App 每次 `relayoutWindow()` 拿回 `RELAYOUT_RES_BLAST_SYNC` 等标志；若 WMS 告知还有别的窗口待同步（`mSyncSeqId`），App 会用 `SurfaceSyncGroup`/`reportNextDraw` 推迟绘制，避免首帧不齐。

## 07 掉帧与 jank 上报

"这帧到底卡没卡"有三层判定，层层递进：

1. **App 侧（libhwui FrameInfo / JankTracker）**：`doFrame()` 里 `mFrameInfo.setVsync(intendedFrameTimeNanos, …, vsyncId, deadline, …)` 记录"预期上屏时刻"；绘制统计汇总进 `GraphicsStats`，即 `dumpsys gfxinfo` 的 janky frames 百分比。老熟人日志 `Skipped N frames!` 来自 jitter 计算。

2. **SurfaceControl.OnJankDataListener**：SF 侧基于 FrameTimeline 给指定 SurfaceControl 回调 per-frame jank 数据（是否错过 deadline、幅度）：

core/java/android/view/SurfaceControl.java（节选）

```java
private static native long nativeCreateJankDataListenerWrapper(
        long surfaceControl, OnJankDataListener listener);
private static native void nativeAddJankDataListener(long nativeListener);
private static native void nativeFlushJankData(long nativeListener);
private static native void nativeRemoveJankDataListener(long nativeListener,
 long afterVsync);
```

3. **SF 侧（FrameTimeline + TimeStats）**：每个帧时间线（vsyncId/deadline）在 SF 存档，commit 时发现 App buffer 晚到记 `jank_type`（AppDeadlineMissed / SurfaceFlingerCpuDeadlineMissed…）；`mTimeStats->incrementMissedFrames()` 汇总进 `dumpsys SurfaceFlinger --timestats`。全链路可见于 perfetto 的 **FrameTimeline track**。

注意区分两种"掉帧" **App jank**（AppDeadlineMissed：UI 线程或 RenderThread 没在 deadline 前提交 buffer）与 **SF jank**（App 准时但 SF 合成迟到）。perfetto FrameTimeline / `dumpsys SurfaceFlinger --timestats -dump` 都能区分归因，定位时先分清责任方再优化。

## 08 面试问答（高频）

Q1：VSYNC-app 与 VSYNC-sf 有什么区别？为什么 PhaseOffset 存在？

App 收到的 VSYNC 是 SF 的 DispSync 根据各阶段耗时**提前偏移**出来的虚拟信号：app phase 先响（做 input/animation/traversal），随后 sf phase 响（SF commit/composite），最后硬件在 VSYNC 边界 present。偏移量保证"UI 线程画完 → SF 合成完 → 上屏"恰好各占一拍，输入到显示延迟恒定。若任一阶段超时，帧顺延一拍，即掉帧。

Q2：Choreographer 五类回调为什么是这个顺序？INPUT 和 ANIMATION 谁先？

INPUT 最先——保证输入事件引起的响应在本帧就生效（否则点击到反馈多一帧）；其次是 ANIMATION（属性动画基于 INPUT 之后的状态插值），INSETS_ANIMATION 需要在普通动画之后"gather"所有 insets 更新；TRAVERSAL 用前序结果做 measure/layout/draw；COMMIT 收尾修正下一帧时间基，防止 frameTime 倒退。

Q3：BLAST 解决了什么问题？没有它为什么会撕裂？

旧路径 buffer 与"让它可见的事务"分两路（queueBuffer → WMS → SF）异步到达，WMS 决定可见时机，SF 可能拿到新 buffer 配旧尺寸/位置。BLAST 让 App 在 RenderThread 结束后把 setBuffer + 尺寸 + crop 等打进同一个 Transaction 原子 apply 给 SF：一帧一事务，杜绝错配；同时减少 binder 往返、WMS 从像素路径退役。

Q4：硬件加速下 invalidate() 指定的 dirty rect 还有用吗？

只用于判断"本帧是否需要画"（`!dirty.isEmpty()`）。进入 `ThreadedRenderer` 后 dirty 立即清空——DisplayList 整树重录、GPU 整 buffer 重画。真正的部分更新以 buffer damage region 随事务给 SF 做合成优化。软件渲染（lockCanvas）才是 rect 级重绘。

Q5：从手指点击到像素变化，经过几帧？各阶段在哪条线程？

典型 2~3 帧：T0 VSYNC-app 主线程处理 input/animation/traversal（measure/layout/录制）→ 同一拍稍后 RenderThread syncAndDrawFrame GPU 绘制 → BBQ 事务提交 → T1 SF commit+composite → T2 显示刷新。主线程：调度+布局+录制；RenderThread：GPU 执行；SF 主线程：合成。任何一环超一拍整体后移。

Q6：SurfaceView 为什么能在 View 树之外"独立刷新"？和 BLAST 什么关系？

SurfaceView 拥有独立的 SurfaceControl/Surface，SF 直接把它的图层合成到 View 挖的洞后面，内容更新可以独立于 View 树走自己的帧率。Android 12 起其绘制路径也接入 BLASTBufferQueue（双 BBQ 支持多 buffer），提交依旧是一个 Transaction，只是挂在独立 layer 上。

Q7：WMS 在渲染链路里的职责边界？它能决定 z 序吗？

WMS 不碰像素：负责窗口增删（addWindow：token 校验 → WindowState → mWindowMap/token.addWindow）、z 序与层级（Transaction.setLayer/相对层级，提交 SF 生效）、insets 分发、输入通道、动画窗口策略。App 的 BLAST 事务只描述"这个 SurfaceControl 的 buffer 与属性"，层级位置仍由 WMS 的策略事务主导，两者在 SF 合流。

Q8：线上如何归因一次掉帧是 App 的锅还是 SF 的锅？

perfetto 抓 FrameTimeline track：每帧有 expectedTimeline/actualTimeline 与 jank_type——AppDeadlineMissed 指向 UI/RenderThread 超时（再看 Choreographer#doFrame 与 RenderThread 的 trace 段），SurfaceFlingerCpu/GpuDeadlineMissed 指向合成侧。命令行快速版：`dumpsys SurfaceFlinger --timestats`（enable/clear/dump）与 `dumpsys gfxinfo <pkg>` 的 janky frames 比例。

## 09 调试与源码索引

### 常用命令

| 命令                                                               | 看什么                                                                                            |
|------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| `adb shell dumpsys SurfaceFlinger`                               | 图层列表（layer stack/z 序/可见区域）、HWC 合成方式、fps/延迟统计                                                   |
| `adb shell dumpsys SurfaceFlinger --timestats enable/clear/dump` | 按包名聚合的 jank 归因（App vs SF missed deadline）                                                      |
| `adb shell dumpsys gfxinfo <pkg> framestats`                     | 近 120 帧各阶段时间戳（sync/startFrame/issueCommands/swap），算 UI/RT 耗时                                   |
| `adb shell dumpsys window windows \| grep -E "mSurface\|Window #"` | 窗口层级、WindowState 与 SurfaceControl 对应关系                                                         |
| perfetto（记录 UI/RT/Camera/FrameTimeline tracks）                   | 一帧全链路：Choreographer#doFrame、RenderThread 的 DrawFrame、SF commit/composite、FrameTimeline jank 归因 |
| `adb shell setprop debug.hwui.profile true` / systrace           | hwui 帧内阶段打点（sync / issue / swapBuffers）                                                        |
| systrace / atrace：gfx, view, wm, sf, binder_driver               | 跨进程时序：relayout binder、Transaction.apply 到 SF latch 的时差                                         |

### 源码索引（本笔记引用）

| 文件                                                                   | 关键符号                                                                                | 要点                                           |
|----------------------------------------------------------------------|-------------------------------------------------------------------------------------|----------------------------------------------|
| `core/java/android/view/Choreographer.java`                          | `doFrame()` 967 / `doCallbacks()` 1124 / `FrameDisplayEventReceiver.onVsync()` 1492 | 五类回调顺序、jitter 重同步、异步 vsync 消息                |
| `core/java/android/view/ViewRootImpl.java`                           | `performTraversals()` 3454 / `draw()` 5601 / `updateBlastSurfaceIfNeeded()` 2755    | 三步曲、dirty 清空、BBQ 创建与 applyToken              |
| `graphics/java/android/graphics/BLASTBufferQueue.java`               | nativeCreate / createSurface / mergeWithNextTransaction                             | 纯 JNI 壳（已从 android.view 迁来）                  |
| `libs/gui/BLASTBufferQueue.cpp`（native）                              | `onFrameAvailable()` 751 / `transactionCallback()` 384                              | acquire → 塞 Transaction → apply；committed 回调 |
| `graphics/java/android/graphics/HardwareRenderer.java`               | `syncAndDrawFrame()` 485 / `FrameRenderRequest.syncAndDraw()` 454                   | sync+draw 两段式；SYNC_* 返回位                     |
| `libs/hwui/jni/android_graphics_HardwareRenderer.cpp`                | `…syncAndDrawFrame` 284                                                             | 进入 libhwui DrawFrameTask                     |
| `services/surfaceflinger/SurfaceFlinger.cpp`（native）                 | `commit()` 2701 / `composite()` 2849                                                | 两段式帧循环（onMessageReceived 已废弃）、HWC 背压         |
| `services/core/java/com/android/server/wm/WindowManagerService.java` | `addWindow()` 1533 / WindowState 1750 / token.addWindow 1845                        | token 校验、WindowState 挂树、z 序管理                |
| `core/java/android/view/SurfaceControl.java`                         | OnJankDataListener native 方法 283~289                                                | SF → App 的 per-frame jank 回调                 |
| `core/java/android/view/Surface.java`                                | `copyFrom(BLASTBufferQueue)` 734                                                    | 从 BBQ 的 IGBP 取 Surface                       |

## 10 一页速查

| 阶段  | 线程/进程          | 入口函数                                                          | 产出                                 |
|-----|----------------|---------------------------------------------------------------|------------------------------------|
| 预约帧 | 主线程            | `Choreographer.postCallback → scheduleVsyncLocked`            | VSYNC 请求                           |
| 帧开始 | 主线程            | `FrameDisplayEventReceiver.onVsync → doFrame`                 | frameTime/vsyncId/deadline 定档      |
| 五回调 | 主线程            | `doCallbacks(INPUT→ANIMATION→INSETS→TRAVERSAL→COMMIT)`        | 动画值更新 + 触发遍历                       |
| 三步曲 | 主线程            | `performTraversals`（performMeasure/performLayout/performDraw） | View 树布局完成、DisplayList 录制          |
| 绘制  | RenderThread   | `HardwareRenderer.syncAndDrawFrame → nSyncAndDrawFrame`       | 渲染进 BBQ 的 graphic buffer           |
| 提交  | App native     | `BLASTBufferQueue::onFrameAvailable → Transaction.apply`      | buffer+状态原子事务到 SF                  |
| 合帧  | surfaceflinger | `SurfaceFlinger::commit`                                      | latch 事务与新 buffer、更新图层状态           |
| 合成  | surfaceflinger | `SurfaceFlinger::composite → CompositionEngine::present`      | HWC/Device 合成 → 送显 + present fence |

走读结论 ① 渲染链路的哲学是**"分工 + 原子"**：主线程管布局与录制、RenderThread 管绘制、BLAST 管原子提交、SF 管合成、WMS 管策略，任何一方都不越界碰像素。
② VSYNC 是全链路的节拍器：app/sf 双相位偏移 + pipeline depth 决定了 2~3 帧的固定延迟，也决定了掉帧的表现形式（整帧右移）。
③ Android 12 的 BLAST 不是小优化而是架构收口——WMS 退出像素路径后，"内容"与"状态"终于在同一笔事务里到达 SF；此后 Android 的演进（FrameTimeline、jank 回调、buffer stuffing recovery）都建立在这个原子提交的地基上。
④ 调优时先归因再动手：FrameTimeline 分清 App/SF 责任，gfxinfo framestats 看 UI/RT 分段耗时，dumpsys SurfaceFlinger 看层级与合成方式。

参考快照：AOSP main（platform_frameworks_base，2026-11）· frameworks/native 侧取自同期 LineageOS 镜像（lineage-23.0，对应 Android 16）· 所有行号为抓取快照行号，阅读时以本地源码为准。
{% endraw %}
