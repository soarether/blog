---
title: "Android Binder 源码走读"
date: 2026-12-23 08:13:00 +0800
layout: post
toc: true
description: "从 open\"/dev/binder\" 到 BC_FREE_BUFFER —— 基于 AOSP main 分支（cs.android.com superproject/main，对…"
categories: [Framework]
tags: [Knowledge, Android, Framework]
permalink: /kb/framework/12-android-binder-study-notes/
---
{% raw %}

# Android Binder 源码走读

从 `open("/dev/binder")` 到 `BC_FREE_BUFFER` —— 基于 AOSP main 分支（cs.android.com superproject/main，对应 android-17 主线开发代码，2026-11）逐函数跟读 kernel drivers/android/binder.cframeworks/native/libs/bindercmds/servicemanagerframeworks/base/core/jni

## 00 全链路鸟瞰

Binder 是 Android 的骨架：四大组件的启动、AMS/PMS/WMS 的调用、应用与系统的每一次跨进程握手，走的都是它。整条链路只涉及**三份代码**：每进程一份的用户态库 `libbinder`（及其 Java 皮肤）、一份唯一的内核驱动 `binder`、一个唯一的守护进程 `servicemanager`。

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">客户端进程 (Client)AIDL Stub / BinderProxy (Java)android_util_Binder.cpp (JNI)BpBinder(handle) + ParcelIPCThreadState::transact()ProcessState（进程单例）mDriverFD · mVMStart · 线程池fd① /dev/binder　fd② mmap 区1MB - 2×PAGE，PROT_READ线程池: binder:pid_1(主) ... binder:pid_15内核 binder 驱动drivers/android/binder.c（android-mainline）binder_ioctl(BINDER_WRITE_READ)用户态唯一入口，读写一体binder_proc / binder_threadbinder_node / binder_refbinder_transaction + binder_buffer(接收缓存)binder_transaction() 核心引擎定位目标</div>
<div class="dg-down">↓</div>
<div class="dg-node">目标进程分配 buffer</div>
<div class="dg-down">↓</div>
<div class="dg-node">一次拷贝</div>
<div class="dg-down">↓</div>
<div class="dg-node">唤醒todo 队列 / waiting_threads / async_todobinder_procs 全局链表 · context（每 binder 设备一个）context_mgr_node = servicemanager 的 node服务进程 (Server)BBinder::transact</div>
<div class="dg-down">↓</div>
<div class="dg-node">onTransactJava 侧是 JavaBBinder</div>
<div class="dg-down">↓</div>
<div class="dg-node">execTransactIPCThreadState（每线程一份, TLS）mIn / mOut Parcel（256B 起步）fd① /dev/binder　fd② mmap 区 1MB驱动在此区内为收到的数据分配 binder_buffer线程池中 idle 线程阻塞在 ioctl 上等活servicemanager (PID 常驻)BINDER_SET_CONTEXT_MGR_EXT成为 handle=0 的 context manager名字</div>
<div class="dg-down">↓</div>
<div class="dg-node">binder 引用 的电话簿Looper+epoll 监听 binder fd，线程池=0ioctl 读写ioctl 阻塞等活也是 binder 客户端(专管 handle 0)一次典型调用：客户端 writeTransactionData</div>
<div class="dg-down">↓</div>
<div class="dg-node">ioctl</div>
<div class="dg-down">↓</div>
<div class="dg-node">驱动在服务进程 mmap 区分配 buffer 并一次拷贝</div>
<div class="dg-down">↓</div>
<div class="dg-node">唤醒服务线程</div>
<div class="dg-down">↓</div>
<div class="dg-node">onTransact</div>
<div class="dg-down">↓</div>
<div class="dg-node">BC_REPLY 原路返回全程只有内核做的一次 copy_from_user；数据从不落在内核中转缓存里</div>
</div>
</div>


图 0 · Binder 三方架构：两个进程 + 一个驱动 + 一个大总管。
注意两个进程各有独立的 1MB mmap 接收区

本笔记与旧资料的差异提示（main 分支新变化） 与几年前的博客相比，主线代码已有多处演进：① `ProcessState` 增加 `pthread_atfork` 保护，**fork 之后使用 binder 直接 FATAL**；② `defaultServiceManager()` 改为 `CppBackendShim` 包装 `BackendUnifiedServiceManager`，带**客户端服务缓存**（addService 即缓存、失效通知）与 RPC `Accessor` 支持；③ 内核 `binder_ref` 的 handle 分配改用**动态位图 dbitmap**；④ oneway 轰炸检测可上报 netlink；⑤ servicemanager 集成 perfetto track event。核心骨架未变。

## 01 本质：一次跨进程的 memcpy

传统 IPC（socket / pipe）数据要经过「发送方用户态 → 内核缓存 → 接收方用户态」两次拷贝。Binder 的做法粗暴而聪明：**接收进程提前把一块虚拟地址空间 mmap 到 binder 驱动上**，发送时驱动直接把数据从发送方用户态地址 `copy_from_user` 到这块「物理上属于接收进程」的内存里——内核只是搬运工，不落地、不中转，两次拷贝变一次。

frameworks/native/libs/binder/ProcessState.cpp（main 分支）

```cpp
#define BINDER_VM_SIZE ((1 * 1024 * 1024) - sysconf(_SC_PAGE_SIZE) * 2)  // 1MB - 2页(通常 1MB-8KB)
#define DEFAULT_MAX_BINDER_THREADS 15
#define DEFAULT_ENABLE_ONEWAY_SPAM_DETECTION 1

// ProcessState 构造函数：每进程只允许一个实例（std::once_flag 保证）
ProcessState::ProcessState(const char* driver) : ... {
    String8 error;
    unique_fd opened = open_driver(driver, &error);      // ① 打开 /dev/binder
    if (opened.ok()) {
        // ② mmap 出「接收事务」用的地址空间，只读映射
        mVMStart = mmap(nullptr, BINDER_VM_SIZE, PROT_READ, MAP_PRIVATE | MAP_NORESERVE,
                        opened.get(), 0);
        if (mVMStart == MAP_FAILED) { ... opened.reset(); }
    }
    if (opened.ok()) mDriverFD = opened.release();   // ③ 之后一切交互只靠这一个 fd
}

```

三个关键数字先记牢：

| 常量                                | 值            | 含义                                                                                     |
|-----------------------------------|--------------|----------------------------------------------------------------------------------------|
| `BINDER_VM_SIZE`                  | 1MB − 2×PAGE | 每进程接收缓冲区上限，因此**单笔 binder 事务不能超过 ~1MB**（oneway 还要减半，见 §6）                               |
| `DEFAULT_MAX_BINDER_THREADS`      | 15           | `BINDER_SET_MAX_THREADS` 默认值：驱动最多为该进程**请求补建** 15 个线程（加上 `startThreadPool` 的主线程，池上限 16） |
| `BINDER_CURRENT_PROTOCOL_VERSION` | 8（64 位）      | `open_driver` 用 `BINDER_VERSION` ioctl 校验用户态与驱动协议必须一致，否则拒绝工作                           |

## 02 Binder 的创建：open → mmap → ProcessState 单例

「Binder 的创建」在用户态视角就是 `ProcessState` 的诞生。入口是 `ProcessState::self()`，全程 `std::call_once` 保证**进程单例**。

frameworks/native/libs/binder/ProcessState.cpp

```cpp
const char* kDefaultDriver = "/dev/binder";        // vendor 分区用 /dev/vndbinder，binderfs 亦可自定义

[[clang::no_destroy]] static sp<ProcessState> gProcess;

sp<ProcessState> ProcessState::self() {
    return init(kDefaultDriver, false /*requireDefault*/);
}

sp<ProcessState> ProcessState::init(const char* driver, bool requireDefault) {
    [[clang::no_destroy]] static std::once_flag gProcessOnce;
    std::call_once(gProcessOnce, [&](){
        if (access(driver, R_OK) == -1) driver = "/dev/binder";   // 兜底
        // ★ main 分支新增：注册 fork 处理器。子进程里 binder 状态全部失效
        int ret = pthread_atfork(ProcessState::onFork, ProcessState::parentPostFork,
                                 ProcessState::childPostFork);
        if (ret != 0) LOG_ALWAYS_FATAL("pthread_atfork error");
        gProcess = sp<ProcessState>::make(driver);   // 构造函数里 open + mmap
    });
    if (requireDefault) {
        // 已用另一个驱动初始化过 → 直接 FATAL（binder 上下文不能混用）
        LOG_ALWAYS_FATAL_IF(gProcess->getDriverName() != driver, ...);
    }
    verifyNotForked(gProcess->mForked);  // fork 后再碰 binder → LOG_ALWAYS_FATAL
    return gProcess;
}

```

为什么 fork 之后 binder 必须「报废」 `childPostFork` 会把 `mForked=true` 并直接 `close(mDriverFD)`（注释里叫 "O_CLOFORK"）。因为 binder 的内核对象（`binder_proc`、todo 队列、引用表）和用户态的线程、TLS 都和「这一个进程」绑定，fork 出来的子进程继承的 fd 背后是**别人家的内核状态**，继续用必然错乱。zygote 派生 app 进程是 exec 而非直接复用，exec 后一切重来。

### 2.1 open_driver：与驱动对暗号

frameworks/native/libs/binder/ProcessState.cpp · open_driver()

```cpp
static unique_fd open_driver(const char* driver, String8* error) {
    auto fd = unique_fd(open(driver, O_RDWR | O_CLOEXEC));      // → 内核 binder_open()
    int vers = 0;
    ioctl(fd.get(), BINDER_VERSION, &vers);                      // 对暗号：协议版本必须 == 8
    if (vers != BINDER_CURRENT_PROTOCOL_VERSION) return {};
    size_t maxThreads = DEFAULT_MAX_BINDER_THREADS;              // 15
    ioctl(fd.get(), BINDER_SET_MAX_THREADS, &maxThreads);        // 告诉驱动：最多帮我补 15 个线程
    uint32_t enable = DEFAULT_ENABLE_ONEWAY_SPAM_DETECTION;
    ioctl(fd.get(), BINDER_ENABLE_ONEWAY_SPAM_DETECTION, &enable); // 打开 oneway 轰炸检测
    return fd;
}

```

每一步在内核侧都有对应动作，`binder_open` 是进程在 binder 世界的「户口登记」：

drivers/android/binder.c（android-mainline）

```cpp
static int binder_open(struct inode *nodp, struct file *filp) {
    struct binder_proc *proc = kzalloc(sizeof(*proc), GFP_KERNEL);
    dbitmap_init(&proc->dmap);          // ★ 新：本进程 handle 的动态位图（分配 ref desc）
    get_task_struct(current->group_leader);
    proc->tsk  = current->group_leader;              // 记住进程组 leader
    proc->cred = get_cred(filp->f_cred);             // 打开者的凭证，后面 SELinux 校验用
    INIT_LIST_HEAD(&proc->todo);                     // 进程级待办队列
    INIT_LIST_HEAD(&proc->waiting_threads);          // 空闲线程链表
    proc->pid  = current->group_leader->pid;
    filp->private_data = proc;                       // fd ↔ binder_proc 绑定
    mutex_lock(&binder_procs_lock);
    hlist_add_head(&proc->proc_node, &binder_procs); // 挂入全局 binder_procs 链表
    mutex_unlock(&binder_procs_lock);
    // debugfs / binderfs 建 /proc 调试文件 ...
    return 0;
}

```

### 2.2 mmap：把「收件箱」映射进进程

内核侧 `binder_mmap` 只做三件事：必须是进程组 leader 线程调用；禁止 `PROT_WRITE`（`FORBIDDEN_MMAP_FLAGS`，防止用户态乱写）；然后调用 `binder_alloc_mmap_handler(&proc->alloc, vma)` 把这段 vma 登记到该进程的 `binder_alloc` 分配器里。此后**驱动随时可以把物理页直接映射进这块区域**，收到多大事务就映射多少页——mmap 的 1MB 是地址空间上限，不是预分配内存。

为什么用户态只需要 PROT_READ 接收缓冲区只允许**驱动**填充（内核态写不受 vma 权限限制），用户态只负责读。写权限在内核用 `vm_insert_page` 逐页授予物理页时天然完成。这就是「一次拷贝」的权限基础。

时序图①把上面三步串起来：

<div class="dg-card dg-seq">
<div class="dg-head">业务线程第一个碰 binder 的线程ProcessState进程单例 std::call_onceopen_driver()libbinder 静态函数内核 binder 驱动drivers/android/binder.c</div>
<ol class="dg-steps">
<li><span class="dg-num">01</span><div class="dg-text">ProcessState::self()</div></li>
<li><span class="dg-num">02</span><div class="dg-text">std::call_once → pthread_atfork() → new ProcessState</div></li>
<li><span class="dg-num">03</span><div class="dg-text">open("/dev/binder", O_RDWR|O_CLOEXEC)</div></li>
<li><span class="dg-num">04</span><div class="dg-text">→ binder_open()建 binder_proc · 挂 binder_procs 链表 · dbitmap_init</div></li>
<li><span class="dg-num">05</span><div class="dg-text">ioctl BINDER_VERSION协议版本必须一致(8)，否则拒绝工作</div></li>
<li><span class="dg-num">06</span><div class="dg-text">ioctl BINDER_SET_MAX_THREADS = 15proc-&gt;max_threads，驱动据此决定要不要喊人加班</div></li>
<li><span class="dg-num">07</span><div class="dg-text">ioctl BINDER_ENABLE_ONEWAY_SPAM_DETECTIONoneway 轰炸检测(可查 /dev/binderfs/features/ 是否支持)</div></li>
<li><span class="dg-num">08</span><div class="dg-text">mmap(nullptr, 1MB-2页, PROT_READ, MAP_PRIVATE|MAP_NORESERVE, fd, 0)→ binder_mmap → binder_alloc_mmap_handler：登记接收缓冲区，内核按需映射物理页gProcess 单例就绪：mDriverFD + mVMStart + max_threads=15此后进程内任何线程调用 IPCThreadState::self() 都会复用这份状态；fork 会令其立即失效(FATAL)</div></li>
</ol></div>

图 ① · ProcessState 初始化时序：open 对暗号 → 设线程上限 → mmap 收件箱。此后进程才算「接入 binder 世界」

## 03 内核四大对象与 handle 体系

后面读线程池和 IPC 都绕不开这四个内核结构，先用一张表钉死：

| 内核对象            | 挂在哪                                       | 一句话职责                                                                                    |
|-----------------|-------------------------------------------|------------------------------------------------------------------------------------------|
| `binder_proc`   | 全局 `binder_procs` 链表                      | 一个打开 /dev/binder 的进程：todo 队列、`waiting_threads`、引用表、`alloc`（mmap 缓冲区管理）、`dmap`（handle 位图） |
| `binder_thread` | `proc->threads` 红黑树                       | 一个参与 binder 的线程：自己的 `todo`、`transaction_stack`（在途同步调用栈）、looper 状态位                       |
| `binder_node`   | 宿主进程 `proc->nodes` 红黑树                    | 一个**实体服务对象**（BBinder 在内核的影子），带 `ptr/cookie` 回指用户态对象                                      |
| `binder_ref`    | 使用方进程 `refs_by_node / refs_by_desc` 两棵红黑树 | 别进程对某 node 的**引用**，`desc` 就是用户态看到的 handle，分配自 `dbitmap`                                  |

三者关系：**node 是实体，ref 是「别人通讯录里的条目」，handle 是条目编号**。进程 A 里的 BBinder 在 A 的世界里是 node；进程 B 拿到的是 ref，B 的用户态用 `BpBinder(handle)` 包装它。handle=0 永远保留给 context manager（servicemanager），普通 handle 从 dbitmap 里按最低可用位分配（用完的位会收缩回去，`dbitmap_grow/dbitmap_shrink`，这是近年内核的新改动，替代了旧的线性分配）。

## 04 Binder 线程池管理

Binder 没有「线程池调度器」——它是一个**用户态与内核协作的懒人池**：用户态先派一个主线程进池，之后由**驱动在每次返回命令时判断人手是否不够**，不够就发 `BR_SPAWN_LOOPER` 让用户态再补一个。

### 4.1 启动：startThreadPool 只负责开第一盏灯

frameworks/native/libs/binder/ProcessState.cpp

```cpp
void ProcessState::startThreadPool() {
    std::unique_lock<std::mutex> _l(mLock);
    if (!mThreadPoolStarted) {
        mThreadPoolStarted = true;
        spawnPooledThread(true);          // isMain=true：整条池的「主线程」，永不主动退出
    }
}

void ProcessState::spawnPooledThread(bool isMain) {
    if (mThreadPoolStarted) {
        String8 name = makeBinderThreadName();   // "binder:1234_1" 这种名字
        sp<Thread> t = sp<PoolThread>::make(isMain);
        t->run(name.c_str());                     // 真正创建 pthread
        mKernelStartedThreads++;
    }
}

class PoolThread : public Thread {
    bool threadLoop() {
        IPCThreadState::self()->joinThreadPool(mIsMain);   // 进池即 eternity
        return false;
    }
};
```

### 4.2 joinThreadPool：线程的一生

frameworks/native/libs/binder/IPCThreadState.cpp

```cpp
void IPCThreadState::joinThreadPool(bool isMain) {
    mProcess->mCurrentThreads++;
    mOut.writeInt32(isMain ? BC_ENTER_LOOPER : BC_REGISTER_LOOPER);  // 向驱动报到
    mIsLooper = true;
    status_t result;
    do {
        processPendingDerefs();               // 清理待释放的强/弱引用
        result = getAndExecuteCommand();      // ioctl 取一条命令并执行，无活则阻塞在内核
        if (result == TIMED_OUT && !isMain) break;   // 非主线程允许撤退
    } while (result != -ECONNREFUSED && result != -EBADF);

    mOut.writeInt32(BC_EXIT_LOOPER);          // 退场也要报告驱动
    talkWithDriver(false);
    mProcess->mCurrentThreads--;
}
```

`BC_ENTER_LOOPER`（自愿入伙的主线程）与 `BC_REGISTER_LOOPER`（**应驱动 BR_SPAWN_LOOPER 之召**而来的线程）在内核会分别置 `BINDER_LOOPER_STATE_ENTERED / REGISTERED` 位；驱动对「没被请求却发 REGISTER」的行为报错——这是防止线程池失控的闸门。

### 4.3 驱动侧：BR_SPAWN_LOOPER 的触发条件

每个池线程阻塞在 `ioctl(BINDER_WRITE_READ)` 上时都睡在驱动的等待队列里。驱动每次从 `binder_thread_read` 返回前做一次「查岗」：

drivers/android/binder.c · binder_thread_read() 尾部

```cpp
if (proc->requested_threads == 0                    // 没有已发出的加班请求
    && list_empty(&thread->proc->waiting_threads)    // 且没有一个空闲线程
    && proc->requested_threads_started < proc->max_threads  // 且还没超编(默认15)
    && (thread->looper & (BINDER_LOOPER_STATE_REGISTERED |
                          BINDER_LOOPER_STATE_ENTERED))) {  // 且报告者本人是池线程
    proc->requested_threads++;                       // 预定一个名额，等 BC_REGISTER_LOOPER 来核销
    put_user(BR_SPAWN_LOOPER, buffer);               // 告诉用户态：再招一个人
}
```

用户态 `executeCommand(BR_SPAWN_LOOPER)` 里的一行就是扩容的全部：`mProcess->spawnPooledThread(false)`。

为什么是「事件驱动补人」而不是「预建 N 个」 空闲 binder 线程是纯开销（每个占栈内存 + 调度成本）。驱动知道**实时负载**（todo 队列、waiting_threads），只有「活来了却没人干」的瞬间才要求补人，人够用时绝不浪费。上限 15 则防止被恶意/失控的客户端把进程线程数打爆。app 侧若把 `maxThreads` 设小（如 servicemanager 的 0），驱动就永远不会发 BR_SPAWN_LOOPER。

另外两个管理机制值得记录：

- **饥饿检测**：`getAndExecuteCommand` 里当 `mExecutingThreadsCount >= mMaxThreads` 时记下时间戳，线程释放后若饥饿持续 >100ms 则打 `"binder thread pool starved"` 错误日志——排查系统卡顿的经典线索。
- **blockUntilThreadAvailable**：饱和时外来调用可在这把条件变量上排队等池里有线程空出（`mOnThreadAvailableCondVar`）。

时序图②：

<div class="dg-card dg-seq">
<div class="dg-head">main 线程调用 startThreadPoolbinder:pid_1 (主)BC_ENTER_LOOPER内核驱动todo / waiting_threadsProcessState(spawn 逻辑)executeCommand(BR_SPAWN_LOOPER)</div>
<ol class="dg-steps">
<li><span class="dg-num">01</span><div class="dg-text">startThreadPool() → spawnPooledThread(isMain=true) → 创建主池线程</div></li>
<li><span class="dg-num">02</span><div class="dg-text">PoolThread::threadLoop → joinThreadPool(true)</div></li>
<li><span class="dg-num">03</span><div class="dg-text">ioctl: 写 BC_ENTER_LOOPER，读…（阻塞）驱动置 ENTERED 位，线程入 waiting_threads 待命</div></li>
<li><span class="dg-num">04</span><div class="dg-text">事务到达 → 分发 BR_TRANSACTION → 主线程 onTransact 干活</div></li>
<li><span class="dg-num">05</span><div class="dg-text">第二笔事务到达，主线程正忙，proc-&gt;todo 没人认领</div></li>
<li><span class="dg-num">06</span><div class="dg-text">read 尾部查岗：requested_threads==0 且 waiting_threads 空且 &lt; max→ 塞一条 BR_SPAWN_LOOPER 给当前在驱动的线程</div></li>
<li><span class="dg-num">07</span><div class="dg-text">executeCommand(BR_SPAWN_LOOPER) → spawnPooledThread(false)</div></li>
<li><span class="dg-num">08</span><div class="dg-text">新线程 binder:pid_2 诞生 → ioctl 写 BC_REGISTER_LOOPER驱动核销 requested_threads 名额，置 REGISTERED 位</div></li>
<li><span class="dg-num">09</span><div class="dg-text">todo 中的事务派给新线程 → 并发服务恢复循环 04→08：忙不过来就补一人，直到 requested_threads_started == max_threads(15)非主线程遇 TIMED_OUT/错误 → BC_EXIT_LOOPER 退出；主线程(joinThreadPool(true))与进程共存亡</div></li>
</ol></div>

图 ② · 线程池启动与驱动主导的动态扩容：驱动是真正的「HR」，用户态只是照单招人

## 05 ServiceManager：句柄 0 之王

所有服务名 → binder 引用的解析都要经过 servicemanager（下称 SM）。它凭什么被所有人找到？答案是**内核特权**：谁先对驱动喊 `BINDER_SET_CONTEXT_MGR`，谁就是这台 binder 设备唯一的大总管，handle 0 永远指向它。

### 5.1 servicemanager 的启动（main 分支源码）

frameworks/native/cmds/servicemanager/main.cpp

```cpp
int main(int argc, char** argv) {
    const char* driver = argc == 2 ? argv[1] : "/dev/binder";
    sp<ProcessState> ps = ProcessState::initWithDriver(driver);
    ps->setThreadPoolMaxThreadCount(0);            // 不养线程池！
SM 单线程 epoll 架构
    ps->setCallRestriction(ProcessState::CallRestriction::FATAL_IF_NOT_ONEWAY);

    sp<ServiceManager> manager = sp<ServiceManager>::make(std::make_unique<Access>());
    manager->addService("manager", manager, ...);   // 把自己注册进自己(名字服务自举)
    IPCThreadState::self()->setTheContextObject(manager);
    if (!ps->becomeContextManager()) LOG(FATAL) << "Could not become context manager";

    sp<Looper> looper = Looper::prepare(false);
    sp<BinderCallback> binderCallback = BinderCallback::setupTo(looper);  // binder fd 加进 epoll
    ClientCallbackCallback::setupTo(looper, manager, binderCallback);     // 5s timerfd→客户端回调
    SetProperty("servicemanager.ready", "true");   // 告诉世界：电话簿开张了
    while(true) looper->pollAll(-1);
}

```

`becomeContextManager` 在内核里的落地是 `binder_ioctl_set_ctx_mgr`：校验 SELinux（`security_binder_set_context_mgr`）、记录第一个成功者的 euid、创建 `binder_node` 并存进 `context->binder_context_mgr_node`——**之后所有 handle=0 的事务都路由到这个 node**。

两个容易忽略的细节 ① `setTheContextObject(manager)`：SM 进程内收到 handle=0 的请求时不走 ref 查表，直接短路到本地对象（`the_context_object`），省一次内核往返。
② SM 用 `setupPolling` 把 binder fd 注册进 Looper(epoll)，**不走 joinThreadPool 线程池**——单线程 + epoll 就能扛住全系统服务查询，因为 SM 的每个事务都极短（查表返回引用而已）。

### 5.2 defaultServiceManager 的最新形态：unified service manager

main 分支上 `defaultServiceManager()` 已从「直接造一个 ServiceManagerShim 代理」演进为三层结构：

defaultServiceManager()*→* CppBackendShim*→* BackendUnifiedServiceManager*→* AIDL IServiceManager 代理(handle 0)*+* BinderCacheWithInvalidation(客户端缓存)

```cpp
// frameworks/native/libs/binder/IServiceManager.cpp（main 分支）
sp<IServiceManager> defaultServiceManager() {
    std::call_once(gSmOnce, []() {
        gDefaultServiceManager = sp<CppBackendShim>::make(getBackendUnifiedServiceManager());
    });
    return gDefaultServiceManager;
}

// BackendUnifiedServiceManager::getService2 —— 注意缓存层
Status BackendUnifiedServiceManager::getService2(const ::std::string& name, os::Service* _out) {
    if (returnIfCached(name, _out)) return Status::ok();   // ★ 命中本地缓存就不发 binder 调用
    Status status = mTheRealServiceManager->getService2(name, &service);  // 真正走 handle 0
    if (status.isOk()) { toBinderService(name, service, _out); return updateCache(name, service); }
    return status;
}

```

这套「unified」架构的动机：① `getService/checkService` 结果客户端缓存 + 失效通知，把高频服务查询的开销降为本地调用；② `os::Service` 是 AIDL union，除普通 binder 外还能装 `IAccessor`（用于按需启动虚拟机/进程内的 **Binder RPC** 服务）；③ 兼容层 `CppBackendShim` 保住老 `IServiceManager` 接口不变。日常开发感知不到，但读源码时要知道 shim 在那。

### 5.3 addService / getService 全流程时序

下面把「注册」与「获取」画在一张图里。核心看点是 **flat_binder_object 的类型翻转**：服务方写出的 `BINDER_TYPE_BINDER`（实体），经过驱动在接收方世界里都变成 `BINDER_TYPE_HANDLE`（引用）。

<div class="dg-card dg-seq">
<div class="dg-head">服务进程addService 的提供方内核 binder 驱动binder_transaction / 对象翻译servicemanagerhandle 0 · epoll 单线程客户进程getService 的调用方── 开机阶段：SM 就位（BINDER_SET_CONTEXT_MGR_EXT）──</div>
<ol class="dg-steps">
<li><span class="dg-num">01</span><div class="dg-text">ioctl BINDER_SET_CONTEXT_MGR_EXT → context-&gt;binder_context_mgr_node = 新 node── 服务注册：addService("activity"…) ──</div></li>
<li><span class="dg-num">02</span><div class="dg-text">defaultServiceManager()-&gt;addService(name, binder)：Parcel 写入 flat_binder_object{BINDER_TYPE_BINDER, ptr, cookie}代理路径：AIDL Stub → BinderProxy.transact → IPCThreadState::transact(handle=0)</div></li>
<li><span class="dg-num">03</span><div class="dg-text">ioctl: BC_TRANSACTION(handle=0)</div></li>
<li><span class="dg-num">04</span><div class="dg-text">handle 0 → ctx_mgr_node；binder_translate_binder：在 SM 进程为该 node 建 ref类型翻转 BINDER → HANDLE；在 SM 的 mmap 区分配 buffer、一次拷贝、唤醒 epoll</div></li>
<li><span class="dg-num">05</span><div class="dg-text">BR_TRANSACTION → ServiceManager::addService → mNameToBinder[name]=引用── 运行期：getService("activity") ──</div></li>
<li><span class="dg-num">06</span><div class="dg-text">checkService2：先查客户端缓存(BinderCacheWithInvalidation)未命中 →</div></li>
<li><span class="dg-num">07</span><div class="dg-text">ioctl: BC_TRANSACTION(handle=0, CHECK_SERVICE_TRANSACTION)驱动：handle 0 → ctx_mgr_node → 唤醒 SM</div></li>
<li><span class="dg-num">08</span><div class="dg-text">BC_REPLY：writeStrongBinder(查到的 node)</div></li>
<li><span class="dg-num">09</span><div class="dg-text">binder_translate_handle：在客户进程建 ref，dbitmap 分配 handle(如 1)类型翻转 HANDLE→HANDLE(换主)；queue 到客户进程，唤醒</div></li>
<li><span class="dg-num">10</span><div class="dg-text">BR_REPLY{BINDER_TYPE_HANDLE} → BpBinder(handle=1) → 写入客户端缓存，返回此后客户进程所有对 activity 的调用都拿 handle=1 直连服务进程，不再打扰 SM —— SM 只负责「查号台」，不当中转站</div></li>
</ol></div>


图 ③ · SM 自举、服务注册与获取：注意 02→04 与 08→09 两次「实体/引用类型翻译」

## 06 IPC 通信全过程

以一次典型的**同步 Java 调用**（app → `ActivityManager.getMyMemoryState()` 之类）为例，用户态调用链是：

Proxy.方法()*·AIDL·* BinderProxy.transact*·Java·* transactNative (JNI)*·android_util_Binder.cpp·* BpBinder::transact*·native·* IPCThreadState::transact*·mOut·* talkWithDriver → ioctl(BINDER_WRITE_READ)

### 6.1 客户端：把调用打包成 BC_TRANSACTION

frameworks/native/libs/binder/IPCThreadState.cpp

```cpp
status_t IPCThreadState::transact(int32_t handle, uint32_t code, const Parcel& data,
                                 Parcel* reply, uint32_t flags) {
    flags |= TF_ACCEPT_FDS;
    err = writeTransactionData(BC_TRANSACTION, flags, handle, code, data, nullptr);
    // ↑ 把 cmd(BC_TRANSACTION) + binder_transaction_data{handle,code,flags,data...} 写进 mOut
    if ((flags & TF_ONE_WAY) == 0) {
        if (reply) err = waitForResponse(reply);        // 同步：原地等回复
        else       { Parcel fake; err = waitForResponse(&fake); }
    } else {
        err = waitForResponse(nullptr, nullptr);      // oneway：只等 BR_TRANSACTION_COMPLETE
    }
    return err;
}

status_t IPCThreadState::waitForResponse(Parcel *reply, status_t *acquireResult) {
    while (1) {
        if ((err=talkWithDriver()) < NO_ERROR) break;   // ioctl(BINDER_WRITE_READ)，没命令就睡
        cmd = mIn.readInt32();
        switch (cmd) {
        case BR_TRANSACTION_COMPLETE:  // 驱动确认已收下我的请求(oneway 到此结束)
            if (!reply && !acquireResult) goto finish;
            break;                                  // 同步：继续等 BR_REPLY
        case BR_REPLY: {                      // 回来了！reply 指向「我自己的 mmap 区」
            mIn.read(&tr, sizeof(tr));
            reply->ipcSetDataReference((const uint8_t*)tr.
data.ptr.buffer, tr.data_size,
                                       ..., freeBuffer);     // 零拷贝接管驱动 buffer
            goto finish;
        }
        case BR_DEAD_REPLY:   err = DEAD_OBJECT;        goto finish;
        case BR_FAILED_REPLY: err = FAILED_TRANSACTION; goto finish;
        case BR_FROZEN_REPLY: ...                        // 目标进程被冻结(cached app freezer)
        default: err = executeCommand(cmd);   // 别的命令(如 BR_SPAWN_LOOPER)顺路处理
        }
    }
}

```

### 6.2 内核：binder_transaction()，整个系统的心脏

`binder_ioctl → binder_ioctl_write_read → binder_thread_write` 解析出 `BC_TRANSACTION` 后，把一切交给约 700 行的 `binder_transaction()`。它的流程是固定的七步：

1. **定位目标**：reply 走 `thread->transaction_stack` 弹出 `in_reply_to`，目标线程就是当初的发线程；普通事务按 handle 查 `binder_get_ref_olocked` → `ref->node` → 目标进程。handle==0 特判：直接取 context->binder_context_mgr_node。
2. **校验**：`security_binder_transaction`（SELinux）、禁止向自己发事务（self transactions not allowed）、同步事务检查 todo/call-stack 合法性、嵌套检测（`is_nested`）。
3. **在目标进程里分配 buffer**：`binder_alloc_new_buf(&target_proc->alloc, ...)` —— 注意这是在**接收方的 mmap 区**里切一块；oneway 用异步区（上限减半），塞不下返回 `-ENOSPC`（客户端表现为 `FAILED_TRANSACTION / TransactionTooLargeException`）。
4. **一次拷贝 + 对象翻译**：`binder_alloc_copy_user_to_buffer` 把用户数据拷进那块 buffer，同时遍历 offsets 数组逐个翻译 `binder_object`：`BINDER_TYPE_BINDER→HANDLE`（`binder_translate_binder`）、`HANDLE→HANDLE`（`binder_translate_handle`，换进程就要换 ref）、`FD→在目标进程 dup 安装`（fd fixup，延迟处理）。优先级也在这一步按策略继承（`binder_transaction_priority`）。

5. **给发送线程准备回执**：`tcomplete`（BINDER_WORK_TRANSACTION_COMPLETE）。同步事务里它被**延迟入队**（deferred），oneway 轰炸检测命中时类型换成 `ONEWAY_SPAM_SUSPECT` 并上报 netlink。
6. **排队投递**：`binder_proc_transaction(t, target_proc, target_thread)` —— reply/嵌套直接挂目标线程 todo；普通同步事务用 `binder_select_thread_ilocked` 从 `proc->waiting_threads` 挑一个**真正空闲**的线程，挑不到就挂 `proc->todo`；oneway 挂 `node->async_todo` **严格串行**（同一 node 同时只有一笔 oneway 在跑，`has_async_transaction` 置位）。
7. **唤醒**：`binder_wakeup_thread_ilocked`（同步用 `wake_up_interruptible_sync`），接收线程的 ioctl 随即返回，进入 binder_thread_read → `BR_TRANSACTION`。

oneway(单向异步) 的三条铁律 ① 没有回复，调用立即返回（只等 `BR_TRANSACTION_COMPLETE`）；② 同一 node 的 oneway **串行**，前一笔没处理完后面全排队（所以 oneway 队列可能越积越长，这就是 oneway 轰炸检测存在的原因）；③ oneway 缓冲区配额只有同步的一半，大 payload 更容易 `-ENOSPC`。另外 `TF_UPDATE_TXN` 标志允许新 oneway 直接顶替排队中的旧 oneway（去重优化，如传感器高频上报）。

### 6.3 服务端与回程

接收线程从 ioctl 醒来后，`binder_thread_read` 把内核事务翻成 `BR_TRANSACTION + binder_transaction_data`：其中 `tr.target.ptr = node->ptr`（用户态弱引用地址）、`tr.cookie = node->cookie`（BBinder 指针）、`tr.data.ptr.buffer = buffer->user_data`（**接收方自己 mmap 区里的地址，零拷贝**）。接下来在 `executeCommand(BR_TRANSACTION)`：

```cpp
case BR_TRANSACTION: {
    Parcel buffer;
    buffer.ipcSetDataReference(tr.data.ptr.buffer, ..., freeBuffer);  // 直接包住驱动 buffer
    mCallingPid = tr.sender_pid;          // ★ 内核盖章的调用者身份，无法伪造
    mCallingUid = tr.sender_euid;
    mCallingSid = tr_secctx.secctx;       // SELinux 上下文(BR_TRANSACTION_SEC_CTX)
    if (tr.target.ptr && attemptIncStrong()) {
        BBinder* binder = (BBinder*)tr.cookie;
        error = binder->transact(tr.code, buffer, &reply, tr.flags);  // → onTransact(AIDL 分发)
    }
    if (!(tr.flags & TF_ONE_WAY)) {
        sendReply(reply, ...)             // writeTransactionData(BC_REPLY) → ioctl
    }
}

```

`BC_REPLY` 再次进入 `binder_transaction()`，但 `reply=1` 路径完全不同：目标不需要 handle —— 直接从 `in_reply_to->from` 找到**当初的客户端线程**，buffer 在**客户端进程**的 mmap 区分配，拷贝后挂到客户端线程的 todo 并唤醒。客户端的 `waitForResponse` 收到 `BR_REPLY`，一气呵成。

**buffer 的归还**：接收方用完 buffer 后（Parcel 析构触发 `freeBuffer`）向驱动发 `BC_FREE_BUFFER`，驱动 `binder_free_buf` 把空间还给 `binder_alloc`。这条命令通常**搭下一次 ioctl 的顺风车**，不单独往返。

| 角色        | ioctl 次数 | 每次干什么                                                    |
|-----------|----------|----------------------------------------------------------|
| 客户端(同步调用) | ①        | 写 BC_TRANSACTION；读回 BR_TRANSACTION_COMPLETE（驱动已投递）       |
| 客户端(同步调用) | ②        | 阻塞读，直到 BR_REPLY（或 BR_DEAD_REPLY 等）；BC_FREE_BUFFER 顺路捎给驱动 |
| 服务端       | ①        | 平时阻塞在读上；醒来拿到 BR_TRANSACTION，处理并 BC_REPLY 写回              |
| 服务端       | ②        | 读回 BR_TRANSACTION_COMPLETE，回到阻塞读继续等下一单                   |

### 6.4 时序图④：一次同步调用全链路

<style>
.seq-figure{background:#0b1220;border:1px solid rgba(148,163,184,.35);border-radius:8px;padding:0;color:#cbd5e1;overflow-x:auto;margin:1.25rem 0}
.seq-canvas{position:relative;width:860px;height:1012px;margin:0 auto;font-size:10.5px;line-height:1.45;font-family:"PingFang SC","Microsoft YaHei",system-ui,sans-serif}
.seq-canvas .seq-lane{position:absolute;top:12px;width:236px;height:52px;border:1px solid;border-radius:8px;text-align:center;padding:6px 8px;box-sizing:border-box;background:rgba(15,23,42,.6)}
.seq-canvas .seq-lane-title{font-size:13px;font-weight:600;line-height:1.5}
.seq-canvas .seq-lane-sub{font-size:10.5px;opacity:.78;line-height:1.5;white-space:nowrap}
.seq-lane.blue{border-color:#3b82f6;color:#60a5fa}
.seq-lane.green{border-color:#22c55e;color:#4ade80}
.seq-lane.orange{border-color:#f59e0b;color:#fbbf24}
.seq-canvas .seq-life{position:absolute;top:68px;height:824px;border-left:1px dashed rgba(148,163,184,.45)}
.seq-canvas .seq-step{position:absolute;left:0;width:100%;height:56px}
.seq-canvas .seq-no{position:absolute;left:16px;top:1px;font-family:ui-monospace,Consolas,monospace;font-size:10.5px;color:#7f8ea3}
.seq-canvas .seq-label{position:absolute;top:0;font-size:10.5px;line-height:1.42;color:#d5dde8}
.seq-canvas .seq-label .kw{color:#93c5fd}
.seq-canvas .seq-label .dim{color:#94a3b8}
.seq-canvas .seq-arrow{position:absolute;height:0;border-top:2px solid currentColor;color:#60a5fa;top:37px}
.seq-canvas .seq-arrow::after{content:"";position:absolute;top:-5px;width:0;height:0;border-top:4.5px solid transparent;border-bottom:4.5px solid transparent}
.seq-canvas .seq-arrow.right::after{right:-1px;border-left:8px solid currentColor}
.seq-canvas .seq-arrow.left::after{left:-1px;border-right:8px solid currentColor}
.seq-canvas .seq-arrow.green{color:#34d399}
.seq-canvas .seq-arrow.orange{color:#f59e0b}
.seq-canvas .seq-arrow.blue{color:#60a5fa}
.seq-canvas .seq-loop{position:absolute;top:40px;width:58px;height:16px;border:2px solid currentColor;border-left:none;border-radius:0 2px 2px 0;color:#60a5fa}
.seq-canvas .seq-loop::after{content:"";position:absolute;left:-1px;bottom:-6px;width:0;height:0;border-left:8px solid currentColor;border-top:4.5px solid transparent;border-bottom:4.5px solid transparent}
.seq-canvas .seq-loop.green{color:#34d399}
.seq-canvas .seq-loop.orange{color:#f59e0b}
.seq-canvas .seq-summary{position:absolute;left:16px;right:16px;top:900px;border:1px solid rgba(148,163,184,.4);background:rgba(30,41,59,.55);border-radius:6px;padding:10px 14px;font-size:11px;line-height:1.65;color:#cbd5e1}
.seq-canvas .seq-summary .sub{font-size:10.5px;color:#94a3b8}
</style>
<div class="seq-figure">
<div class="seq-canvas">
  <div class="seq-lane blue" style="left:24px"><div class="seq-lane-title">客户端线程（caller）</div><div class="seq-lane-sub">BinderProxy → IPCThreadState::transact</div></div>
  <div class="seq-lane green" style="left:312px"><div class="seq-lane-title">内核驱动 binder.c</div><div class="seq-lane-sub">binder_ioctl / binder_transaction</div></div>
  <div class="seq-lane orange" style="left:600px"><div class="seq-lane-title">服务进程 idle 线程 binder:X_2</div><div class="seq-lane-sub">阻塞在 ioctl(BINDER_WRITE_READ)</div></div>
  <div class="seq-life" style="left:142px"></div>
  <div class="seq-life" style="left:430px"></div>
  <div class="seq-life" style="left:718px"></div>

  <div class="seq-step" style="top:82px">
    <span class="seq-no">01</span>
    <div class="seq-loop blue" style="left:148px"></div>
    <div class="seq-label" style="left:214px;width:600px">writeTransactionData(BC_TRANSACTION)：cmd + binder_transaction_data 进 mOut</div>
  </div>
  <div class="seq-step" style="top:140px">
    <span class="seq-no">02</span>
    <div class="seq-label" style="left:150px;width:280px">ioctl(BINDER_WRITE_READ)：写 mOut(BC_TRANSACTION) + 请求读</div>
    <div class="seq-arrow right blue" style="left:142px;width:288px"></div>
  </div>
  <div class="seq-step" style="top:198px">
    <span class="seq-no">03</span>
    <div class="seq-label" style="left:440px;width:410px">binder_thread_write → binder_transaction()：<br>handle → ref → node → target_proc（handle=0 则 ctx_mgr_node）</div>
    <div class="seq-loop green" style="left:436px"></div>
  </div>
  <div class="seq-step" style="top:256px">
    <span class="seq-no">04</span>
    <div class="seq-label" style="left:440px;width:410px">binder_alloc_new_buf：在【服务进程】的 mmap 区切一块 binder_buffer<br><span class="dim">oneway 走异步区(配额减半)；放不下 → -ENOSPC → BR_FAILED_REPLY</span></div>
    <div class="seq-loop green" style="left:436px"></div>
  </div>
  <div class="seq-step" style="top:314px">
    <span class="seq-no">05</span>
    <div class="seq-label" style="left:440px;width:410px">copy_from_user：数据一次拷入该 buffer；遍历 offsets 翻译 binder 对象<br><span class="dim">BINDER→HANDLE / HANDLE→HANDLE / fd 安装 / 优先级继承</span></div>
    <div class="seq-loop green" style="left:436px"></div>
  </div>
  <div class="seq-step" style="top:372px">
    <span class="seq-no">06</span>
    <div class="seq-label" style="left:440px;width:410px">binder_proc_transaction：binder_select_thread_ilocked 挑空闲线程挂 thread-&gt;todo；<br>tcomplete(TRANSACTION_COMPLETE) 延迟入队给调用方</div>
    <div class="seq-loop green" style="left:436px"></div>
  </div>
  <div class="seq-step" style="top:430px">
    <span class="seq-no">07</span>
    <div class="seq-label" style="left:440px;width:400px">wake_up_interruptible_sync → 服务线程的 ioctl 返回</div>
    <div class="seq-arrow right green" style="left:436px;width:282px"></div>
  </div>
  <div class="seq-step" style="top:488px">
    <span class="seq-no">08</span>
    <div class="seq-label" style="left:150px;width:420px">同一 ioctl 读出 BR_TRANSACTION_COMPLETE（请求已被接收）<br><span class="dim">waitForResponse 循环：再次 talkWithDriver，阻塞等 reply</span></div>
    <div class="seq-arrow left blue" style="left:142px;width:288px"></div>
  </div>
  <div class="seq-step" style="top:546px">
    <span class="seq-no">09</span>
    <div class="seq-label" style="left:440px;width:410px">binder_thread_read：BR_TRANSACTION + binder_transaction_data<br><span class="dim">data.ptr.buffer = 服务进程自己 mmap 区的地址（零拷贝）</span></div>
    <div class="seq-arrow left orange" style="left:430px;width:288px"></div>
  </div>
  <div class="seq-step" style="top:604px">
    <span class="seq-no">10</span>
    <div class="seq-label" style="left:436px;width:410px">executeCommand：mCallingPid/Uid=内核盖章身份<br>cookie→BBinder→transact→onTransact(AIDL 分发) 干活</div>
    <div class="seq-loop orange" style="left:724px"></div>
  </div>
  <div class="seq-step" style="top:662px">
    <span class="seq-no">11</span>
    <div class="seq-label" style="left:440px;width:300px">sendReply：ioctl 写 BC_REPLY</div>
    <div class="seq-arrow left orange" style="left:430px;width:288px"></div>
  </div>
  <div class="seq-step" style="top:720px">
    <span class="seq-no">12</span>
    <div class="seq-label" style="left:440px;width:410px">binder_transaction(reply=1)：in_reply_to→目标=客户端线程<br><span class="dim">在【客户端】mmap 区分配 buffer → 拷贝 → 挂 client thread-&gt;todo → 唤醒，同时释放 in_reply_to、恢复服务线程优先级</span></div>
    <div class="seq-loop green" style="left:436px;top:50px"></div>
  </div>
  <div class="seq-step" style="top:798px">
    <span class="seq-no">13</span>
    <div class="seq-label" style="left:150px;width:430px">BR_REPLY → reply-&gt;ipcSetDataReference（指向自己 mmap 区）→ transact 返回</div>
    <div class="seq-arrow left green" style="left:142px;width:288px"></div>
  </div>
  <div class="seq-step" style="top:856px">
    <span class="seq-no">14</span>
    <div class="seq-label" style="left:150px;width:420px">reply Parcel 析构 → BC_FREE_BUFFER（搭下次 ioctl 顺风车归还 buffer）</div>
    <div class="seq-arrow right blue" style="left:142px;width:288px"></div>
  </div>

  <div class="seq-summary">
    <div>一次同步调用 = 客户端 2 次 ioctl + 服务端 2 次 ioctl；数据只经历一次 copy_from_user；buffer 生命周期：分配(3)→翻译(5)→使用(9/13)→BC_FREE_BUFFER 归还(14)</div>
    <div class="sub">oneway 调用则是：客户端 1 次 ioctl(拿到 COMPLETE 即返回)，服务端 09→10，无 11~13</div>
  </div>
</div>
</div>

图 ④ · 一次同步 IPC 全链路：三次穿越用户/内核边界，两块分属不同进程的 mmap buffer

## 07 引用计数、死亡通知与冻结

binder 对象的生死由「内核 ref 计数 + 用户态 RefBase」双轨驱动：

- **引用建立**：翻译 `BINDER_TYPE_BINDER` 时驱动在目标(使用方)进程创建 ref 并**立即**让它有强引用（`BR_ACQUIRE → 用户态 incStrong → BC_ACQUIRE_DONE` 闭环）。
- **释放**：客户端 `sp<BpBinder>` 归零触发 `onLastStrongRef → BC_RELEASE/BC_DECREFS`，驱动减 `node` 计数；node 的 local 强/弱引用都归零且无人持 ref 时，`binder_unref_node` 释放，宿主进程收到 `BR_DECREFS/BR_RELEASE` 走 RefBase 释放。
- **死亡通知**：`linkToDeath → BC_REQUEST_DEATH_NOTIFICATION`；宿主进程 close(fd)（`binder_deferred_release`）时，驱动对每个持 death 通知的 ref 发 `BR_DEAD_BINDER` → 用户态 `BpBinder::sendObituary` 回调 DeathRecipient。这就是 `IBinder.DeathRecipient` 的内核支撑。
- **冻结(cached app freezer)**：进程冻结时在途同步事务返回 `BR_FROZEN_REPLY`（新版映射为 `FROZEN_OBJECT`），已排队 oneway 记入 `async_recv`；反向可 `BC_REQUEST_FREEZE_NOTIFICATION` 订阅冻结状态变化（`BR_FROZEN_BINDER`）——这是近年为配合冻结机制新增的协议。

## 08 面试高频问答

Q1：为什么 mmap 是 1MB−8KB？超了会怎样？

单个进程接收缓冲区上限 `BINDER_VM_SIZE = 1MB − 2×PAGE`，因此**单笔事务的 data 上限就是它**（且与进程总余量共享）。超限驱动分配 buffer 失败返回 `-ENOSPC`，Java 层表现为 `TransactionTooLargeException`。oneway 事务受异步区限制，实际可用更小（约一半）。它不是预分配——mmap 只保留地址空间，物理页按需映射。

Q2：Binder 为什么只要一次拷贝？

发送方 copy 时目的地是 **接收进程 mmap 到驱动的那块内存**（binder_alloc_new_buf 在接收方的地址空间里切出来），物理页直接归接收进程，内核只是带着发送方的用户指针做一次 `copy_from_user`。socket/pipe 则必须先拷进内核中转缓冲，再拷出到接收方，共两次。

Q3：Binder 线程池最多多少线程？怎么扩容的？

libbinder 默认 `max_threads=15`（+startThreadPool 的主线程）。扩容由驱动主导：当 todo 有活、`waiting_threads` 为空、且 `requested_threads_started < max_threads` 时，驱动在返回命令里夹一条 `BR_SPAWN_LOOPER`，用户态 `executeCommand` 调 `spawnPooledThread(false)` 补人，新线程发 `BC_REGISTER_LOOPER` 核销名额。

Q4：oneway 和同步调用的本质区别？

oneway（TF_ONE_WAY）无 reply、不等目标处理完；驱动把 oneway 排到 `node->async_todo` **串行执行**（同一实体同时只有一笔），缓冲配额减半。同步事务走 `waiting_threads/proc->todo` 可并发，调用线程阻塞在 `waitForResponse`。oneway 滥用会触发驱动 `BR_ONEWAY_SPAM_SUSPECT` 告警（netlink 上报）。

Q5：handle、ref、node 是什么关系？为什么 handle 0 是 servicemanager？

node 是服务实体在宿主进程内的内核表示；ref 是使用方进程对 node 的引用；handle 是 ref 在该进程通讯录(dbitmap)里的编号。handle 0 是协议保留值：`binder_transaction` 见到 handle 0 直接取 `context->binder_context_mgr_node`，而那个 node 只属于第一个成功执行 `BINDER_SET_CONTEXT_MGR(_EXT)` 的进程——即 servicemanager。

Q6：一次同步 binder 调用涉及几次 ioctl、几次拷贝？

客户端 2 次（发请求拿 COMPLETE；等 BR_REPLY），服务端 2 次（拿 BR_TRANSACTION 回 BC_REPLY），共 4 次 ioctl、跨越两次进程上下文；数据拷贝仅 1 次 copy_from_user（reply 方向同理各 1 次）。buffer 由 BC_FREE_BUFFER 归还，通常搭便车不占额外往返。

Q7：调用方怎么拿到对方的 uid/pid？能伪造吗？

不能。驱动在 `binder_transaction` 里以发送方真实凭证填 `t->sender_euid`、`from_pid`，接收侧 `executeCommand(BR_TRANSACTION)` 直接采信内核数据写入 `IPCThreadState::mCallingUid/mCallingPid`——Binder 权限模型的基石，应用层任何代码都改不了。

Q8：进程被杀/退出后，持有其服务代理的进程怎么知道？

进程退出 → fd close → 驱动 `binder_deferred_release` 清理全部 node/ref → 向订阅了死亡的 ref 发 `BR_DEAD_BINDER` → `BpBinder::sendObituary` 触发 `DeathRecipient::binderDied`。Java 层 `linkToDeath` 与 `bindService` 的重连机制都基于此。

Q9：为什么 fork 之后不能用 binder？

binder 的内核状态（proc、线程、等待队列）与用户态线程一一绑定，fork 只复制调用线程，子进程继承的 fd 背后是残缺状态。main 分支 libbinder 用 `pthread_atfork` 在子进程里直接关 fd 并置 `mForked`，再使用即 `LOG_ALWAYS_FATAL`。Zygote 派生应用靠 fork+exec 重建一切。

Q10：近年 binder 有什么值得注意的演进？

① unified service manager（客户端缓存 + AIDL 化 + RPC Accessor）；② Binder RPC（域名 socket/VCI 上跑 binder 协议，脱离 /dev/binder）；③ 冻结感知协议（FROZEN_REPLY / freeze notification）；④ handle 分配 dbitmap 化；⑤ oneway 转发检测 + netlink 报告；⑥ libbinder fork 防护。方向：更少的跨进程往返、更好的资源回收与可观测性。

## 09 调试与源码索引

### 9.1 调试入口

| 手段                                                                      | 说明                                                                  |
|-------------------------------------------------------------------------|---------------------------------------------------------------------|
| `/dev/binderfs/binder_logs/state\|stats\|transactions\|failed_transaction` | 驱动实时快照：每个 proc/thread/node/ref 的状态、在途事务（最新内核已把 proc 日志也搬进 binderfs） |
| `debugfs /sys/kernel/debug/binder/*`                                    | 老入口，部分内核仍在                                                          |
| `adb shell dumpsys -l` / `service list`                                 | 列出 SM 登记的全部服务                                                       |
| `strace -e ioctl -p <pid>`                                              | 观察 BINDER_WRITE_READ 往返（tracepoint `binder:binder_transaction` 更精细） |
| `logcat -s binder` / `BINDER_LOG`                                       | 驱动打印；`"binder thread pool starved for N ms"` = 线程池饥饿实锤              |
| `/dev/binderfs/features/*`                                              | 驱动特性开关探测（oneway_spam_detection、extended_error、freeze_notification）  |

### 9.2 源码文件索引（cs.android.com 路径）

- `common/drivers/android/binder.c` — 驱动心脏：binder_open / binder_mmap / binder_ioctl / binder_transaction / binder_thread_write|read（本笔记所有内核摘录的出处）
- `common/drivers/android/binder_alloc.c` — 接收缓冲区分配器（mmap 区管理、异步配额）
- `common/include/uapi/linux/android/binder.h` — 用户/内核契约：binder_write_read、binder_transaction_data、BC_/BR_ 命令表
- `frameworks/native/libs/binder/ProcessState.cpp` — 进程单例：open_driver、mmap、线程池 spawn
- `frameworks/native/libs/binder/IPCThreadState.cpp` — 每线程会话：transact / waitForResponse / talkWithDriver / executeCommand / joinThreadPool
- `frameworks/native/libs/binder/BpBinder.cpp` / `Binder.cpp` — 代理与实体；`IServiceManager.cpp` + `BackendUnifiedServiceManager.cpp` — 电话簿客户端与缓存层
- `frameworks/native/cmds/servicemanager/main.cpp` + `ServiceManager.cpp` — 大总管本体与访问控制(Access)
- `frameworks/base/core/java/android/os/Binder.java` / `ServiceManager.java` — Java 门面；`core/jni/android_util_Binder.cpp` — JavaBBinder/BinderProxy 桥

笔记基于 AOSP main 分支（superproject/main，2026-11 快照；PixelOS "seventeen" 同步镜像 + aosp-mirror kernel_common android-mainline）逐文件核对。时序图均为手绘 SVG，可与源码对照阅读。
{% endraw %}
