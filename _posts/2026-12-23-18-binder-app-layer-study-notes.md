---
title: "Binder 应用层源码走读"
date: 2026-12-23 08:19:00 +0800
layout: post
toc: true
description: "AIDL Stub/Proxy → Parcel 编解码 → ashmem 共享内存 · 基于 AOSP main 分支（2026-11 快照，经 aosp-mirror GitH…"
categories: [Framework]
tags: [Knowledge, Android, Framework]
permalink: /kb/framework/18-binder-app-layer-study-notes/
---
{% raw %}

# Binder 应用层源码走读

AIDL Stub/Proxy → Parcel 编解码 → ashmem 共享内存　·　基于 AOSP main 分支（2026-11 快照，经 aosp-mirror GitHub 镜像取证）；行号对应该快照源码，代码有删减

本篇定位：Java/应用层视角，与 11 号笔记互补 11 号笔记（`android-binder-study-notes.html`）走的是 **native/驱动视角**：binder_open / mmap / binder_transaction、flat_binder_object 在内核里的形态、ServiceManager 注册查询。本篇**不再重复驱动层细节**，聚焦四件事：① Java 层 Binder 框架三个接口的角色分工；② AIDL 工具生成的 Stub/Proxy 代码模式；③ Parcel 编解码规则与异常码表；④ 大数据如何绕开 1MB 限制走 ashmem/SharedMemory。所有代码均从 aosp-mirror 镜像实拉，标注了文件与行号。

## 01 Binder 应用层全景

视角切换从应用层看，一次 Binder 调用其实只有四步：**拿到代理 → 打包参数（Parcel）→ `transact()` 进驱动 → 对端 `onTransact()` 拆包执行**。native 层的 ioctl、binder_proc、红黑树全被藏在了下面，Java 层看到的只是三个接口和一套编解码规范。

调用方进程（Client）AIDL 接口 = ProxywriteInterfaceToken + 参数→ mRemote.transact()Binder 驱动/dev/binder1MB 共享缓冲区（细节见 11 号笔记）服务端进程（Server）Binder 线程池 → execTransact→ Stub.onTransact 拆包→ 真正的服务实现BC_TRANSACTION唤醒BR_REPLY回包

图 1 · 应用层视角的 Binder 调用全景：Java 代码只碰 Proxy.transact 与 Stub.onTransact，中间的驱动是黑盒

本篇所有源码引用均来自以下实拉文件（GitHub raw 镜像 `aosp-mirror/platform_frameworks_base`，native 侧取自 LineageOS `android_frameworks_native` lineage-22.2 分支）：

| 文件                                        | 本篇用到的内容                                                                                                           |
|-------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| `android/os/Binder.java`                  | attachInterface(:750)、queryLocalInterface(:785)、onTransact(:919)、execTransact(:1343)、异常回传(:1425-1449)             |
| `android/os/IBinder.java`                 | 事务码/FLAG 常量(:95-190)、transact 契约(:309)、DeathRecipient(:318)                                                       |
| `android/os/Parcel.java`                  | VAL_* 类型系统(:311-327)、writeInterfaceToken(:1053)、writeStrongBinder(:1287)、writeValue 分支(:2650+)、EX_* 异常码(:348-370) |
| `android/os/SharedMemory.java`            | create(:82)、mapReadWrite(:204)、setProtect(:150)、writeToParcel→writeFileDescriptor(:292)                           |
| `android/os/ParcelFileDescriptor.java`    | dup(:370)、跨进程 fd 语义                                                                                               |
| `app/IActivityManager.aidl` 等             | oneway 真实用例（finishReceiver、setPowerBoost 等）                                                                       |
| `libs/binder/ProcessState.cpp`（LineageOS） | BINDER_VM_SIZE = 1MB − 2 页(:47)                                                                                   |

读源码时的版本提示（2026-11 main） 相比 Android 12 时代的旧笔记，main 分支的 Binder.java 已经多了不少"观察者"设施，读的时候别被带偏：**①** 构造函数 `Binder(String descriptor)`（:729）成为主路径，descriptor 在构造时就注入（旧习惯是构造后再 attachInterface）；**②** 新增 `BinderInternal.Observer`（callStarted/callEnded/callThrewException，:1379-1380、:1454-1460）用于 system_server 的调用观测；**③** 新增 heavy-hitter watcher（:1403-1407）识别高频调用者；**④** Trace 名固定为 `AIDL::java::接口::方法::server` 格式（:1013）。这些都不改变核心骨架：execTransact → onTransact 的两跳没变过。

## 02 IBinder / Binder / IInterface：三个接口的角色

核心三角整个 Java Binder 框架的骨架就是三个类型，理解了它们各自"站在哪一侧"，Stub/Proxy 的所有代码就都能看懂：

| 类型           | 是什么                                              | 谁持有                                              | 关键方法                                                 |
|--------------|--------------------------------------------------|--------------------------------------------------|------------------------------------------------------|
| `IBinder`    | 跨进程对象的**通用句柄**（可以理解为"Binder 引用"），只描述"能 transact" | Client 持有的是远端句柄；Server 端 `Binder` 对象自身就是 IBinder | `transact()`、`queryLocalInterface()`、`linkToDeath()` |
| `Binder`     | IBinder 的本地实现，**服务端实体**，内部持有 native BBinder      | Server 进程                                        | `onTransact()`、`attachInterface()`                   |
| `IInterface` | 业务接口的标记父接口，**带类型的视图**（"这个句柄能干什么"）                | 双方都通过它调用业务方法                                     | `asBinder()`                                         |

frameworks/base/core/java/android/os/Binder.java:750 / :785

```java
public void attachInterface(@Nullable IInterface owner, @Nullable String descriptor) {
    mOwner = owner;          // 业务接口本体（通常就是 Stub 自己）
    mDescriptor = descriptor; // 接口全名，如 "android.os.IVibratorManagerService"
}

public @Nullable IInterface queryLocalInterface(@NonNull String descriptor) {
    if (mDescriptor != null && mDescriptor.equals(descriptor)) {
        return mOwner;       // 描述符匹配 → 本地直连，不走 IPC
    }
    return null;             // 不匹配 → 调用方只能包一层 Proxy
}
```

mDescriptor 的两个用途 ① **进程内直连判断**：`queryLocalInterface` 用它判断"你要的是不是我"，是就直接返回 `mOwner`，省掉一次打包+驱动往返；② **Parcel 头校验**：调用方 `writeInterfaceToken(DESCRIPTOR)` 写进包头，服务端 `enforceInterface` 比对，防止事务码串台（Parcel.java:1053/:1063）。

### IBinder 的保留事务码与标志位

frameworks/base/core/java/android/os/IBinder.java:95-190

| 常量                          | 值                     | 含义                                  |
|-----------------------------|-----------------------|-------------------------------------|
| `FIRST_CALL_TRANSACTION`    | `0x00000001`          | 用户自定义事务码的起点                         |
| `LAST_CALL_TRANSACTION`     | `0x00ffffff`          | 用户自定义事务码的终点（约 1600 万个）              |
| `INTERFACE_TRANSACTION`     | `'_'<<24\|'N','T','F'` | 问对端"你是谁"，返回 descriptor 字符串          |
| `DUMP_TRANSACTION`          | `'_'<<24\|'D','M','P'` | `dumpsys` 走的就是它                     |
| `SHELL_COMMAND_TRANSACTION` | `'_'<<24\|'C','M','D'` | shell 命令通道（in/out/err 三个 fd + args） |
| `FLAG_ONEWAY`               | `0x00000001`          | 单向异步调用，不等待返回                        |
| `FLAG_CLEAR_BUF`            | `0x00000020`          | 调用结束后清空发送缓冲区（防敏感数据残留）               |

### onTransact 的返回值语义

frameworks/base/core/java/android/os/Binder.java:919-968（节选）

```java
protected boolean onTransact(int code, @NonNull Parcel data, @Nullable Parcel reply,
        int flags) throws RemoteException {
    if (code == INTERFACE_TRANSACTION) {
        reply.writeString(getInterfaceDescriptor());  // 保留码：报上名来
        return true;
    } else if (code == DUMP_TRANSACTION) {
        ParcelFileDescriptor fd = data.readFileDescriptor();
        String[] args = data.readStringArray();
        if (fd != null) { dump(fd.getFileDescriptor(), args); }
        if (reply != null) reply.writeNoException();
        return true;
    } else if (code == SHELL_COMMAND_TRANSACTION) { /* in/out/err fd + args + 回调 */ }
    return false;   // ← 不认识的 code 一律 false
}
```

return false 意味着什么 IBinder.java:309 的注释写得很清楚：**false 一般表示"这个事务码我不认识"**。AIDL Stub 的 `onTransact` 会先 `switch` 自己声明过的方法，没匹配上就 `return super.onTransact(...)`，最终落到这里返回 false——调用端 `transact()` 的返回值就是 false。注意：返回 false **不是异常**，调用方需要自己检查返回值。

## 03 AIDL → Stub/Proxy：生成代码逐段解析

生成物写一个 AIDL 文件，aidl 工具会生成一个 Java 接口，里面固定有三样东西：**Stub（服务端基类）、Proxy（客户端代理）、TRANSACTION_xxx 事务码常量**。下面以 system service 真实的 AIDL 文件为蓝本（`android/os/IVibratorManagerService.aidl`，AOSP main 实拉，声明了 `int[] getVibratorIds()` 等），按 AIDL 工具的固定生成模式整理代码（**非逐字源码**，模式以真实 .aidl 与生成规则为依据）：

### 3.1 服务端：Stub 继承 Binder，重写 onTransact

```java
public interface IVibratorManagerService extends android.os.IInterface {
    /** 服务端基类：把"业务接口"挂到"Binder 传输"上 */
    public static abstract class Stub extends android.os
.Binder
            implements IVibratorManagerService {
        private static final String DESCRIPTOR = "android.os.IVibratorManagerService";

        /** 事务码：按 .aidl 中方法声明顺序分配，FIRST_CALL_TRANSACTION 起步 */
        static final int TRANSACTION_getVibratorIds = android.os.IBinder.FIRST_CALL_TRANSACTION + 0;
        static final int TRANSACTION_getCapabilities = android.os.IBinder.FIRST_CALL_TRANSACTION + 1;

        public Stub() {
            this.attachInterface(this, DESCRIPTOR);  // Binder.java:750
        }

        /** 核心：同一进程拿 Stub，跨进程包 Proxy */
        public static IVibratorManagerService asInterface(android.os.IBinder obj) {
            if (obj == null) return null;
            android.os.IInterface iin = obj.queryLocalInterface(DESCRIPTOR);
            if (iin != null && iin instanceof IVibratorManagerService) {
                return (IVibratorManagerService) iin;   // 同进程：直接就是本尊
            }
            return new IVibratorManagerService.Stub.Proxy(obj); // 跨进程：包一层代理
        }

        @Override public android.os.IBinder asBinder() { return this; }

        @Override public boolean onTransact(int code, Parcel data, Parcel reply, int flags) {
            try {
                data.enforceInterface(DESCRIPTOR);     // 校验 writeInterfaceToken 写的头
                switch (code) {
                    case TRANSACTION_getVibratorIds: {
                        int[] _result = this.getVibratorIds();  // 调到真正的实现
                        reply.writeNoException();              // 先写 0 占位
                        reply.writeIntArray(_result);           // 再写返回值
                        return true;
                    }
                }
            } catch (RuntimeException e) { /* execTransact 也有兜底，这里 AIDL 生成代码内层同样处理 */ }
            return super.onTransact(code, data, reply, flags); // 不认识 → 走基类 → false
        }
    }
}

```

### 3.2 客户端：Proxy 打包 → transact → 拆返回值

```java
    private static class Proxy implements IVibratorManagerService {
        private android.os.IBinder mRemote;   // 远端句柄（native 层是 BpBinder）
        Proxy(android.os.IBinder remote) { mRemote = remote; }
        @Override public android.os.IBinder asBinder() { return mRemote; }

        public int[] getVibratorIds() throws RemoteException {
            Parcel _data = Parcel.obtain();    // 出参包裹（对象池复用）
            Parcel _reply = Parcel.obtain();   // 回包包裹
            try {
                _data.writeInterfaceToken(DESCRIPTOR);  // 必须第一个写：接口头
                // 无入参可写 → 直接 transact
                mRemote.transact(Stub.TRANSACTION_getVibratorIds, _data, _reply, 0);
                _reply.readException();          // 服务端异常在这里"原地重放"
                return _reply.createIntArray();  // 按服务端写入顺序读
            } finally {
                _reply.recycle(); _data.recycle();  // 归还对象池
            }
        }
    }
}

```

Proxy.transact 的固定三段式（背下来） **① writeInterfaceToken** → ② **mRemote.transact(code, data, reply, flags)**（同步调用在这里**阻塞**，直到服务端写完 reply 唤醒）→ ③ **readException + 读返回值**。flags 传 0 是同步调用，传 `FLAG_ONEWAY` 则不阻塞、reply 直接传 null。

### 3.3 oneway：异步无返回

`oneway`（即 `oneWay=true`）方法在 AIDL 里的生成差异很小——Proxy 不创建 `_reply`、transact 的 flags 传 `FLAG_ONEWAY`、方法不声明 `throws RemoteException` 之外的阻塞语义。framework 里到处是真实用例（均为 aosp-mirror main 实拉）：

| .aidl                          | oneway 方法（行号为 .aidl 内行号）                                                                                                         |
|--------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| `IActivityManager.aidl`        | `oneway void finishReceiver(...)` (:197)、`oneway void serviceDoneExecuting(...)` (:297)、`oneway void logFgsApiBegin(...)` (:150) |
| `IPowerManager.aidl`           | `oneway void setPowerBoost(int, int)` (:37)、`oneway void acquireWakeLockAsync(...)` (:127)                                       |
| `IVibratorManagerService.aidl` | `oneway void performHapticFeedback(...)` (:47)                                                                                   |

oneway 的三个特性 ① **不阻塞**：客户端把数据丢进驱动就返回，适合"通知类"调用（finishReceiver、releaseWakeLock）；② **异常蒸发**：服务端抛的异常没法回传（Binder.java:1386 注释原话 "these exceptions disappear into the ether"），只打 Log.w；③ **仍保序**：同一 Binder 对象发给同一进程的多个 oneway 调用按顺序投递。

### 3.4 Parcel.obtain 与对象池

生成代码里每次调用都 `Parcel.obtain()` 两次、`recycle()` 两次，这不是可有可无的礼貌，而是**硬性要求**：Parcel 背后是一块 native 内存（`nativeCreate` 分配的 C++ `Parcel`），obtain 从进程级对象池取、recycle 还回去并清空。不 recycle 的后果是 native 内存持续增长；recycle 之后还继续用则直接崩溃（`IllegalStateException: object has been recycled`）。所以 try/finally 包裹 recycle 是生成代码的铁律，手写 binder 代码也必须照做。

一个常见的坑：reply 里存了 Parcel 引用 从 `data` 里读出的嵌套 `Parcel`（如 `readBundle` 内部分配的）生命周期依附于外层包裹——外层 recycle 后内层数据失效。`execTransact` 的 finally（Binder.java:1364-1365）在 onTransact 返回后立刻 recycle，所以**服务端实现里绝不能把 data/reply 的引用存到成员变量或异步任务里**，要拿走的只有读出来的对象。

## 04 Parcel 编解码与类型系统

编解码契约Parcel 是一个**只往一个方向顺序读写的紧凑字节流**，没有字段名、没有 schema——收发双方必须严格按相同顺序读写。类型系统靠一个 int 的"类型标签 + 值"来表达：

frameworks/base/core/java/android/os/Parcel.java:311-327（getValueType 的分支依据）

| VAL_*              | 值    | writeValue 分支（Parcel.java:2650+）                                                                       |
|--------------------|------|--------------------------------------------------------------------------------------------------------|
| `VAL_NULL`         | `-1` | 什么都不写（占位一个空）                                                                                           |
| `VAL_STRING`       | `0`  | `writeString()`（UTF-16，长度前缀）                                                                           |
| `VAL_INTEGER`      | `1`  | `writeInt()`                                                                                           |
| `VAL_PARCELABLE`   | `4`  | 先写 Creator 类名字符串（:2763 `writeParcelableCreator`），再调 `p.writeToParcel()`——对端靠类名反射找 CREATOR              |
| `VAL_IBINDER`      | `15` | `writeStrongBinder((IBinder) v)`（:2708-2709）——Java 侧一行，native 侧压成一个 `flat_binder_object`（驱动细节见 11 号笔记） |
| `VAL_SERIALIZABLE` | 最后判断 | 兜底走 Java 序列化（性能最差，framework 代码里忌用）                                                                     |

frameworks/base/core/java/android/os/Parcel.java:2540-2556（writeTypedObject 内部，长度回填）

```java
writeInt(type);
if (isLengthPrefixed(type)) {
    int length = dataPosition();
    writeInt(-1);            // 先占位
    int start = dataPosition();
    writeValue(type, v);     // 写真正的对象
    int end = dataPosition();
    setDataPosition(length);
    writeInt(end - start);   // 回填长度
    setDataPosition(end);
}
```

### 4.1 包头：writeInterfaceToken / enforceInterface

Parcel.java:1053-1065

```java
public final void writeInterfaceToken(@NonNull String interfaceName) {
    nativeWriteInterfaceToken(mNativePtr, interfaceName); // native 写 strict-mode binder 头
}
public final void enforceInterface(@NonNull String interfaceName) {
    // 头里的接口名对不上 → SecurityException，防止事务码发错对象
    nativeEnforceInterface(mNativePtr, interfaceName);
}
```

这个头里除了 descriptor 还带 **strict-mode 策略**、WorkSource uid 等 RPC 头信息（native 层 `IPCThreadState::writeTransactionHeader` 的 Java 侧对应物）。所以 Proxy 里 `writeInterfaceToken` 必须是**第一个写**的调用，Stub 的 `onTransact` 里 `enforceInterface` 必须是**第一个读**的调用——顺序错了整个流就错位了。

### 4.2 writeStrongBinder：句柄如何上包裹

Parcel.java:1287-1296

```java
public final void writeStrongBinder(IBinder val) {
    writeStrongBinder(val == null ? null : val.asBinder()); // JNI → parcel->writeStrongBinder
}
```

Java 侧就一行 JNI 调用；native 层会把它编码为 `flat_binder_object`：本地 Binder 对象编码为 `BINDER_TYPE_BINDER`（服务端实体），已获取的远端引用编码为 `BINDER_TYPE_HANDLE`；驱动收到后负责在目标进程"翻译"成对应形态并维护引用计数。这层翻译是 11 号笔记的主题，本篇只需要记住：**Java 侧传 IBinder 句柄 = 一个 32 字节的 flat_binder_object，非常便宜，所以 Binder 句柄常被当作 token 传（如 `finishReceiver(in IBinder who, ...)`）**。

### 4.3 读侧对称性：一个字节都不能多读或少读

Parcel 没有 schema，读写靠**约定**对齐。生成代码保证了这一点：Proxy 写入的顺序 = Stub 读取的顺序，Stub 写回的顺序 = Proxy 读取的顺序。以带两个参数和一个返回值的方法为例，四个方向的对称关系是：

| 阶段  | Proxy（客户端）                                    | Stub（服务端）                           |
|-----|-----------------------------------------------|-------------------------------------|
| 请求头 | `_data.writeInterfaceToken(DESCRIPTOR)`       | `data.enforceInterface(DESCRIPTOR)` |
| 参数  | `_data.writeInt(uid); _data.writeString(tag)` | `data.readInt(); data.readString()` |
| 回包头 | `_reply.readException()`                      | `reply.writeNoException()`          |
| 返回值 | `return _reply.readInt()`                     | `reply.writeInt(result)`            |

读侧 API 也成对出现：数组类读法有两套——`readIntArray(int[] val)`（调用方自带容器）与 `createIntArray()`（框架 new 一个返回）；读 `Parcelable` 则靠包裹里的 Creator 类名反射定位 `CREATOR.createFromParcel`。手写 onTransact 时如果读写顺序错位，轻则读到垃圾值，重则触发 `BadParcelableException`；框架在 Parcel.java:1073 还提供了 `enforceNoDataAvail()` 用来断言"包裹读干净了"，生成代码在稳定 AIDL 模式下会在每次读完后调用它防注入。

字节对齐：Parcel 的 4 字节规则 Parcel 内部所有元素按 **4 字节对齐**（native 层 `pad_size`）。这对 Java 侧基本透明，但两个场景会感知到：① 手工 `setDataPosition(n)` 跳读时，n 必须落在对齐边界；② `writeByteArray` 等变长类型在末尾有 padding，用 `dataAvail()` 判断剩余时要考虑对齐字节。这也是为什么"自己数偏移量"在 Parcel 里行不通——用 API 顺序读写才是唯一正解。

## 05 跨进程调用全流程时序

把 ③ 的 Proxy 代码和驱动串起来，一次同步调用的完整时序如下（native 驱动部分只画接口，细节见 11 号笔记）：

<div class="dg-card dg-pano"><div class="dg-pano-body">客户端线程Proxy.getVibratorIds()Binder 驱动/dev/binder服务端 Binder 线程池Binder.sBinderThreads 默认 16 条writeInterfaceToken打包参数到 _datamRemote.transact(code, _data, _reply, 0)ioctl(BINDER_WRITE_READ)：拷入 1MB 共享缓冲区从线程池取空闲线程，BR_TRANSACTIONexecTransact(code, dataObj,replyObj, flags) :1343JNI 入口（android_util_Binder.cpp）Stub.onTransact <span class="dg-arrow">→</span> 业务方法writeNoException + 返回值写入 reply ParcelBR_REPLY，驱动把 reply 拷回客户端缓冲区transact() 解除阻塞readException + 拆返回值recycle() 归还包裹池oneway 时：无 <br>⑧<br>⑨ 的等待回路，reply=null，服务端异常不回传</div></div>

图 2 · 同步 Binder 调用全时序：transact 阻塞点在驱动，真正的 Java 业务在服务端 Binder 线程池里执行

### 5.1 execTransact：服务端线程的入口

frameworks/base/core/java/android/os/Binder.java:1341-1371（节选）

```java
// Entry point from android_util_Binder.cpp's onTransact.
private boolean execTransact(int code, long dataObj, long replyObj, int flags) {
    Parcel data = Parcel.obtain(dataObj);   // 把 native 层的 parcel 指针包成 Java Parcel
    Parcel reply = Parcel.obtain(replyObj);
    try {
        return execTransactInternal(code, data, reply, flags, callingUid);
    } finally {
        reply.recycle();
        data.recycle();
    }
}

```

`execTransactInternal`（:1373-1472）里除了调 `onTransact`，还做三件事：Trace 埋点（`AIDL::java::Xxx::方法名::server`，perfrace 里看到的 AIDL 调用标签就是这里生成的，:1013）、AppOps 收集（:1415-1421）、以及最关键的——**异常回传**（下一节）。

### 5.2 阻塞语义与超时

- **客户端阻塞点**：`mRemote.transact()` 把事务写进驱动后，当前线程进入 `ioctl(BINDER_WRITE_READ)` 等待 `BR_REPLY`——期间不持有任何锁（所以"持有自家锁再做 binder 调用"是死锁高发模式）。
- **没有超时**：同步 binder 调用默认**无限等待**。系统服务挂住，客户端就永久挂住——ANR 的是主线程等待 5 秒，不是 binder 有 5 秒超时。
- **死锁三角**：服务端 onTransact 里再同步调回客户端（双向依赖），而客户端只有一条线程在等 reply——回调进不来，双方互等。framework 的解法是回调一律设计成 oneway（如 `ICancellationSignal`），或客户端预留独立 binder 线程。
- **唯一的"提前返回"**：对端进程死亡（收到 `BR_DEAD_REPLY`，转成 RemoteException）或缓冲区满（TransactionTooLargeException）。想让等待可中断，就得自己加 `Handler` 超时或用 `IBinder.CANCEL...` 之外的异步封装。

## 06 异常传递与 TransactionTooLargeException

### 6.1 异常如何跨进程"原样重放"

Binder.java:1425-1449（execTransactInternal 的 catch 块）

```java
} catch (RemoteException|RuntimeException e) {
    if ((flags & FLAG_ONEWAY) != 0) {
        // oneway：异常没有回程票，只打日志
        Log.w(TAG, "Binder call failed.", e);
        onUnhandledException(code, flags, e);
    } else {
        // 同步调用：清空 reply，写一个异常标记让客户端重放
        reply.setDataSize(0);
        reply.setDataPosition(0);
        reply.writeException(e);
    }
    res = true;   // 注意：onTransact 抛异常也算"处理完成"，返回 true
}

```

`writeException`（Parcel.java:3018）并不序列化堆栈，而是写一个 **int 异常码 + 消息字符串**；客户端 `readException()`（:3166）读到非零码就 new 出对应的异常抛出。码表如下（Parcel.java:348-370 实拉）：

| 异常码    | 常量                                 | 客户端重放为                                                 |
|--------|------------------------------------|--------------------------------------------------------|
| `-1`   | `EX_SECURITY`                      | `SecurityException`                                    |
| `-2`   | `EX_BAD_PARCELABLE`                | `BadParcelableException`                               |
| `-3`   | `EX_ILLEGAL_ARGUMENT`              | `IllegalArgumentException`                             |
| `-4`   | `EX_NULL_POINTER`                  | `NullPointerException`                                 |
| `-5`   | `EX_ILLEGAL_STATE`                 | `IllegalStateException`                                |
| `-6`   | `EX_NETWORK_MAIN_THREAD`           | `NetworkOnMainThreadException`                         |
| `-7`   | `EX_UNSUPPORTED_OPERATION`         | `UnsupportedOperationException`                        |
| `-8`   | `EX_SERVICE_SPECIFIC`              | `ServiceSpecificException`（带 errorCode）                |
| `-9`   | `EX_PARCELABLE`                    | 自定义 Parcelable 异常（走 writeParcelable 通道）                |
| `-127` | `EX_HAS_NOTED_APPOPS_REPLY_HEADER` | 特殊头，非真异常（AppOps 记录）                                    |
| `-128` | `EX_HAS_STRICTMODE_REPLY_HEADER`   | 特殊头，非真异常（StrictMode 违规回传）                              |
| `-129` | `EX_TRANSACTION_FAILED`            | 仅 native 使用（TransactionTooLargeException 的 native 侧对应） |

writeNoException 不是"什么都没写" 服务端正常返回时 AIDL 生成代码也调 `reply.writeNoException()`（Parcel.java:3132-3140）——它写入一个 int：**正常是 0，或 -128（带 StrictMode 头时）**。所以 Proxy 里 readException 必须先读这个 int。返回值永远是"异常码在前，业务数据在后"。

### 6.2 1MB 缓冲区与 TransactionTooLargeException

LineageOS android_frameworks_native / libs/binder/ProcessState.cpp:47（native 侧实拉）

```cpp
#define BINDER_VM_SIZE ((1 * 1024 * 1024) - sysconf(_SC_PAGE_SIZE) * 2)
```

- 每个进程通过 `mmap` 拿到 **(1MB − 2 个 PAGE_SIZE)** 的 binder 缓冲区（这就是 `Binder.java:1462` "Unreasonably large binder reply buffer" 检查的底座）。
- 这个缓冲区是**本进程所有进行中的 binder 事务共享的**——不是"一次调用 1MB"，而是整个进程同时在途的事务加起来不能超过 1MB。
- 超限后 native 层标记失败，Java 侧抛 `TransactionTooLargeException`（`RemoteException` 的子类），logcat 出现 `!!! FAILED BINDER TRANSACTION`。
- 注意方向：**回包也算**。服务端往 reply 里写大数据，超的是**客户端**的接收缓冲区，所以"服务端返回大 List"和"客户端传大参数"一样危险。

大数据的正确姿势 Parcel.java:1146 的 `writeBlob` 注释本身就给出了官方路线："小数据原地存，大数据转 **anonymous shared memory region** 传"。也就是：byte[]/Bitmap/音视频块这类大块数据 → 写入 ashmem（SharedMemory）→ 包裹里只传一个 **fd**（几十字节）→ 对端 mmap 读。这正是下一节的主题。另外 Parcel 的数组写入都有 `ensureWithinMemoryLimit`（:1640）在 Java 侧先估大小拦一道，把"恶意/手滑的超大数组"挡在进驱动之前。

### 6.3 ensureWithinMemoryLimit：Java 侧的预检

frameworks/base/core/java/android/os/Parcel.java:1640-1665（节选，实拉）

```java
private void ensureWithinMemoryLimit(int typeSize, int length) {
    // 估算 typeSize * length，用 multiplyExact 防溢出
    // 超出限制 → BadParcelableException（在写入动作前就拦截）
    ...
}
```

这是 main 分支相对老版本的新增防线：`writeIntArray`、`writeList`、`readStringArray` 等所有数组/集合类 API 在真正写/读之前，先按 `元素大小 × 数量` 估算内存（:1657），异常巨大的声明（比如对方发来"长度 10 亿"的数组头）会直接抛 `BadParcelableException`，防止对端用一个假长度头骗取本进程分配海量内存。**但它防的是恶意构造，不防"诚实的 2MB 真数据"**——后者依然要靠 SharedMemory 方案。

## 07 ashmem / SharedMemory：大数据传输

### 7.1 SharedMemory 的关键 API（全部实拉自 AOSP main）

frameworks/base/core/java/android/os/SharedMemory.java

| 方法                                                  | 行号   | 作用                                                                                  |
|-----------------------------------------------------|------|-------------------------------------------------------------------------------------|
| `static SharedMemory create(String name, int size)` | :82  | 创建 ashmem 区域（size 必须 > 0），native 层 `nCreate` → `ASharedMemory_create`            |
| `ByteBuffer mapReadWrite()`                         | :204 | `mmap(PROT_READ\|PROT_WRITE, 0, mSize)`，返回 DirectByteBuffer                          |
| `ByteBuffer mapReadOnly()`                          | :218 | `mmap(PROT_READ, ...)`                                                              |
| `ByteBuffer map(int prot, int offset, int length)`  | :236 | 底层实现：`Os.mmap(..., MAP_SHARED, mFileDescriptor, offset)`（:248）                      |
| `boolean setProtect(int prot)`                      | :150 | **权限只能降不能升**；先 mapReadWrite 自己写，再 setProtect(PROT_READ) 后发出去，对端就只能读                 |
| `void writeToParcel(Parcel, int)`                   | :292 | `dest.writeFileDescriptor(mFileDescriptor)` —— SharedMemory 是 Parcelable，包裹里装的就是 fd |
| `static SharedMemory fromFileDescriptor(PFD)`       | :110 | 接收端从 native/其他进程给的 fd 还原 SharedMemory（detachFd 收编所有权）                               |
| `ParcelFileDescriptor getFdDup()`                   | :307 | dup 一个 fd 出去（要继续自己持有原 fd 时用）                                                        |
| `void close()`                                      | :278 | 关自己的 fd；**已建立的 mmap 依然有效**，内存要到所有 fd 关闭且映射解除后才释放                                    |

纠正一个常见误解 **Parcel 没有 writeSharedMemory/readSharedMemory 方法**。SharedMemory 传递走的是通用 Parcelable 通道：`writeToParcel` 内部就是 `dest.writeFileDescriptor(mFileDescriptor)`（:294）。fd 在 native 层被编码为 `BINDER_TYPE_FD` 类型的 flat_binder_object，**驱动负责在目标进程 dup 出一个新 fd**——两个进程的 fd 数字通常不同，但指向同一个 ashmem 区域。

### 7.2 全流程图：Bitmap 走 ashmem

发送方进程1. SharedMemory.create("frame", 4*1024*1024)2. mapReadWrite() → ByteBuffer（mmap 写）3. bitmap.copyPixelsToBuffer(buffer) 写 4MB4. setProtect(PROT_READ) 收紧写权限ashmem 区域：匿名共享内存，fd=7fd 7Binder 驱动（内核）5. parcel.writeFileDescriptor(fd7) → flat_binder_object　　类型 BINDER_TYPE_FD，载荷只有 fd 编号6. 驱动校验后 task_get_fd / dup：在目标进程 fd 表　　里安装一个新 fd（指向同一 ashmem inode）包裹里没有 4MB 数据，只有一个 fd（几十字节）接收方进程（fd 数字变了，内存还是同一份）7. data.readFileDescriptor() → ParcelFileDescriptor（驱动已 dup，本进程 fd=12）8. SharedMemory.fromFileDescriptor(pfd) 或 new SharedMemory(fd)（Java 侧还可读 data.readSharedMemory? 不存在——走 Parcelable CREATOR）9. mapReadOnly() → 本进程 mmap 同一物理页 → 直接读 4MB，零拷贝10. 用完 bitmap.copyPixelsFromBuffer / unmap / closefd 12transactfd 传递（dup）两个进程的虚拟地址各自映射到同一批物理页 → 谁也不拷贝谁cf. 传统 Parcel 方案：4MB 序列化进 1MB 缓冲区 → TransactionTooLargeException

图 3 · ashmem 大数据传输：包裹里只走一个 fd，数据本体靠两端各自 mmap 到同一物理页

### 7.3 可运行的最小示例

```java
// —— 发送方（如相机帧、大图）——
SharedMemory shm = SharedMemory.create("big_frame", 4 * 1024 * 1024);
ByteBuffer buf = shm.mapReadWrite();
bitmap.copyPixelsToBuffer(buf);          // 写入 4MB 位图数据
SharedMemory.unmap(buf);
shm.setProtect(OsConstants.PROT_READ);   // 只能降权：之后谁都写不了
service.pushFrame(shm);                  // AIDL 方法参数类型直接写 SharedMemory

// —— AIDL 声明（SharedMemory 本身是 Parcelable，可直接当参数）——
// void pushFrame(in SharedMemory frame);

// —— 接收方 ——
public void pushFrame(SharedMemory frame) {
    try (ByteBuffer rb = frame.mapReadOnly()) {   // mmap 同一物理页
        Bitmap bmp = Bitmap.createBitmap(w, h, ARGB_8888);
        bmp.copyPixelsFromBuffer(rb);
        // ... 用完 frame.close()
    } finally {
        frame.close();
    }
}

```

一个 fd 的两种典型载体 ① **SharedMemory 直接当 AIDL 参数**（如上，它是 Parcelable，describeContents 返回 `CONTENTS_FILE_DESCRIPTOR`）；② **ParcelFileDescriptor 传任意文件/管道/socket**——`ParcelFileDescriptor.dup(FileDescriptor)`（:370）在发送侧先 dup 防止关闭竞态，接收侧 `readFileDescriptor()` 拿到的 fd 是驱动 dup 出来的新句柄。两者在包裹里的编码完全相同（BINDER_TYPE_FD）。

### 7.4 生命周期与线程安全

- **引用计数语义**：ashmem 区域的存活 = 所有 fd 都关闭 + 所有 mmap 解除。发送方 close 之后，接收方只要还持有自己那份 fd/mmap，数据依然完整可读（SharedMemory.java:272-275 注释原文）——这个语义和普通文件不同，**不是"创建者一关对端就失效"**。
- **fd 泄漏**：忘了 close/recycle 是 ashmem 场景最常见的泄漏。系统服务的 binder 线程池只有 16 条线程，一条泄漏路径可能积累上千个 fd。
- **并发写**：ashmem 是裸共享内存，没有内建同步。发送方写、接收方读，必须靠协议约定（先写数据、再写"就绪"标志位、或干脆 setProtect 收紧写权限来声明"写完了"）。`setProtect(PROT_READ)` 是最可靠的一锤定音：之后**任何进程**（包括发送方自己已映射的写映射除外——已有映射保留原权限，新建映射才受限，见 :133-135）都无法再写入。
- **限流**：SharedMemory 依然是"同步 Binder 事务"里传过去的，只是载荷变成了 fd。但回调风暴下大量 4MB 区域同时存活会推高系统内存——生产代码要配 `oneway + 队列` 或明确的生命周期回调来回收。

## 08 linkToDeath 与 Binder 线程池

### 8.1 死亡通知

Binder 句柄是跨进程的，对端进程随时可能被 LMK 杀掉。`linkToDeath` 让内核在**对端进程消亡**时回调你注册的 `DeathRecipient`：

frameworks/base/core/java/android/os/IBinder.java:318-330（节选，实拉）

```java
public interface DeathRecipient {
    public void binderDied();
    // This callback will be called from any binder thread like any other binder
    // transaction. If the process receiving this notification is multithreaded
    // then synchronization may be required...
}
```

- 注册：`remote.linkToDeath(recipient, 0)`；注销：`unlinkToDeath(recipient, 0)`。
- **回调线程不固定**：来自 Binder 线程池的任意一条线程，多线程进程必须自己加锁。
- 典型用法：App 监听 `IBinder token`（比如系统服务持有的客户端回调 `IApplicationThread`）死亡后清理注册表；反向场景：客户端检测 `getService()` 拿到的服务是否还活着。
- 只能对**远端**句柄注册；对本进程 Binder 对象注册没有意义（它不可能"先死"）。

### 8.2 Binder 线程池

- 每个进程默认启动 **16 条** binder 线程（可由 `Process.setArgV0`… 实际由 native `ProcessState::self()->startThreadPool()` 与 `spawnPooledThread` 控制），**所有进入本进程的 binder 调用都并发地跑在这 16 条线程上**——这就是系统服务必须做线程安全的原因。
- `execTransact` 就在这些线程上执行；`onTransact` 里看到的 callingUid/callingPid（`Binder.getCallingUid()`）是 **ThreadLocal 语义**（Binder.java:1357-1359 还会给 WorkSource 设 uid）。
- 服务端在 onTransact 里又同步调出去（嵌套 binder 调用）时，会占用两条线程；设计不当可造成线程池耗尽、对端阻塞超时。
- 主线程**默认不是** binder 线程，但 `Binder.getCallingPid/Uid` 等静态状态在跨线程传递时要小心（进入 onTransact 才有效）。

### 8.3 手写/扩展服务时的线程池要点

| 场景            | 要点                                                                                                                                              |
|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| 服务端状态共享       | onTransact 并发进入，成员变量要么加锁，要么用 ConcurrentHashMap/原子类；"检查再设置"两步操作必须原子化                                                                             |
| 重活下沉          | onTransact 里只做拆包+校验，耗时任务转交给自有 HandlerThread/Executor，防止占满 16 条 binder 线程                                                                        |
| 回调客户端         | 对客户端传来的 IBinder 回调对象，asInterface 后调用尽量 oneway；同步回调有对端 ANR 拖死自己的风险                                                                               |
| callingUid 可信 | 权限校验用 `Binder.getCallingUid()/getCallingPid()`（驱动填充、不可伪造）；注意 clearCallingIdentity()/restoreCallingIdentity() 配对使用，否则权限判断会误用 system_server 自己的身份 |

## 09 面试问答

Q1 · AIDL 生成的 asInterface 为什么要先 queryLocalInterface？

为了**同进程零开销直连**。Stub 构造时 `attachInterface(this, DESCRIPTOR)` 记住了自己的接口名（Binder.java:750）；asInterface 拿到 IBinder 后先问 `queryLocalInterface(DESCRIPTOR)`（:785）——如果对方就是本进程的 Stub 本体，直接返回，后续方法调用就是普通 Java 调用，不走驱动；否则包一层 Proxy 走 IPC。这也是为什么系统服务常在"服务可能在本进程"的场景（如 embedded 模式）复用同一份代码。

Q2 · Binder.onTransact 返回 false 到底意味着什么？调用方会发生什么？

返回 false = **"这个事务码我不认识"**（Binder.java:916-917 注释：returning false is generally used to indicate that you did not understand the transaction code）。Stub 的 onTransact 匹配不到 code 时 `return super.onTransact(...)` 落到基类默认实现返回 false；客户端 `transact()` 的返回值就是 false。注意三点：它不是异常；INTERFACE_TRANSACTION/DUMP_TRANSACTION/SHELL_COMMAND_TRANSACTION 这类保留码由基类处理返回 true；普通业务代码几乎不需要检查这个返回值，因为 AIDL 保证 code 由编译器分配、双方一致。

Q3 · 服务端抛的 NullPointerException，客户端怎么"原样"收到？堆栈呢？

同步调用时服务端 `execTransactInternal` 捕获 `RemoteException|RuntimeException`，清空 reply 后 `reply.writeException(e)`（Binder.java:1441-1447）。writeException 只写**异常码 int + 消息字符串**（Parcel.java:3018，如 NPE → EX_NULL_POINTER(-4)），**不传堆栈**；客户端 Proxy 里的 `readException()` 读到非零码，new 一个同类型异常（消息原样、堆栈是客户端本地的）抛出。所以跨进程异常类型和消息保真、堆栈丢失——排障要两边日志对着看。oneway 调用则完全没有这个通道，异常只在本端打 Log.w。

Q4 · TransactionTooLargeException 什么时候出现？为什么传 700KB 的 List 也可能炸？

binder 缓冲区是**每进程 (1MB − 2 页)**，且是所有在途事务共享的（ProcessState.cpp:47 BINDER_VM_SIZE）。所以炸不炸不只取决于你这一次的数据量，还取决于**当时同进程还有多少事务占着缓冲区**——700KB 单看没问题，但若同时有多个 300KB 的事务在途就超了。另外**回包同样占接收方缓冲区**：服务端返回大列表，炸的是客户端侧。解法：拆分数据、只传必要字段、或改走 SharedMemory/文件（fd 只占几十字节）。

Q5 · oneway 方法有什么坑？为什么 framework 里 releaseWakeLock 是 oneway 而 getVibratorIds 不是？

oneway = `FLAG_ONEWAY`：客户端立即返回、不创建 reply、不阻塞。
坑 ①：**异常不回传**（"disappear into the ether"，Binder.java:1386），服务端挂了客户端无感知；坑 ②：由于不阻塞，**调用与效果之间没有 happens-before**，紧接着的另一个 binder 调用可能"抢跑"到服务端先执行（同一对象保序、跨对象不保证）；坑 ③：oneway 大量堆积会占满服务端 **async 空间**（驱动为异步事务预留一半缓冲区）。setPowerBoost/acquireWakeLockAsync 这类"发完就走"的通知适合 oneway；getVibratorIds 需要返回值，天然是同步。

Q6 · 传一张 8MB 的 Bitmap 跨进程，有哪些方案？为什么推荐 SharedMemory？

方案 A：直接 `parcel.writeByteArray(pixels)` —— 8MB 远超 1MB-2页 缓冲区，TransactionTooLargeException；方案 B：压成 JPEG 再 writeByteArray —— 可能压到 1MB 内，但有**双份拷贝 + 压缩失真 + CPU 编解码开销**；方案 C（推荐）：`SharedMemory.create` → `mapReadWrite` → `copyPixelsToBuffer` → `setProtect(PROT_READ)` → AIDL 传 SharedMemory。包裹里只有一个 fd（flat_binder_object，几十字节），驱动在目标进程 dup fd，两端各自 mmap **同一物理页**，零拷贝、无限流风险（Java 堆外内存），且 ashmem 可按需回收（close + unmap）。

Q7 · linkToDeath 的回调在哪个线程？服务端进程被杀，客户端一定会收到 binderDied 吗？

回调在**本进程 Binder 线程池的某条线程**上执行（IBinder.java:318-330 注释明确：called from any binder thread），不是主线程，多线程访问共享状态要自己同步。会收到——只要之前 `linkToDeath` 成功，内核会在持有该 binder 引用的进程死亡时向所有注册者投递死亡通知（驱动 BR_DEAD_REPLY → framework 层派发）；但如果注册的对象是**本进程**的 Binder，或注册前句柄已经失效（isBinderAlive() 已为 false），行为就不同：前者永远不回调，后者 `linkToDeath` 可能直接抛 RemoteException。稳妥写法是 link 后立即 `isBinderAlive()` 双查。

## 10 调试索引

| 手段                               | 用法                                                                                                            | 看什么                                                                           |
|----------------------------------|---------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| `adb shell service list`         | 列出 context 上注册的全部系统服务                                                                                         | 确认服务名/描述符（AM 汇总自 ServiceManager）                                              |
| `adb shell service check <name>` | `service check package` 等                                                                                     | 快速判断某服务是否已注册（返回 Service package: found）                                       |
| `adb shell dumpsys -l`           | 列出可 dump 的服务                                                                                                  | 本质是走 `DUMP_TRANSACTION`（Binder.java:924），能 dump 即 binder 通路健康                 |
| debugfs binder 节点                | `/sys/kernel/debug/binder/{state,stats,transactions,transaction_log,failed_transaction_log,binder_allocinfo}` | allocinfo 看各进程缓冲区占用；failed_transaction_log 直接定位 FAILED BINDER TRANSACTION 的元凶 |
| logcat 关键字                       | `adb logcat \| grep -E "FAILED BINDER TRANSACTION\|TransactionTooLarge"`                                        | 超限抛异常时的 native 日志                                                             |
| Perfetto / atrace                | 抓 `binder_driver` / `aidl` category                                                                           | 每个事务一条 `AIDL::java::接口::方法::server` track（Binder.java:1013 生成）                |
| StrictMode 头                     | `reply` 的 -128 头                                                                                              | StrictMode 违规通过 binder 头回传，客户端 readException 前已处理                             |

调试组合拳（实战推荐顺序） ① 现象先看 logcat：`FAILED BINDER TRANSACTION` → 转缓冲区问题，去查 failed_transaction_log；`DeadObjectException` → 对端进程没了，去查对端 tombstone/LMK 记录。
② 找"谁在疯狂调"：Perfetto 抓 `aidl` category，按 `AIDL::java::接口::方法::server` track 聚合（trace 名就是 Binder.java:1013 拼出来的）。
③ 查缓冲区水位：`cat /sys/kernel/debug/binder/binder_allocinfo` 看各进程 free_size，接近 0 即在途事务积压。
④ 服务端卡死：watchdog 会打印 `Blocked in monitor` / binder 线程栈，对照 `/sys/kernel/debug/binder/transactions` 里挂起的事务码反查 Stub 方法。

## 11 一页速查

| 主题        | 一句话结论                                                                | 源码锚点                           |
|-----------|----------------------------------------------------------------------|--------------------------------|
| 三个接口      | IBinder=句柄，Binder=服务端实体，IInterface=带类型的业务视图                          | Binder.java / IBinder.java     |
| 同进程直连     | attachInterface 记 mDescriptor，queryLocalInterface 命中即直返              | Binder.java:750/:785           |
| Proxy 三段式 | writeInterfaceToken → mRemote.transact（阻塞）→ readException + 拆返回值     | AIDL 生成模式                      |
| 服务端入口     | 驱动 → binder 线程池 → execTransact → Stub.onTransact → 业务                | Binder.java:1343               |
| 返回 false  | "事务码不认识"；不是异常，调用方 transact 返回 false                                  | Binder.java:916-968            |
| oneway    | FLAG_ONEWAY：不阻塞、无 reply、异常蒸发、同对象保序                                   | IBinder.java:176               |
| 包头        | writeInterfaceToken 第一个写，enforceInterface 第一个读，不符抛 SecurityException | Parcel.java:1053/:1063         |
| 类型系统      | int 类型标签 + 值；Parcelable 先写 Creator 类名；IBinder → flat_binder_object   | Parcel.java:311-327/:2763      |
| 异常码       | EX_SECURITY(-1) ~ EX_PARCELABLE(-9)，-127/-128 是特殊头，-129 仅 native     | Parcel.java:348-370            |
| 1MB 限制    | 每进程 1MB−2页，在途事务共享，回包也算，超限 TransactionTooLargeException               | ProcessState.cpp:47            |
| 大数据       | SharedMemory.create → mapReadWrite → 包裹只传 fd（驱动 dup）→ 对端 mapReadOnly | SharedMemory.java:82/:204/:292 |
| 权限降级      | setProtect 只能降不能升；先写后收紧，对端只读                                         | SharedMemory.java:150          |
| 死亡通知      | linkToDeath/unlinkToDeath；binderDied 在 binder 线程池回调，需自行同步            | IBinder.java:318-330           |
| 线程池       | 默认 16 条 binder 线程并发服务所有入站调用，服务必须线程安全                                 | native ProcessState            |

延伸阅读 驱动层的 flat_binder_object 翻译、binder_proc 红黑树、mmap 布局、ServiceManager 协议，见同系列 11 号笔记 `android-binder-study-notes.html`（native/架构视角）。两篇合起来就是 Binder 从 `interface IXxx.aidl` 一路到 `binder_ioctl` 的完整地图。

自测清单：合上笔记你应该能答出 ① `asInterface` 里 `queryLocalInterface` 命中与未命中各返回什么？② `writeNoException` 写了几个字节、值是什么？③ 为什么回包 600KB 也可能炸而 fd 只占几十字节？④ oneway 调用服务端抛 NPE，客户端收到什么？⑤ `binderDied` 回调跑在哪个线程？⑥ `enforceInterface` 校验失败抛什么异常？——全部有答案，就说明这篇笔记的骨架你拿到了。（第⑥题答案在 4.1 节：`SecurityException`；第⑤题在 8.1 节：Binder 线程池任意线程。）

—— 全文完 · 2026-11 快照取证 ——
{% endraw %}
