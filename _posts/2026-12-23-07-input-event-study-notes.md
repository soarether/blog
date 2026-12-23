---
title: "输入事件全链路源码走读"
date: 2026-12-23 08:08:00 +0800
layout: post
toc: true
description: "内核 evdev → EventHubepoll/inotify → InputReader → InputDispatcher → InputChannelsocket → In…"
categories: [Framework]
tags: [Knowledge, Android, Framework]
permalink: /kb/framework/07-input-event-study-notes/
---
{% raw %}

# 输入事件全链路源码走读

内核 evdev → EventHub(epoll/inotify) → InputReader → InputDispatcher → InputChannel(socket) → InputEventReceiver → ViewRootImpl → DecorView → Activity → ViewGroup → View　·　基于 AOSP `main` 分支（2026-11 快照），代码有删减、行号以实际源码为准

相对老教材的几个主要变化（2026-11 main 分支） ① inputflinger 目录早已重组：`reader/`、`dispatcher/`、`include/` 子目录，`EventHub.cpp` / `InputReader.cpp` 在 `reader/` 下，`InputDispatcher.cpp` 在 `dispatcher/` 下。
② `InputReader::loopOnce()` 产出的不再是老代码里的 `NotifyArgs直接flush` 风格，而是先攒到 `mPendingArgs`，出锁后再逐条 `mNextListener.notify(args)`（监听链默认就是 InputDispatcher）。
③ 触摸命中逻辑拆进 `DispatcherTouchState::findTouchedWindowTargets()` / `DispatcherWindowInfo::findTouchedWindowAt()`，.spy 窗口（手势监听）参与命中。
④ ANR 机制变成「两级」：默认超时 `5000ms`（`UNMULTIPLIED_DEFAULT_DISPATCHING_TIMEOUT_MILLIS`），到期前 `2000ms`（pre-ANR 窗口）先发 pre-ANR 信号给肥槽（Google 的 Watchdog 上报通道），再真正 `onAnrLocked`。
⑤ `InputChannel` 的 fd/token 被抽成 `os::InputChannelCore`（AIDL 可打包），socketpair 本身没变：`AF_UNIX + SOCK_SEQPACKET`。

## 00 全链路鸟瞰

一句话 输入事件是一条「内核原始报文 → Reader 翻译成 KeyEvent/MotionEvent → Dispatcher 决定发给谁 → socket 推给 App → App 主线程沿 View 树逐层询问谁要消费」的流水线；**system_server 里两个线程负责"给"，App 主线程负责"收和分"**，中间靠一对 socket fd 连接，靠 ack/超时机制倒逼出 ANR。

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">内核态触摸屏 / 键盘驱动/dev/input/eventX (evdev)input_event 报文type/code/value 三元组system_server（native：inputflinger）EventHubepoll 监听所有设备 fd + inotify 热插拔InputReader 线程RawEvent</div>
<div class="dg-down">↓</div>
<div class="dg-node">KeyEvent / MotionEventInputDispatcher 线程焦点窗口 / 命中测试 / ANR 计时App 进程（主线程）InputEventReceiverdispatchInputEventViewRootImplInputStage 责任链DecorView</div>
<div class="dg-down">↓</div>
<div class="dg-node">ActivitydispatchTouchEventViewGroup</div>
<div class="dg-down">↓</div>
<div class="dg-node">ViewonIntercept / onTouchEventread(fd)NotifyArgsnotify()socketpair(InputChannel)finishInputEvent(ack)</div>
</div>
</div>

图 0-1　输入事件全链路：内核 → inputflinger（system_server）→ socket → App View 树

### 角色表

| 角色                 | 所处进程 / 线程                       | 职责一句话                                                | 关键源码                                                                   |
|--------------------|---------------------------------|------------------------------------------------------|------------------------------------------------------------------------|
| evdev              | 内核                              | 把硬件中断翻译成 `input_event` 报文挂在 `/dev/input/eventX`      | 内核 `drivers/input/evdev.c`                                             |
| EventHub           | system_server / InputReader 线程内 | 用 epoll 统一监听所有设备 fd，inotify 感知热插拔，读出 `RawEvent`      | `reader/EventHub.cpp`                                                  |
| InputReader        | system_server / 专属线程            | 维护设备状态机，把 RawEvent 翻译成 KeyEvent/MotionEvent（含视口坐标转换） | `reader/InputReader.cpp`                                               |
| InputDispatcher    | system_server / 专属线程            | 决定事件发给哪个窗口（焦点 / 命中测试），控制 ack 与 ANR 超时                | `dispatcher/InputDispatcher.cpp`                                       |
| InputChannel       | 两端各持一个 fd                       | `SOCK_SEQPACKET` socketpair，承载序列化后的 InputMessage     | `libs/input/InputTransport.cpp`                                        |
| InputEventReceiver | App / 主线程 Looper                | fd 可读时从 native 侧取事件，回调 `dispatchInputEvent`          | `view/InputEventReceiver.java` + `android_view_InputEventReceiver.cpp` |
| ViewRootImpl       | App / 主线程                       | InputStage 责任链；IME 优先、View 树兜底；ack 回内核链路             | `view/ViewRootImpl.java`                                               |
| ViewGroup / View   | App / 主线程                       | 拦截（onInterceptTouchEvent）与逐层分发 / 消费（onTouchEvent）    | `view/ViewGroup.java`、`view/View.java`                                 |

## 01 内核 evdev 与 EventHub：一切从 /dev/input 开始

触摸屏、键盘等输入设备在内核侧由 evdev 驱动暴露为 `/dev/input/eventX` 字符设备。每次硬件上报，内核写入一个 `struct input_event`（type/code/value 三元组 + 时间戳）。system_server 的 InputReader 线程不直接 open 这些设备，而是全部委托给 **EventHub**。

frameworks/native/services/inputflinger/reader/EventHub.
cpp

### 1.1 构造：epoll + inotify 两大基础设施

```cpp
// EventHub::EventHub —— 摘录
mEpollFd = epoll_create1(EPOLL_CLOEXEC);          // ① 一个 epoll 实例，监听所有设备 fd
mINotifyFd = inotify_init1(IN_CLOEXEC);           // ② inotify，监听 /dev/input 目录变化
...
mDeviceInputWd = inotify_add_watch(mINotifyFd, DEVICE_INPUT_PATH,
                                    IN_DELETE | IN_CREATE);  // 热插拔：新设备插入 → DEVICE_ADDED
...
eventItem.events = EPOLLIN | EPOLLWAKEUP;         // 有输入就阻止系统休眠
eventItem.data.fd = mINotifyFd;
epoll_ctl(mEpollFd, EPOLL_CTL_ADD, mINotifyFd, &eventItem);
...
// 还有一个 wake pipe：InputDispatcher/其他线程调用 wake() 时写它，
// 把阻塞在 epoll_wait 里的 InputReader 线程踢醒
```

为什么是 epoll + inotify 设备数量不定（多触屏 + 键盘 + 触控板 + 手柄…），逐个设备开线程阻塞 read 不可扩展；epoll 一次性监听所有 fd，**一个线程服务所有设备**。inotify 解决"运行中插拔设备"：`/dev/input` 下出现新节点时产生 `DEVICE_ADDED` 合成事件，EventHub 随后 open 新 fd 并加入 epoll。

### 1.2 getEvents：RawEvent 的唯一入口

```cpp
// std::vector<RawEvent> EventHub::getEvents(int timeoutMillis) —— 摘录
for (;;) {
    ...
    handleDeviceChangesLocked(events, now);        // 处理 inotify 积压的插拔 → 合成事件
    while (mPendingEventIndex < mPendingEventCount) {
        const struct epoll_event& eventItem = mPendingEventItems[mPendingEventIndex++];
        if (eventItem.data.fd == mINotifyFd) { ... // 目录变了，标记待扫描 continue; }
        if (eventItem.data.fd == mWakeReadPipeFd) { ... // 被唤醒，排空管道 continue; }

        // ③ 真正的设备事件：
        if (eventItem.events & EPOLLIN) {
            int32_t readSize = read(device->fd, readBuffer.data(), ...);
            ...
            for (size_t i = 0; i < count; i++) {
                struct input_event& iev = readBuffer[i];
                RawEvent& ev = events.emplace_back(RawEvent{
                        .when = processEventTimestamp(iev),   // 内核时间戳
                        .readTime = systemTime(SYSTEM_TIME_MONOTONIC), // 读到的时间，算延迟用
                        .deviceId = deviceId, .type = iev.type,
                        .code = iev.code, .value = iev.value });
            }
        }
        ...
    }
    ...
    int pollResult = epoll_wait(mEpollFd, mPendingEventItems, EPOLL_MAX_EVENTS, timeoutMillis);
}
```

读法 `getEvents()` 是"有货就打包返回，没货就 epoll_wait 挂起"的循环。返回的 `RawEvent` 仍是原始三元组——触摸屏按下一次可能产生一串 `ABS_MT_POSITION_X/Y`、`BTN_TOUCH`、`SYN_REPORT`。把这一串"翻译"成人话，是 InputReader 的活。

## 02 InputReader 线程：把三元组翻译成 KeyEvent / MotionEvent

frameworks/native/services/inputflinger/reader/InputReader.cpp

### 2.1 loopOnce：Reader 的主循环

```cpp
void InputReader::loopOnce() {
    ...
    // ① 阻塞式取事件（内部就是上面的 epoll_wait）
    std::vector<RawEvent> events = mEventHub->getEvents(timeoutMillis);

    { // acquire lock
        if (!events.empty()) {
            mPendingArgs += processEventsLocked(events.data(), events.size());
        }

        // 超时处理（如长按检测）→ timeoutExpiredLocked
        ...
        std::swap(notifyArgs, mPendingArgs);
    }
    // ② 出锁后再交给监听链（默认是 InputDispatcher），避免死锁
    for (const NotifyArgs& args : notifyArgs) {
        mNextListener.notify(args);
    }
    ...
}
```

```cpp
// InputReader::processEventsLocked —— 摘录
for (const RawEvent* rawEvent = rawEvents; count;) {
    int32_t type = rawEvent->type;
    if (type < EventHubInterface::FIRST_SYNTHETIC_EVENT) {
        // 真实设备事件：按 deviceId 分发给对应的 InputMapper
        out += processEventsForDeviceLocked(deviceId, rawEvent, batchSize);
    } else {
        switch (rawEvent->type) {          // EventHub 合成事件：热插拔
            case EventHubInterface::DEVICE_ADDED:  addDeviceLocked(...); break;
            case EventHubInterface::DEVICE_REMOVED: removeDeviceLocked(...); break;
        }
    }
    ...
}

```

InputMapper 才是翻译官 每类设备对应一个 Mapper：键盘走 `KeyboardInputMapper`（扫描码 → keycode，维护 meta 状态），触摸走 `TouchInputMapper` 系列（积累一帧触摸点，SYN_REPORT 时产出完整 `NotifyMotionArgs`）。这一层完成**坐标视口转换**：把触摸屏物理坐标经设备校准 → 显示视口（logical display）映射成 App 能用的窗口坐标，双屏/旋转也是在这消化的。

## 03 InputDispatcher 线程：决定发给谁、什么时候算 ANR

frameworks/native/services/inputflinger/dispatcher/InputDispatcher.cpp

### 3.1 键盘：dispatchKeyLocked —— 焦点窗口 + 策略拦截

```cpp
bool InputDispatcher::dispatchKeyLocked(nsecs_t currentTime, std::shared_ptr<const KeyEntry> entry,
                                        DropReason* dropReason, nsecs_t& nextWakeupTime) {
    // Preprocessing：维护 key repeat 状态（长按自动重复由这里合成）
    if (!entry->dispatchInProgress) { ... entry->dispatchInProgress = true; }

    // 给 policy 一次拦截机会（PhoneWindowManager 的 interceptKeyBeforeDispatching，
    // 比如 HOME 键、系统快捷键在这里被吃掉）
    if (entry->interceptKeyResult == KeyEntry::InterceptKeyResult::UNKNOWN) {
        if (entry->policyFlags & POLICY_FLAG_PASS_TO_USER) {
            // post command → doInterceptKeyBeforeDispatchingCommand，异步等结果
            return false; // wait for the command to run
        }
        ...
    }
    // 找焦点窗口：mFocusResolver.getFocusedWindowToken(displayId)
    // 没有焦点窗口且事件需要投递 → 启动无焦点 ANR 计时（mNoFocusedWindowAnrState）
    ...
    dispatchEventLocked(currentTime, entry, inputTargets);  // 最终按 InputTarget 列表分发
    ...
}

```

要点键盘事件不看坐标，只认**焦点窗口**（由 WMS 在 addView/焦点变化时上报给 Dispatcher）。没有焦点窗口时事件会先挂起并启动「无焦点 ANR」计时，等焦点就绪后重试。

### 3.2 触摸：findTouchedWindowAt —— 从前到后命中测试

```cpp
// DispatcherWindowInfo::findTouchedWindowAt —— 摘录
sp<WindowInfoHandle> findTouchedWindowAt(ui::LogicalDisplayId displayId, float x, float y,
                                          bool isStylus, ...) {
    // Traverse windows from front to back to find touched window.
    for (const sp<WindowInfoHandle>& windowHandle : windowHandles) {
        const WindowInfo& info = *windowHandle->getInfo();
        if (!info.isSpy() && windowAcceptsTouchAt(info, displayId, x, y, isStylus)) {
            return windowHandle;   // 第一个"盖在指尖上且可接收触摸"的窗口胜出
        }
    }
    return nullptr;
}
```

触摸与键盘的分水岭 触摸 DOWN 时做一次命中测试，**后续 MOVE/UP 全部跟随 DOWN 时选中的窗口**（即使手指滑出窗口边界）——这就是"滑出按钮仍收到 UP"的原因。spy 窗口（如手势导航层）可旁听事件但不拦截。窗口列表由 WMS 通过 `WindowInfosListener` 同步给 Dispatcher。

### 3.3 ANR 计时：startDispatchCycleLocked 起表，ack 停表

```cpp
void InputDispatcher::startDispatchCycleLocked(nsecs_t currentTime,
                                               const std::shared_ptr<Connection>& connection) {
    while (connection->status == Connection::Status::NORMAL && !connection->outboundQueue.empty()) {
        std::unique_ptr<DispatchEntry>& dispatchEntry = connection->outboundQueue.front();
        dispatchEntry->deliveryTime = currentTime;
        const std::chrono::nanoseconds timeout = getDispatchin
gTimeoutLocked(connection);
        dispatchEntry->timeoutTime = currentTime + timeout.count();   // ④ 起表！

        switch (eventEntry.type) {
            case EventEntry::Type::KEY:
                status = connection->inputPublisher
                        .publishKeyEvent(dispatchEntry->seq, ...);   // ⑤ 经 socket 写给 App
                break;
            case EventEntry::Type::MOTION:
                status = publishMotionEvent(*connection, *dispatchEntry);
                break;
            ...
        }
    }
}

```

App 处理完调用 `finishInputEvent` → 经 socket 回 ack → Dispatcher 的 `handleReceiveCallback` 收到后把 entry 从 waitQueue 摘除，**停表**。若超时未 ack，`processAnrsLocked` 判定 ANR：

```cpp
// InputDispatcher.cpp 顶部常量 —— 摘录
const std::chrono::duration DEFAULT_INPUT_DISPATCHING_TIMEOUT = std::chrono::milliseconds(
        android::os::IInputConstants::UNMULTIPLIED_DEFAULT_DISPATCHING_TIMEOUT_MILLIS *
        HwTimeoutMultiplier());   // 5000ms × 厂商倍率（平板/车机可放大）
const std::chrono::milliseconds DEFAULT_PRE_ANR_TIMEOUT_WINDOW = std::chrono::milliseconds(
        android::os::IInputConstants::UNMULTIPLIED_DEFAULT_PRE_ANR_TIMEOUT_WINDOW_MILLIS *
        HwTimeoutMultiplier());   // 到期前 2000ms 先发 pre-ANR 信号
// libs/input/android/os/IInputConstants.aidl:
//   const int UNMULTIPLIED_DEFAULT_DISPATCHING_TIMEOUT_MILLIS = 5000; // 5 seconds
//   const int UNMULTIPLIED_DEFAULT_PRE_ANR_TIMEOUT_WINDOW_MILLIS = 2000; // 2 seconds

```

ANR 的本质：一条"未确认回执"的倒计时 ① 事件经 socket 送达 App 后进入 Dispatcher 的 `waitQueue`，同时记录 `timeoutTime`；② App 主线程 5 秒内没回 ack（主线程被别的活卡住也一样中招，因为收/分发/ack 都在主线程 Looper 上）；③ 超时前 2 秒先上报 pre-ANR（给系统侧观测），到点后 `onAnrLocked` → AMS 弹「应用无响应」。所以 **输入 ANR 的根因永远是"主线程没在跑"**——-input 只是揭发者。

## ◆时序图①：native 侧从内核到 socket

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">内核 evdevEventHubInputReaderInputDispatcherApp socketinput_event 中断上报（read fd）type/code/value</div>
<div class="dg-down">↓</div>
<div class="dg-node">RawEventgetEvents() 返回批量 RawEventMapper 翻译Keyboard/Touch Mapper：事件合成+视口转换notify(NotifyKeyArgs / NotifyMotionArgs)决定目标窗口焦点(键盘) / 命中测试(触摸)publishKeyEvent / publishMotionEvent写 socket，seq 编号，waitQueue 起表(5s)finishInputEvent(seq) —— ack 回执waitQueue 摘除，停表若 5s 内无 ack</div>
<div class="dg-down">↓</div>
<div class="dg-node">processAnrspre-ANR(-2s)</div>
<div class="dg-down">↓</div>
<div class="dg-node">onAnrLocked</div>
<div class="dg-down">↓</div>
<div class="dg-node">AMS ANR 弹窗loop [InputReader::loopOnce]</div>
</div>
</div>

图 3-1　native 侧时序：evdev → EventHub → InputReader → InputDispatcher → socket → ack/ANR

## 04 跨进程通道：为什么是一对 socket 而不是 binder

frameworks/native/libs/input/InputTransport.cpp

```cpp
status_t InputChannel::openInputChannelPair(const std::string& name,
        std::unique_ptr<InputChannel>& outServerChannel,
        std::unique_ptr<InputChannel>& outClientChannel) {
    int sockets[2];
    if (socketpair(AF_UNIX, SOCK_SEQPACKET, 0, sockets)) {
        ... // 报错返回
    }
    int bufferSize = SOCKET_BUFFER_SIZE;
    setsockopt(sockets[0], SOL_SOCKET, SO_SNDBUF, &bufferSize, sizeof(bufferSize));
    setsockopt(sockets[1], SOL_SOCKET, SO_RCVBUF, &bufferSize, sizeof(bufferSize));
    ...
    outServerChannel = InputChannel::create(name, std::move(serverFd), token); // Dispatcher 持有
    outClientChannel = InputChannel::create(name, std::move(clientFd), token); // 经 binder 传给 App
    return OK;
}

```

窗口添加时（`ViewRootImpl.setView` → `Session.addToDisplay` → `InputDispatcher::createInputChannel`）创建这对 fd：server 端留在 system_server，client 端经 binder **传一次 fd** 给 App。之后每条事件都是 App 进程内的 `Looper` 在 client fd 上被 epoll 唤醒，**不再跨 binder 调用**。

为什么用 socket 而不是 binder（面试高频） ① **方向不对**：输入是 system_server → App 的高频推送，binder 的核心模型是"调用-回包"，做反向异步推送要么oneway+回调代理（每窗口一套代理，重量级），要么轮询，都不优雅；socket fd 一旦传好，写入即推送。
② **要挂到 Looper 上**：App 侧需要"fd 可读 → 唤醒主线程"的原生机制，native Looper 本来就是 epoll 封装，socket fd 直接 `addFd` 即可；binder 是特殊驱动 fd，无法纳入同一 epoll 语义。
③ **唤醒优先级**：input fd 以 `ALOOPER_POLL_CALLBACK` 注册并可发异步唤醒消息（asynchronous message），保证输入插队到同步消息之前，UI 响应优先。
④ **背压与超时语义**：SOCK_SEQPACKET 保消息边界（一条 InputMessage 一包），send 非阻塞 + waitQueue/ack 让 Dispatcher 能精确测量"App 多久没响应"，这是 ANR 判定的物理基础；binder 的异步缓冲区满了只会报错，没有这套回执语义。
⑤ **安全**：server fd 只在 system_server，client fd 只在一个 App，token（BBinder）校验归属；App 无法伪造别家窗口的连接。

## 05 App 侧接收：InputEventReceiver.dispatchInputEvent

frameworks/base/core/java/android/view/InputEventReceiver.java

```java
// Called from native code.
private void dispatchInputEvent(int seq, InputEvent event) {
    Trace.traceBegin(Trace.TRACE_TAG_INPUT, "dispatchInputEvent " + getShortDescription(event));
    mSeqMap.put(event.getSequenceNumber(), seq);  // 记住 seq，ack 时要还回去
    onInputEvent(event);                          // 交给子类（ViewRootImpl 的实现）
    Trace.traceEnd(Trace.TRACE_TAG_INPUT);
}
```

Java 层构造 receiver 时（`WindowInputEventReceiver`），native 层把 client fd 注册进主线程 Looper：**fd 可读 → native dispatchInputEvent → 反序列化成 InputEvent → 上面的 Java 方法**，全程在主线程。

frameworks/base/core/java/android/view/ViewRootImpl.java

```java
final class WindowInputEventReceiver extends InputEventReceiver {
    @Override
    public void onInputEvent(InputEvent event) {
        ...
        enqueueInputEvent(event, this, 0, true);  // processImmediately=true
    }
    ...
}

```

```java
// ViewRootImpl —— 摘录
QueuedInputEvent enqueueInputEvent(InputEvent event, InputEventReceiver receiver, int flags, ...) {
    QueuedInputEvent q = obtainQueuedInputEvent(event, receiver, flags);
    ... // 按到达顺序入队（不信任注入事件的时间戳）
    if (processImmediately) {
        doProcessInputEvents();          // 同步开跑
    } else {
        scheduleProcessInputEvents();    // 发异步消息，稍后跑
    }
    ...
}

void doProcessInputEvents() {
    while (mPendingInputEventHead != null) {
        QueuedInputEvent q = mPendingInputEventHead
; ...
        deliverInputEvent(q);            // 逐条进入 InputStage 责任链
    }
    ...
}

private void deliverInputEvent(QueuedInputEvent q) {
    ...
    InputStage stage;
    stage = q.shouldSkipIme() ? mFirstPostImeInputStage : mFirstInputStage;
    // 责任链：NativePreIme → ViewPreIme → Ime → EarlyPostIme → NativePostIme
    //        → ViewPostIme → Synthetic（顺序按构造时的 next 串起来）
    if (stage != null) {
        handleWindowFocusChanged();
        stage.deliver(q);
    } else {
        finishInputEvent(q);
    }
    ...
}

```

### ViewPostImeInputStage：进入 View 世界的最后一级

```java
final class ViewPostImeInputStage extends InputStage {
    @Override
    protected int onProcess(QueuedInputEvent q) {
        if (q.mEvent instanceof KeyEvent) {
            return processKeyEvent(q);
        } else {
            final int source = q.mEvent.getSource();
            if ((source & InputDevice.SOURCE_CLASS_POINTER) != 0) {
                return processPointerEvent(q);
            } ...
        }
    }

    ...
    private int processPointerEvent(QueuedInputEvent q) {
        final MotionEvent event = (MotionEvent)q.mEvent;
        ...
        handled = handled || mView.dispatchPointerEvent(event);  // mView 就是 DecorView
        ...
        return handled ? FINISH_HANDLED : FINISH_NOT_HANDLED;    // 返回值决定 ack 内容
    }
}
```

责任链返回值的三种去向 `onProcess` 返回 `FINISH_HANDLED` / `FINISH_NOT_HANDLED`（链终止，回 ack）/ `FORWARD`（交给下一级）。IME 级别在 View 之前：可聚焦输入框按键盘先问 ImeInputStage；触摸天然走 PostIme。回给 Dispatcher 的 handled 还会影响后续事件走向（如无焦点窗口的按键、滑动手势判定）。

## 06 View 树分发：DecorView → Activity → ViewGroup → View

### 6.1 绕经 Activity 的一步

frameworks/base/core/java/com/android/internal/policy/DecorView.java

```java
public boolean dispatchTouchEvent(MotionEvent ev) {
    final Window.Callback cb = mWindow.getCallback();
    return cb != null && !mWindow.isDestroyed() && mFeatureId < 0
            ? cb.dispatchTouchEvent(ev)          // cb 就是 Activity
            : super.dispatchTouchEvent(ev);
}

```

frameworks/base/core/java/android/app/Activity.java

```java
public boolean dispatchTouchEvent(MotionEvent ev) {
    if (ev.getAction() == MotionEvent.ACTION_DOWN) {
        onUserInteraction();                // 空实现钩子：熄屏保活/统计埋点常用处
    }
    if (getWindow().superDispatchTouchEvent(ev)) {  // → PhoneWindow → DecorView.super…
        return true;                       // View 树有人消费，到此为止
    }
    return onTouchEvent(ev);               // 全树无人消费 → Activity 兜底
}
```

为什么要绕 Activity 一圈 `Window.Callback` 让 Activity/Dialog 有机会在 View 树之前观察或劫持事件（`onUserInteraction`、全局手势、无障碍等）。Dispatcher/ViewRootImpl 不认识 Activity，DecorView 是两者之间唯一的桥。

### 6.2 ViewGroup.dispatchTouchEvent：拦截 + TouchTarget 链表

frameworks/base/core/java/android/view/ViewGroup.java

```java
public boolean dispatchTouchEvent(MotionEvent ev) {
    ...
    final int actionMasked = action & MotionEvent.ACTION_MASK;
    if (actionMasked == MotionEvent.ACTION_DOWN) {
        cancelAndClearTouchTargets(ev);   // 新手势：清空上一轮遗留状态
        resetTouchState();                // 重置 FLAG_DISALLOW_INTERCEPT
    }

    // Check for interception.
    final boolean intercepted;
    if (actionMasked == MotionEvent.ACTION_DOWN || mFirstTouchTarget != null) {
        final boolean disallowIntercept = (mGroupFlags & FLAG_DISALLOW_INTERCEPT) != 0;
        if (!disallowIntercept) {
            intercepted = onInterceptTouchEvent(ev);   // ① 子 View 可 requestDisallowInterceptTouchEvent 关掉
        } else { intercepted = false; }
    } else {
        intercepted = true;  // ② 非 DOWN 且没有 target：继续拦截（自己接管）
    }

    if (!canceled && !intercepted) {
        if (actionMasked == MotionEvent.ACTION_DOWN

                || (split && actionMasked == MotionEvent.ACTION_POINTER_DOWN) ...) {

            // ③ 倒序遍历子 View，找能接住这个 pointer 的 child
            final int idBitsToAssign = split ? 1 << ev.getPointerId(actionIndex)
                                             : TouchTarget.ALL_POINTER_IDS;
            for (int i = childrenCount - 1; i >= 0; i--) {
                ...
                if (!child.canReceivePointerEvents()

                        || !isTransformedTouchPointInView(x, y, child, null)) { continue; }

                ...
                if (dispatchTransformedTouchEvent(ev, false, child, idBitsToAssign)) {
                    ... newTouchTarget = addTouchTarget(child, idBitsToAssign); break;
                }
            }
        }
    }

    if (mFirstTouchTarget == null) {
        // ④ 没有任何 child 接住 → 把自己当普通 View 处理（child=null 走 super）
        handled = dispatchTransformedTouchEvent(ev, canceled, null, TouchTarget.ALL_POINTER_IDS);
    } else {
        // ⑤ 已有 target：逐个投递；intercepted 变 true 时对 target 发 ACTION_CANCEL
        while (target != null) {
            ...
            final boolean cancelChild = ... || intercepted;
            if (dispatchTransformedTouchEvent(ev, cancelChild, target.child, target.pointerIdBits)) {
                handled = true;
            }
            ...
        }
    }
    ...
}

```

```java
private boolean dispatchTransformedTouchEvent(MotionEvent event, boolean cancel,
        View child, int desiredPointerIdBits) {
    ...
    // 多点触控核心：只把该 child 认领的 pointer id 拆出来发给它
    final int oldPointerIdBits = event.getPointerIdBits();
    int newPointerIdBits = oldPointerIdBits & desiredPointerIdBits;
    ...
    if (newPointerIdBits == oldPointerIdBits) {
        if (child == null) {
            handled = super.dispatchTouchEvent(event);   // child==null → 自己的 View.dispatchTouchEvent
        } else {
            final float offsetX = mScrollX - child.mLeft;
            final float offsetY = mScrollY - child.mTop;
            event.offsetLocation(offsetX, offsetY);       // 坐标平移到 child 系
            handled = child.dispatchTouchEvent(event);
            event.offsetLocation(-offsetX, -offsetY);
        }
        return handled;
    }
    ...
    transformedEvent = event.split(newPointerIdBits);  // 拆分 pointer 后再发
    ...
}

```

### 6.3 View 层：return 值即"消费"

frameworks/base/core/java/android/view/View.java

```java
// View.dispatchTouchEvent —— 摘录
if (onFilterTouchEventForSecurity(event)) {
    result = performOnTouchCallback(event);  // 依次尝试 OnTouchListener → onTouchEvent
}
...
return result;

```

```java
// View.onTouchEvent —— 摘录
final boolean clickable = ((viewFlags & CLICKABLE) == CLICKABLE

        || (viewFlags & LONG_CLICKABLE) == LONG_CLICKABLE)
        || (viewFlags & CONTEXT_CLICKABLE) == CONTEXT_CLICKABLE;

if ((viewFlags & ENABLED_MASK) == DISABLED ...) {
    ...
    return clickable;  // disabled 但 clickable 的 View 依然"消费"事件
}
if (clickable || (viewFlags & TOOLTIP) == TOOLTIP) {
    switch (action) {
        case MotionEvent.ACTION_UP:
            // 松手：prepressed → performClick()（在 performClickInternal 里回调 onClick）
            ...
        case MotionEvent.ACTION_DOWN:
            // postDelayed 检测长按 tapable；setPressed(true)
            ...
        case MotionEvent.ACTION_CANCEL: ...
        case MotionEvent.ACTION_MOVE: // 出界超热区 → setPressed(false)
    }
    return true;   // clickable 的 View 一律消费
}
return false;
```

## ◆时序图②：App 主线程内的分发

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">InputEventReceiverViewRootImplDecorViewActivityViewGroupViewonInputEvent(event)enqueue入队doProcessInputEventsInputStage 责任链</div>
<div class="dg-down">↓</div>
<div class="dg-node">ViewPostImedispatchPointerEventcb.dispatchTouchEventsuperDispatchTouchEventPhoneWindow</div>
<div class="dg-down">↓</div>
<div class="dg-node">DecorView.super（回到 ViewGroup）ViewGroup.dispatchTouchEventonInterceptTouchEvent</div>
<div class="dg-down">↓</div>
<div class="dg-node">找 child</div>
<div class="dg-down">↓</div>
<div class="dg-node">dispatchTransformedTouchEventchild.dispatchTouchEventonTouchEvent 返回值true=消费handled 层层回传</div>
<div class="dg-down">↓</div>
<div class="dg-node">finishInputEvent</div>
<div class="dg-down">↓</div>
<div class="dg-node">ack 给 Dispatcher</div>
</div>
</div>

图 6-1　App 内时序：Receiver → ViewRootImpl → DecorView → Activity →
 ViewGroup → View → ack

## 07 关键问答（面试高频）

Q1：为什么输入事件用一对 socket 传输，而不是直接走 binder？

① 输入是 system_server 向 App 的高频单向推送，binder 模型是"调用-回包"，反向推送要为每个窗口维护回调代理，重且慢；socketpair 传一次 fd 后，写即达。② App 侧要把"有事件"挂进主线程 Looper 的 epoll（native Looper.addFd），socket fd 天然支持；binder fd 不行。③ SOCK_SEQPACKET 保消息边界 + 非阻塞 send + seq/ack 回执，让 Dispatcher 能精确计时（waitQueue + timeoutTime），这是 ANR 判定的基础。④ 安全模型简单：server fd 在 system_server，client fd 只发给对应 App，配合 token 校验。⑤ 事件很频繁且要求低延迟，socket 拷贝路径比 binder 事务更轻。补充：fd 只在窗口建立时经 binder 传一次，之后零 binder 参与。

Q2：输入 ANR 的超时机制是怎样的？为什么主线程 sleep 会 ANR？

事件经 socket 发出时，Dispatcher 记录 deliveryTime 和 timeoutTime（默认 5000ms × HwTimeoutMultiplier，无焦点窗口等场景也用该默认值）；App 处理完 finishInputEvent 回 ack，Dispatcher 从 waitQueue 摘除并停表；到期前 2000ms 先发 pre-ANR 信号（新版观测机制），到点 processAnrs → onAnrLocked → AMS。因为"从 socket 读事件 → 反序列化 → 分发 → ack"全部在 App 主线程 Looper 上执行，主线程被任何事卡住（binder 同步调用、锁、GC、消息堆积）都意味着没有线程去回 ack，5 秒后 ANR。所以输入 ANR 本质是"主线程 5 秒内没消费完一条消息"。

Q3：dispatchTouchEvent / onInterceptTouchEvent / onTouchEvent 的返回值分别是什么语义？

dispatchTouchEvent 返回 true 表示"这个事件被我（的子树或自己）消费了"，父级不会再问别人；返回 false（仅对 DOWN 有意义）表示不参与，父容器把它当普通 View 兜底（onTouchEvent）。onInterceptTouchEvent 返回 true 表示"我要抢"，子 target 收 ACTION_CANCEL，之后事件改走自己的 onTouchEvent，且后续 MOVE 不再询问（除 DOWN 外，本 ViewGroup 已无 target 时直接 intercepted=true）。onTouchEvent 返回 true 表示消费；DOWN 时没人消费 → 整棵树对该手势失明（后续 MOVE/UP 不会再发给它，只会发给 DOWN 的消费者）。注意 DOWN 返回 false 的 View，其后续事件永远收不到。

Q4：多点触控时事件是怎么拆分给不同子 View 的？pointer id 起什么作用？

每个 pointer 有稳定递增的 pointerId（ACTION_POINTER_INDEX 是帧内下标，pointerId 才是身份）。ViewGroup 用 TouchTarget 链表维护「child → pointerIdBits（位图）」映射：ACTION_POINTER_DOWN 时按新 pointer 的 idBits 找/建 target；dispatchTransformedTouchEvent 里 oldPointerIdBits & desiredPointerIdBits 决定发哪些点，不一致时 event.split(idBits) 拆出一个只含该子集的 MotionEvent 再发（坐标也按 child 平移/逆矩阵变换）。split MotionEvent 开关（FLAG_SPLIT_MOTION_EVENTS）关闭时（如鼠标）全部 pointer 给同一个 target。up 时按 idBits 回收，target 清空后手势结束。这也解释了为什么分析多点问题要看 pointerId 而不是 pointerIndex。

Q5：滑动冲突的内部机制依据是什么？（嵌套滚动的老方案）

依据就是拦截逻辑的两条规则：① 拦截只在 DOWN 或已有 target 时询问 onInterceptTouchEvent，且子 View 可用 requestDisallowInterceptTouchEvent（FLAG_DISALLOW_INTERCEPT）关掉父级拦截（注意 DOWN 会 resetTouchState 重置该标志，所以子 View 要在 MOVE 里设置）；② 一旦父级在 MOVE 中拦截，子 target 收到 ACTION_CANCEL，本手势归父级。因此外部拦截法 = 父级在 onInterceptTouchEvent 里按位移判断；内部拦截法 = 子级先 requestDisallowInterceptTouchEvent(true) 锁住处理权，发现不满足条件时放行（调用 parent.requestDisallowInterceptTouchEvent(false) 让父级重新有机会拦截）。新方案优先用 NestedScrolling（NestedScrollingParent/Child），它是显式协商而非劫持。

Q6：EventHub 为什么用 epoll + inotify？InputReader 与 InputDispatcher 为什么是两个线程而不是一个？

epoll：设备 fd 数量不定且多数时间静默，一个线程统一多路复用最省资源；inotify：监听 /dev/input 目录的 IN_CREATE/IN_DELETE，实现运行时热插拔（新设备生成 DEVICE_ADDED 合成事件）。两个线程：Reader 要做设备状态机和坐标重采样（CPU 密集、可阻塞在 epoll 上），Dispatcher 要维护窗口表/等待队列/计时器（依赖 WMS 状态与 Looper 定时器）；拆开后 Reader 永远忙于"取料"，Dispatcher 独立"派单+计时"，两者经 InputListener/InputDispatcher 单向消息衔接，避免互相阻塞，也避免 Dispatcher 锁与设备锁嵌套死锁。 loopOnce 出锁后再 notify 的注释就明说了这一点。

Q7：触摸事件 DOWN 之后手指滑出了按钮范围，为什么松手时按钮的 UP 还能收到？点击却又不生效？

因为命中测试只在 DOWN 时做一次，后续 MOVE/UP 跟随 DOWN 选中窗口/View（TouchTarget 不因出界而变），所以 UP 仍派发给原 target；但 View.onTouchEvent 在 MOVE 时检查坐标是否超出热区（touch slop 之外），超出会 setPressed(false) 取消按压态，UP 时因不是 PRESSED 状态不触发 performClick。窗口层面同理：跨窗口滑动（如通知栏下拉）由 Dispatcher 的特殊逻辑（如 spy/通道移交）处理，普通窗口内则是上面的机制。

Q8：从 adb 角度，如何快速判断一个卡顿/无响应问题出在 input 链路的哪一段？

三板斧：① `adb shell getevent -lt /dev/input/eventX` 确认内核层有原始报文（没有 → 驱动/硬件问题）；② `adb shell dumpsys input` 看 InputDispatcher 状态：DispatchState、waitQueue 是否堆积（有堆积且 App 侧无 ack → App 主线程阻塞，对照 `data/anr/traces` 主线程栈）；Connection 的 outboundQueue/waitQueue、各窗口的 dispatchingTimeout 都在里面；③ `adb logcat -s InputDispatcher InputReader EventHub` 看丢弃/ANR 日志（"Application Not Responding"、drop reason）。再配合 systrace/perfetto 的 trace 点（dispatchInputEvent、deliverInputEvent、startDispatchCycleLocked 等 ATRACE 埋点）看时间断在谁身上。

## 08 调试与源码索引

### 常用命令

| 命令                                                                      | 作用 / 看什么                                                                                            |
|-------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| `adb shell getevent -lt`                                                | 内核层原始事件（带时间戳和名称）；确认驱动→内核这一段是否正常，`/dev/input/eventX` 编号对应设备                                          |
| `adb shell getevent -i`                                                 | 列出所有输入设备与能力（absinfo、 keycode 表），触摸屏分辨率/触点上限在这里                                                      |
| `adb shell dumpsys input`                                               | InputDispatcher/InputReader 全量状态：EventHub 设备表、窗口列表、Connection 的 outboundQueue/waitQueue、ANR 配置、最近事件 |
| `adb logcat -s InputDispatcher InputReader EventHub InputEventReceiver` | 分发丢弃原因、ANR 判定、设备增删等关键日志                                                                             |
| `adb shell monkey -p <pkg> --throttle 100 -v 1000`                      | 注入随机事件压测（经 InputManager 注入通道，同一 Dispatcher 路径）                                                      |
| perfetto / systrace                                                     | 看 `deliverInputEvent`、`dispatchInputEvent`、`startDispatchCycleLocked` 等 ATRACE 段，量化每段延迟             |
| `adb bugreport`                                                         | ANR 后抓 traces：主线程栈在哪个函数，一目了然                                                                        |

### 源码索引（AOSP main 分支）

| 文件                                                                       | 关键符号                                                                                                            | 对应章节    |
|--------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|---------|
| `frameworks/native/services/inputflinger/reader/EventHub.cpp`            | `EventHub()`、`getEvents()`、`epoll_wait`                                                                         | 01      |
| `frameworks/native/services/inputflinger/reader/InputReader.cpp`         | `loopOnce()`、`processEventsLocked()`、各 InputMapper                                                              | 02      |
| `frameworks/native/services/inputflinger/dispatcher/InputDispatcher.cpp` | `dispatchKeyLocked()`、`findTouchedWindowAt()`、`startDispatchCycleLocked()`、`createInputChannel()`、`processAnrs` | 03 / 04 |
| `frameworks/native/libs/input/InputTransport.cpp`                        | `openInputChannelPair()`、`sendMessage()`、`InputPublisher/InputConsumer`                                         | 04      |
| `frameworks/base/core/java/android/view/InputEventReceiver.java`         | `dispatchInputEvent()`、`onInputEvent()`、`consumeBatchedInputEvents()`                                           | 05      |
| `frameworks/base/core/java/android/view/ViewRootImpl.java`               | `WindowInputEventReceiver`、`enqueueInputEvent()`、`deliverInputEvent()`、`ViewPostImeInputStage`                  | 05      |
| `frameworks/base/core/java/com/android/internal/policy/DecorView.java`   | `dispatchTouchEvent()`、`superDispatchTouchEvent()`                                                              | 06      |
| `frameworks/base/core/java/android/app/Activity.java`                    | `dispatchTouchEvent()`、`onUserInteraction()`                                                                    | 06      |
| `frameworks/base/core/java/android/view/ViewGroup.java`                  | `dispatchTouchEvent()`、`onInterceptTouchEvent()`、`dispatchTransformedTouchEvent()`、`TouchTarget`                | 06      |
| `frameworks/base/core/java/android/view/View.java`                       | `dispatchTouchEvent()`、`onTouchEvent()`、`performClick()`                                                        | 06      |
| `frameworks/native/libs/input/android/os/IInputConstants.aidl`           | `UNMULTIPLIED_DEFAULT_DISPATCHING_TIMEOUT_MILLIS = 5000`                                                        | 03      |

## 09 一页速查

| 环节              | 一句话记法                                                                                             | 关键符号                                                          |
|-----------------|---------------------------------------------------------------------------------------------------|---------------------------------------------------------------|
| 内核              | 硬件中断 → `/dev/input/eventX` 的 `input_event`（type/code/value）                                       | evdev                                                         |
| EventHub        | epoll 收报文，inotify 管插拔，wake pipe 管唤醒                                                               | `getEvents()`                                                 |
| InputReader     | Mapper 翻译三元组 → KeyEvent/MotionEvent，顺带视口转换                                                        | `loopOnce()` → `notify()`                                     |
| InputDispatcher | 键盘找焦点，触摸做命中（DOWN 一次定终身），5s 超时判 ANR                                                                | `dispatchKeyLocked()` / `findTouchedWindowAt()`               |
| 通道              | socketpair(AF_UNIX, SOCK_SEQPACKET)，server 留 WMS 侧，client 经 binder 传给 App                         | `openInputChannelPair()`                                      |
| App 接收          | client fd 挂主线程 Looper → native 回调 → `dispatchInputEvent` → 入队 → InputStage 链                      | `enqueueInputEvent()` / `deliverInputEvent()`                 |
| View 树          | DecorView → Activity(dispatchTouchEvent) → DecorView.super → ViewGroup（拦截/拆分）→ View(onTouchEvent) | `onInterceptTouchEvent()` / `dispatchTransformedTouchEvent()` |
| 回执              | `finishInputEvent` ack → waitQueue 停表；5s 无 ack = ANR，前 2s 有 pre-ANR                               | `handleReceiveCallback` / `processAnrs`                       |

走读结论 这条链路其实是三个设计原则的示范：**① 职责分层**——内核报文(raw) → 语义事件(KeyEvent/MotionEvent) → 路由决策(InputTarget) → UI 消费，每层只做一件事，靠明确的中间结构（RawEvent / NotifyArgs / InputTarget / InputMessage）衔接；**② 异步回执驱动**——Dispatcher 从不假设 App 会多快处理，一切以 seq/ack 回执为准，超时即证据，ANR 是这套回执机制的副产品而非单独检测；**③ 传输与调度解耦**——socketpair 只管送达，唤醒、排队、优先级全部交给两端的 Looper。理解了这三点，滑动冲突、输入 ANR、多点触控怪象都能沿链路定位到具体环节，而不是背结论。

本笔记基于 AOSP main 分支源码快照（frameworks/native @ GrapheneOS 镜像 2026-11、frameworks/base @ aosp-mirror main）整理，代码有删减，行号请以实际源码为准。
{% endraw %}
