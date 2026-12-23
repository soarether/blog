---
title: "Android Framework 深入学习教程"
date: 2026-12-23 08:02:00 +0800
layout: post
toc: true
description: "专为「熟悉 Java 的 Android App 工程师」定制 · 骨架 + 深度详解双模式 · 2026 版"
categories: [Framework]
tags: [Knowledge, Android, Framework]
permalink: /kb/framework/00-android-framework-tutorial/
---
{% raw %}

# Android Framework 深入学习教程

专为「熟悉 Java 的 Android App 工程师」定制 · 骨架 + 深度详解双模式 · 2026 版

**这份教程怎么用？** 每一节都分两层：**骨架层**（直接展示，帮你 30 秒抓住脉络）和**详解层**（点击蓝色的 「📖 查看详细讲解」按钮展开，包含源码级原理、数据结构、调用链细节、命令实操）。 建议第一遍只读骨架建立地图，第二遍逐个展开详解精读。紫色按钮是详解内部的二级展开（源码细节级）。

## 01 你与 Framework 的距离

先说结论：**App 程序员学 Framework 有巨大的先发优势**。因为 Framework 的上层（AMS、WMS、PMS、View、Handler……）几乎全是 Java 写的，你每天调用的那些 API，背后就是这些类的 public 方法。

### 你的知识盘点

| 你已掌握（App 层）                                | Framework 需要补的                                     |
|--------------------------------------------|----------------------------------------------------|
| Activity / Service / BroadcastReceiver 的使用 | 它们的**生命周期由谁驱动**（AMS），跨进程如何调度                       |
| Handler / Looper / Message 的日常使用           | 主线程 Looper 是**谁在什么时候创建**的，native 层的 Looper 又是什么    |
| View 绘制回调（onMeasure / onDraw）              | VSYNC、Choreographer、Surface、SurfaceFlinger 的完整渲染管线 |
| 知道 Binder 是"IPC 工具"                        | Binder 的**四层架构**、AIDL 背后的代理-Stub 模式原理              |
| Java 基础扎实（反射、动态代理、多线程）                     | JNI / Native 开发、C++ 基础语法阅读能力（只读不写，门槛低）             |

详解 1.1 · 你的 Java 能力如何逐一映射到 Framework

| Java 知识点                                | 在 Framework 中的真实用途                                                                                                                      | 你会在哪遇到它           |
|-----------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|-------------------|
| **反射（Class.forName / newInstance）**     | AMS 拉起 Activity 时并不知道你的类，通过 `Instrumentation.newActivity(cl, className, intent)` 用反射加载并实例化；Application 同理（`LoadedApk.makeApplication`）。 | 跟 Activity 启动流程必经 |
| **动态代理（Proxy.newProxyInstance）**        | 理解 Binder 代理的思想雏形：Proxy 与 Stub 实现同一接口，客户端拿到的永远是"假对象"。插件化框架 hook `IActivityManager` 也是用动态代理包一层。                                          | Binder 专题、插件化     |
| **ThreadLocal**                         | `Looper.sThreadLocal` 存每个线程自己的 Looper；`Choreographer.sThreadInstance` 同理。看懂它才能明白"为什么子线程不能 new Handler"。| Handler 专题        |
| **synchronized / volatile / Condition** | AMS、WMS 内部几乎每个 public 方法都带 `synchronized(this)`——system_server 里 Binder 线程池是并发的，服务内部必须串行保护状态。                                           | 所有系统服务源码          |
| **接口 + Stub 模式**                        | AIDL 生成的 `<接口>.Stub` 本质就是"服务端实现载体 + transact 分发器"。| Binder 专题         |
| **enum / Builder 模式**                   | Framework 源码大量使用（如 `ClientTransaction` 的回调项、ProcessRecord 状态机）。                                                                         | 阅读时扫一眼即可          |

详解 1.2 · JNI：Java 与 Native 的边界怎么读

Framework 里凡是类名带 `native` 前缀的方法（如 `MessageQueue.nativePollOnce`、`BinderProxy.nativeTransact`），实现都在 C++ 中。阅读时你只需掌握三件事：

1. **注册方式**：Framework 全部使用 `JNINativeMethod` 数组静态注册（见 `AndroidRuntime.cpp` 的 `startReg()` → `register_jni_procs(gRegJNI, ...)`），比 `JNI_OnLoad` 动态注册更整齐。
2. **签名查找**：在源码里搜 `JNINativeMethod gMethods[]` 或直接搜 native 方法名字符串（如 `"nativePollOnce"`），就能找到对应 C++ 实现。
3. **指针传递**：Java 对象与 C++ 对象互持的套路是"long 存指针"——Java 层一个 `long mNativePtr`，C++ 层 `reinterpret_cast<T*>(ptr)`。看懂这个模式，90% 的 JNI 边界代码都能看懂。

详解 1.3 · C++ 只读能力最小集（一周速成）

读 Framework Native 层只需认识下面几样，不需要会写：

- **sp<T> / wp<T> 智能指针**：强引用/弱引用，等价于 Java 的强/弱引用。`sp<Surface> surface = ...` 读作"强引用一个 Surface 对象"。
- **RefBase**：被引用对象基类，构造时 `onFirstRef()` 会在第一次被强引用时回调（源码里常见初始化逻辑藏在这里，是新手读代码最容易漏的一步）。
- **Vector / String8 / String16**：自造容器与字符串，类比 ArrayList / String。
- **AutoMutex _l(mLock)**：作用域锁，出作用域自动解锁，等价于 `synchronized`。
- **头文件与实现分离**：读类先看 `.h` 里的成员变量和方法声明，再按需跳 `.cpp`。

```cpp
// 一个典型的 Framework C++ 片段，认识以上几点后可以无障碍阅读：
void MyService::onFirstRef() {          // 第一次被 sp 强引用时回调
    AutoMutex _l(mLock);                  // 作用域加锁
    sp<IBinder> binder = defaultServiceManager()->getService(String16("surfaceflinger"));
    mSurfaceFlinger = interface_cast<ISurfaceComposer>(binder); // 拿其他服务的代理
}

```

💡 学习顺序结论

完全不需要先学 C++ 再学 Framework。正确顺序是：先用 Java 层专题把 Framework 主线走通，遇到跨到 native 的断点（如 Binder 驱动、Surface 传递），再回来按上面最小集补对应知识。

🎯 学 Framework 的实际收益

- **疑难杂症终结者**：ANR、OOM、卡顿、进程被杀等"玄学问题"，根因都在 Framework。
- **性能优化天花板**：启动优化、内存优化做到深处，必然要读懂系统行为。
- **职业路径拓宽**：系统开发、车机/IoT、手机厂商 ROM 团队、逆向与安全，都以此为门槛。
- **面试降维打击**：Framework 原理是大厂中高级岗位的必考区。

⚠️ 三个常见误区

- **误区一：一上来就死磕 Binder 驱动源码**。Binder 驱动是 C 内核代码，属于"地狱难度开局"，正确姿势是从 Java 层的使用模式入手倒推。
- **误区二：通读 AOSP**。AOSP 有上千万行代码，通读毫无意义。Framework 学习 = **带着问题精读关键调用链**。
- **误区三：必须会 C++ 才能学**。核心专题（AMS/WMS/组件调度）90% 是 Java。C++ 只在 Surface 渲染底层和 Binder native 层才大量出现，可以后期按需补。

## 02 Android 系统架构总览

先在脑子里装一张"地图"。图中标红的部分就是本教程的主战场——**Framework 层**，它是 App 与内核之间的全部中间层。

<div class="dg-card dg-pano"><div class="dg-pano-body"><br>📱 App 层（你现在的位置）：你的 APK · 系统自带 App<br>★ Framework Java 层（主战场）ActivityManagerService · WindowManagerService · PackageManagerServiceView/WMS 渲染体系 · Handler/Looper · NotificationManager · LocationManager ...Framework Native 层（C++）SurfaceFlinger · AudioFlinger · Binder libbinder · init · lmkd🔧 HAL 硬件抽象层：Camera HAL · Audio HAL · Sensors HAL🐧 Linux Kernel：进程调度 · 内存管理 · binder 驱动 · 显示驱动</div></div>

图 1 · Android 分层架构：本教程 70% 精力在紫色区域（Java 层），30% 在绿色区域（Native 层）

### Framework 进程视角：两个关键进程

分层是"静态视角"，理解 Framework 还需要一个"动态视角"——**谁在运行这些代码**：

- **system_server 进程**：Framework Java 代码的主宿主。AMS、WMS、PMS 等几乎所有系统服务都运行在这个进程里（由 Zygote 孵化）。
- **zygote 进程**：所有 App 进程的"母亲"。它预加载了 Framework 资源和常用类，App 进程由它 fork 而来，因此共享这套预加载成果（这就是 App 启动快的原因之一）。

详解 2.1 · Native 层的关键守护进程逐个认识

| 进程 / 守护程序                                  | 职责                                                                                                     | 与 App 的关联                                          |
|--------------------------------------------|--------------------------------------------------------------------------------------------------------|----------------------------------------------------|
| `servicemanager`                           | Binder 的"DNS"：所有系统服务在这里注册名字，App 通过名字查到服务代理。handle 恒为 0。                                                | AMS/WMS 等启动时 `ServiceManager.addService()` 就是在跟它通信 |
| `SurfaceFlinger`                           | 把所有 App 的 Surface 图层按 Z 序合成为最终画面，交给显示。                                                                 | 渲染专题的终点；掉帧分析常看它                                    |
| `audioserver`（含 AudioFlinger）              | 音频混音与输出。                                                                                               | AudioTrack 底层对端                                    |
| `lmkd`                                     | 低内存查杀守护：接收 AMS 设置的 oom_score_adj，内存吃紧时按分值杀进程（内核态 lowmemorykiller 已在 4.12+ 移除，改由用户态 lmkd + PSI 压力信号实现）。 | 你的进程"莫名其妙被杀"就是它干的                                  |
| `installd`                                 | 以 root 权限替 PMS 做脏活：创建数据目录、dexopt（dex2oat）、文件权限调整。                                                      | APK 安装专题                                           |
| `vold / netd / mediaserver / cameraserver` | 存储挂载 / 网络管理 / 媒体服务 / 相机服务。                                                                             | 对应各自的 Manager API                                  |
| `logd`                                     | 日志守护，logcat 的后端，带日志量配额（超量的进程日志会被压缩丢弃，logcat 里显示 chatty）。                                               | 调试时发现日志"消失"先想到它                                    |

详解 2.2 · system_server 里的服务是怎么分类启动的

`SystemServer.run()` 分三批启动服务，优先级从高到低：

| 批次            | 方法                         | 代表服务                                                                                                                                          | 特点                                                         |
|---------------|----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------|
| **Bootstrap** | `startBootstrapServices()` | Installer、ATMS/AMS、PowerManagerService、DisplayManagerService、**PackageManagerService**、UserManagerService                                     | 互相依赖、必须最先就位。任何一个抛异常，system_server 直接崩溃 → 手机会不断重启进 recovery |
| **Core**      | `startCoreServices()`      | BatteryService、UsageStatsService、WebViewUpdateService                                                                                         | 基础支撑服务                                                     |
| **Other**     | `startOtherServices()`     | **WindowManagerService**、InputManagerService、NotificationManagerService、LocationManagerService、AudioService、NetworkManagementService 等 100+ 个 | 依赖前面服务；WMS 会回调 `ams.setWindowManager(wms)` 互相绑定            |

全部启动后通过 `mSystemServiceManager.startBootPhase()` 推进阶段值（PHASE_WAIT_FOR_DEFAULT_DISPLAY=100 → PHASE_LOCK_SETTINGS_READY=200 → PHASE_SYSTEM_SERVICES_READY=500 → PHASE_BOOT_COMPLETED=600），各服务在对应阶段做初始化。**开机广播 ACTION_BOOT_COMPLETED 是在 AMS.systemReady 之后的最后阶段发出的**——这也是第三方 App 开机自检的时机。

详解 2.3 · 跨进程协作实例：一次 setNotification 走了哪些层

```text
App 进程                              system_server 进程                 init/native
─────────────────────────────────────────────────────────────────────────────────
NotificationManager.notify()
  └─ INotificationManager (Binder代理)
      └─ /dev/binder 驱动  ──────────→ NMS.onTransact (Binder线程池)
          (一次拷贝)                      └─ 排队消息 → handler 处理
                                          └─ 排序、权限检查、渠道匹配
                                          └─ 调 WMS/StatusBar 服务展示
                                          └─ 如有声音 → audioserver
                                          └─ 如有震动 → vibrator HAL
App 回到主线程继续跑   ←── reply ─────── 返回结果
```

看懂这张图，"Framework 在干嘛"就有了具象：它就是一组运行在 system_server 里的 Java 服务对象，靠 Binder 收请求、靠 Handler 排队处理、靠 HAL 驱动硬件。

详解 2.4 · 现在就能跑的观察命令

```bash

# 看 zygote / system_server 进程（注意 system_server 的 uid=1000 system）

adb shell ps -A | grep -E "zygote|system_server"

# 枚举 ServiceManager 里注册的所有服务（数一数，100+ 个）

adb shell service list

# 看某个服务的接口与状态

adb shell dumpsys -l            # 所有可 dump 的服务名
adb shell dumpsys activity top  # 当前栈顶 Activity 的完整信息
```

💡 一句话建立体感

你调用 `startActivity()` 时，发生的事情是：**你的 App 进程 通过 Binder 把请求发给 system_server 进程里的 AMS，AMS 完成校验、栈管理等一整套逻辑后，再让 Zygote fork 出（或复用）目标进程**。这就是 Framework 日常工作的缩影：一切皆跨进程协作。

## 03 学习路线图（6 个阶段）

推荐总时长约 **3~4 个月**（每天 1~2 小时）。核心原则：**先 Java 后 Native，先主线后支线，每个专题配一个练手项目**。

#### 阶段 1：打通系统观（1 周）简单

目标：看懂系统分层 + 启动全流程，能回答"按下电源键后发生了什么"

学 init → Zygote → SystemServer 三部曲，理解 fork 模型与系统服务注册（见 专题 5）。练手：画出完整启动时序图（凭记忆默画）。

#### 阶段 2：攻克 Binder（2 周）困难

目标：彻底理解 AIDL 背后的机制，这是读懂一切系统服务的门票

从你熟悉的 AIDL 用法出发，深入 JavaBBinder / BinderProxy → libbinder → 驱动（见 专题 4）。练手：手写 AIDL 双向通信 + 用 dumpsys 观察系统服务的 Binder 线程。

#### 阶段 3：AMS 与组件管理（3 周）中等

目标：跟完 Activity 启动全链路，理解生命周期由谁驱动

精读 startActivity 调用链、ActivityRecord/TaskRecord/ActivityThread、ClientTransaction 机制（见 专题 6）。练手：hook startActivity 打印完整调用链。

#### 阶段 4：WMS 与渲染管线（3 周）中等

目标：理解一帧画面从 Choreographer 到屏幕的完整旅程

VSYNC → Choreographer → ViewRootImpl → Surface → SurfaceFlinger 合成（见 专题 7）。练手：用 Systrace 分析一次掉帧，逐段对应到管线阶段。

#### 阶段 5：支线专题按需深入（2~4 周）中等

目标：根据工作方向选择 2~3 个支线

可选：Handler 框架视角（专题 8）、PMS 与资源加载（专题 9）、广播/Service 调度、ANR 机制、内存管理（lmkd/AMS kill 逻辑）、权限系统。

#### 阶段 6：Native 与综合实战（持续）困难

目标：具备阅读 C++ 层代码与独立分析系统问题的能力

补 C++ 阅读能力（只读不写，重点：智能指针 sp/wp、RefBase、Parcel），深入 SurfaceFlinger / Binder native。练手：编译一个属于你自己的 AOSP 系统镜像并刷机。

详解 3.1 · 每个阶段的每日执行清单

#### 阶段 1（第 1 周）日常安排

- Day1-2：读本教程专题 5 骨架 + 详解，配合《Android 进阶解密》启动章节；跑通 `ps -A` / `service list` 观察。
- Day3-4：跟一遍 `ZygoteInit.main` → `forkSystemServer` → `SystemServer.run` 源码（cs.android.com，选 Android 13 分支）。
- Day5：默画"电源键 → Launcher 显示"时序图，对照检查遗漏。
- Day6-7：输出博客/笔记；用 `logcat | grep -E "Zygote|SystemServer"` 观察一次真机重启的日志顺序。

#### 阶段 2（第 2~3 周）日常安排

- 第 1 周：精读 AIDL 生成代码 + `Binder.java` / `Parcel.java`，写双向通信 Demo。
- 第 2 周：向下追一层 JNI（`android_util_Binder.cpp`），理解 JavaBBinder 与 BinderProxy 的 native 指针；浏览 libbinder 的 `IPCThreadState.cpp` 主流程，不逐行。
- 里程碑自测：能给同事讲清"transact 一次数据经过哪些缓冲、拷贝了几次、在哪里切换了进程与线程"。

#### 阶段 3/4（第 4~9 周）

- 每周一个"主线调用链"：Activity 启动 → Service 绑定 → 广播 → ViewRootImpl 添加窗口 → 一帧渲染。每周产出一张时序图。
- 配套每天 20 分钟 dumpsys 观察（见专题 11），把源码和运行时状态对上号。

详解 3.2 · 版本差异速查（读旧资料时的"翻译表"）

| 版本            | 关键变化                                                          | 对学习的影响                                                    |
|---------------|---------------------------------------------------------------|-----------------------------------------------------------|
| Android 8.0   | Treble 架构（HAL 独立进程）；Binder 异步事务缓冲减半限制                         | 读老文章时无感，不影响 Java 层主线                                      |
| Android 9.0   | 生命周期调度改为 **ClientTransaction**（旧消息 LAUNCH_ACTIVITY 等被废弃）      | 老博客里"AMS 发 LAUNCH_ACTIVITY 消息"已过时，看 `EXECUTE_TRANSACTION` |
| Android 10    | 引入 `ActivityTaskManager` 类；Usap 预 fork 进程池                    | AMS 职责开始拆分                                                |
| Android 11    | **ATMS 正式拆分**（Task/栈管理归 ATMS，进程/服务/广播归 AMS）；Scoped Storage 落地 | 找 startActivity 主流程要去 `ActivityTaskManagerService`        |
| Android 12    | **BLASTBufferQueue**（App 侧直接向 SF 提交缓冲）；SplashScreen API       | 渲染专题注意新旧两种提交路径                                            |
| Android 13/14 | 预测性返回手势、UWB/健康等新服务、`ParsingPackageUtils` 替代旧 PackageParser    | PMS 专题看新解析器                                               |

⚠️ 版本选择建议

以 **Android 13（T）为主读本**：结构最清晰、中文资料覆盖渐多。读任何旧博客先看它基于哪个版本，对不上时以本表翻译。

详解 3.3 · 如何判断自己"学会了"

- 骨架级（读骨架能懂）：知道每个子系统"是谁、在哪、负责什么"。
- 调用链级（读完详解能懂）：能不看资料复述一条完整调用链，含跨进程点。
- 问题级（做实战项目后）：给出一个线上现象（如"应用切后台再回来白屏了"），能列出 3 个可疑系统环节并给出验证命令。
- 改造级（阶段 6 后）：能修改 AOSP 并验证，说明具备了工程师而非读者的能力。

## 04 专题 1：Binder —— Framework 的地基

难度：困难 · 建议投入：2 周 · 源码入口：frameworks/base/core/java/android/os/Binder.java

### 4.1 为什么是 Binder 而不是 Socket / 管道？

- **性能**：一次拷贝（传统 IPC 需要两次），通过内核态内存映射实现。
- **安全**：内核层校验调用方 UID/PID，进程身份无法伪造——这是 Socket 做不到的，也是 Android 权限体系的地基。
- **易用**：面向对象的使用模型，调用远端方法像调用本地方法一样（得益于代理模式）。

### 4.2 四层架构：从你熟悉的代码往下挖

① Java 应用层：你写的 AIDL 接口 · Stub / Stub.Proxy（自动生成代码）② Framework Java 层：Binder / BinderProxy · Parcel · aidl 运行时③ Native 层：libbinder（IPCThreadState · ProcessState · BBinder/BpBinder）④ 内核层：/dev/binder 驱动（binder_mmap 一次拷贝 · red-black tree 管理节点）

图 2 · Binder 四层架构。学习顺序建议：①→② 精读，③ 理解职责，④ 了解设计思想即可

### 4.3 核心心智模型：代理 - Stub 模式

你写 AIDL 时系统生成的 `Stub` 和 `Stub.Proxy` 就是整个 Binder 世界的缩影：

```java
// AIDL 自动生成的代码结构（简化），这就是 Binder 的灵魂：
public static abstract class Stub extends Binder implements IMyService {
    // 服务端：继承 Stub，实现业务方法。onTransact 是 Binder 驱动回调的入口
    @Override protected boolean onTransact(int code, Parcel data, Parcel reply, int flags) {
        switch (code) {
            case TRANSACTION_getName:
                data.enforceInterface(descriptor);
                String name = getName();          // ← 真正执行业务逻辑
                reply.writeNoException();
                reply.writeString(name);
                return true;
        }
        return super.onTransact(code, data, reply, flags);
    }

    private static class Proxy implements IMyService {
        // 客户端：Proxy 把参数打包成 Parcel，通过 transact 发给驱动，阻塞等待结果
        @Override public String getName() {
            Parcel data = Parcel.obtain();
            Parcel reply = Parcel.obtain();
            try {
                data.writeInterfaceToken(descriptor);
                mRemote.transact(TRANSACTION_getName, data, reply, 0); // ← 发起 IPC
                reply.readException();
                return reply.readString();
            } finally { data.recycle(); reply.recycle(); }
        }
    }
}

```

详解 4.1 · Binder 驱动与"一次拷贝"的真实原理

传统管道/Socket 的两次拷贝：发送方用户态 → 内核缓冲区 → 接收方用户态。Binder 的优化是：

1. 进程启动打开 `/dev/binder` 后，通过 `mmap` 把**同一块物理内存**同时映射到"该进程的用户空间"和"内核空间"（`binder_mmap`）。
2. 发送时驱动只做一次 `copy_from_user`：数据从发送方用户空间直接落到**接收方的 mmap 缓冲区**——因为这块缓冲对内核可见，也对接收方用户态可见，所以不需要第二次拷贝。
3. 接收方线程被唤醒后直接从自己的缓冲区读出 Parcel。

驱动内部用红黑树管理核心数据结构：

| 结构              | 含义                                                                  |
|-----------------|---------------------------------------------------------------------|
| `binder_proc`   | 每打开 /dev/binder 的进程一个：持有 mmap 缓冲、binder_node 红黑树、binder_ref 红黑树、线程池 |
| `binder_node`   | 一个 Binder 实体（服务端对象的内核表示），"活着"的 BBinder 在驱动里的影子                      |
| `binder_ref`    | 客户端进程对某个 node 的引用（handle 就是对 ref 的编号）                               |
| `binder_buffer` | 从 mmap 缓冲中按事务分配的块，事务结束回收                                            |

01. 客户端线程调用 `Proxy.getName()` → `BinderProxy.transact()`（Java）。
02. JNI 进入 `android_util_Binder.cpp`，取出 BinderProxy 持有的 `native BpBinder` 指针。
03. `BpBinder::transact` → `IPCThreadState::transact`：把请求写成 `binder_transaction_data`，放入 `mOut`。
04. `talkWithDriver()` 执行 `ioctl(fd, BINDER_WRITE_READ, ...)`，客户端线程进入内核态**休眠等待**。
05. 驱动解析事务：通过目标 handle（红黑树查 `binder_ref` → `binder_node` → `binder_proc`）找到目标进程；从目标进程 mmap 缓冲分配 `binder_buffer`，**copy_from_user 一次拷贝**。
06. 驱动把事务节点挂到目标进程/线程的 todo 队列，唤醒一个空闲的 Binder 线程（没有则通过 `BR_SPAWN_LOOPER` 要求它新建，默认池上限 15）。
07. 目标进程某 Binder 线程从 `ioctl` 返回拿到 `BR_TRANSACTION`，`IPCThreadState::executeTransaction` 回调 `BBinder::transact`。
08. 这个 BBinder 是 `JavaBBinder`（JNI 桥）：通过 JNIEnv 找到对应的 Java `Binder` 对象，调用其 `execTransact` → 你的 `Stub.onTransact()`。
09. onTransact 写好 reply 返回，驱动把应答同样一次拷贝送回客户端进程。
10. 客户端 `ioctl` 返回 `BR_REPLY`，解析 reply，方法返回。**全程客户端线程同步阻塞。**

详解 4.2 · ServiceManager：Binder 世界的"DNS 服务器"

- 它是 init 拉起的独立进程，地位特殊：客户端访问它不需要查询（**handle 固定为 0**）。
- 系统服务启动时调用 `ServiceManager.addService("activity", new Binder())`：把"名字 → Binder 实体"登记到 SM。
- 客户端 `ServiceManager.getService("activity")`：向 SM 查询，拿回一个 **handle**，据此创建 `BinderProxy`。之后所有调用直接与目标进程通信，不再经过 SM（SM 只做"介绍人"，不做传话人）。
- 查到的代理会被 Framework 缓存（`ServiceManager` 内部 sCache），所以 getService 通常只真正跨进程一次。
- 权限：谁有资格注册什么名字由 `sepolicy` 和 allowlist 控制，App 是不能随意 addService 的——这就是系统服务的准入门槛。

详解 4.3 · Java 层与 Native 层的桥接细节

| Java 对象                | Native 对应                 | 连接方式                                                                                  |
|------------------------|---------------------------|---------------------------------------------------------------------------------------|
| `Binder`（服务端基类）        | `JavaBBinder`（继承 BBinder） | JavaBinder 持有 JNIEnv 里的 Java 全局引用；BR_TRANSACTION 到达时 upcall 到 `Binder.execTransact()` |
| `BinderProxy`（客户端代理底层） | `BpBinder`                | BinderProxy 的 `mNativeData` long 字段存 C++ 侧结构体指针                                       |
| `Parcel`               | `Parcel(C++)`             | 同样 long 指针互持；读写方法多为 native                                                            |

这就是"long 存指针"模式最大的应用场景。理解了它，`BinderProxy` 的 `finalize` 释放 native 资源、`linkToDeath` 的注册链路都能顺藤摸瓜。

详解 4.4 · Parcel 序列化要点（面试与踩坑双料高频）

- **4 字节对齐**：所有数据按 32 位对齐写入，连续 writeString("a") writeString("b") 中间有填充字节——所以 Parcel **不支持**用于持久化，只能进程间传输。
- **InterfaceToken**：每次 transact 先写 `descriptor + 魔数`，服务端 `enforceInterface` 校验，防止 A/B 两个不同 AIDL 接口串台。
- **writeStrongBinder**：打包的不是对象内容而是 `flat_binder_object`（实体/引用描述）。App 把自己的 Binder 对象传给 AMS（如 `IApplicationThread`），走的正是它——这就是"匿名 Binder"的传递原理，也是 ClientTransaction 能反向调 App 的基础。
- **大小限制**：每个进程的 binder mmap 缓冲约 **1MB**，单次事务超过即抛 `TransactionTooLargeException`；Android 8.0 起异步（oneway）事务最多占用缓冲一半。实践建议：单次 IPC 数据 < 200KB，大列表改用分页/共享内存/文件描述符传递。

详解 4.5 · 死亡通知与线程池细节

```java
// 服务进程崩溃时，客户端如何感知？（App 保活/重连的标准姿势）
IBinder binder = ServiceManager.getService("myservice");
binder.linkToDeath(new IBinder.DeathRecipient() {
    @Override public void binderDied() {
        // 在一个专用线程回调（不是主线程！）。服务端进程死亡 →
        // 驱动清理 binder_node → 向所有引用者发送 BR_DEAD_BINDER →
        // Framework 上抛 binderDied()。此处应清理引用并重连
    }
}, null, 0);
```

- **线程池大小**：`ProcessState::self()` 默认 `setMaxThreads(15)`，加上驱动要求的启动线程，服务端最多约 16 个 Binder 线程并发处理 onTransact。
- **oneway 的排序保证**：发往**同一目标节点**的异步事务按提交顺序串行执行（驱动 async todo 队列），所以 oneway 依然有序，但调用立即返回、可能后发先至返回结果。

详解 4.6 · Binder 相关的调试手段

```bash

# 看某进程的 Binder 线程池与事务统计

adb shell dumpsys -l | grep binder        # 确认可用服务
cat /sys/kernel/debug/binder/state        # 全局 binder 状态（老内核）
cat /sys/kernel/debug/binder/failed_transaction_log

# TransactionTooLargeException 排查：看 transaction_log 里 size 字段

# 观察某个服务的 binder 使用（如 AMS）

adb shell dumpsys activity --proto | head  # proto 版更快
```

🔑 必须记住的三个关键认知

- **Binder 句柄是"引用"不是"对象拷贝"**：跨进程传递的是对同一 Binder 实体的引用，所以系统服务全局唯一。
- **默认是同步调用**：transact 会阻塞客户端线程，直到服务端 onTransact 返回。这也是为什么 AMS 里到处都是 Handler 异步消息——Binder 线程不能被长任务堵死。
- **每个进程有一个 Binder 线程池**（默认约 16 个线程），服务端 onTransact 运行在 Binder 线程池而非主线程。

### 4.4 学习检验清单

- ☐ 能手画一次跨进程调用的完整数据流（Client Proxy → 驱动 → Server 线程池 → 回传）
- ☐ 明白为什么 `AMS.getService()` 拿到的是代理对象
- ☐ 理解 ServiceManager 的作用：它是"DNS"，负责 名字 → Binder 引用 的解析
- ☐ 知道 AIDL 的 oneway 关键字、in/out/inout 方向标签的含义
- ☐ 能解释为什么 Binder 只能一次拷贝（mmap 把用户空间和内核空间映射到同一块物理内存）

## 05 专题 2：启动流程三部曲（init → Zygote → SystemServer）

难度：中等 · 建议投入：1 周 · 源码入口：system/core/init/ · frameworks/base/core/java/com/android/internal/os/ZygoteInit.java

### 5.1 全景时序

Linux Kernelinit 进程Zygote 进程system_server加载内核, 挂载分区解析 init.rc, 启动服务ZygoteInit.main(): 预加载fork 出 system_server进入 socket 死循环(等待 App 启动请求)SystemServer.run():startBootstrapServices → AMS/WMS/PMS

图 3 · 系统启动时序：init 是所有进程的祖先，Zygote 是所有 Java 进程的父亲

### 5.2 三个进程各自干了什么

| 进程                | 关键动作                                                                                                                                                                         | 源码位置                |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------|
| **init**          | 第一个用户态进程（PID=1）。解析 `init.rc` 启动脚本 → 挂载分区、启动守护进程（lmkd、servicemanager...）、以 service 方式拉起 Zygote。还负责监听子进程死亡并重启（属性触发器机制）。                                                        | `system/core/init/` |
| **Zygote**        | ① 创建 App 进程用的 ART 虚拟机（JavaVM）；② `preload()` 预加载系统常用类（几千个）和资源；③ 进入 `runSelectLoop` 死循环，监听 socket，收到请求就 `fork()` 出 App/system_server 进程。                                       | `ZygoteInit.java`   |
| **system_server** | Zygote fork 的第一个也是最重要的子进程。`startBootstrapServices()` 创建 AMS/PMS（先有 PKMS 才能解析 APK）→ `startCoreServices()` → `startOtherServices()`（WMS 等 100+ 服务）→ 最后进入 `Looper.loop()` 永不返回。 | `SystemServer.java` |

详解 5.1 · 引导链全景：从通电到 init

1. **Boot ROM**：芯片内部固化代码，上电后从固定地址执行，加载 Bootloader 到内存。
2. **Bootloader**（如 Qualcomm 的 XBL/abl）：初始化内存/外设，校验 boot 分区签名（AVB，Android Verified Boot），把 kernel + ramdisk 加载进内存并跳转。
3. **Linux Kernel**：解压自解压，初始化调度器/内存/驱动，挂载 ramdisk 为根文件系统，最后 `start_kernel` 结束时启动第一个用户进程——**/init（PID=1）**。此后内核把"人间事务"全部交给 init。

详解 5.2 · init 进程详解

`system/core/init/main.cpp` 的 main() 分两阶段：

- **第一阶段（FirstStageMain）**：挂载 /dev /proc /sys 等基础目录，加载内核模块，然后重启自己进入第二阶段（exec）。
- **第二阶段（SecondStageMain）**：

  1. **属性系统**：初始化 `property_service`（你用的 `adb shell setprop / getprop` 的后端，属性存储在共享内存 /dev/__properties__，进程间只读共享）。
  2. **解析 rc 文件**：`init.rc` + 各分区的 `*.rc`（如 vold.rc、zygote 由 `init.zygote64_32.rc` 定义）。语法四要素：

     ```
     # 1. service 声明（init 要拉起的进程）
     service zygote /system/bin/app_process64 -Xzygote /system/bin --zygote --start-system-server
         class main
         socket zygote stream 660 root system      # init 负责创建 socket 并通过 fd 传给子进程
         onrestart restart audioserver             # zygote 死了会连带重启这些服务
         onrestart restart zygote? no              # ...

     # 2. action 触发器（条件满足时执行命令）
     on property:sys.boot_completed=1
         write /data/system/boot_complete 1
     ```
  3. **epoll 事件循环**：init 常驻监听属性变更、子进程 SIGCHLD（谁死了按 onrestart 策略处理并 reap）、socket 命令。
  4. **SELinux**：加载 sepolicy，之后所有进程受强制访问控制约束。

详解 5.3 · Zygote 详解：App 进程的孵化器

Zygote 的可执行文件是 `app_process64`，入口main 会调 `AndroidRuntime::start("com.android.internal.os.ZygoteInit")`：

1. **startVm()**：JNI_CreateJavaVM 创建 ART 虚拟机——这是所有 Java 进程共享虚拟机的源头。
2. **startReg()**：注册全部 Framework 的 JNI native 方法（gRegJNI 数组）。
3. 调用 `ZygoteInit.
main()`（Java 世界开始）：

   1. `registerZygoteSocket()`：把 init 传来的 fd 包装成 LocalServerSocket，名字叫 "zygote"——AMS 将来往这个 socket 发"给我 fork 个进程"。
   2. `preload()`：

      - `preloadClasses()`：读 `frameworks/base/config/preloaded-classes`（上千个高频类，由官方用真机启动统计自动生成），逐个 `Class.forName` 装入 ART。
      - `preloadResources()`：加载 framework-res.apk 的 drawable/layout/color 等系统资源。
      - `preloadSharedLibraries()`：加载 libandroid.so、libjnigraphics.so 等常用 so。
      - WebView 相关预加载。
   3. `forkSystemServer()`：fork 出 system_server（uid=1000）。子进程走 `handleSystemServerProcess` → `RuntimeInit.applicationInit` → **反射找到 SystemServer.main 并调用**。
   4. `runSelectLoop()`：父进程进入死循环，监听 socket 等待 App 启动请求。

**App 进程 fork 时发生了什么**：AMS `startProcess()` → `Process.start()` → 通过 socket 发参数（uid、gid、进程名、入口类 `android.app.ActivityThread`）→ Zygote `forkAndSpecialize`：fork 后子进程设置 uid/gid、进程名、SELinux 域，关闭 zygote socket，然后 `RuntimeInit` 反射调用 **ActivityThread.main()**——这就是你 App 进程的真正入口。

💡 Usap（Android 10+）

为进一步加速，Zygote 可以预先 fork 出一批"未特化进程"（Unspecialized App Process）放池子里，AMS 要进程时直接特化一个现成进程，省掉 fork 时间。受属性 `sys.usap` 控制。

详解 5.4 · SystemServer 详解

`SystemServer.main()` → `new SystemServer().run()`，核心步骤按顺序：

1. `System.loadLibrary("android_servers")` 加载 native 库；检查系统时间是否异常。
2. `Looper.prepareMainLooper()`：system_server 的主线程消息循环就位。
3. `createSystemContext()`：通过 `ActivityThread.systemMain()` 创建 **systemContext**——system_server 自己的 Context/资源/主题，后续很多服务要用它加载资源。
4. 创建 `SystemServiceManager`：统一管理系统服务生命周期（onStart/onBootPhase）。
5. 三批启动服务（见详解 2.2 的表格）。关键点：**AMS 构造后会 setSystemProcess 把自己注册进 ServiceManager（"activity"），WMS 由 InputManagerService 之后再创建并互相绑定**；PMS 依赖 Installer 完成安装目录/dexopt 相关准备。

6. `activityManagerService.systemReady()`：系统就绪回调链——启动 SystemUI、启动 Launcher（发 CATEGORY_HOME intent）、正式广播 BOOT_COMPLETED。
7. `Looper.loop()`：主线程永不返回。所有系统服务的主逻辑都在这个 loop 的消息驱动下运转。

🔑 Watchdog：system_server 的自我体检

SystemServer 里启动了 `Watchdog`：周期性检查关键线程（AMS/WMS/PMS 的 main 线程等）能否在限定时间内拿到锁；连续超时则认为 system_server 死锁 → dump 全局栈 → **自杀重启整个 system_server**（表现就是手机黑屏转圈重进桌面，第三方 App 全部被杀）。排查"系统界面卡死自动重启"问题就看它。

💡 为什么用 fork 而不是新建进程？

fork 是 Linux 的写时复制（Copy-On-Write）：子进程直接继承 Zygote 已加载的 ART 虚拟机、预加载的类和资源**物理内存页**。上千个 App 进程共享同一份 Framework 预加载数据，既省内存又极大加速启动。理解这一点，你才能理解后面 App 进程"天生就带着 Looper 和 Context 雏形"的原因。

### 5.3 学习检验清单

- ☐ 能完整讲述"按下电源键到桌面出现"的全流程（Boot ROM → Bootloader → Kernel → init → Zygote → system_server → Launcher）
- ☐ 明白 App 进程的 main 方法入口是 `ActivityThread.main()`，且是由 Zygote fork 后反射调用的
- ☐ 知道 `zygote` 服务的启动参数含义（--start-system-server 等）

## 06 专题 3：AMS 与四大组件的生命周期驱动

难度：中等 · 建议投入：3 周 · 源码入口：frameworks/base/services/core/java/com/android/server/am/ActivityManagerService.java

### 6.1 颠覆认知的第一课：组件不属于进程

App 开发时你以为"Activity 在我的应用里"，但 Framework 视角是：**Activity 的"灵魂"（记录、状态、栈管理）活在 system_server 的 AMS 里，你的进程只是它的"肉体"（承载实例与 UI）**。AMS 通过 ClientTransaction 机制远程指挥你的进程执行 onCreate / onResume / onPause。

### 6.2 必须跟完的一条主线：startActivity 全链路

```java
// 你在 App 里写：
startActivity(intent);

// Framework 层真实发生的调用链（跨了 2 个进程、来回 3 次 Binder）：
YourActivity.startActivity()
  └─ Activity.startActivity() → Instrumentation.execStartActivity()
      └─ ActivityTaskManager.getService().startActivity(...)   // Binder #1 → system_server
          └─ ActivityStarter.startActivity()                    // 解析 intent, 权限检查
              └─ RootWindowContainer.startActivity()            // 找到目标 Display/Task
                  └─ Task 挂载 → 新建 ActivityRecord（AMS 侧的 Activity"档案"）
                      └─ ClientLifecycleManager.scheduleTransaction()  // Binder #2 → 目标进程
                          └─ ActivityThread.handleLaunchActivity()
                              └─ performLaunchActivity() → onCreate()   // 你的代码终于执行
                              └─ handleResumeActivity()  → onResume()
                                  └─ WindowManager.addView(decorView)   // 触发专题4的渲染流程
```

详解 6.1 · AMS 与 ATMS 的分工（Android 11+）

| 服务                                   | 负责                                                     | 对外接口                   |
|--------------------------------------|--------------------------------------------------------|------------------------|
| **ATMS**（ActivityTaskManagerService） | Activity 与 Task 的管理：启动、栈/任务层级、窗口任务协作、Activity 生命周期事务下发 | `IActivityTaskManager` |
| **AMS**（ActivityManagerService）      | 进程管理、Service/广播/Provider 调度、内存与 oom_adj、权限检查入口、电池/性能统计 | `IActivityManager`     |

两者都是标准 `SystemService`：包一个 `Lifecycle` 内部类，在 `SystemServer` 里 `new` 出来后 `sm.addService()` 注册。读代码时记住：**凡 Task/ActivityRecord 相关在 ATMS 树（wm/ 包），凡 ProcessRecord/ServiceRecord 相关在 AMS 树（am/ 包）**。

详解 6.2 · App 进程从无到有：冷启动完整时序

```text
system_server (AMS)                        App 进程（尚未存在）
────────────────────────────────────────────────────────────────
1. 进程不存在 → ProcessList.startProcess()
2. 写 socket 给 zygote ──→ fork + 特化
                                        3. ActivityThread.
main()
                                           ├─ Looper.prepareMainLooper()
                                           └─ ActivityThread attach(false)
4. attachApplication(IApplicationThread) ←─ Binder：App 自我介绍
5. AMS 补建 ProcessRecord，绑定 appThread
6. scheduleTransaction { BindService? no → LaunchActivity + Resume }
                                        7. handleBindApplication()
                                           ├─ 创建 Instrumentation
                                           ├─ 创建 LoadedApk + ContextImpl
                                           ├─ Application.attachBaseContext()
                                           ├─ installContentProviders()
                                           └─ Application.onCreate()
                                        8. performLaunchActivity → Activity.onCreate()
9. 完成启动上报 activityIdle            9. handleResumeActivity → onResume
   → 此时才发 "Displayed xxx +xxxms" 日志

```

注意两个经典结论的出处：**Application.onCreate 在第一个 Activity.onCreate 之前**（步骤 7 → 8）；**启动耗时日志 "Displayed" 是 AMS 在收到 idle 上报后打印的**（步骤 9），不是 onCreate 结束就算启动完成。

详解 6.3 · startActivity 在 system_server 侧的细节

1. **ActivityStarter**：解析 intent（经 PMS 的 `queryIntentActivities` 找到目标组件）、权限/导出检查、处理 `startActivityForResult` 的 requestCode。
2. **启动模式与 Flag 计算**：`computeLaunchingTaskFlags()` 处理 NEW_TASK / CLEAR_TOP / SINGLE_TASK / 文档模式等组合——这是"为什么我的页面没有新建任务/为什么 onNewIntent 没走"等问题的答案源头。
3. **Task 定位**：`RootWindowContainer` → `DisplayContent` → `TaskDisplayArea` → 找到或新建 `Task`，压入新的 `ActivityRecord`。
4. **Pause 上一个**：向旧 Activity 所在进程发 `PauseActivityItem`，等它 `activityPaused` 回报（同步等待！超时则继续）。
5. **目标进程判断**：`ProcessRecord` 不存在 → 走 6.2 的冷启动；存在 → 直接发 Launch 事务。
6. **Resume**：目标 Activity onResume 后上报 idle，AMS 继续做 stop 旧 Activity、trim 任务栈等收尾。

详解 6.4 · ClientTransaction 机制（Android 9+ 的生命周期调度）

旧版本每个生命周期回调都是一条独立消息（LAUNCH_ACTIVITY、RESUME_ACTIVITY……）；新版本改为**一次 Binder 传一个事务包**：

```java
ClientTransaction {
    List<ClientTransactionItem> callbacks;   // 例: [LaunchActivityItem, ...]
    ActivityLifecycleItem finalState;        // 例: ResumeActivityItem（期望到达的最终状态）
}
// AMS 侧: ClientLifecycleManager.scheduleTransaction(appThread, activityToken, items...)
// App 侧: ActivityThread.H 收到 EXECUTE_TRANSACTION → TransactionExecutor.execute:
//   1. executeCallbacks(): 依次执行每个 item.execute(client, token, pendContext)
//   2. executeLifecycleState(): 从当前状态逆推路径, 调用最终 item 到达 finalState
```

好处：减少 Binder 往返次数 + 状态机化（AMS 只声明"我要它到达 Resumed"，App 侧自动补齐中间回调）。读懂这个类，四大组件的调度全部打通。

详解 6.5 · ActivityThread 关键结构

- **ActivityThread 不是 Thread**：它只是"App 进程在 Framework 层的管理者"类，其 main() 准备好主线程 Looper 后死循环。
- **H（Handler）**：接收 system_server 发来的事务消息，在主线程执行回调。
- **mPackages（ArrayMap → LoadedApk）**：每个 APK 一份 LoadedApk（持有 ClassLoader、资源路径、application 对象缓存）——插件化框架 hook 的核心对象之一。
- **ApplicationThread**：内部 Binder 存根（IApplicationThread.Stub），AMS 手里握着它才能随时指挥你的进程。

详解 6.6 · Service / 广播 / Provider 的调度要点

##### Service

- `startService()`：App → AMS（IActivityManager.startService）→ AMS 创建/查找 ServiceRecord → 若宿主未启动先启动进程 → 发 `CreateServiceItem` → onCreate → `ServiceStartArgs` → onStartCommand。**返回值 START_STICKY/START_NOT_STICKY 是 AMS 的重启策略**：进程被杀后 AMS 按 flag 决定是否重建 Service 并重发 intent（sticky 重发最后一次，null intent 重发）。
- `bindService()`：App 侧 `LoadedApk.getServiceDispatcher` 把你的 ServiceConnection 包成 **IServiceConnection Binder 存根**传给 AMS → AMS 记录 ConnectionRecord → 告诉服务端 bind（onBind 返回 IBinder）→ **AMS 把这个 IBinder 经 IServiceConnection 回传给调用方进程** → dispatcher 回调 onServiceConnected。双向 Binder 的又一实例。
- 前台服务：startForeground 本质是让 ServiceRecord 关联一个必须显示的通知，提升 oom_adj 到 PERCEPTIBLE 级。

##### 广播

- 动态注册：ReceiverDispatcher 同样是 Binder 存根；静态注册：PMS 安装扫描时把 manifest 里的 receiver 收进 ResolveInfo 库，广播到达时 AMS 动态查询。
- 发送后进入 **BroadcastQueue**（前台/后台两条队列），普通无序广播并行群发；**有序广播串行逐个投递**，每个接收者可 setResult 传递结果。
- 超时：manifest 接收者前台 10s / 后台 60s，超时触发 ANR。

##### ContentProvider

- App 进程启动时 `installContentProviders()` 把 provider 的 **IContentProvider Binder（Transport）发布给 AMS**，登记进 ProviderMap。
- 调用方 `acquireContentProviderClient`：AMS 查 ProviderMap → 若宿主进程没启动，**先拉起进程并阻塞等待 publish**（这就是为什么访问未启动应用的 provider 会感觉卡）。

详解 6.7 · oom_adj 与进程查杀（保活问题的真相）

| 级别                            | oom_adj（约）   | 典型进程                        |
|-------------------------------|--------------|-----------------------------|
| NATIVE / SYSTEM               | -1000 ~ -900 | native 守护、system_server     |
| PERSISTENT                    | -800         | 电话/蓝牙等常驻 App（persistent 属性） |
| FOREGROUND                    | 0            | 前台 Activity 所在进程            |
| VISIBLE / PERCEPTIBLE         | 100 / 200    | 可见但非前台；前台服务/通知可见进程          |
| SERVICE / PREVIOUS_APP / HOME | 300~600      | 后台服务进程、刚切走的进程、桌面            |
| CACHED                        | 900~999      | 缓存进程（LRU 淘汰首选）              |

流程：组件状态变化（Activity resume、Service unbind 等）→ AMS `updateOomAdjLSP` 重算各进程 adj → 写入内核 `/proc/<pid>/oom_score_adj` → 内存吃紧时 **lmkd 收到 PSI 压力信号，从 adj 最高的缓存进程开始杀**。结论：**App 层的"保活黑科技"都是在对抗 AMS 的评分与 lmkd 的水位线，系统侧随时可以合法地杀你**——做后台任务的正解是前台服务 + WorkManager，而不是对抗。

详解 6.8 · ANR 机制全解

| 类型          | 超时阈值    | 检测点                                           |
|-------------|---------|-----------------------------------------------|
| 输入事件无响应     | 5s      | InputDispatcher 等待事件被 ACK（finishInputEvent）超时 |
| 前台 Service  | 20s     | AMS 发出的 Service 超时消息未被移除                      |
| 广播（前台）      | 10s/接收者 | BroadcastQueue 超时消息                           |
| 广播（后台）      | 60s/接收者 | 同上                                            |
| Provider 发布 | 10s     | publish 超时                                    |

`appNotResponding()` 流程：收集所有进程栈（发 SIGQUIT，写 /data/anr/）→ 判断忽略策略 → 弹 ANR 对话框并杀进程。**读 ANR traces 的核心技巧：找到目标进程的 "main" 线程段，看状态是 Blocked（等锁，看 "waiting to lock <0x...> held by thread N"）还是 Runnable（CPU 忙，看栈在干什么）**。

🔑 App 与 AMS 的通信是"双向 Binder"

App → AMS：调用 `IActivityManager`（AMS 的代理）。
AMS → App：调用 `IApplicationThread`（每个进程注册给 AMS 的回调存根）。
这套"双向通信 + Handler 消息化"的模式，是读懂所有系统服务（WMS、NotificationManagerService...）交互的通用范式。学会 AMS，等于学会了所有。

### 6.3 核心数据结构（AMS 侧）

| 类                   | 含义                                                         | 类比                   |
|---------------------|------------------------------------------------------------|----------------------|
| `ActivityRecord`    | 一个 Activity 实例在 system_server 侧的记录                         | Activity 的"身份证 + 档案" |
| `Task / TaskRecord` | 任务栈（返回栈的基本单位）                                              | 一叠 Activity 档案       |
| `ProcessRecord`     | 一个应用进程在 system_server 侧的记录（含 oom_adj）                      | 进程的"户籍信息"            |
| `ActivityThread`    | **运行在你的 App 进程里**，是 App 与 AMS 通信的"驻外大使"（其内部 H 是一个 Handler） | AMS 派驻你进程的联络官        |
| `ApplicationThread` | ActivityThread 的内部 Binder 存根，供 AMS 反向调用 App 进程             | 联络官的加密电话             |

### 6.4 顺带攻克：ANR 机制（面试高频）

- Input 事件 5 秒无响应 / 前台广播 10 秒 / Service 前台 20 秒超时 → AMS 的 `appNotResponding`。
- 本质：AMS 发一个延迟消息（如 INPUT_EVENT_TIMEOUT），如果事件在超时前被处理完就撤回消息；否则弹出 ANR 对话框并 dump 线程栈。理解它 = 理解"主线程为什么不能阻塞"的系统级原因。

### 6.5 学习检验清单

- ☐ 能白板画出 startActivity 的进程交互时序图
- ☐ 能说清 `ActivityThread` 不是"线程"而是一个管理主线程消息循环的类
- ☐ 理解生命周期回调都是 AMS 发 Transaction 消息驱动的，不是 App 自己控制的
- ☐ 能解释进程保活的原理边界（为什么 App 无法真正对抗 AMS 的低内存查杀）

## 07 专题 4：WMS 与渲染管线 —— 一帧画面的旅程

难度：中等（Java 部分）/ 困难（SF 部分） · 建议投入：3 周 · 源码入口：ViewRootImpl.java · Choreographer.java · frameworks/native/services/surfaceflinger/

### 7.1 一帧画面的完整旅程

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">VSYNC 信号(16.6ms 一次)Choreographerinput</div>
<div class="dg-down">↓</div>
<div class="dg-node">anim</div>
<div class="dg-down">↓</div>
<div class="dg-node">draw测量布局绘制onMeasure等RenderThread录制+GPU渲染BufferQueueGraphicBufferSurfaceFlinger 合成App 进程内（主线程）跨进程</div>
<div class="dg-down">↓</div>
<div class="dg-node">SF 进程合成上屏输入事件回调也在同一条 VSYNC 心跳上：Choreographer 每 16.6ms 唤醒一次，依次执行 输入</div>
<div class="dg-down">↓</div>
<div class="dg-node">动画</div>
<div class="dg-down">↓</div>
<div class="dg-node">绘制 三种回调理解了这条管线，卡顿优化（Systrace 掉帧分析）、invalidate/requestLayout 的时机都有据可依</div>
</div>
</div>

图 4 · 渲染管线：主线程负责"画什么"，RenderThread/SF 负责"怎么上屏"

### 7.2 关键概念拆解

- **Window vs View**：View 是内容，Window 是"窗位"。每个 Window 在 WMS 侧对应一个 `WindowState`。Activity 的窗口由 `ViewRootImpl` 管理——它是 View 体系与 WMS 之间的唯一桥梁（跨进程后是 `IWindowSession`）。
- **Surface**：一块可以被绘图的内存缓冲区（GraphicBuffer）的封装。App 往 Surface 写像素，SurfaceFlinger 读出来做合成。一个 Activity 窗口 = 一个 Surface（普通 View 层级都在同一块 Surface 上绘制）。
- **Choreographer**：App 进程里的"节拍器"。注册 VSYNC 回调，每拍依次执行 INPUT → ANIMATION → TRAVERSAL(measure/layout/draw)。你调用的 `requestLayout()` / `invalidate()` 本质都是"向节拍器预约下一拍"。
- **三重缓冲与掉帧**：主线程绘制超时 16.6ms 会怎样？Buffer 队列如何防撕裂？这是性能优化面试的核心素材。

详解 7.1 · 一个窗口的诞生：从 setContentView 到 WMS

```text
Activity.attach()
  └─ mWindow = new PhoneWindow(this)           // 每个 Activity 一个窗口对象
  └─ mWindow.setWindowManager(...)              // WindowManagerImpl (每个窗口一份, 持 parentWindow)
setContentView()
  └─ PhoneWindow.setContentView → LayoutInflater.inflate 填充到 mContentParent
Activity.onResume 之后 makeVisible()
  └─ mWindowManager.addView(mDecor, params)     // ★ 窗口真正注册的时刻
      └─ WindowManagerGlobal.addView()
          ├─ new ViewRootImpl()                // View 层级与系统之间的桥梁
          └─ root.setView(view, wparams, panelParentView)
              └─ requestLayout()                // 排第一次绘制
              └─ IWindowSession.addToDisplay()  // Binder → WMS：申请窗位
                  └─ WMS.addWindow()
                      ├─ 权限校验（系统窗口 type 需要特权）
                      ├─ new WindowState(挂到 WindowToken 下)
                      └─ 分配 layer / Surface

```

| Binder 对象        | 方向        | 作用                                                 |
|------------------|-----------|----------------------------------------------------|
| `IWindowSession` | App → WMS | 窗口增删、relayout（拿 Surface、新尺寸）——**每进程一个 Session 单例** |
| `IWindow`        | WMS → App | 系统反向通知：窗口大小变了、可见性变了、触摸事件派发入口                       |
| `IWindowManager` | App → WMS | 全局管理接口（openSession 从这里拿）                           |

详解 7.2 · performTraversals：三大流程的调度细节

1. **relayout**：ViewRootImpl 调 `session.relayout()`，WMS 计算窗口最终尺寸并把 **SurfaceControl/真实 Surface 返回**给 App——App 拿到"画板"。
2. **performMeasure**：根据窗口尺寸构造 DecorView 的 MeasureSpec（EXACTLY 屏幕宽高）→ 递归整棵树。你写的自定义 View 的 onMeasure 规则全部源于这一步的规格下传。
3. **performLayout**：递归 setFrame 确定位置。
4. **performDraw**：硬件加速下走 `mThreadedRenderer.draw(view)`（见 7.3）；软件绘制走 `Surface.lockCanvas → decor.draw(canvas) → unlock`。

<!--THE END-->

- `requestLayout()`：标 PFLAG_FORCE_LAYOUT，触发 measure+layout+draw（完整三大流程）。
- `invalidate()`：只标需重绘，跳过 measure/layout（只 draw）。传播链：子 View → `invalidateChildInParent` 层层上抛 → ViewRootImpl.scheduleTraversals。
- `postInvalidate()`：非 UI 线程用 Handler 投递到主线程再 invalidate。

详解 7.3 · 硬件加速：主线程与 RenderThread 的分工

- **主线程（录制）**：每个 View 有 `RenderNode`。`updateDisplayListIfDirty()` 用 RecordingCanvas 把 `view.draw()` 的绘图指令**录制成 DisplayList**（指令列表而非像素）。只有失效的 View 才重新录制。
- **RenderThread（光栅化）**：`HardwareRenderer.syncAndDrawFrame()` 把 DisplayList 提交给 RenderThread，由 Skia（OpenGL/Vulkan 后端）执行指令生成像素，写入 GraphicBuffer，最后 `queueBuffer` 提交。
- 这就是为什么**主线程死循环会卡 UI 但动画可能还在飘**（已提交帧仍可上屏），也是掉帧分析里 "UI Thread" 和 "RenderThread" 两条 track 要分开看的原因。

详解 7.4 · BufferQueue 与三缓冲（防撕裂的本质）

- **GraphicBuffer**：gralloc 分配的共享内存块，App（producer）写、SF（consumer）读，跨进程零拷贝（fd 传递 + dmabuf）。
- **BufferQueue 状态机**：FREE → DEQUEUED（App 取出绘制）→ QUEUED（App 画完提交）→ ACQUIRED（SF 取走合成）→ FREE。经典队列 3 个 buffer：**三缓冲让 App 画第 N+2 帧时 SF 还在合成第 N 帧，流水线不空转，同时避免半成品撕裂**。
- **BLASTBufferQueue（Android 12+）**：旧路径 App queueBuffer 要经 `Surface` 的 binder（IGraphicBufferProducer）逐次往返；新路径 App 侧直接把 buffer 塞进 `SurfaceSyncGroup/Transaction` 一次提交给 SF，减少往返、降低延迟。

详解 7.5 · SurfaceFlinger 合成与 VSYNC 偏移

- SF 收到 VSYNC(sf) 后：收集本周期所有已提交的 Layer → 决定合成方式 → 上屏。合成方式两种：**HWC（Hardware Composer）**：尽量把图层"叠加"（overlay plane）交给显示硬件，零 GPU 开销；叠不了的走 **Client 合成**：GPU 渲染一张合成图。
- **VSYNC 偏移设计**：硬件 VSYNC 派生出两条相位——`VSYNC-app`（App 开始画，提前）与 `VSYNC-sf`（SF 开始合成，靠后），中间留给 App 绘制时间，避免"SF 在合成时 App 又改同一帧"。
- 高刷屏（90/120Hz）的 VSYNC 周期随之缩短，Choreographer 的节拍自动适配（帧时长 16.6ms → 8.3ms）。

详解 7.6 · 用 Perfetto 定位一次掉帧（实战步骤）

1. 抓取：`adb shell perfetto -o /data/misc/perfetto-traces/trace --time 10s sched freq gfx view wm am input binder_driver`，期间滑动界面复现卡顿。
2. 传到 [ui.perfetto.dev](https://ui.perfetto.dev) 打开，开启 FrameLifecycle 视图。
3. 找一个 Janky frame，看三段耗时：`Choreographer#doFrame`（主线程干啥超时了？input/animation/traversal 哪段长）→ `RenderThread#DrawFrame`（录制/光栅化慢？查看过度绘制）→ SF 侧 `onMessageReceived / composite`（合成排队？）。
4. FrameTimeline 会直接给出 Jank 类型：`App Deadline Missed`（App 没画完）/ `SurfaceFlinger Stuff`（SF 排队）——对症下药。

💡
学习建议：从 invalidate() 追起

不要直接啃 WMS（几万行）。推荐从你最熟的 `View.invalidate()` 开始逐层追：`invalidate → ViewParent.invalidateChild → ViewRootImpl.scheduleTraversals → Choreographer.postCallback → doTraversal → performDraw → draw(Software) / HardwareRenderer(SyncAndDraw)`。追完这一条链，渲染体系的骨架就全通了。

### 7.3 学习检验清单

- ☐ 能说清 requestLayout / invalidate / postInvalidate 三者的区别与触发链路
- ☐ 理解 Choreographer 的 CALLBACK_INPUT/ANIMATION/TRAVERSAL 顺序及屏障消息（SyncBarrier）的作用
- ☐ 知道 Surface、BufferQueue、SurfaceFlinger 三者的关系
- ☐ 能用 Systrace 定位一次掉帧并指出卡在管线哪一环

## 08 专题 5：Handler 的 Framework 视角

难度：简单（你已经很熟） · 建议投入：3 天 · 源码入口：frameworks/base/core/java/android/os/

你对 Handler 的日常使用已经足够，框架视角只需补齐这几个"App 层看不到的事实"：

- **谁创建了主线程 Looper？** App 进程被 Zygote fork 后，入口 `ActivityThread.main()` 里执行 `Looper.prepareMainLooper()` + `Looper.loop()`——每个 App 的主线程死循环从此开始。system_server 也一样（SystemServer.run 最后一句就是 Looper.loop()）。
- **同步屏障（SyncBarrier）**：`postSyncBarrier()` 可以让消息队列优先处理异步消息。Choreographer 的 VSYNC 回调就是靠屏障插队保证渲染不迟到的。这是 API 隐藏但极其重要的机制。
- **IdleHandler**：消息队列空闲时回调，AMS / GC 等利用它做"闲时任务"。做启动优化（延迟初始化）的利器。
- **native 层的 Looper**（`system/core/libutils/Looper.cpp`）：基于 epoll，Java MessageQueue 通过 nativePollOnce 与之联动——主线程"死循环"却几乎不耗 CPU 的原因（epoll 休眠，有消息才唤醒）。

详解 8.1 · MessageQueue 的内部数据结构与调度

- **Message 是链表节点**：`MessageQueue.mMessages` 指向链表头，按 `when` 升序插入。所以 postDelayed 不是"定时器"，而是"排进时间序链表，loop 到点才取"。
- **Message 复用池**：`Message.obtain()` 从 sPool 取回收的对象（链表结构，上限 50），dispatch 完 `recycleUnchecked()` 归还。这正是 Looper 死循环却低 GC 的原因之一。
- **next() 的取消息循环**：找第一条"到点"的同步消息或异步消息（有屏障时）；没到点 → 算出睡到何时；没消息 → 睡到被 wake。

详解 8.2 · native 层联动：epoll 才是"不耗 CPU"的真相

```cpp
// Java MessageQueue 构造 → nativeInit → native Looper 构造：
Looper(bool allowNonCallbacks) {
    mEpollFd = epoll_create1(EPOLL_CLOEXEC);   // epoll 实例
    mWakeEventFd = eventfd(0, ...);            // 唤醒用的事件 fd
    epoll_ctl(mEpollFd, EPOLL_CTL_ADD, mWakeEventFd, ...);
}
// enqueueMessage（Java）→ nativeWake → write(mWakeEventFd, 1)  ← 一个字节吵醒 epoll
// nativePollOnce(timeoutMillis) → pollInner → epoll_wait(...)  ← 真正的休眠在这里
```

结论：**主线程的"死循环"大部分时间阻塞在 epoll_wait 上，处于内核休眠态，CPU 占用为 0**。有消息（哪怕来自其他进程的 Binder 唤醒、input 事件 fd）才被唤醒处理。这也回答了经典面试题"主线程死循环为什么不 ANR 不费电"：ANR 是"消息处理慢"，不是"有消息循环"；费电与否看是否在休眠。

详解 8.3 · 同步屏障的正确理解

```java
// 屏障 = 一个 target 为 null 的特殊消息，插在队首
MessageQueue.postSyncBarrier();          // @hide：App 层拿不到，framework 内部专用
// next() 逻辑：遇到屏障(target==null)时，只允许取"异步消息"(msg.isAsynchronous())
// Choreographer.scheduleTraversals 的标准套路：
mChoreographer.postCallback(CALLBACK_TRAVERSAAL, mTraversalRunnable, null); // 异步消息
mTraversalBarrier = mHandler.getLooper().getQueue().postSyncBarrier();      // 上屏障
// doTraversal 时 removeSyncBarrier —— 保证 VSYNC 到达的绘制不被主线程积压的普通消息延误
```

常见坑：屏障 post 后若异常路径没有 remove，消息队列永远只处理异步消息 → 主线程"假死"。排查这类"queue 卡住"问题时看 MessageQueue dump（`adb shell dumpsys activity` 的进程信息或调试器看 mMessages 链）。

详解 8.4 · IdleHandler 与 framework 用法

- `queueIdle()` 在队列空且将阻塞前调用；返回 true 表示保留监听，false 用完即删。
- Framework 例子：ActivityThread 用 IdleHandler 做延迟 GC（GcIdler）、处理 pending 事务；App 启动优化里常把非关键初始化塞进来（替代 postDelayed 的拍脑袋延迟）。
- 坑：IdleHandler 里做耗时任务 = 占用主线程空闲窗口，可能挤掉下一帧渲染。

详解 8.5 · Framework 的 Handler 使用范式（抄作业模板）

```java
// system_server 几乎所有服务都是这个模板：Binder 线程收请求，专用线程串行处理
class MySystemService {
    private final HandlerThread mWorkerThread = new HandlerThread("MyService");
    private final ServiceHandler mHandler;

    void onStart() {
        mWorkerThread.start();
        mHandler = new ServiceHandler(mWorkerThread.getLooper()); // 自己的串行队列
    }
    // Binder 线程入口（onTransact 触发）只做一件事：
    public void someApi(int arg) {
        mHandler.obtainMessage(MSG_XX, arg, 0).sendToTarget();  // 快速投递
    }
    // 真正的业务在 worker 线程串行执行 → 服务内部状态天然线程安全
    private class ServiceHandler extends Handler {
        public void handleMessage(Message msg) { handleXx(msg.arg1); }
    }
}

```

## 09 专题 6：PMS 与资源体系

难度：中等 · 建议投入：2 周 · 源码入口：frameworks/base/services/core/java/com/android/server/pm/

- **APK 安装全流程**：PackageInstaller → PMS 解析（解析 manifest）→ 签名校验 → dexopt（ART AOT 编译）→ 权限授予 → 广播 ACTION_PACKAGE_ADDED。
- **权限系统**：权限的声明（manifest）→ 授予（install/运行时）→ 检查（checkPermission 走 Binder 查 system_server 侧的权限数据库）。理解它才能做权限相关的兼容适配。
- **资源加载链**：`Resources → ResourcesImpl → AssetManager → native 层`，以及为什么同一个 APK 在不同设备能加载不同资源（资源配置限定符的匹配算法）。
- **应用插件化的边界**：理解了 PMS 与资源加载，就明白插件化框架到底在 hook 什么，以及为什么 Android 官方一直在封堵这些路径。

详解 9.1 · APK 安装全流程（一次 install 的完整旅程）

1. **Session 机制**：`PackageInstaller.createSession()` → APK 流分块写入 staging 目录 → `commit()`。Session 让"传大文件"与"装"解耦，且支持多 APK（split）一起装。
2. **解析**：PMS 的 `preparePackageLI` 用 `ParsingPackageUtils`（新版）解析 AndroidManifest → PackageInfoLite：拿到包名、版本、组件表、权限声明、ABI。
3. **签名校验**：apksig 库按 v1（JAR META-INF）→ v2（APK Signing Block 全文件摘要）→ v3（密钥轮换）逐级校验；升级覆盖时校验签名一致性，不一致直接 INSTALL_FAILED_UPDATE_INCOMPATIBLE。
4. **落盘**：从 staging 移动到 `/data/app/<包名>~随机串/`，改 SELinux 上下文与文件权限（这些需要 root 的脏活全部委托给 **installd**）。
5. **dexopt**：installd 调 `dex2oat`，默认 filter `speed-profile`（只 AOT 编译热点方法，profile 由 ART 后台跑出来的 `.prof` 提供；全新安装先 verify 运行时 JIT）。
6. **权限授予**：install-time 权限直接授予，写入 `runtime-permissions.xml`（危险权限留给运行时）。
7. **持久化**：`packages.xml`（每个包的 codePath、userId、权限、签名摘要）、`packages.list`；开机的"扫描已有包"就是把这些 xml 加载回来 + 重新 scan 各系统分区比对。
8. **广播收尾**：发 `ACTION_PACKAGE_ADDED`（替换则 ADDED+REPLACED），Launcher 收到刷新图标。

详解 9.2 · 权限系统的三层结构

- **声明层**：manifest 的 uses-permission / 自定义 permission（permission 树、protectionLevel: normal/dangerous/signature）。
- **授予层**：install-time 自动授予；危险权限走 `requestPermissions` → AMS/PermissionManagerService 弹窗 → 授予记录持久化；**signature 级**要求与声明方（或平台）同签名——比如系统级 API 的准入。
- **执行层**：`checkSelfPermission` → Binder 查 system_server 侧内存中的权限表（App 侧不存真权限，防篡改）；**AppOps** 额外记录"使用次数/是否被用户单独关闭"（如定位的"仅本次允许"）。

详解 9.3 · 资源加载：resId 如何变成一张图

```text
// resId = 0x pptteeee：pp=package, tt=type, eeee=entry
Resources.getString(R.string.hello)
  └─ ResourcesImpl / AssetManager (Java)
      └─ AssetManager2 (native, 持有多个 ApkAssets —— 你的 APK + framework-res + overlay)
          ├─ 1. 按 pp 找到对应 apk 的资源表 (resources.arsc, mmap 只读共享)
          ├─ 2. 按 tt 定位类型池, 按 eeee 定位条目
          └─ 3. Config 匹配: 拿当前 Configuration (语言/密度/横竖屏...)
              与该 entry 的所有候选值做"最佳匹配"淘汰赛 → 命中 values-zh/dimens.xml 之类
```

- **资源共享**：framework-res.apk（系统资源）被 Zygote 预加载，所有 App 共享同一份；你的 APK 资源通过 mmap 只读共享，多进程同 APK 不重复占内存。
- **overlay / RRO**：运行时资源覆盖（手机厂商换主题色的机制），AssetManager2 里排在你的 apk 之前命中。
- **Configuration 变更**：旋转屏幕 → AMS 下发 config change → App 侧 Resources 更新 Configuration → Activity 重建（或 onConfigurationChanged）。追这条链能彻底理解"为什么切语言会重建页面"。

详解 9.4 · 插件化/热修复 hook 点一览（知原理即可，勿用于线上）

| 目的             | hook 点                                                       | 现状                                                   |
|----------------|--------------------------------------------------------------|------------------------------------------------------|
| 启动未注册 Activity | 占坑 manifest + hook `IActivityManager` 动态代理 / Instrumentation | hidden API 限制 + 各版本校验变化，维护成本极高                       |
| 加载插件类          | 构造插件 DexClassLoader，塞进 `LoadedApk` 的 ClassLoader 链           | Google 官方方向是 Play Feature Delivery / Dynamic Feature |
| 资源注入           | AssetManager.addAssetPath（反射）构造插件 Resources                  | 新版本签名收紧，主流方案（如腾讯 Shadow）改宿主预埋                        |
| 热修复            | 插桩（InstantRun 式）或修改 DexPathList 的 dexElements 顺序             | ART 校验（内联、deopt）使方案复杂化                               |

## 10 AOSP 源码阅读指南

### 10.1 获取源码（按需选一种）

| 方式                      | 适合场景           | 说明                                                                 |
|-------------------------|----------------|--------------------------------------------------------------------|
| **cs.android.com**      | ⭐ 大多数人的最佳选择    | 谷歌官方在线源码，支持全版本跳转、交叉引用、搜索。零配置直接读。                                   |
| AndroidXRef / GitHub 镜像 | 快速查旧版本         | [android.googlesource.com](https://android.googlesource.com) 的镜像仓库 |
| 本地完整编译（repo + make）     | 阶段 6 需要刷机/改系统时 | 需 Linux/Mac + 250GB+ 磁盘 + 数小时。初学阶段不必要。                             |

详解 10.1 · cs.android.com 高效用法

- **选版本**：左上角分支切换（android-13.0.0_r1 等），读源码务必固定一个版本，避免跨版本串读。
- **符号跳转**：点击类名/方法名直接 XRef（谁引用了它/它引用谁）；`IActivityManager` 点进 aidl 能直达服务端实现。
- **搜索语法**：支持 `file:ActivityThread.java` 限定文件、支持精确符号搜索。找系统服务实现最快的方式：搜 `"activity"` `ServiceManager.addService` 附近。

详解 10.2 · 本地编译（阶段 6 预习）

```bash

# 1. 拉源码（Linux/86GB内存16核起步更快，磁盘 ≥ 250GB）

sudo apt install repo git
mkdir aosp && cd aosp
repo init -u https://android.googlesource.com/platform/manifest -b android-13.0.0_r1
repo sync -c -j8                          # -c 只拉当前分支，省一半空间

# 2. 编译（Soong: Blueprint → ninja）

source build/envsetup.sh
lunch sdk_phone_x86_64-userdebug          # 模拟器 target; 真机选对应 device 的 userdebug
m -j16                                    # 全量编译, 数小时
emulator                                  # 直接跑自编译镜像

# 3. 改单模块快速迭代（例：改了 frameworks/base）

m framework-minus-apex && adb sync && adb reboot   # 或重编 boot 迭代
```

⚠️ 新手最常卡的三个点

- **SELinux denial**：添加系统服务后起不来，先看 `adb shell dmesg | grep avc`，八成是 sepolicy 没配（需在 `system/sepolicy` 加 service_context 和 allow 规则）。
- **API 检查失败**：改 frameworks/base 的 public API 会触发 api lint，需更新 `api/current.txt`（`m update-api`）。
- **编译产物找不到**：镜像在 `out/target/product/<device>/`，system 镜像多拆分在 system.img/system_ext 等分区。

详解 10.3 · 添加自定义系统服务的完整步骤清单

1. 定义 AIDL：`frameworks/base/core/java/android/os/IHelloService.aidl`，跑 `m update-api`。
2. 实现服务：`frameworks/base/services/core/java/com/android/server/HelloService.java`（继承 IHelloService.Stub）。
3. SystemServer 注册：在 `startOtherServices()` 里 `ServiceManager.addService("hello", new HelloService(context))`。
4. SELinux：service_contexts 加 `hello u:object_r:hello_service:s0`，对应 .te 文件加 allow 规则。
5. App 端获取：`IBinder b = ServiceManager.getService("hello")` → `IHelloService.Stub.asInterface(b)`。
6. 验证：编译刷模拟器 → `adb shell service list | grep hello` → 调用测试。

### 10.2 必须记住的目录地图

```text
aosp/
├── frameworks/base/            ★ 90% 的学习时间在这里
│   ├── core/java/              ★ App 侧看到的 API：Activity、View、Handler、Binder...
│   ├── core/java/android/app/  ★ ActivityThread、IActivityManager.aidl 在这附近
│   ├── services/core/java/com/android/server/  ★ system_server 侧：am/ wms/ pm/
│   ├── graphics/java/android/graphics/         渲染相关 Java 层
│   └── native/                 Framework 的 C++ 部分（android_runtime 等）
├── frameworks/native/          surfaceflinger、libbinder、libutils
├── system/core/                init、logd、lmkd、libutils 的 Looper
├── system/sepolicy/            SELinux 策略（安全专题时看）
├── packages/apps/              系统自带 App（Launcher、Settings、SystemUI）
├── art/                        ART 虚拟机（需要时再深入）
└── kernel/                     内核（binder 驱动在 drivers/android/）

```

### 10.3 源码阅读方法论

📖 四步精读法（以"Activity 如何启动"为例）

1. **从 API 入口下钻**：从你调用的 `startActivity()` 开始，用 IDE/在线工具一路 Step Into，遇到跨进程就先记下"跨越点"，不要陷入。
2. **标注关键类**：边读边画时序图，只记录"谁创建、谁持有、谁回调"三类信息，忽略分支逻辑。
3. **验证**：用打日志 / 调试器 / strace 验证你的调用链理解（见下一节工具箱）。
4. **输出**：写一篇博客或给同事讲一遍。讲不出来 = 没读懂。

## 11 调试与分析工具箱

Framework 学习不只有"读代码"一条路，**运行时观察往往比读代码更快建立认知**：

| 工具                             | 用途                     | 示例命令 / 入口                                                                                     |
|--------------------------------|------------------------|-----------------------------------------------------------------------------------------------|
| `adb shell dumpsys`            | 查看所有系统服务的运行时状态 ⭐ 最高频   | `dumpsys activity activities`（栈信息）、`dumpsys window`、`dumpsys meminfo <pkg>`、`dumpsys battery` |
| `adb shell service list`       | 枚举全部 Binder 系统服务       | 看看 ServiceManager 里到底注册了什么                                                                    |
| **Systrace / Perfetto**        | 可视化分析渲染、调度、Binder 耗时 ⭐ | [perfetto.dev](https://perfetto.dev) 在线打开，`adb shell perfetto` 抓取                             |
| `am / pm 命令`                   | 模拟触发系统行为               | `am start -n pkg/.MainActivity`、`am force-stop`、`pm grant pkg.permission`                     |
| `bugreport`                    | 一站式抓取全部系统状态            | `adb bugreport`，学习别人分析问题的报告结构                                                                 |
| Android Studio 调试 Framework 代码 | 断点调试系统进程               | 配 AOSP 源码路径 + "Attach to Android Process" 选 system_server（需 userdebug 或模拟器）                   |
| `watch Props` / `settings`     | 观察系统配置变化               | `adb shell settings get global`、`getprop`                                                     |

详解 11.1 · dumpsys 重点输出解读

```bash

# 任务栈全景（学 AMS 必看）

adb shell dumpsys activity activities

# 重点字段:

#   Task N: affinity=xxx  → 任务栈

#     * TaskRecord{... #id A=包名 U=0}      → Task

#       * ActivityRecord{... tN}} ...       → 每个活动实例

#   mResumedActivity: ActivityRecord{...}   → 当前前台

# 内存（性能优化必看）

adb shell dumpsys meminfo com.example.app

# 重点: TOTAL PSS（总量）/ Java Heap / Native Heap / Graphics（GPU 纹理）/ Code

# 进程优先级现状（保活/被杀分析必看）

adb shell dumpsys activity processes | grep -A5 "OOMADJ"

```

详解 11.2 · Perfetto 抓取与关键轨道

```bash

# 抓 10 秒全量（渲染+调度+Binder+输入）

adb shell perfetto -o /data/misc/perfetto-traces/trace.pftrace --time 10s \
  sched freq idle am wm gfx view input binder_driver
adb pull /data/misc/perfetto-traces/trace.pftrace

# 打开 ui.perfetto.dev 拖入，重点轨道：

#   进程内: main 线程 / RenderThread / binder 线程池每条一条

#   FrameLifecycle: 每帧的预期/实际完成时间, Jank 类型直接标注

#   CPU: 看线程 R(运行)/D(不可中断IO)/S(睡眠) 状态与频率

```

详解 11.3 · logcat 高级用法

- 分 buffer：`logcat -b main -b system -b events -b crash`。**events buffer** 记录系统事件（am_proc_start、am_activity_launch_time、wm_* 等），分析启动/调度问题首选：`logcat -b events | grep am_proc_start`。
- 关键 tag：`ActivityTaskManager: Displayed com.x/.MainActivity +1234ms`（官方启动耗时）；`lowmemorykiller`（进程被杀记录）；`chatty`（该进程日志超量被丢弃——日志"失踪"先查它）。

详解 11.4 · ANR 排查标准流程

1. 触发后 `adb bugreport`，解压找 `FS/data/anr/` 下的 traces。
2. 定位目标进程段，先看 `"main"` 线程：**Blocked** → 看 "waiting to lock <0x…> held by thread N"，再去看 thread N 在干嘛（锁链）。
3. **Runnable/Running** → 主线程在算东西，结合栈顶方法定位业务。
4. 对照 `am_anr` 事件（events buffer）确认类型（input/broadcast/service）。
5. 输入 ANR 还要查 `InputDispatcher` 段：事件是否卡在某个窗口的 waitQueue。

详解 11.5 · 常用 am/pm/cmd 命令速查

```bash
am start -n com.x/.MainActivity -e key val   # 带参启动
am start-foreground-service -n com.x/.S      # 启动前台服务
am broadcast -a android.intent.acti
on.BOOT_COMPLETED  # 模拟广播(需权限)
am force-stop com.x / am kill com.x          # 杀进程(两种力度)
am monitor                                   # 监控 crash/ANR
pm grant com.x android.permission.X / pm path com.x / pm dump com.x
cmd activity / cmd window / cmd notification # 直接调服务端 binder shell 接口
settings put global window_animation_scale 0 # 关动画(测试)
getprop ro.build.version.sdk / setprop persist.debug.x y
```

💡 每日一练：把 dumpsys 当日记读

每天挑一个服务 `dumpsys` 一下，对照源码理解输出里的每一个字段。一个月后，你会拥有"看一眼系统状态就知道问题在哪"的直觉——这是 Framework 工程师最值钱的能力。

## 12 实战项目（由易到难）

#### 项目 1：系统行为观察报告简单

一周内每天用 dumpsys/Systrace 记录：Activity 切换时栈的变化、进程优先级变化、一个 ANR 的完整 trace。产出：你自己的《系统行为笔记》。

#### 项目 2：手写 Binder 双向通信 Demo简单

用 AIDL 实现 App ↔ Service 双向回调（注册 listener + oneway 通知），并手动演示 Binder 死亡通知 `linkToDeath`。彻底打通代理/Stub 心智模型。

#### 项目 3：跟踪并绘制 startActivity 完整时序图中等

在真机（可调试模拟器）上用 `am start` + logcat（过滤 ActivityTaskManager）+ 源码对照，画出跨进程时序图并写成博客。

#### 项目 4：做一个自己的系统服务注入实验中等

在模拟器（AOSP 模拟器源码环境）里给 SystemServer 添加一个自定义服务，注册到 ServiceManager，并写一个 App 通过 ServiceManager 查询调用它。走通"注册-获取-调用"全链路。

#### 项目 5：ANR 分析实战中等

故意制造主线程阻塞 ANR，用 traces 文件（或 bugreport）定位阻塞点；再分析一次 Service 超时 ANR 与广播 ANR。产出三种 ANR 的对比分析文档。

#### 项目 6：编译并魔改 AOSP（终极）困难

编译 AOSP 模拟器镜像 → 修改 SystemUI 状态栏或给 AMS 加自定义日志 → 编译刷入验证。走完这条流程，你就从"读源码"进化为"改系统"。

详解 12.1 · 项目 2：双向 Binder 通信代码骨架

```java
// IBookManager.aidl —— 注意 import 和 in/out 方向
parcelable Book;
interface IBookManager {
    List<Book> getBooks();
    // 注册监听器：listener 是 App 自己的 Binder 对象（匿名 Binder 的典型用法）
    void registerListener(IOnNewBookListener listener);
}
interface IOnNewBookListener {
    oneway void onNewBook(in Book book);   // oneway: 服务端群发不阻塞
}

// 服务端关键逻辑：
private final RemoteCallbackList<IOnNewBookListener> mListeners = new RemoteCallbackList<>();
// RemoteCallbackList 自动处理了跨进程 Binder 的死亡清理 —— 面试加分点
int n = mListeners.beginBroadcast();
for (int i = 0; i < n; i++) mListeners.getBroadcastItem(i).onNewBook(book);
mListeners.finishBroadcast();

// 客户端加死亡重连：
binder.linkToDeath(deathRecipient, 0);   // binderDied 里解除注册并 5s 后重连

```

详解 12.2 · 项目 5：三种 ANR 制造与分析步骤

1. **Input ANR**：主线程 `Thread.sleep(30000)` 后快速点击屏幕 → 5s 后 ANR。看 traces 中 main 线程处于 sleep 栈（park/sleep）。
2. **Service ANR**：onStartCommand 里 sleep 25s（前台服务）→ 20s 超时。events buffer 搜 `am_anr` 看 type=service。
3. **广播 ANR**：manifest 注册 receiver，onReceive 里 sleep 12s，另一进程发前台广播。
4. 对比三者 traces 中 main 线程栈、触发方（AMS/InputDispatcher）与 `am_anr` 事件差异，写一页对比表。

详解 12.3 · 项目 6：魔改 AMS 打印启动日志

```java
// frameworks/base/services/core/java/com/android/server/wm/ActivityStarter.java
// 在 executeRequest() 入口加：
android.util.Log.e("MyFwk", "startActivity: " + intent + " caller=" + callerApp);

# 编译单模块并跑模拟器：

source build/envsetup.sh && lunch <模拟器target>
m services && adb root && adb remount
adb push out/.../services.jar /system/framework/  # 或直接 m 重打 system 镜像
adb reboot

# 验证：adb logcat -s MyFwk —— 你的日志出现在每次 startActivity 时

```

跑通这一个闭环（改源码 → 编译 → 刷入 → 验证），你对 Framework 的理解会完成从"读书人"到"工程师"的质变。

## 13 学习资源清单

### 一手资料（最优先）

- [cs.android.com](https://cs.android.com) — AOSP 在线源码（官方，支持跳转）
- [source.android.com（AOSP 官方文档）](https://source.android.com/docs/core) — 架构与各子系统设计文档，质量极高但常被忽视
- [Perfetto 文档](https://perfetto.dev) — 学会它等于拥有系统级显微镜

详解 13.1 · 官方文档按专题的直达路径

| 专题           | source.android.com 路径                                                  |
|--------------|------------------------------------------------------------------------|
| Binder / IPC | `/docs/core/architecture/aidl`、内核文档 `Documentation/android/binder.rst` |
| 启动与 Boot     | `/docs/core/architecture/configuration`、`/docs/core/boot`              |
| 渲染/Graphics  | `/docs/core/graphics`（SurfaceFlinger、HWC、vTSO 全在这里）                    |
| 权限           | `/docs/core/permissions`                                               |
| 存储/安装        | `/docs/core/storage`、`/docs/core/runtime`（ART/dexopt）                  |

详解 13.2 · 搜索关键词模板（中文社区高效检索）

- 调用链类：`「startActivity 源码 Android 13」`、`「ClientTransaction 原理」`
- 原理类：`「Binder mmap 一次拷贝」`、`「Choreographer VSYNC 源码」`、`「BLASTBufferQueue」`
- 实战类：`「Perfetto 掉帧分析实战」`、`「ANR traces 分析」`、`「AOSP 添加系统服务 SELinux」`
- 检索技巧：加上版本号（如"Android 11"）能显著提高结果与当前源码的匹配度；优先选带源码行号截图的文章。

### 书籍

- 《Android 进阶解密》（刘望舒）— Framework 入门首选，专题式讲解，覆盖启动、AMS、WMS、PMS
- 《Android 系统源代码情景分析》（罗升阳）— 经典老书，Binder 与启动流程讲得细，注意版本较老
- 《深入理解 Android 内核设计思想》— 架构视角，适合阶段 1 建立全局观
- 《Linux 内核设计与实现》— 阶段 6 补内核知识用（选读）

### 在线社区

- 各大小厂技术博客：搜索关键词「Activity 启动流程 源码」「Binder 原理」「Systrace 实战」
- AOSP 的 Gerrit 代码评审记录：看系统大牛如何讨论设计，进阶宝贵材料
- Gityuan 博客（袁辉辉，前小米系统架构师）— Framework 分析的事实标准之一

🚨 最后的忠告

Framework 学习最大的坑不是难，而是**在错误的深度上停留太久**。记住节奏：**用（你知道怎么用）→ 跟链路（跑通一次主线）→ 读关键类（只读主线上的）→ 运行时验证（dumpsys/Systrace）→ 输出**。绕过这个循环的"通读源码"都是低效的。3 个月后，你应该能做到：任何 App 层的"玄学问题"，你都有能力顺着调用链挖到系统层的真相。

— 完 — 保存本页面即可离线学习 · 骨架速览 + 点开详解精读 · 按路线图逐项打勾推进
{% endraw %}
