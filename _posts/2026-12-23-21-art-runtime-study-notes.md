---
title: "ART 运行时源码走读"
date: 2026-12-23 08:22:00 +0800
layout: post
toc: true
description: "JIT / AOT / GC / 混合编译 · 基于 AOSP main 分支（2026-11 快照，经 GitHub 镜像取证；native 部分部分文件未逐行核验已标注）"
categories: [Framework]
tags: [Knowledge, Android, Framework]
permalink: /kb/framework/21-art-runtime-study-notes/
---
{% raw %}

# ART 运行时源码走读

JIT / AOT / GC / 混合编译　·　基于 AOSP main 分支（2026-11 快照，经 GitHub 镜像取证；native 部分部分文件未逐行核验已标注）

取证说明（先读我） aosp-mirror 在 GitHub 上**没有** `platform_art` 仓库（404 实测）；GrapheneOS 的 GitLab 镜像被 Cloudflare 拦截（403）；android.googlesource.com 本网络不可达。最终采用 **LineageOS GitHub 镜像 `LineageOS/android_art` 的 `lineage-24.0` 分支**（2026-10-25 推送，对应 AOSP main 2026 年快照）。所有行号均出自该快照实测；个别大文件（`jit_code_cache.cc`、`dex2oat.cc`、`heap.cc` 全文等）只精读了头部注释与关键函数，未逐行核验的部分在文中标注。

两个重要实证结论提前说：**① 编译期默认 GC 已从 CC 切换为 CMC（Concurrent Mark-Compact）**（`build/art.go` 中 `ART_DEFAULT_GC_TYPE` 默认 `"CMC"`），且 **② `ART_USE_GENERATIONAL_GC` 在 CMC 下默认开启**——分代式收集已是新版本的默认行为；CC 仍是可选收集器。

## 01 Dalvik → ART 十年演变

历史脉络ART（Android Runtime）替换 Dalvik 不是一夜之间完成的，而是走过了一条 "预览 → 全 AOT → 混合编译 → profile 引导 → 分代压缩" 的十年路线。理解这条时间线，面试里"为什么 Android 7.0 改成混合编译"这类问题就有了坐标系。

| 版本                    | 关键变化                                       | 说明                                                                                                                                 |
|-----------------------|--------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| Dalvik 时代 2.1 ~ 4.4   | 解释器 + Trace-based JIT                      | Dalvik 基于寄存器执行 DEX 字节码；2.1 起带一个方法级 JIT。缺点：每次运行都重复解释/编译，无持久化本机代码。|
| **4.4 KitKat**        | ART 首次引入（可选）                               | 开发者选项里可切换 ART 提前体验，dex2oat 安装期全量 AOT 编译。                                                                                           |
| **5.0 Lollipop**      | AOT 默认 ART 全面替换 Dalvik                     | 安装时 `dex2oat` 把所有 DEX 编成 OAT 本机码，运行零 JIT。代价：安装慢、占用空间大、单条代码路径更新成本高。                                                                 |
| 6.0 Marshmallow       | AOT 微调                                     | 仍是安装期 AOT，开始引入 "profile" 概念的雏形讨论。                                                                                                  |
| **7.0 Nougat**        | JIT + AOT 混合                               | 核心转折：安装只做验证 + 快速优化；运行时 JIT 热点方法；JIT 产出的 profile 在设备空闲时交给 `dex2oat` 做 **profile-guided AOT**。安装快、占用小、热点方法跑得快。|
| **8.0 Oreo**          | CC GC 默认                                   | Concurrent Copying GC（读屏障 + Brooks 指针）成为默认收集器，大幅压缩堆、消除大部分碎片。                                                                       |
| **9.0 Pie**           | Cloud Profile                              | 聚合多台设备的 JIT/使用 profile 上传 Play，新装机即用"别人跑出来的热点"，首启性能大幅改善。                                                                           |
| 10 ~ 13               | 分代 CC 实验、boot classpath 完善、主线程 AOT 检查等持续演进 | `ART_USE_GENERATIONAL_CC` 以实验开关存在；GC 停顿与回滚机制持续打磨。                                                                                  |
| **14 UpsideDownCake** | artd 接管 dexopt                             | dexopt 逻辑从 `system_server` 内嵌调用迁入独立守护进程 `artd`（源码 `art/artd/artd.cc`），Java 侧由 `ArtManagerLocal` API 驱动。                            |
| 15 ~ 16+              | CMC + 分代                                   | 本快照实测：`ART_DEFAULT_GC_TYPE` 默认 `CMC`（Concurrent Mark-Compact），且 CMC 下 `ART_USE_GENERATIONAL_GC=1` 默认开启（`build/art.go`）。分代 CC 退居可选。 |

演变主线一句话 从 "把所有代码提前编译好"（5.0 全 AOT）走到 "该快的快、该省的省"：用 **JIT 探测热点** + **profile 记录热点** + **空闲时 AOT 固化热点** + **其余代码保持解释执行省空间**——这就是今天混合编译模型的全部动机。

## 02 AOT / JIT / 解释：三模式混合编译模型

ART 里任何一条方法字节码，同一时刻处于三种执行形态之一：**解释执行（Interpreter / nterp）**、**JIT 代码**（jit code cache 里的本机码）、**AOT 代码**（OAT 文件里的本机码）。三种形态可以无缝切换——方法入口处的入口桩（entrypoint）决定走哪条路。

- **解释执行**：默认形态。Android 12 起大部分场景先走 **nterp**（`interpreter/mterp`，汇编实现的快速解释器）。nterp 在执行时内联做热点计数（hotness count），不必每次回 `Jit::MethodEntered`。
- **JIT**：方法热度达到阈值后，`Jit` 把方法丢进编译线程池，产出本机码存入 **jit code cache**。JIT 编译可选多档强度（`CompilationKind`：`kFast` / `kBaseline` / `kOptimized`）。
- **AOT**：安装/OTA 后、设备空闲时的 background dexopt，或 `pm compile` 手动触发，由 `dex2oat`（新版本经 `artd`）按 profile 把热点方法编进 OAT。

### 编译强度档位：CompilerFilter（实测 8 档）

libartbase/base/compiler_filter.h : 34-42（lineage-24.0 实测）

```cpp
enum Filter {
  kAssumeVerified,      // 跳过校验但把所有类标记为已校验
  kVerify,              // 只做字节码校验，不编译
  kSpaceProfile,        // 按 profile 最大限度省空间
  kSpace,               // 最大限度省空间
  kSpeedProfile,        // 按 profile 最大限度提升运行时性能
  kSpeed,               // 最大限度提升运行时性能
  kEverythingProfile,   // 按 profile 编译所有可编译内容
  kEverything,          // 编译所有可编译内容
};

static const Filter kDefaultCompilerFilter = kSpeed;
```

注意三点：**①** 注释强调 "Order here matters. Later filter choices are considered 'as good as' earlier filter choices"——即 `kSpeed` 视为比 `kVerify` 更好，用于 `IsAsGoodAs` 判断是否需要重新 dexopt；**②** 带 `Profile` 后缀的档位依赖 profile 文件（`DependsOnProfile`）；**③** 旧资料里的 `kInterpretOnly`、`kVerifyAtRuntime` 已被这 8 档取代（`NameOfFilter` 的注释例子仍用 `verify-at-runtime` 说明命名风格）。

手动触发命令（新版实测） `cmd package compile -m speed-profile -f <pkg>` 仍可用；底层实现已迁到 ART 的 `ArtShellCommand`（`art/libartservice/service/java/com/android/server/art/ArtShellCommand.java` : 1055 `printHelp` 实测输出 `compile [-r REASON] [-m COMPILER_FILTER] [-p PRIORITY] [-f] [--primary-dex] [--secondary-dex] ...`）。`--check-prof` 已是过时 flag（源码原话 "unconditionally enabled now"）。

### 一个方法的一生（混合视角）

1. 安装时 `dex2oat` 按 `speed-profile` + 内置/云端 profile 编译；无 profile 命中的方法只校验不编译（VDEX 保存校验结果）。
2. 运行时未编译方法走 nterp 解释，同时累加热度计数。
3. 热度超 `warmup` 阈值 → JIT 可能只记录 profile；超 `optimize` 阈值 → 真正 JIT 编译进 code cache。
4. ProfileSaver 异步把热点签名写入本地 profile（`/data/misc/profiles/cur/...`）。
5. 设备空闲时 background dexopt 读 profile → 产出新 OAT → 下次进程启动直接用 AOT 代码，JIT 计数清零重来。

<div class="dg-card dg-pano"><div class="dg-pano-body">APKclasses.dex + 内置 profile安装期 dex2oat / artdverify + speed-profile.vdex + .odex(.oat)校验结果 + AOT 热点本机码profile .prof 文件安装期合并的内置/云端 profileApp 进程（zygote fork）解释执行 / nterp热点计数（hotness）JIT 编译超阈值方法 <span class="dg-arrow">→</span> JitThreadPooljit code cache本机码 + ProfilingInfoProfileSaver异步落盘本地 profile空闲时 bg dexoptartd 调 dex2oat 重编Cloud Profile（Android 9+）聚合多设备热点，下发新装机安装启动进程：热点方法直接 AOT，其余解释超 optimize 阈值热点签名触发重编更新 odex/profile上报聚合下次安装/更新时下发</div></div>

图 1 · 混合编译生命周期：安装期 verify+profile AOT → 运行期解释/JIT → ProfileSaver 落盘 → 空闲 bg dexopt 固化 → cloud profile 反哺新装机

### 2.1 解释执行：解释器与 nterp

三形态里最容易被轻视的是解释器，但它是**唯一零成本兜底**：dex 校验未过、JIT 未命中、AOT 退化、调试器附加，全都落到它。ART 有两套解释器：

- **mterp**（`interpreter/mterp/`）：按指令集（arm64/x86_64...）生成的**汇编解释器**，热点指令处理片段用汇编手写，是默认快速路径。它内嵌热点计数——字节码级计数攒到阈值才回调 C++ 侧 `Jit::MethodEntered`，避免每条指令都进 C++（jit.h 实测 include `interpreter/mterp/nterp.h`，两者已深度耦合）。
- **C++ 解释器（Switch/Go）**：可移植兜底，debuggable 场景与平台无汇编生成时使用（`ART_USE_CXX_INTERPRETER`，build/art.go 实测）。

nterp 的价值在于把"字节码执行 + 热点统计 + inline cache 布点"压进同一段机器码里——JIT 的输入数据一半是它喂的。这也是为什么 Android 12 之后"先解释后 JIT"的窗口期反而变短了：nterp 本身已经快到接近基线编译产物。

### 2.2 三形态的切换开关：entrypoint 与 deopt

每个 ArtMethod 的入口点（entrypoint）决定下一条调用进哪：解释桩 / JIT 码 / OAT 码。切换不需要改调用方——**改方法自己的 entrypoint 即可**。反方向（本机码 → 解释）叫 **deoptimization**，触发源包括：调试器附加、`JVMTI` 改方法、验证发现 AOT 码假设失效（CHA 类层次变化，jit_code_cache.cc 实测 include `cha.h`）、栈上校验失败。面试能讲出"deopt 不是异常而是 entrypoint 重绑定 + 栈帧翻译"，就是源码级理解。

## 03 JIT 源码主线：jit.cc 入口 · 热点探测 · code cache

### 3.1 入口：Jit::MethodEntered 与 AddSamples

解释器每进入一个方法（或 nterp 内联计数达阈值回调）都会走到 `Jit::MethodEntered`——这是 JIT 的总入口。

art/runtime/jit/jit.cc : 1528（实测）

```cpp
void Jit::MethodEntered(Thread* self, ArtMethod* method) {
  Runtime* runtime = Runtime::Current();
  if (UNLIKELY(runtime->UseJitCompilation() && JitAtFirstUse())) {
    // 调试/特殊配置：首次进入就编译
    ArtMethod* np_method = method->GetInterfaceMethodIfProxy(kRuntimePointerSize);
    if (np_method->IsCompilable()) {
      if (!CompileMethod(method, self, CompilationKind::kFast, /* prejit= */ false)) {
        CompileMethod(method, self, CompilationKind::kBaseline, /* prejit= */ false);
      }
    }
    return;
  }
  AddSamples(self, method);   // 正常路径：累加热度
}

```

`AddSamples` 是 ALWAYS_INLINE 的热度计数核心，放在 `jit-inl.h` 里：

art/runtime/jit/jit-inl.h : 31（实测）

```cpp
inline void Jit::AddSamples(Thread* self, ArtMethod* method) {
  // intrinsics 天生视为热点；内存共享方法用共享计数器
  if (method->CounterIsHot()) {
    if (method->IsMemorySharedMethod()) {
      if (!method->IsIntrinsic()) {
        if (self->DecrementSharedMethodHotness() == 0) {
          self->ResetSharedMethodHotness();
        } else { return; }
      }
    } else {
      method->ResetCounter(Runtime::Current()->GetJITOptions()->GetWarmupThreshold());
    }
    MaybeEnqueueCompilation(method, self);   // 决定入队 JIT 还是只记 profile
  } else {
    method->UpdateCounter(1);                // 计数 +1
  }
}

```

### 3.2 两级阈值：Warmup 与 Optimize

JIT 不是一个阈值打天下，而是**两级水位**（jit.h 实测）：

| 接口                                        | 来源                                   | 达到后的行为                                               |
|-------------------------------------------|--------------------------------------|------------------------------------------------------|
| `HotMethodThreshold()`                    | `JitOptions::GetOptimizeThreshold()` | 触发 JIT 优化编译（`kOptimized`），产出高质量本机码                   |
| `WarmMethodThreshold()`                   | `JitOptions::GetWarmupThreshold()`   | "热身"水位：先做快速/基线编译或记录 profile，为优化编译收集 inline cache 等信息 |
| `kIndividualSharedMethodHotnessThreshold` | `0x3f`（jit.h 实测常量）                   | 多进程内存共享方法（zygote 共享）的独立阈值                            |

细节加分项 ① ArtMethod 的热度计数器是 **16 位**（`uint16_t`），溢出前必然触发判断；② `JitAtFirstUse()` 走 `kFast` 编译失败还会退到 `kBaseline`——JIT 编译档位是**分级降级**的；③ JIT 编译任务跑在专门的 `JitThreadPool`（jit.h 注释："A customized thread pool for the JIT, to prioritize compilation kinds"），编译在后台线程做，解释线程只负责入队，几乎无感。

### 3.3 JIT code cache：JitCodeCache 与 JitMemoryRegion

JIT 产出的本机码不能随便往可执行内存里写——W^X 约束、GC 需要扫栈上的 JIT 码定位引用、还要支持失效回收。这些职责全在 `JitCodeCache`：

- **两块内存**：`jit code cache`（RX/RW，放本机码）+ `jit data cache`（放 `ProfilingInfo`、stack map、inline cache 等元数据）。新版把两者组织成 `JitMemoryRegion`（`jit_memory_region.h`，本次未逐行核验，机制描述为通用认知）。
- **写保护**：写入时短暂切 RW（`jit_scoped_code_cache_write.h` 在 include 列表中实测可见），其余时间保持不可写，对抗代码注入。
- **GC 清理**：code cache 会注册到 GC 的 system-weak holders；堆回收后不再被引用的 JIT 方法对应内存被标记可复用。满载时触发清理（`GcCause::kGcCauseJitCodeCache` 这个枚举值就是为它与 GC 互斥而存在的，`gc_cause.h` 实测注释 "used to implement exclusion between code cache metadata and GC"）。

- **热/冷两部分的历史**：早期版本（Android 7~9）code cache 内部分 hot/cold 两个区域存放不同温度的代码；本快照中该划分已演进为 region 化管理（`JitMemoryRegion` + `MemoryRangeBitmap`，`jit_code_cache.h` 实测 include），面试提及"曾有热/冷区分"即可，不要咬死现版本仍是二字段布局。

未逐行核验标注 `jit_code_cache.cc`（2050 行）本次只精读了头部 include 与 `JniStubKey` 类；热/冷区演进的表述基于头文件结构（`JitMemoryRegion`、`MemoryRangeBitmap`）推断，行号级细节请以实机 `dumpsys` 或完整阅读为准。

### 3.4 编译档位：CompilationKind（实测 4 级）

art/runtime/compilation_kind.h : 27（实测）

```cpp
enum class CompilationKind {
  kOsr = 0,        // On-Stack Replacement：方法正在栈上执行时就地换成本机码
  kFast = 1,       // 快速档：极短超时、低优化，首次使用即编（调试/JitAtFirstUse）
  kBaseline = 2,   // 基线档：轻优化 + 记录 inline cache，为后续优化攒数据
  kOptimized = 3,  // 优化档：完整优化器输出，对应 HotMethodThreshold 触发
};

```

- **OSR** 解决"方法刚进栈还没返回，代码已经热了"的场景：JIT 产出 OSR 版本后，解释帧在下一个安全点直接跳到本机码继续执行，长循环不用等这一次调用结束（`jit.h` 中 `kJitCheckForOSR = -1` 常量与 `OsrData` 结构体实测存在）。
- **降级链**：`kOptimized` 失败可退 `kBaseline` 再退 `kFast`（MethodEntered 实测先试 kFast 失败退 kBaseline 的镜像逻辑）。
- **优先级线程**：`JitOptions::GetPriorityThreadWeight()` 允许前台/渲染线程的热点以更低阈值触发 JIT（jit_options.cc 实测校验 "Priority thread weight is above the warmup threshold" 则 FATAL），这是"用户可感知路径优先编译"的实现。

### 3.5 JIT 阈值的来源与调参入口

art/runtime/jit/jit_options.cc : 51-84（节选实测）

```cpp
JitOptions* JitOptions::CreateFromRuntimeArguments(const RuntimeArgumentMap& options) {
  auto* jit_options = new JitOptions;
  jit_options->use_jit_compilation_ = options.GetOrDefault(RuntimeArgumentMap::UseJitCompilation);
  ...
  jit_options->optimize_threshold_ = kIsDebugBuild
      ? (kSlowMode ? kJitSlowStressDefaultOptimizeThreshold : kJitStressDefaultOptimizeThreshold)
      : kJitDefaultOptimizeThreshold;          // 默认优化阈值（编译期常量）
  jit_options->warmup_threshold_ = kIsDebugBuild
      ? ... : kJitDefaultWarmupThreshold;      // 默认热身阈值
  // 运行期可用 RuntimeArgumentMap::JITOptimizeThreshold / JITWarmupThreshold 覆盖
  DCHECK_LE(jit_options->optimize_threshold_, kJitMaxThreshold);
}

```

具体数值常量在 `jit_options.h` 附近定义且随版本调整，本笔记不硬编数字（未逐行核验具体常量值）；要改行为，正规途径是 `-Xjitoptimize-threshold` 等 RuntimeArgumentMap 键，或系统属性注入 `dex2oat`/运行时参数。

## 04 Profile-Guided：本地 profile 与 cloud profile

### 4.1 本地 profile：JIT 侧的持续沉淀

JIT 编译不只是为了当下跑得快——它同时是**探针**。`Jit` 里所有热点方法的签名（DexFile + method index + 热度 + inline cache 形态）会被 **ProfileSaver** 异步合并写入 `/data/misc/profiles/cur/<user>/<pkg>.prof`：

- `profile_saver.cc`（1370 行，头部实测）：由 `Jit::StartProfileSaver` 启动（`jit.h` 中 `AddSamples` 声明上方的注释原文："Starts the profile saver if the config options allow profile recording"）；
- 写盘是**延迟批处理**的（攒一批、空闲触发、避免 IO 抖动）；
- 下一次 background dexopt（或用户 `pm compile`）读这个 profile 决定哪些方法值得 AOT——这就是 `speed-profile` 档位的 "profile"。

profile 文件甚至可以**嵌入 APK 分发**（开发者上传baseline profile），安装时直接按它做首次 dexopt，跳过冷启动的学习期。

### 4.2 Cloud Profile（Android 9+）

单设备的本地 profile 覆盖不了"新装机第一次启动"的场景。Cloud Profile 的思路：Play 服务端把**同包名多台真实设备的 profile 聚合**，新装机/更新时随安装流程下发，安装期 dexopt 直接用。源码佐证：`oat.h` 的 `OatHeader` 专门设计了**跨宿主确定性字段**（实测注释："deterministic across hosts and devices ... important for Cloud Compilation, where we generate an oat file on a host and use it on a device"）——云编译场景连 OAT 产物都要求"在主机上生成、设备上使用"的结果一致。

三条 profile 汇合点 本地 JIT profile（运行中沉淀）、baseline/内置 profile（开发者随 APK 附带）、cloud profile（服务端聚合下发）——三者最终都汇到 `ProfileCompilationInfo` 的解析路径，由 dex2oat 的 `speed-profile` 消费。区别只是来源与新鲜度。

### 4.3 profile 文件在磁盘上的位置与形态

| 路径模式                                        | 内容                        | 谁写谁读                                                                                                        |
|---------------------------------------------|---------------------------|-------------------------------------------------------------------------------------------------------------|
| `/data/misc/profiles/cur/<user>/<pkg>.prof` | 运行期持续更新的本地 profile        | ProfileSaver 写；background dexopt / artd 读                                                                   |
| `/data/misc/profiles/ref/<pkg>.prof`        | 上次 dexopt 使用的"参考"快照       | artd 判断 profile 是否有足够新增热点（决定要不要重编）                                                                          |
| APK 内 `assets/dexopt/baseline.prof`         | 开发者随包分发的 baseline profile | 安装期 dexopt 直接消费（`INSTALL_IGNORE_DEXOPT_PROFILE` flag 可忽略之——frameworks/base PackageManager.java : 1968 实测注释） |
| 云端聚合 profile                                | 多设备聚合后经安装通道下发             | 安装期与 baseline 合并消费                                                                                          |

设计观察"cur 与 ref 两份" 是这套机制最值得学的细节：**diff 出增量热点才值得付出一次 dexopt**，避免没意义的高频重编。面试聊到 profile-guided 时，主动讲出 cur/ref 的分工就是深度信号。

## 05 dex2oat 与 OAT / VDEX / ART 产物

### 5.1 dex2oat 主流程

art/dex2oat/dex2oat.cc（3257 行；头部已核验，主流程未逐行）

`dex2oat` 是安装期/空闲期的离线编译器，输入 DEX 输出 OAT。宏观流程：**解析参数（compiler-filter、指令集、profile、classpath）→ 加载 DEX → Verify → （按 filter）编译热点/全部方法 → 写出 odex + vdex + app image（可选）**。Android 14 起，"何时调、拿什么参数调" 的决策逻辑从 system_server 抽到独立守护进程 **artd**（`art/artd/artd.cc`，实测存在），Java 侧走 `ArtManagerLocal`；`dex2oat.cc` 本体反而更纯粹了——只负责"给我 DEX 和 filter，我给你产物"。

### 5.2 OAT 文件：OatHeader 实测

art/runtime/oat/oat.h（oat_file.h 已迁至 runtime/oat/ 子目录，本快照实测）

```cpp
class EXPORT PACKED(4) OatHeader {
 public:
  static constexpr std::array<uint8_t, 4> kOatMagic { { 'o', 'a', 't', '\n' } };
  static constexpr std::array<uint8_t, 4> kOatVersion{{'2', '7', '5', '\0'}};
  static constexpr const char* kCompilerFilter = "compiler-filter";
  static constexpr const char* kBootClassPathChecksumsKey = "bootclasspath-checksums";
  static constexpr const char* kConcurrentCopying = "concurrent-copying";
  static constexpr const char* kCompilationReasonKey = "compilation-reason";
  // ... 还有 debuggable / apex-versions / enable-profile-code 等 key-value 头字段
};
```

- OAT 是 ELF 格式的封装：magic `"oat\n"`，版本 `275`（本快照实测，每次格式不兼容变更都会 bump）；
- 头里存 **bootclasspath checksum**——boot image（ART 系统镜像）一变，依赖它的 app OAT 全部失效重编，这就是**OTA 后开机变慢**的原因之一；
- 扩展名注意：磁盘上的 app 优化产物叫 **`.odex`** （在 `app/oat/<isa>/` 下），内容即 OAT（ELF）。

### 5.3 VDEX：校验结果的"免重验"缓存

art/runtime/vdex_file.h : 36（头注释实测）

```cpp
// VDEX files contain extracted DEX files. The VdexFile class maps the file to
// memory and provides tools for accessing its individual sections.
//
// File format:
//   VdexFileHeader    fixed-length header
//   VdexSectionHeader[kNumberOfSections]
//   Checksum section
//     VdexChecksum[D]
//   Optionally:
//      DexSection
//          DEX[0]   ...   DEX[D-1]     (array of the input DEX files)

```

VDEX 解决两个问题：**① 快速校验**——上次 dexopt 已验证过的类直接标记 verified（记录类间依赖 `VerifierDeps`），下次 OTA/boot image 变化时不用重新全量验证；**② 反优化**——即使 OAT 失效，原始 DEX 也在 VDEX 里，可退回解释执行而不用碰 APK。

| 产物                 | 本质                | 由谁写                   | 失效条件                                        |
|--------------------|-------------------|-----------------------|---------------------------------------------|
| `*.odex`（OAT）      | ELF，含热点方法本机码      | dex2oat               | boot image checksum 变化 / APK 更新 / filter 变化 |
| `*.vdex`           | 压缩/原样 DEX + 校验元数据 | dex2oat               | APK 更新（DEX 校验和变化）                           |
| `*.art`（app image） | 预初始化堆快照（可选产物）     | dex2oat `--app-image` | 随 odex 一起失效                                 |
| `*.prof`           | 方法热点 profile      | ProfileSaver / 安装期合并  | 用户卸载 / 包数据清除                                |

### 5.4 artd：dexopt 决策的独立守护进程（Android 14+）

13 及之前，system_server 里 `DexManager`/PKG 的 dexopt 逻辑与 `dex2oat` 进程纠缠在一起：权限、时机、重试、失败回滚全塞在系统服务里。14 起 AOSP 把这块整体抽出为 `artd`：

- 源码位于 `art/artd/`（artd.cc / art_service 的 `ArtManagerLocal`，目录结构实测存在）；
- 决策"要不要 dexopt、用什么 filter/reason"上移到 `ArtService` Java API；执行仍落 `dex2oat` 二进制；
- 附带收益：**dex2oat 崩溃不再连累 system_server**，ota/background dexopt 可独立调度、独立隔离；
- 用户可见接口统一为 `pm compile`（转发给 artd）与 `cmd art compile`（ArtShellCommand 实测）。

## 06 ART GC 全解：CC 算法 · 读屏障 · 触发时机 · 暂停点

### 6.1 收集器全景（collector_type.h 实测）

art/runtime/gc/collector_type.h : 24-60（节选实测）

```cpp
enum CollectorType {
  kCollectorTypeMS,          // 非并发 Mark-Sweep
  kCollectorTypeCMS,         // 并发 Mark-Sweep（Dalvik 后期 / ART 早期默认）
  kCollectorTypeCMC,         // Concurrent Mark-Compact（本快照默认）
  kCollectorTypeSS,          // Semi-space，测试用
  kCollectorTypeHeapTrim,    // 只裁剪不收集
  kCollectorTypeCC,          // (mostly) concurrent copying（Android 8~13 默认）
  kCollectorTypeCCBackground, // CC 的后台压缩形态
  // ... 其余为 GC 互斥用的 "假收集器"（Debugger/Hprof/ClassLinker 等）
};
```

而默认值是编译期决定的，`build/art.go` 实测：

art/build/art.go : 50-105（节选实测）

```text
gcType := ctx.Config().GetenvWithDefault("ART_DEFAULT_GC_TYPE", "CMC")
...
} else if gcType == "CMC" {
    tlab = true
    if !(ctx.Config().IsEnvFalse("ART_USE_RESTRICTED...") ||
        ctx.Config().IsEnvFalse("ART_USE_GENERATIONAL_GC")) {
      cflags = append(cflags, "-DART_USE_GENERATIONAL_GC=1")   // 分代默认开
    }
}

```

版本语义所以准确的版本表述是：**Android 8.0 ~ 13 默认 CC（Baker 读屏障）；14 前后引入分代 CC 实验开关；15/16 起默认切到 CMC 且分代默认开启；CC 仍是可编选项**。GC 日志里看到 `Concurrent copying` 还是 `Concurrent mark-compact`，直接暴露了设备用的收集器。

### 6.2 CC：并发复制收集

CC 的目标：**在不长时间暂停 mutator（业务线程）的前提下移动对象、压缩堆**。堆被切成 region，存活对象从旧 region 复制（evacuate）到新 region，旧 region 整块回收。它是 "mostly concurrent" 的——绝大部分工作与 mutator 并发，只有几个极短的全局暂停。

art/runtime/gc/collector/concurrent_copying.cc : 214（RunPhases 实测）

```cpp
void ConcurrentCopying::RunPhases() {
  CHECK(kUseBakerReadBarrier || kUseTableLookupReadBarrier);  // CC 必须配读屏障
  is_active_ = true;
  {
    ReaderMutexLock mu(self, *Locks::mutator_lock_);
    InitializePhase();                       // ① 初始化（并发）
    if (use_generational_cc_ && !young_gen_ && !force_evacuate_all_) {
      MarkingPhase();                        // 分代模式：非年轻代 GC 时才全量标记
    }
  }

  ...
  GrayAllDirtyImmuneObjects();               // ② 并发灰化 immune space 脏对象
  FlipThreadRoots();                         // ③ 短暂停：翻转线程根，切换 from/to space
  {
    ReaderMutexLock mu(self, *Locks::mutator_lock_);
    CopyingPhase();                          // ④ 并发复制（mutator 经读屏障协同）
  }
  ReclaimPhase();                            // ⑤ 回收 from-space region、清位图
  FinishPhase();                             // ⑥ 收尾
}
```

### 6.3 读屏障与 Brooks 指针

复制式 GC 的死结：GC 一边搬对象，mutator 一边读写引用——mutator 怎么保证拿到的是"新地址"？ART 的答案是**把检查塞进每一次引用读取**：

- **Brooks 指针**：每个对象头部多一个转发指针字段，平时**自指**；对象被复制后，旧位置的这个字段改指新地址。所有引用读都先经过这个转发指针解引用——旧引用自动"飘"到新地址。
- **Baker 风格读屏障**（`kUseBakerReadBarrier`，RunPhases 第一行 CHECK 实测强制要求）：读引用时检查目标对象颜色——白/灰对象在 from-space 就触发"陷阱"，mutator 把它拉黑并（递归地）帮忙复制，保证三色不变式在并发下成立。表查找读屏障（table lookup）是备选实现。
- **代价**：每次引用读都多条指令（AArch64 上用未用位做着色检查，可做到近乎免费）；收益是暂停时间从 CMS 的十几毫秒级压到亚毫秒级。

### 6.4 触发时机（gc_cause.h + heap.cc 实测）

| GcCause                                                                              | 含义（源码注释直译）                                                                   | 典型场景                                                                                                 |
|--------------------------------------------------------------------------------------|------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| `kGcCauseForAlloc`                                                                   | "GC triggered by a failed allocation... blocked waiting for GC"              | 分配失败 → **阻塞式 GC**（heap.cc:2092 实测日志 "Starting a blocking GC"）                                        |
| `kGcCauseBackground`                                                                 | "A background GC trying to ensure there is free memory ahead of allocations" | 堆涨过 `concurrent_start_bytes_` 水位 → 后台并发 GC，先于分配失败发生（heap.cc:4104 `RequestConcurrentGCAndSaveObject`） |
| `kGcCauseForNativeAlloc`                                                             | "NativeAllocationGcWatermark is exceeded"                                    | Bitmap/FD 等 native 内存经 JNI 注册后，native 侧水位触发                                                          |
| `kGcCauseExplicit`                                                                   | "An explicit System.gc() call"                                               | 显式调用                                                                                                 |
| `kGcCauseCollectorTransition` / `kGcCauseHomogeneousSpaceCompact` / `kGcCauseTrim` 等 | 收集器切换 / 前后台压缩 / 裁剪                                                           | 后台切前台、内存紧张时 Heap Trim                                                                                |

OOM 关系OOM 前的最后挣扎也是这个机制：`kGcCauseForAlloc` 的阻塞 GC 会依次尝试更重的收集计划（`gc_plan_`），包括 full compact，全部失败才抛 OOM。

### 6.5 暂停点与日志怎么读

CC 一轮的暂停只有：`FlipThreadRoots`（翻转根）、CopyingPhase 起止的对齐点、ReclaimPhase 的收尾小停——都是亚毫秒级。日志形态：

```text
// background 并发 GC（不等它完成，业务无感）
Background concurrent copying GC freed 28MB AllocSpace bytes, 12(%) ... paused 87us total 92.418ms
// 阻塞 GC（分配线程卡住等它）
Background partial concurrent copying GC freed ...
Suspending all threads took: 8.512ms   // ← 出现这行说明暂停超预期，要查
```

读法：`paused XXXus` 是所有暂停点之和（健康值 <1ms）；`total` 是整轮时长（并发，不阻塞业务）；频繁出现 `Suspending all threads took` 毫秒级，通常是某个线程在临界区（JNI Critical / 同步块绑卡）不配合挂起。

<div class="dg-card dg-seq">
<div class="dg-head">Mutator（业务线程）Heap 触发器CC 收集线程（RunPhases）分配使堆量超 concurrent_start_bytes_RequestConcurrentGC（kGcCauseBackground）</div>
<ol class="dg-steps">
<li><span class="dg-num">01</span><div class="dg-text">InitializePhase</div></li>
<li><span class="dg-num">02</span><div class="dg-text">GrayDirtyImmune(并发)短暂 STW：</div></li>
<li><span class="dg-num">03</span><div class="dg-text">FlipThreadRoots（亚毫秒）</div></li>
<li><span class="dg-num">04</span><div class="dg-text">CopyingPhase（并发）evacuate region读引用走 Baker 读屏障：遇 from-space 对象 → 自救式拉黑+复制</div></li>
<li><span class="dg-num">05</span><div class="dg-text">ReclaimPhase +</div></li>
<li><span class="dg-num">06</span><div class="dg-text">FinishGC 完成：from-space 整块回收，logcat 打印 freed/paused 统计■ 红色窄带 = 全局暂停窗口（全部亚毫秒级）</div></li>
</ol></div>

图 2 · Concurrent Copying GC 并发阶段时序：全程仅 FlipThreadRoots 等几个亚毫秒暂停，并发期靠读屏障保证三色不变式

### 6.6 GC 的三种"规模"：GcType（sticky / partial / full）

除了"什么触发"，还要区分"收多大"。枚举顺序即回收计划的执行顺序（源码注释原话 "The ordering of the enum matters, it is used to determine which GCs are run first"）：

art/runtime/gc/collector/gc_type.h（实测）

```cpp
enum GcType {
  kGcTypeNone,
  kGcTypeSticky,   // Sticky mark bits：只清上次 GC 之后新分配的对象
  kGcTypePartial,  // 只标记应用堆，不碰 Zygote 堆（保住跨进程共享页）
  kGcTypeFull,     // 应用堆 + Zygote 堆全量标记与回收
  kGcTypeMax,
};
```

- **Sticky**：新生代思想在 ART 的体现——大部分对象朝生夕死，sticky 位图只记"上次 GC 后分配的"，成本最低，分代模式下（`use_generational_cc_ / ART_USE_GENERATIONAL_GC`）由年轻代 GC 走这条路（heap.cc : 2943 附近 `use_generational_cc_ && gc_type == kGcTypeSticky` 逻辑实测存在）；
- **Partial vs Full**：分界线就是 **zygote space**。Partial 不标记 zygote 堆，既省时间又避免触碰 COW 共享页；Full 在 sticky/partial 均未回收出足够空间时按计划升级（heap.cc 的 `gc_plan_` 逐级尝试）。
- 阅读 heap.cc 时注意区分三组概念：**GcCause**（为什么收）、**GcType**（收多大）、**CollectorType**（用什么算法收）——面试常说混这三种。

### 6.7 分代模式的细节（本快照默认开启）

- 分代判断是编译期宏 + 运行时标志双轨：`build/art.go` 决定宏，`Heap` 持有 `use_generational_gc_` 成员（heap.cc:422 实测），初始化日志直接打印（heap.cc:450-451 实测）：

```cpp
std::string generational = use_generational_gc_ ? "generational " : "non-generational ";
LOG(INFO) << "Using " << generational << foreground_collector_type_ << " GC.";
```

- CC 分代下还有 `young_gen_` 标志与 userfaultfd 协同（heap.cc:2643 `gUseUserfaultfd && use_generational_cc_` 实测）——年轻代借助 userfaultfd 把"页缺失"变成 GC 事件，减少读屏障开销；这部分实现较新且涉及内核协同，本笔记只做机制提示，未逐行核验。

### 6.8 跨 space 引用怎么记：Card Table / Mod Union Table / Read Barrier Table

分 space 堆的死穴是**跨空间引用**：region space 里的对象可能引用 zygote space，LOS 的大数组可能引用 region space。全堆扫描不可接受，ART 用三张表解决（concurrent_copying.cc 头部 include 实测： `mod_union_table-inl.h`、`read_barrier_table.h`）：

| 表                      | 记录什么                         | 谁在什么时机写                                                                           |
|------------------------|------------------------------|-----------------------------------------------------------------------------------|
| **Card Table**         | 每 128 字节一张"脏卡"：本卡片内对象发生过引用写入 | 写屏障（每次引用赋值）置脏；GC 只扫脏卡对应的对象                                                        |
| **Mod Union Table**    | 某轮 GC 期间被改过的卡的持久快照           | 收集器在标记阶段末尾清卡前"合并"脏卡，供并发阶段回扫（immune space 靠它维护与可回收空间的引用一致性）                        |
| **Read Barrier Table** | "哪些地址范围的引用读需要走读屏障"           | CC 专用；分代模式下把读屏障范围缩小到年轻代相关页，是分代 CC/CMC 省开销的关键（配合 heap.cc 实测的 `gUseUserfaultfd` 路径） |

一句话串起来：**写屏障记"谁被写了"（Card），Mod Union 把"这轮 GC 期间被写的"固化下来，Read Barrier Table 决定"谁被读时需要拦截"**。三张表 + Brooks 指针 + 三色标记，构成 CC 并发正确性的完整地基。

## 07 内存空间布局：Space 分类

ART 堆不是一整块，而是由多个 `Space`（`gc/space/space.h` 实测类层次：`ContinuousSpace` / `DiscontinuousSpace` / `MallocSpace` / `BumpPointerSpace` 等）拼成。Heap 初始化时按收集器类型布空间（heap.cc : 640-700 实测）：

| Space                     | 实现类                | 职责                                                                                                                                             | 能否被移动     |
|---------------------------|--------------------|------------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| Boot Image Space          | `ImageSpace`       | boot.art 预初始化的类/方法/字符串快照，zygote 启动时映射，全系统共享                                                                                                    | 否（immune） |
| Zygote Space              | `ZygoteSpace`      | zygote preload 阶段产生的对象；fork 后各进程只读共享（COW），对应 CC 下的 "zygote / non moving space"（heap.cc:650 实测命名）                                               | 否         |
| Non-Moving Space          | `DlMallocSpace`    | 必须保持地址稳定的对象（如 JNI 全局引用目标、Class 对象），GC 不搬                                                                                                       | 否         |
| 主分配空间（CC 下）               | `RegionSpace`      | region 化的 bump-pointer 空间；CC 从这里 evacuate 对象。初始化时预留 **2 倍容量**（heap.cc:669 实测注释 "Reserve twice the capacity, to allow evacuating every region"） | 是         |
| 主分配空间（CMC 下）              | `BumpPointerSpace` | "Bump pointer space 1"；CMC 的 temp space 由 GC 自己创建，不占低 4GB 连续地址（heap.cc:685 实测注释）                                                               | 是         |
| LOS                       | `LargeObjectSpace` | 大对象（数组等 > 阈值）离散映射，避免搬运大块；互访用 card table 记录                                                                                                  | 否（默认）     |
| Bump Pointer / Temp Space | `BumpPointerSpace` | Semi-space 类收集器或 CMC 的中转空间                                                                                                                     | 是         |

### 7.2 堆初始化的空间创建顺序（heap.cc 实测节选）

art/runtime/gc/heap.cc : 640-700（结构化节选）

```cpp
// 1. 先建 non-moving space——位图不占用它后面的地址范围
if (separate_non_moving_space) {
  non_moving_space_ = space::DlMallocSpace::CreateFromMemMap(...,
      "zygote / non moving space", /* can_move_objects= */ false);
  ...
}
// 2. 再按前台收集器分派主空间形态
if (foreground_collector_type_ == kCollectorTypeCC) {
  CHECK(separate_non_moving_space);
  main_space_reservation += capacity_;   // CC：预留 2x，容纳全部 region 被 evacuate
  region_space_ = space::RegionSpace::Create(kRegionSpaceName, ..., use_generational_gc_);
} else if (IsMovingGc(foreground_collector_type_)) {
  bump_pointer_space_ = space::BumpPointerSpace::CreateFromMemMap("Bump pointer space 1", ...);
  // CMC 的 temp space 由 GC 自己创建，不必占用低 4GB 连续地址
  if (foreground_collector_type_ != kCollectorTypeCMC) { /* 旧式：建 temp space 2 */ }
}

// 3. LOS、Mod-Union/Card 表、位图等随后挂到 Heap 上
```

读这段源码的两个记忆锚点：**"zygote / non moving space" 这个名字本身就是空间布局与 zygote 关系的直接证据**；CC 预留 2 倍地址空间而 CMC 不需要——这就是 CMC 相对 CC 省虚拟内存的源码级出处。

与 02 号笔记（Zygote）的呼应 Zygote 预加载的几千个类与资源对象，就落在 **zygote space + boot image space**。fork 出的每个 App 物理上共享这些页面，**GC 对 zygote space 做的是"标记可达性"而非回收**（zygote 还活着，这些页面一删全系统崩）；同时因为共享，App 侧对它们的写会触发 COW 复制——这就是为什么 boot image 里的对象要尽量不可变。zygote fork 的时间点也刻意避开 GC 进行中（02 号笔记 forkSystemServer 一节）。

### 7.1 Space 类层次（space.h 实测前向声明）

art/runtime/gc/space/space.h : 30-45（节选）

```cpp
namespace space {
class AllocSpace;
class BumpPointerSpace;          // 指针碰撞分配：CMC/SS 主战场
class ContinuousMemMapAllocSpace;
class ContinuousSpace;           // 连续地址空间（有位图）
class DiscontinuousSpace;        // 离散空间（LOS 的基类方向）
class MallocSpace;               // malloc 家族：可释放单个对象
class DlMallocSpace;             // non-moving space 的实现
// ... 还有 RosAllocSpace / RegionSpace / ZygoteSpace / ImageSpace / LargeObjectSpace
}  // namespac
e space
```

两个维度正交：**连续与否**（Continuous / Discontinuous）决定 GC 用位图还是卡片扫描；**可移动与否**（moving GC 只搬 RegionSpace / BumpPointerSpace 里的对象）决定空间属于哪一档 GcType 的回收范围。

## 08 面试问答（8 题）

Q1 · JIT 和 AOT 怎么取舍？为什么 Android 7.0 从全 AOT 改成混合编译？

全 AOT（5.0）三大痛：安装慢（首次安装编译全量 DEX）、磁盘占用大（本机码体积数倍于 DEX）、单条代码路径更新难（boot image 一变全量重编）。混合方案把"编什么"的决策交给运行时数据：安装只 verify + 按 profile 编热点（秒装），运行中 JIT 兜底冷启动与突发热点，ProfileSaver 沉淀热点，空闲时 dex2oat 用本地/云端 profile 把真正高频的方法 AOT 固化。结果：安装快、占用小、长期性能反而更贴近真实使用画像。JIT 与 AOT 不是二选一——JIT 是"探测器 + 应急"，AOT 是"固化最终答案"。

Q2 · CC 的读屏障是怎么工作的？Brooks 指针是什么？

每个对象头部带一个转发指针（Brooks pointer），平时自指；对象被 GC 复制到新 region 后，旧位置字段改指新地址。mutator 每次读取引用字段都会经过这个指针做一次解引用前检查（Baker 读屏障，concurrent_copying.cc:215 实测 CHECK 强制 `kUseBakerReadBarrier || kUseTableLookupReadBarrier`）：如果目标还是 from-space 的白/灰对象，当前线程把它标记并加入复制队列（自救式协助），保证并发复制期间 mutator 永远不会拿到失效地址。代价是引用读多几条指令，收益是 GC 暂停压到亚毫秒。

Q3 · GC 日志怎么读？"paused 87us total 92.418ms" 矛盾吗？

不矛盾。`total` 是整轮 GC 从头到尾的墙上时间，但 CC/CMC 是并发收集，绝大部分工作与业务线程并行，业务无感；`paused` 才是所有全局暂停点（FlipThreadRoots、CopyingPhase 对齐点、Reclaim 收尾）的累计值。健康标准：paused 应在几十~几百微秒；如果 logcat 频繁出现 `Suspending all threads took: X ms` 毫秒级，说明有线程不配合挂起（JNI Critical 区、持锁阻塞），才是真正要查的问题。日志前缀 `Background concurrent copying GC` vs `Background partial concurrent copying GC` 区分后台并发/阻塞式。

Q4 · OAT / VDEX / ART（.art）文件分别是什么？为什么删了 odex 应用还能跑？

OAT（磁盘上叫 .odex）是 ELF 封装的本机码产物，magic `"oat\n"`、版本号实测 275；VDEX 保存抽取的原始 DEX + 校验结果 + 类依赖（VerifierDeps）；.art 是可选的 app image（预初始化堆快照）。删掉 odex 应用照跑，因为运行退回解释执行/JIT，VDEX 里的 DEX 兜底连 APK 都不用重读；而 VDEX 的校验缓存让下次重新 dexopt 时跳过全量 verify。boot image checksum（OatHeader 的 bootclasspath-checksums 字段）是 OAT 失效的主开关——OTA 后开机慢就是全量重编。

Q5 · speed-profile 和 speed 有什么区别？什么时候用 everything？

compiler_filter.h 实测 8 档：`speed-profile` 只编译 profile 覆盖的方法（体积小、缓存命中高），是系统默认 background dexopt 的选择；`speed` 无视 profile 编译所有"值得编"的方法（体积大、无 profile 数据时首次性能好）；`everything` 连 JNI 桩等一切可编译内容都编（最重，用于极端性能要求或压测）；`verify` 只校验不编译（"保证产物无编译代码"，ArtShellCommand 实测原文）。注意旧版 interpret-only/verify-at-runtime 已废弃，枚举顺序决定"as good as"判断，speed 天然满足 speed-profile 的目标。

Q6 · zygote 与 ART 堆的关系？为什么 zygote fork 出的 App 省内存？

zygote 启动时预加载几千个系统类与资源，这些对象落在 boot image space（映射自 boot.art，全系统一份）与 zygote space（preload 期分配）。fork 后子进程通过 COW 物理共享这些页面——App 进程的 ART 堆一开始大部分是父进程的只读映射。GC 侧对应两个细节：zygote space 在 fork 时定死、各进程独立标记其中可达对象但绝不回收共享页；CC/CMC 把必须可变的对象放 non-moving space（heap.cc 实测命名 "zygote / non moving space"）避免搬动破坏共享。这也是 JIT code cache 里"多进程共享方法计数"（kIndividualSharedMethodHotnessThreshold=0x3f）存在的原因——同一份方法元数据被多个进程映射。

Q7 · System.gc() 在 ART 上会发生什么？为什么不能依赖它？

产生 `kGcCauseExplicit`（gc_cause.h 实测），但 ART 对显式 GC 有去抖：短时间内重复 System.gc() 会被合并；如果恰逢并发收集进行中则直接搭车（等待完成后返回）。它触发的是当轮收集器（CC/CMC）而非特殊算法。不能依赖它回收 native 内存：Bitmap 等的 native 释放走 `NativeAllocationRegistry` 的 `kGcCauseForNativeAlloc`（native 水位触发）与 Finalizer 队列，时序不保证。现代 Android 上正确的内存治理手段是 onTrimMemory 响应与避免引用泄漏，而不是手动 GC。

Q8 · ART 的默认 GC 一直是 CC 吗？分代 GC 是什么时候引入的？

不是"一直"。时间线：早期 CMS（并发标记清除，碎片化，暂停毫秒级）→ Android 8.0 起 CC 成为默认（复制式，堆被 region 化，天然压缩）→ 分代 CC 以 `ART_USE_GENERATIONAL_CC` 实验开关存在多年 → 本快照（AOSP main 2026-11，经 LineageOS lineage-24.0 镜像取证）实测：编译期默认 `ART_DEFAULT_GC_TYPE="CMC"`（Concurrent Mark-Compact），且 CMC 下 `ART_USE_GENERATIONAL_GC=1` 默认开启（build/art.go:50-104）。判断设备行为最直接的方法是看 GC 日志里的收集器名。面试答这题的加分点是指出"默认值是编译期配置，不同厂商/版本可能不同"，不要背死结论。

## 09 调试索引

| 命令 / 属性                                                    | 作用                                     | 备注                                                                        |
|------------------------------------------------------------|----------------------------------------|---------------------------------------------------------------------------|
| `cmd package compile -m speed-profile -f <pkg>`            | 按指定 filter 手动 dexopt                   | 新版由 artd/ArtShellCommand 承接；`-a` 全包；`--reset` 清产物                         |
| `cmd package dump-profiles <pkg>`                          | 导出应用 profile（文本/可视化）                   | 注意没有 `am dump-profile` 这个命令，profile 导出走 package 命令（用户侧常见误记，本笔记实测纠正）       |
| `pm trim-caches 128G`                                      | 强制释放全部缓存                               | 内存压力测试                                                                    |
| `adb shell setprop dalvik.vm.extra-opts "-Xjitconfig:..."` | 给运行时追加 JIT 参数                          | 需要 root；JIT 阈值、code cache 大小等也能经 `-Xjit*` 系列调                             |
| `adb shell setprop persist.log.tag ART` / `logcat -s ART`  | 只看 ART 日志（GC/启动）                       | GC 行默认打在 logcat 的 I 级                                                     |
| `adb shell setprop debug.art.gclog 1`（旧版本）                 | 增强 GC 输出                               | 新版本以 `-verbose:gc` 系统属性 / build variant 为准，行为随版本变化，实测为准                   |
| `am dumpheap <pkg> /data/local/tmp/h.hprof`                | dump Java 堆                            | 配合 Android Studio / MAT 分析；触发 `kGcCauseHprof` 互斥保护（gc_cause.h 实测）         |
| `adb shell perfetto`（art 分类）                               | 看 GC 阶段/JIT 编译的 systrace 片段            | CC 各阶段（CopyingPhase 等）有 trace 点（concurrent_copying.cc 里 ScopedTrace 实测存在） |
| `oatdump --oat-file=<path>`                                | 反汇编 OAT 内容                             | art 源码树 `oatdump/oatdump.cc` 实测存在；看某方法是否真被 AOT                            |
| `cmd package compile --reset <pkg>`                        | 清除该包 dexopt 产物回退解释态                    | 复现"无 AOT 时的行为"做对照实验                                                       |
| `simpleperf record -e instructions <pkg>`                  | 区分热点落在解释器/JIT/AOT 代码                   | 调用栈里出现 `nterp` / `JIT-` 前缀帧 / `.odex` 帧即为三种形态的直接证据                        |
| `dumpsys meminfo <pkg>`                                    | 看 Java 堆 / JIT code cache / 各 space 分布 | Java Heap 与 "Code" 两栏可交叉印证 JIT 占用                                         |

提醒 表中 setprop 系行为随版本差异较大（且多需 root/debuggable build），面试与排查时先以 `getprop | grep dalvik` 看当前设备实际属性集，再对照源码 `runtime_options.h` 的键名（本笔记未逐行核验该文件，仅机制说明）。

### 9.1 高频误区对照表

| 误区（常见错误说法）                         | 实情（本笔记取证后）                                                                       |
|------------------------------------|----------------------------------------------------------------------------------|
| "ART 的 JIT 和 AOT 是两个模式，选一个"        | 同一进程同一时刻可并存：方法级粒度上 nterp/JIT/AOT 三形态共存，entrypoint 决定每次调用走哪条                      |
| "aosp-mirror 有 platform_art，直接拉就行" | 实测 404；可用 LineageOS/GrapheneOS 镜像或 android.googlesource.com                      |
| "oat_file.h 在 art/runtime/ 下"      | 本快照实测已迁至 `art/runtime/oat/oat_file.h`（vessel: runtime/oat/ 子目录化重构）               |
| "profile 就是 JIT 日志文件"              | 是结构化二进制（`ProfileCompilationInfo`）：方法签名 + inline cache 形态 + 热度，cur/ref 双份协作决定重编时机 |
| "Android 默认 GC 一直是 CC / 一直是分代"     | 编译期宏决定：本快照 CMC + 分代默认；历史上 CMS → CC（8.0）→ CMC（15/16）迁移，不同设备可能不同                   |
| "CC 是 stop-the-world 复制 GC"        | "mostly concurrent"：仅 FlipThreadRoots 等亚毫秒暂停，复制阶段与 mutator 并发（读屏障协同）             |
| "删了 .odex 应用打不开 / 立刻重新生成"          | 回退解释+JIT 照常运行；重编只发生在下次安装/更新/手动 compile/后台 dexopt 条件满足时                           |
| "GC 日志 total 时间就是卡顿时间"             | 并发 GC 的 total 与业务无关，**paused 才是**；另看 `Suspending all threads took` 异常值           |

## 10 一页速查

| 主题         | 一句话记忆点                                                                                            | 源码锚点（lineage-24.0 实测）                            |
|------------|---------------------------------------------------------------------------------------------------|--------------------------------------------------|
| 演变         | 5.0 全 AOT → 7.0 JIT+AOT 混合 → 9.0 cloud profile → 14 artd → 15/16 CMC+分代                           | —                                                |
| 编译档位       | 8 档：assume-verified / verify / space(-profile) / speed(-profile) / everything(-profile)，默认 kSpeed | `libartbase/base/compiler_filter.h:34`           |
| JIT 入口     | MethodEntered → AddSamples → MaybeEnqueueCompilation                                              | `jit.cc:1528` · `jit-inl.h:31`                   |
| JIT 双阈值    | warmup（热身/profile）与 optimize（真编译）两级水位；共享方法阈值 0x3f                                                 | `jit.h` HotMethodThreshold / WarmMethodThreshold |
| code cache | code + data 双区，W^X，GC 经 system-weak 清理；kGcCauseJitCodeCache 做互斥                                   | `jit_code_cache.{h,cc}` · `gc_cause.h`           |
| profile 链  | JIT 热点 → ProfileSaver 落盘 → bg dexopt 读 → cloud/baseline profile 反哺安装期                             | `jit/profile_saver.cc`                           |
| OAT        | ELF，magic "oat\n"，version 275，头带 bootclasspath checksum（OTA 失效开关）                                 | `runtime/oat/oat.h`                              |
| VDEX       | 原始 DEX + 校验结果 + VerifierDeps；免重验 + OAT 失效兜底                                                       | `runtime/vdex_file.h:36`                         |
| 默认 GC      | 本快照 CMC 默认 + ART_USE_GENERATIONAL_GC 默认开；CC 为可选（8.0~13 时代默认）                                      | `build/art.go:50-104`                            |
| CC 核心      | RunPhases：Initialize → GrayDirtyImmune → FlipThreadRoots(STW) → Copying(并发) → Reclaim             | `concurrent_copying.cc:214`                      |
| 读屏障        | Brooks 转发指针 + Baker 检查；mutator 读写引用时自救式复制                                                         | `concurrent_copying.cc:215` CHECK                |
| GC 触发      | alloc 失败（阻塞）/ 超 concurrent_start_bytes_（后台）/ native 水位 / 显式                                       | `heap.cc:2092` · `heap.cc:4104`                  |
| 空间布局       | Image / Zygote / Non-Moving / Region(或 BumpPointer) / LOS；CC 主空间预留 2x 容量                          | `heap.cc:640-700`                                |
| 三张表        | Card 记写、ModUnion 固化本轮脏卡、ReadBarrierTable 圈定拦截范围                                                   | `concurrent_copying.cc` include 实测               |
| GcType     | Sticky（只清新分配）→ Partial（不碰 Zygote 堆）→ Full，枚举顺序即升级顺序                                               | `collector/gc_type.h`                            |
| nterp      | 汇编解释器内联热点计数，喂给 JIT；deopt 是 entrypoint 重绑定而非异常                                                     | `interpreter/mterp/`（机制说明）                       |
| artd       | Android 14+ dexopt 决策独立守护进程，dex2oat 崩溃不连累 system_server                                           | `art/artd/artd.cc`                               |

下篇预告与关联 Zygote 如何把 ART 堆"原样遗传"给每个 App、preload 与 fork 时机的配合，见同系列 **02 号笔记（Zygote → SystemServer 链路）**；本篇 GC 触发里的 `kGcCauseAddRemoveAppImageSpace`（app image 动态装卸）与 artd 的 profile 合并流程，值得在读完 05/06 章后回看源码加深理解。

本篇未逐行核验项汇总（诚实清单） ① `jit_code_cache.cc` 2050 行仅精读头部与 JniStubKey，热/冷区演进为结构推断；② `dex2oat.cc` 3257 行仅头部核验，主流程为机制描述；③ `heap.cc` 5215 行节选精读（640-700、4090-4160、2940 附近），其余为 grep 定位；④ `profile_saver.cc` 仅头部；⑤ JIT 阈值具体数值常量未展开；⑥ userfaultfd 协同路径仅定位到 heap.cc:2643。以上均已在正文对应位置标注，引用时注意。
{% endraw %}
