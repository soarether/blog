---
title: "ClassLoader 与插件化地基源码走读"
date: 2026-12-23 08:17:00 +0800
layout: post
toc: true
description: "ClassLoader.loadClass → BaseDexClassLoader → DexPathList → Element · 基于 AOSP main 分支（2026-…"
categories: [Framework]
tags: [Knowledge, Android, Framework]
permalink: /kb/framework/16-classloader-plugin-study-notes/
---
{% raw %}

# ClassLoader 与插件化地基源码走读

ClassLoader.loadClass() → BaseDexClassLoader → DexPathList → Element　·　基于 AOSP `main` 分支（2026-11 快照，经 aosp-mirror GitHub 镜像取证；libcore 部分经 GrapheneOS/platform_libcore 镜像兜底），行号以实际拉取源码为准

走读前先记住三个事实（main 分支现状） ① `DexClassLoader` 与 `PathClassLoader` **已经没有本质区别**：前者的 `optimizedDirectory` 参数在 API 26 起标记 deprecated，源码里直接传 `null` 给 `BaseDexClassLoader`，与 PathClassLoader 完全同构。
② `BaseDexClassLoader` 新增了 `sharedLibraryLoaders`（委派 parent 之后、pathList 之前查找）与 `sharedLibraryLoadersAfter`（pathList 之后查找）两层数组，**修改了教科书上的双亲委派顺序**。
③ App 的 ClassLoader 由 `LoadedApk` 缓存在 `mClassLoader`，classpath 来自 `/data/app/~~随机串/<pkg>-随机串/base.apk`，构建入口是 `ApplicationLoaders.getClassLoaderWithSharedLibraries()`，最后还会经 `AppComponentFactory.instantiateClassLoader()` 包装。

## 00 全链路鸟瞰

一句话概括这条链路：**Java 代码里写下的每个 `new` 触发类加载时，`ClassLoader.loadClass()` 沿 parent 链向上委派，最终落到 App 的 `PathClassLoader`（由 LoadedApk 持有、classpath 指向 base.apk），它再委托给 `DexPathList` 逐个遍历 `Element[]`，由 `Element` 内的 `DexFile` 走 native 层从 dex 里 define 出 `Class<?>`。**插件化框架要"无中生有"地加载未安装的类，动的就是这条链上的某几环。

| 环节                      | 宿主文件                                                       | 职责                                                                                                               |
|-------------------------|------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| `ClassLoader.loadClass` | `libcore/ojluni/.../java/lang/ClassLoader.java`            | 双亲委派模板方法：查缓存 → 问 parent → 自己 `findClass`                                                                         |
| `BootClassLoader`       | 同上（ClassLoader.java 文件尾部包级类）                               | 加载 framework.jar 等启动类，进程内单例，parent 为 `null`                                                                      |
| `BaseDexClassLoader`    | `libcore/dalvik/.../dalvik/system/BaseDexClassLoader.java` | dex 系 ClassLoader 公共基类：持有 `DexPathList`、共享库 loader 数组                                                            |
| `DexPathList`           | `libcore/dalvik/.../dalvik/system/DexPathList.java`        | 把 dexPath 拆成 `Element[]`，`findClass` 顺序遍历；native 库同理走 `NativeLibraryElement[]`                                   |
| `LoadedApk`             | `frameworks/base/core/java/android/app/LoadedApk.java`     | App 侧 ClassLoader 的工厂 + 缓存：`makePaths` 拼出 classpath，经 ApplicationLoaders / AppComponentFactory 产出 `mClassLoader` |

## 01 JVM/ART 里 Class 对象与类加载时机

前置知识在 ART 里，每个被加载的类在堆上都对应一个 `java.lang.Class` 对象，而 native 层有一个 `mirror::Class` 与之镜像。`Class` 对象由**定义它的 ClassLoader（defining loader）**唯一持有，ART 用 `(loader, name)` 二元组做类去重——这就是"同一个类被两个 ClassLoader 各加载一次，会出现两个不相干的 Class 对象，`instanceof` 为 false、强转抛 `ClassCastException`"的根源，也是插件化里最经典的坑。

### 1.1 类加载的触发时机

- **首次主动使用**：`new`、访问静态字段/方法（非 final）、反射 `Class.forName()`、初始化子类触发父类初始化等，都会触发 `<clinit>` 前的加载-验证-准备-解析-初始化流程。
- **被动引用不触发**：通过子类引用父类静态字段、定义数组 `Foo[] arr`、编译期常量 `static final int`——这些只加载相关类而不初始化目标类。
- **Zygote 预加载**：几千个常用 framework 类在 Zygote `preload()` 阶段就被 BootClassLoader 加载好，所有 App 进程 fork 后直接共享，App 里 `TextView` 之类的类第一次用其实是"命中缓存"。

### 1.2 loadClass 的两个入口

ClassLoader.java

```java
// 行 579 附近：公开入口，resolve 恒为 false
public Class<?> loadClass(String name) throws ClassNotFoundException {
    return loadClass(name, false);
}

// 行 624 附近：模板方法本体（双亲委派就在这里）
protected Class<?> loadClass(String name, boolean resolve)
    throws ClassNotFoundException
{
        // First, check if the class has already been loaded
        Class<?> c = findLoadedClass(name);          // ① 查本 loader 已加载缓存
        if (c == null) {
            try {
                if (parent != null) {
                    c = parent.loadClass(name, false);  // ② 向上委派
                } else {
                    c = findBootstrapClassOrNull(name); // ③ parent 为 null 时查启动类
                }
            } catch (ClassNotFoundException e) {
                // parent 找不到会抛 CNFE，这里吞掉，继续往下找
            }

            if (c == null) {
                c = findClass(name);                  // ④ 自己找（子类覆写点）
            }
        }
        return c;
}

```

注意 resolve 参数ART 上 `resolve` 恒为 `false`：链接（验证 + 解析符号引用）被推迟到首次真正使用时按需进行，公开的 `resolveClass()` 在 Android 上是空操作。面试里说"loadClass 第二参数传 true 会立即链接"在 Android 上不成立。

### 1.3 Class.forName 与 loadClass 的差别

```java
// Class.forName：加载 + 必然初始化（执行 <clinit>）
Class<?> c1 = Class.forName("com.example.Foo");          // initialize = true
// ClassLoader.loadClass：只加载到"可反射使用"的程度，不执行 <clinit>
Class<?> c2 = cl.loadClass("com.example.Foo");
```

插件化里启动一个未初始化的类用 `loadClass` 更安全：静态初始化块里的代码可能依赖插件宿主环境（Application、资源），过早触发 `<clinit>` 会把环境缺口的 crash 提前炸出来。而 `BootClassLoader.findClass` 底层的 `Class.classForName(name, false, null)` 正是"只加载不初始化"语义。

### 1.4 getSystemClassLoader 的真身

ClassLoader.java · 行 1824 附近

```java
// Android 无 JVM 的 ExtClassLoader/PlatformClassLoader，系统加载器直接落到 BootClassLoader
static ClassLoader createSystemClassLoader() {
    String classPath = System.getProperty("java.class.path");
    return new PathClassLoader(classPath, /* librarySearchPath */ null,
            BootClassLoader.getInstance());     // 行 269：parent 即 BootClassLoader 单例
}
```

App 进程里 `ClassLoader.getSystemClassLoader()` 返回的这个 PathClassLoader 与 LoadedApk 建的**不是同一个实例**（前者 classpath 常为空串，后者带 base.apk），业务代码里拿 Context 的 ClassLoader 一律应该用 `context.getClassLoader()` 而不是 `getSystemClassLoader()`——用错了会导致插件类"明明在 apk 里却 ClassNotFound"。

与 Zygote 笔记的衔接上一册（Zygote 链路）里 `preload()` 的 `preloadClasses()` 走的就是 `Class.forName(className, true, null)`，defining loader 是 BootClassLoader——几千万次 fork 后，framework 类的加载成本被摊薄成共享只读页。这也解释了一个观测现象：**App 里断点 framework 类的 `<init>`，触发栈里永远找不到"类加载"帧**，因为加载早在 Zygote 就完成了，App 侧只剩 `findLoadedClass` 缓存命中。

## 02 双亲委派源码逐行

### 2.1 三步委派的精确语义

1. `findLoadedClass(name)`：native 方法，查 ART 在该 ClassLoader 上维护的已加载类表。**同一 loader 重复 loadClass 直接命中**，所以"热修复后不重启不生效"——旧 Class 还躺在缓存里。
2. `parent.loadClass(name, false)`：递归委派。注意传给 parent 的 resolve 是 `false`（Java 8 同款写法）。
3. `findBootstrapClassOrNull(name)`：parent 为 `null` 时的兜底。Android 上 `BootClassLoader` 的 parent 就是 `null`（构造器 `super(null)`），由它自己 `findClass → Class.classForName(name, false, null)` 完成启动类查找。

### 2.2 BootClassLoader：单例 + 双检锁

ClassLoader.java · 行 2681-2799（文件尾部包级类）

```java
class BootClassLoader extends ClassLoader {

    private static volatile BootClassLoader instance;   // volatile 禁止指令重排

    public static BootClassLoader getInstance() {
        BootClassLoader myInstance = instance;
        if (myInstance == null) {            // ① 无锁快路径：99.9% 的调用走这里
            return maybeCreateInstance();
        }
        return myInstance;
    }

    @NeverInline   // 冷路径单独抽方法，避免膨胀热路径的内联
    private static BootClassLoader maybeCreateInstance() {
        synchronized (BootClassLoader.class) {   // ② 加锁后二次检查
            BootClassLoader myInstance = instance;
            if (myInstance == null) {
                instance = myInstance = new BootClassLoader();
            }
            return myInstance;
        }
    }

    public BootClassLoader() {
        super(null);          // parent = null，委派链的顶点
    }

    @Override
    protected Class<?> findClass(String name) throws ClassNotFoundException {
        return Class.classForName(name, false, null);  // 直接问 ART：boot classpath 里找
    }

    @Override
    protected Class<?> loadClass(String className, boolean resolve) {
        Class<?> clazz = findLoadedClass(className);
        if (clazz == null) {
            clazz = findClass(className);   // 已是顶点：跳过委派，直接找
        }
        return clazz;
    }
}
```

三个值得背下来的细节：

- **为什么是单例**：启动类是进程级全局的，boot classpath 在 ART 启动时（ima
ge / boot.art）就已映射好，任何"多造一个 BootClassLoader"都只会浪费内存且制造平行 Class 命名空间。`ClassLoader.getSystemClassLoader()` 的 parent、`ClassLoader.getPlatformClassLoader()` 语义位，Android 里都收敛到 `BootClassLoader.getInstance()`（见 ClassLoader.java 行 1824 附近）。
- **并发安全**：`instance` 是 `volatile`，读-判空走无锁快路径；真正 new 的冷路径被 `@NeverInline` 抽成 `maybeCreateInstance()`，在 `synchronized (BootClassLoader.class)` 里二次判空——经典 DCL，但比教科书版多了内联优化考量（源码注释里保留了被注释掉的老版 getInstance 对照）。
- **它打破委派吗**：没有。它只是"没有 parent 可委派"，于是覆写 `loadClass` 去掉了 parent 分支，等价于委派链的终止条件。

### 2.3 findBootstrapClassOrNull：顶点兜底的真相

ClassLoader.java · 行 1249-1268 附近

```java
static Class<?> findBootstrapClassOrNull(String name) {
    return VMClassLoader.findLoadedClass(name, false);  // 只查 boot classpath，找不到返回 null 不抛异常
}

private Class<?> findBootstrapClassOrNull(String name) {
    if (checkName(name)) {
        return findBootstrapClassOrNull(name);   // 转静态版本 → native
    }
    return null;
}
```

与 JVM 不同，Android 的"bootstrap 查找"不是独立加载器，而是直接问 `VMClassLoader`（ART boot classpath 的已映射 image）。由于 BootClassLoader 自己覆写了 `loadClass`，普通 App CL 委派到它之后就终结，`findBootstrapClassOrNull` 这条 else 分支在实践中只覆盖 parent 为 null 的自定义 loader 场景。

### 2.4 委派失败长什么样：CNFE 的 suppressed

```java
// BaseDexClassLoader.findClass 抛出的异常形态（行 258-264）
ClassNotFoundException cnfe = new ClassNotFoundException(
        "Didn't find class \"com.example.Foo\" on path: DexPathList[[file ...]]");
for (Throwable t : suppressedExceptions) {
    cnfe.addSuppressed(t);   // 每个 Element 的打开失败原因都挂进来
}
```

排查 ClassNotFound 时只看主 message 只知道"没找到"，**suppressed 里才是每个 dex 文件打开失败的真实 IOException**（zip 损坏、classes.dex 缺失、权限不足）。插件化框架日志里把 suppressed 完整打出来是基本素养。

## 02 +图解：委派模型树

<div class="dg-card dg-pano"><div class="dg-pano-body">BootClassLoader（单例）parent = null · 加载 framework.jar / boot.artPathClassLoader（App 主 CL）LoadedApk.mClassLoader · classpath = base.apk + splits插件 ClassLoaderDexClassLoader / InMemoryDexClassLoader业务多 ClassLoader（Tinker 类）每个补丁/插件一个 CL，互不越界<br>② parent.loadClass() 委派<br>② 委派<br>④ 全链 miss 后 findClass()<br>④ 遍历 dexElements向上委派 loadClass（先查缓存）自己 findClass（DexPathList 逐 Element 找）</div></div>

图 1 · 双亲委派树：任何 loadClass 先沿蓝箭头上行，全链 miss 后才沿绿箭头下行各自 findClass；插件 CL 的 parent 按流派可指向宿主 PathClassLoader 或直接 BootClassLoader

## 03 Android ClassLoader 家族（对比表）

| 类                         | 继承自                      | dex 来源                              | optimizedDirectory                     | 典型用途                                                     |
|---------------------------|--------------------------|-------------------------------------|----------------------------------------|----------------------------------------------------------|
| `BootClassLoader`         | ClassLoader（parent=null） | boot classpath（ART image）           | —                                      | framework.jar、系统核心类；进程内单例                                |
| `PathClassLoader`         | BaseDexClassLoader       | 已安装路径：base.apk / split / system app | 源码固定传 `null`                           | App 主 ClassLoader（LoadedApk 持有）、`getSystemClassLoader()` |
| `DexClassLoader`          | BaseDexClassLoader       | 任意可读路径：apk/jar/dex，含 SD 卡（需权限）      | **API 26 起 deprecated、无效果**，源码传 `null` | 动态加载插件/补丁的入口类                                            |
| `InMemoryDexClassLoader`  | BaseDexClassLoader       | `ByteBuffer[]` 内存 dex，不落盘           | 无此参数                                   | 内存化加固/动态下发场景，对抗文件扫描                                      |
| `DelegateLastClassLoader` | BaseDexClassLoader       | 同 PathClassLoader                   | —                                      | Webview 等：先自己找、再问 parent（委派顺序反转）                         |

### 3.1 DexClassLoader 与 PathClassLoader 的源码对照

DexClassLoader.java · 行 53-57（全文仅 57 行）

```java
public class DexClassLoader extends BaseDexClassLoader {
    public DexClassLoader(String dexPath, String optimizedDirectory,
            String librarySearchPath, ClassLoader parent) {
        super(dexPath, null /*optimizedDirectory：API 26 起 deprecated 无效果*/,
              librarySearchPath, parent);
    }
}

```

PathClassLoader.java · 行 44-45

```java
public PathClassLoader(String dexPath, ClassLoader parent) {
    super(dexPath, null, null, parent);   // 与 DexClassLoader 传参完全一致
}
```

结论Android 8.0（API 26）之后两者只剩"名字不同"：都把 `optimizedDirectory` 丢弃（dex 优化统一交给系统 `dex2oat` + `DexLoadReporter` 上报后台编译）。老教程里"DexClassLoader 支持指定 odex 输出目录所以能加载未安装插件"的说法在 main 分支上已过时——能不能加载插件取决于**目标路径是否可读 + isTrusted 标记**，与这个参数无关。

### 3.2 BaseDexClassLoader 的骨架

BaseDexClassLoader.java · 行 150-169

```java
public BaseDexClassLoader(String dexPath,
        String librarySearchPath, ClassLoader parent, ClassLoader[] sharedLibraryLoaders,
        ClassLoader[] sharedLibraryLoadersAfter, boolean isTrusted) {
    super(parent);
    // 先建共享库 loader 再建 pathList：ART 要求 CL 层级先定型才能加载 dex
    this.sharedLibraryLoaders = sharedLibraryLoaders == null
            ? null : Arrays.copyOf(sharedLibraryLoaders, sharedLibraryLoaders.length);
    this.pathList = new DexPathList(this, dexPath, librarySearchPath, null, isTrusted);
    this.sharedLibraryLoadersAfter = ...;
    this.pathList.maybeRunBackgroundVerification(this);  // 后台线程预验证 dex
    reportClassLoaderChain();   // 上报给 DexLoadReporter，供 PMS 后台 dexopt
}
```

`isTrusted` 是 API 29 引入的隐藏参数：`trusted` 的 dex 可以使用 hidden API（平台本身加载系统模块时使用），App 侧 `DexClassLoader` 恒为 false，这也是插件化框架在新系统上被 hidden API 限制卡住的原因之一。

### 3.3 DelegateLastClassLoader：官方的"打破委派"样板

```java
// DelegateLastClassLoader（dalvik/system，frameworks 同包）：委派顺序反转
protected Class<?> loadClass(String name, boolean resolve) {
    // 1. 先查自己缓存 + 自己 findClass（含共享库）
    // 2. 自己没有才委派 parent
    // 3. 还没有则走 boot classpath 兜底
}
```

WebView 与 App Kit（如 `webviewprovider` 体系）用它保证"我自己的类优先于宿主同名类"，行为类似 JVM 上的 OSGi / Tomcat WebappClassLoader。它证明了一件事：**委派顺序是 ClassLoader 的策略而非纪律**——BaseDexClassLoader 的 sharedLibraryLoaders（先于 pathList）与 DelegateLastClassLoader（后于自身）一先一后，两个官方变形就够面试画半天。

## 04 DexPathList 与 Element 详解

### 4.1 构造：dexPath → Element[]

DexPathList.java · 行 137-190（构造器）

```java
DexPathList(ClassLoader definingContext, String dexPath,
        String librarySearchPath, File optimizedDirectory, boolean isTrusted) {
    ...
    this.definingContext = definingContext;   // 类最终 define 在哪个 loader 名下
    ArrayList<IOException> suppressedExceptions = new ArrayList<>();
    this.dexElements = makeDexElements(splitDexPath(dexPath), optimizedDirectory,
            suppressedExceptions, definingContext, isTrusted);
    // native 库三路来源：① librarySearchPath ② apk 内 lib/<abi> ③ 系统 java.library.path
    this.nativeLibraryDirectories = splitPaths(librarySearchPath, false);
    this.systemNativeLibraryDirectories = splitPaths(System.getProperty("java.library.path"), true);
    this.nativeLibraryPathElements = makePathElements(getAllNativeLibraryDirectories());
    ...
}

```

`makeDexElements`（行 368-426）对每个文件分三种情况处理：

- 目录 → `new Element(file)`（仅用于资源查找，libcore 测试场景）；
- `.dex` 后缀裸 dex → `loadDexFile` 后 `new Element(dex, null)`；
- 其他（apk/jar/zip）→ 从压缩包中取 `classes.dex`，成功则 `new Element(dex, file)`，失败（纯资源包）则降级 `new Element(file)`，IOException 进 suppressed 列表——所以 ClassNotFound 时把 suppressed 一并打出来才能看到真相。

`Element`（行 653 起）就两个核心字段：`DexFile dexFile`（真正持有 native dex 句柄）与 `File path`（zip 容器，供资源查找）。`Element.findClass()`（行 773-777）只有一行主干：

```java
public Class<?> findClass(String name, ClassLoader definingContext, List<Throwable> suppressed) {
    return dexFile != null
        ? dexFile.loadClassBinaryName(name, definingContext, suppressed)  // → native
        : null;
}
```

### 4.2 findClass：顺序遍历，先到先得

DexPathList.java · 行 530-542

```java
public Class<?> findClass(String name, List<Throwable> suppressed) {
    for (Element element : dexElements) {
        Class<?> clazz = element.findClass(name, definingContext, suppressed);
        if (clazz != null) return clazz;   // 数组序 = 优先级！这就是热修复的命门
    }
    if (dexElementsSuppressedExceptions != null) {
        suppressed.addAll(Arrays.asList(dexElementsSuppressedExceptions));
    }
    return null;
}

```

整篇笔记最重要的一行`dexElements` 是普通数组、顺序遍历、先命中先返回。**把修复后的 dex 的 Element 插到数组头部，同名类就永远先从补丁里 define**——QZone 超级补丁、腾讯 Tinker、美团的 Robust 之外的类注入方案，地基全在这。而写入时机必须在"用户还没触发该类加载"之前，否则 `findLoadedClass` 命中旧类，一切白搭。

<div class="dg-card dg-seq">
<div class="dg-head">BaseDexClassLoader.findClass(name)parent 委派失败后走到这里</div>
<ol class="dg-steps">
<li><span class="dg-num">01</span><div class="dg-text">sharedLibraryLoadersuses-library 共享库 loader 数组逐个 loader.loadClass()</div></li>
<li><span class="dg-num">02</span><div class="dg-text">pathList.findClass()for (Element e : dexElements)e.findClass → DexFile(native)</div></li>
<li><span class="dg-num">03</span><div class="dg-text">sharedLibraryLoadersAfterOEM 注入、排在 pathList 之后逐个 loader.loadClass()Element[0] 补丁dex热修复插入位Element[1] base.apkclasses.dexElement[2] split.apkfeature 分包</div></li>
<li><span class="dg-num">04</span><div class="dg-text">throw ClassNotFoundExceptionsuppressed 异常合并进 CNFE有共享库先查命中即 return（前置）全 miss</div></li>
</ol></div>

图 2 · BaseDexClassLoader.findClass 完整查找顺序：共享库（前）→ DexPathList 逐 Element → 共享库（后）→ 抛 CNFE；Element[0] 的"前置位"正是热修复注入点

### 4.3 addDexPath：运行期动态追加

DexPathList.java · 行 218-234

```java
public void addDexPath(String dexPath, File optimizedDirectory, boolean isTrusted) {
    final List<IOException> suppressedExceptionList = new ArrayList<>();
    final Element[] newElements = makeDexElements(splitDexPath(dexPath),
            optimizedDirectory, suppressedExceptionList, definingContext, isTrusted);
    if (newElements != null && newElements.length > 0) {
        dexElements = concat(Element.class, dexElements, newElements);  // 追加到尾部
    }
    ...
}
```

注意 `concat` 是**尾部追加**：官方 `addDexPath` 不具备热修复所需的"前置"语义。所以热修复要么反射拿到 `dexElements` 数组手工拼接后整体替换（System.arraycopy 实现 System.arraycopy 数组前置合并），要么直接构造新数组把补丁 Element 放下标 0。`InMemoryDexClassLoader` 走的是另一条路：`initByteBufferDexPath`（行 249-276）直接 `dexElements = new Element[]{ new Element(dex) }`，内存 dex 不落盘、无 odex 依赖。

### 4.4 Element 之下：DexFile → native 的最后一跳

`Element.findClass → DexFile.loadClassBinaryName` 之后进入 native 世界（`art/runtime/native/dalvik_system_DexFile.cc`），大致链路：

1. `DexFile` Java 层持有 `mCookie`（long），指向 native 层 `art::DexFile` 对象数组；
2. `loadClassBinaryName → defineClassNative`：把 "com.example.Foo" 转成 ART 内部描述符 "Lcom/example/Foo;"，在 dex 的 class_def 表里查找；
3. 命中后经 `ClassLinker::DefineClass` 完成 verify + link，`Class<?>` 对象以 `definingContext`（即 pathList 的宿主 ClassLoader）为 defining loader 注册进运行时——**类与 ClassLoader 的绑定关系在这一刻凝固**。

对插件化的推论既然类定义发生在 native 层且绑定 defining loader，任何"事后改归属"都做不到——要么提前注入（Element 流派），要么换 loader 加载（沙箱流派），要么改 native 层方法入口（hook 流派）。三层选择的分界线，就是这条 defineClassNative。

### 4.5 路径解析的小细节：splitDexPath 与 zipSeparator

```java
// DexPathList：dexPath 按 File.pathSeparator(':' ) 拆分（行 280 附近）
private static List<File> splitDexPath(String dexPath) {
    return splitPaths(dexPath, false);
}
// native 库路径里支持 "path.zip!/lib/arm64" 形态：
private static final String zipSeparator = "!/";   // makePathElements 行 502 按它 split
```

一个 dexPath 字符串（如 `base.apk:feature1.apk:feature2.apk`）拆出的每个文件各自对应一个 Element，顺序即优先级；而 `!` 语法只出现在 native 库路径里（apk 内 so 直读）。理解这两个分隔符，看 `dumpsys`/断点里的 classpath 就不再有密文感。

## 05 LoadedApk 的 ClassLoader 构建全链路

### 5.1 缓存与懒加载

LoadedApk.java · 行 1135-1146

```java
public ClassLoader getClassLoader() {
    ClassLoader ret = mClassLoader;
    if (ret != null) {
        return ret;              // 无锁快路径：整个 App 生命周期只建一次
    }
    synchronized (mLock) {
        if (mClassLoader == null) {
            createOrUpdateClassLoaderLocked(null /*addedPaths*/);
        }
        return mClassLoader;
    }
}

```

`mClassLoader` 是 LoadedApk 的成员字段（行 146），首次调用 `getClassLoader()`（通常发生在 handleBindApplication 创建 Application 时）才触发构建，之后整个进程复用同一实例——**插件化框架改它就是"接管全局类加载"**。

### 5.2 classpath 从哪来：makePaths

LoadedApk.java · 行 480-494、556-572

```java
public static void makePaths(ActivityThread activityThread, boolean isBundledApp,
        ApplicationInfo aInfo, List<String> outZipPaths, List<String> outLibPaths) {
    final String appDir = aInfo.sourceDir;      // /data/app/~~r4nd0m/pkg-x9k/base.apk
    final String libDir = aI
nfo.nativeLibraryDir; // /data/app/~~r4nd0m/pkg-x9k/lib/arm64
    outZipPaths.clear();
    outZipPaths.add(appDir);                    // ① base.apk 排第一
    if (aInfo.splitSourceDirs != null && !aInfo.requestsIsolatedSplitLoading()) {
        Collections.addAll(outZipPaths, aInfo.splitSourceDirs);  // ② 各 split apk
    }
    ...
    if (aInfo.primaryCpuAbi != null) {
        for (String apk : outZipPaths) {
            outLibPaths.add(apk + "!/lib/" + aInfo.primaryCpuAbi); // ③ apk 内 so 目录
        }
    }
}

```

main 分支上 `sourceDir` 形如 `/data/app/~~AbCd1234/com.example.app-XyZ5678/base.apk`：PM 安装时为每个包生成随机目录名与后缀，防路径猜测。这个字符串最终成为 PathClassLoader 的 `dexPath`。

### 5.3 三层产出：ApplicationLoaders → AppComponentFactory → mClassLoader

LoadedApk.java · 行 1042-1093（createOrUpdateClassLoaderLocked 主干）

```java
if (mActivityThread != null && !ActivityThread.isSystem()) {
    BaseDexClassLoader.setReporter(DexLoadReporter.getInstance()); // dex 加载上报，喂后台 dexopt
}

...
mDefaultClassLoader = ApplicationLoaders.getDefault()
        .getClassLoaderWithSharedLibraries(            // 真正 new PathClassLoader 的地方
            zip, mApplicationInfo.targetSdkVersion, isBundledApp, librarySearchPath,
            libraryPermittedPath, mBaseClassLoader,   // parent = BootClassLoader（经 getSystemClassLoader）
            mApplicationInfo.classLoaderName, sharedLibraries.first, ...);
mAppComponentFactory = createAppFactory(mApplicationInfo, mDefaultClassLoader);
...
if (mClassLoader == null) {
    mClassLoader = mAppComponentFactory.instantiateClassLoader(  // App 可自定义包装层
            mDefaultClassLoader, new ApplicationInfo(mApplicationInfo));
}

```

- **ApplicationLoaders**：进程级缓存表（按 zip 路径），保证同一 apk 不会重复建 CL；内部最终 `new PathClassLoader(zip, libSearchPath, parent)`，parent 链顶端是 BootClassLoader。
- **AppComponentFactory**（API 28+）：Manifest 里可声明工厂类接管 instantiateClassLoader/instantiateApplication，是官方留给 App 的"合法钩子"，部分插件框架用它替代反射。
- **DexLoadReporter** + `BaseDexClassLoader.reportClassLoaderChain()`：每次新建 BaseDexClassLoader 都会把 dex 路径 + 类加载器上下文（如 `PCL[];PCL[base.apk]`）上报 PMS，后台按此做针对性 dexopt——插件 dex 想享受 AOT 编译就走这条上报路。

### 5.4 split apks 的独立加载器：mSplitLoader

当 Manifest 里 `android:isolatedSplits="true"` 时，`makePaths` 不会把 splitSourceDirs 并入主 classpath（见行 492 的 `!aInfo.requestsIsolatedSplitLoading()` 分支），而是交给 `SplitClassLoader` 按 split 名字懒加载（行 669-729）：

LoadedApk.java · 行 669-696 附近

```java
// 主 CL 缓存在 mCachedClassLoaders[0]，各 split 各占一格
mCachedClassLoaders[0] = mClassLoader;
...
mCachedClassLoaders[splitIdx] = ApplicationLoaders.getDefault().getClassLoader(
        splitPath, ... /* parent */ mClassLoader, ...);   // split CL 的 parent 是主 CL
...
public ClassLoader getClassLoaderForSplit(String splitName) throws NameNotFoundException {
    if (mSplitLoader == null) return mClassLoader;   // 未开隔离：全部走主 CL
    return mSplitLoader.getClassLoaderForSplit(splitName);
}
```

这印证了委派树：split CL 与插件 CL 的形态几乎一样——都是"parent 指向宿主主 CL 的 BaseDexClassLoader"，官方 split 隔离机制就是插件化沙箱流派的"官方参照实现"。

## 06 so 库加载与 nativeLibraryDir

### 6.1 System.loadLibrary 的完整链路

1. `System.loadLibrary("foo")` → `Runtime.loadLibrary` → 用**调用方的 ClassLoader**（不是系统 CL！）调 `findLibrary("foo")`；
2. `BaseDexClassLoader.findLibrary` → `pathList.findLibrary`（DexPathList.java 行 590-602）：`System.mapLibraryName` 映射成 `libfoo.so`，遍历 `nativeLibraryPathElements`（`NativeLibraryElement[]`）找第一个存在的文件；
3. 返回绝对路径 → `Runtime natives` → `Linker`/`libdl_android` 按 `ldLibraryPath` 与 linker namespace 打开 so 并 dlopen。

DexPathList.java · 行 590-602

```java
public String findLibrary(String libraryName) {
    String fileName = System.mapLibraryName(libraryName);   // foo → libfoo.so
    for (NativeLibraryElement element : nativeLibraryPathElements) {
        String path = element.findNativeLibrary(fileName);
        if (path != null) {
            return path;        // 与 dexElements 同款：先到先得
        }
    }
    return null;
}

```

### 6.2 nativeLibraryDir 与 apk 内 so 的双重来源

`makePaths` 给 lib 路径塞了两类来源：安装时解压出来的 `nativeLibraryDir`（如 `/data/app/~~xx/pkg/lib/arm64`），以及 `base.apk!/lib/arm64`（直接从 apk 内读取，extractNativeLibs=false 时代的主路径）。`NativeLibraryElement` 支持 `zip + internal dir` 形态（`makePathElements` 行 496-516 里 `path.split(zipSeparator)` 处理 `!` 分隔），运行时惰性初始化。

### 6.3 反射注入插件 so 目录（so 版"热修复"）

```java
// 把插件解压后的 so 目录前置进宿主 CL 的 nativeLibraryPathElements（伪代码）
Object hostPathList = fPathList.get(context.getClassLoader());
Field fNative = hostPathList.getClass().getDeclaredField("nativeLibraryPathElements");
Object[] oldElems = (Object[]) fNative.get(hostPathList);
Object pluginElem = newNativeLibraryElement(pluginLibDir);  // 反射构造 NativeLibraryElement
Object[] merged = new Object[oldElems.length + 1];
merged[0] = pluginElem;                        // 前置：同 so 名先命中插件的
System.arraycopy(oldElems, 0, merged, 1, oldElems.length);
fNative.set(hostPathList, merged);
```

与 dex 注入同理，`findLibrary` 也是顺序先命中先返回。另注意 `libraryPermittedPath`（LoadedApk 行 925-942）：这是 linker namespace 的可访问目录白名单，SELinux 下插件 so 若放在 App 数据目录之外，即使 pathList 注入成功、dlopen 仍可能被 namespace 拒绝——报错形态是 `dlopen failed: library ... not accessible for the namespace`，属于比"找不到路径"更深一层的失败原因。

### 6.4 插件 so 的两条通路

- **反射追加**：往宿主 PathClassLoader 的 `pathList.nativeLibraryPathElements` 前置插件 so 目录的 NativeLibraryElement——等价于 dex 前置的 so 版。
- **官方 API**：`BaseDexClassLoader.addNativePath(Collection<String>)`（BaseDexClassLoader.java 行 299-301 → DexPathList.addNativePath 行 630-647，带去重）。@SystemApi，普通 App 拿不到，但原理一样：重建数组整体替换。

另一个高频坑`System.loadLibrary` 绑定**调用栈上的 ClassLoader**。插件的 so 若由宿主代码（宿主 CL）发起加载，宿主 CL 的 nativeLibraryPathElements 里没有插件 so 目录 → 直接 UnsatisfiedLinkError。解法：用插件 CL 去加载一个中间入口类，由它发起 loadLibrary；或把插件 so 路径注入宿主 CL。

## 07 插件化/热修复三大流派的地基

### 7.1 流派一：Dex Element 注入（热修复：QZone / Tinker / Amigo 系）

核心动作全部围绕第 04 章那行 `if (clazz != null) return clazz;`：

1. 反射 `PathClassLoader → pathList → dexElements`；
2. 用 `DexClassLoader`/内存 CL 加载补丁 dex，同样反射取它的 elements；
3. **拼新数组：补丁 element 放头部**，System.arraycopy 回写 `pathList.dexElements`；
4. 趁早执行（Application attachBaseContext 最前），确保业务类尚未被加载。

```java
// 伪代码：核心就这几行反射（Android 9+ 对BootClassLoader 反射受限，需 metadata 解除或免安装场景处理）
Field fPathList = ClassLoader.class.getDeclaredField("pathList"); // BaseDexClassLoader
Object hostPathList = fPathList.get(context.getClassLoader());
Field fElements = hostPathList.getClass().getDeclaredField("dexElements");
Element[] old = (Element[]) fElements.get(hostPathList);
Element[] patch = elementsOf(new DexClassLoader(patchApk, codeCacheDir, null, hostCL));
Element[] merged = concat(patch, old);        // 前置！顺序决定优先级
fElements.set(hostPathList, merged);

```

QZone 方案在同一思路下还要求**插入前置 Element 的同时处理 `dexElementsSuppressedExceptions`** ，并把补丁 so 一并塞进 nativeLibraryPathElements。Tinker 更彻底：全量合成新 dex 替换，规避 ART 下 mixed-mode 校验问题（旧版 ArtMethod 地址长度差异坑），但地基仍是同一数组。

Element 注入的三个工程细节①**合并要原子**：先在本地构造完整新数组再一次性赋值 `fElements.set(pathList, merged)`，不要边遍历边改（其他线程可能正在 findClass）；②**sharedLibraryLoaders 顺序**：若补丁 CL 的 parent 链上有能命中同名类的 loader，前置就白做——parent 检查发生在 findClass 之前（ClassLoader.java 行 631-632），所以补丁 CL 的 parent 应尽量"干净"；③**verify 时机**：BaseDexClassLoader 构造里的 `maybeRunBackgroundVerification` 会后台预验证，注入的补丁 dex 首次类验证开销要考虑启动抖动。

### 7.2 流派二：DexClassLoader 隔离（沙箱插件化：DroidPlugin / VirtualApk / Shadow 系）

不给宿主 CL 动刀，每个插件一个独立 `DexClassLoader`（parent 指向宿主 CL 以共享 framework 与宿主公共库）。代价是 **Class 隔离**：插件 Activity 之所以能被系统实例化，靠的是占坑 Activity 声明 + 反射 `dexClassLoader.loadClass("插件Activity")` 转发。同一公共库被插件 CL 与宿主 CL 各 define 一份的问题，靠 parent 委派让公共类一律由宿主先加载来规避——这就是插件 CL 的 parent 绝不能乱填 `null` 的原因。

### 7.3 流派三：native hook / 运行时替换（Sophix 旧行 / Epic / Whale）

不走 ClassLoader，直接在 ART 内部做文章：替换 `ArtMethod` 入口点、改 jni 函数指针、或 hook `DefineClass` 相关 native 函数把类加载请求重定向。优点是不受"类已加载"限制（可替换已加载类的方法体），缺点是强依赖 ART 内部结构（ArtMethod 字段布局随版本漂移），main 分支 + 新版 hidden API 管控下维护成本最高。
三派对比如下：

| 流派                | 动的环节                         | 能否修已加载类   | 主要风险                    |
|-------------------|------------------------------|-----------|-------------------------|
| Element 注入        | `DexPathList.dexElements` 顺序 | 否（缓存命中旧类） | 反射受限；ART 类校验/预编译干扰      |
| DexClassLoader 隔离 | 新增平级 CL + 组件代理               | 否         | 资源/四大组件需全面代理；多 CL 公共类重复 |
| native hook       | ArtMethod / 函数入口             | **是**     | ART 版本耦合；稳定性、审核合规       |

地基视角总结三大流派本质上是对同一条链的三种切割：改 `dexElements` 顺序（数据层）、换 ClassLoader 实例（对象层）、改 ART 方法表（执行层）。看懂 04/05 章的两段源码，任何插件化框架的 README 都能秒懂。

### 7.4 选型速断

- **只修 bug、不发版** → Element 注入（Tinker 类），改动面小、产物是 dex；接受"不能修已加载类"约束。
- **动态发功能 / 多业务独立迭代** → 沙箱插件化（Shadow 类），组件代理换可控性；接受工程改造量。
- **SDK 化产品、强稳定性兜底** → 字节码插桩（Robust 类）替代 native hook：不碰 ArtMethod 布局，兼容性最好，代价是包体积与接入成本。
- **新项目（API 28+）**：优先评估 `AppComponentFactory` + `InMemoryDexClassLoader` 的官方面组合，反射面最小。

## 08 面试问答（高频）

Q1 · 双亲委派为什么存在？能不能打破？

A：两个目的——①**类唯一性**：一个类只由委派链上最先命中它的 loader define，避免 `java.lang.String` 被自定义 dex 重复加载造成命名空间分裂与安全绕过；②**缓存/性能**：向上委派天然复用已加载类。能打破，但只能打破"下层先自己找"的顺序：`DelegateLastClassLoader`（先自己后 parent）、BaseDexClassLoader 的 sharedLibraryLoaders（parent 之后 pathList 之前插入额外查找）都是官方变形；热修复前置 dexElements 则是绕过 findClass 顺序的数据层"打破"。完全去掉委派（每个 CL 平行加载 java.*）做不到，BootClassLoader 的存在就是底线。

Q2 · Android 与 JVM 的类加载体系有什么差异？

A：①JVM 有 Bootstrap（C++ 实现、无 Java 对象）/Extension/Application 三层；Android 简化为 `BootClassLoader`（Java 类、parent=null）+ App CL（PathClassLoader）两层，没有 Extension 层；②JVM 加载 .class 字节码，Android 加载 dex（DexPathList/Element/DexFile 专有）；③Android 没有模块系统（源码注释 "Android-removed: The module system isn't supported yet"）；④resolve 语义不同：ART 恒 false、链接延迟到使用时；⑤Android 有 boot.art image 预加载与 Zygote 共享，"类何时加载"的观测行为与 JVM 不同。

Q3 · 为什么 DexClassLoader 不再特殊（API 26 后）？

A：看源码：它的构造器把 optimizedDirectory 直接传 `null`（deprecated 且无效果），与 PathClassLoader 传参一致，行为完全等价。历史上差异在于是否把 odex 写到 App 可写目录（加载未安装 dex 必需）；ART 改为统一交给系统 dex2oat 在 `app_*/* /odex` 等受控目录编译 + DexLoadReporter 上报后台优化后，该参数失去意义。判断"能否加载某 dex"的标准变成路径可读性 + SELinux + isTrusted，与用哪个类无关。

Q4 · 热修复为什么必须"前置"Element，addDexPath 不行吗？

A：`findClass` 按 `dexElements` 数组顺序先命中先返回（DexPathList.java 行 530-542），而 `addDexPath → concat` 是尾部追加（行 224）——同名类会先命中宿主旧版本。必须反射拼数组把补丁放 [0]。且要在目标类未被加载前完成，因为 `loadClass` 第一步 `findLoadedClass` 命中后直接返回，后续修改永不生效。

Q5 · BootClassLoader 如何保证单例与并发安全？

A：`volatile instance` + 双检锁：getInstance 无锁读快路径，miss 后进 `maybeCreateInstance()` 在 `synchronized(BootClassLoader.class)` 内二次判空创建；volatile 保证发布可见性与禁止重排。AOSP 额外做了 `@NeverInline` 抽方法，把锁竞争冷路径从热路径剥离。parent=null + 全进程唯一实例也意味着它永远不会被重复创建的合理需求。

Q6 · App 的 ClassLoader 是什么时候、由谁创建的？

A：`LoadedApk.getClassLoader()` 懒加载（双检锁 + mClassLoader 缓存），首次发生在 bindApplication 阶段。链路：LoadedApk.createOrUpdateClassLoaderLocked → makePaths 拼出 base.apk+splits 的 zip 串 → ApplicationLoaders.getClassLoaderWithSharedLibraries new 出 PathClassLoader（parent 为 BootClassLoader）→ AppComponentFactory.instantiateClassLoader 可再包装 → 赋给 mClassLoader。整个进程只建一次，插件化"偷梁换柱"改的就是这个字段。

Q7 · System.loadLibrary 找不到 so 时为什么报 UnsatisfiedLinkError，而不是 FileNotFound？

A：因为查找发生在 ClassLoader 层：`Runtime.loadLibrary` 用调用方 CL 的 `findLibrary` 遍历 nativeLibraryPathElements，找不到返回 null，Runtime 层直接抛 UnsatisfiedLinkError（"libfoo.so not found" 或 "dlopen failed"）。所以排查要打 `classLoader.findLibrary()` 的返回值、看 pathList 的 nativeLibraryDirectories，而不是去文件系统盲找。

Q8 · 同一个类被插件 CL 和宿主 CL 各加载一次会怎样？

A：产生两个独立 Class 对象（ART 按 loader+name 去重），`==`/`instanceof` 判 false，跨边界传参抛 ClassCastException。规避：公共类全部交 parent（宿主 CL）加载；插件间共享的接口下沉到宿主或 sharedLibraryLoaders；避免把宿主类打进插件包（Gradle provided/compileOnly 的插件化版实践）。

Q9 · Android 9 之后反射改 dexElements 为什么"变难"了？

A：hidden API 管控（meta-reflection 拦截 + NonSdkApiUsage 检测）把 `pathList`、`dexElements`、`Element.dexFile` 等列入浅灰/深灰名单，直接反射可能被拒或打 log。常见应对：①用 `setHiddenApiExemptions`（借助 meta-reflection 元反射豁免，如 FreeReflection 方案）；②改用官方面：`AppComponentFactory`、`ApplicationLoaders` @SystemApi（系统 App/模块可用）、InMemoryDexClassLoader 从源头接管；③字节码插桩流派（Robust/Sonic）完全不碰反射内建 API。注意 main 分支上 `@UnsupportedAppUsage` 标记越多，这条路越窄。

Q10 · 为什么热修复偏爱 InMemoryDexClassLoader / 内存 dex？

A：三点：①不落盘：补丁内容不经过 `/data/user/0/<pkg>/code_cache` 等明文路径，降低被竞品扫描和篡改的风险（也绕开部分厂商对"下载可执行文件"的风控）；②构造直接 `dexElements = new Element[]{ new Element(dex) }`（DexPathList.initByteBufferDexPath 行 249-276），无需 optimizedDirectory，天然规避 API 26 后的参数废弃问题；③与 Element 注入流派完全兼容：取出它的 elements 前置即可，与文件 dex 补丁同构。

## 09 调试与取证索引

### 9.1 命令行取证

| 命令                                                                   | 能看到什么                                                                                                                                                                     |
|----------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `adb shell pm path com.example.app`                                  | apk 真实安装路径（含 `/data/app/~~随机串/` 前缀），即 dexPath 的来源                                                                                                                         |
| `adb shell dumpsys package <pkg>`                                    | codePath / primaryCpuAbi / nativeLibraryDir / splits 等安装元数据；**不含运行时 classpath 字符串**，classpath 由 LoadedApk.makePaths 在 App 进程内拼出                                           |
| `adb shell cmd package compile -m speed --check-prof false -f <pkg>` | 手动触发 dexopt；配合 `cmd package compile --list <pkg>` 观察哪些 dex（含插件上报的）被编译                                                                                                     |
| `adb shell dumpsys package dexopt`                                   | DexLoadReporter 上报的 secondary dex / 插件 dex 的编译状态（BackgroundDexOpt 证据链）                                                                                                    |
| StrictMode / `debuggable` + Android Studio Profiler                  | 运行时用 `getClassLoader().toString()` 打印 `PathClassLoader[DexPathList[[file base.apk...],nativeLibraryDirectories=...]]`（BaseDexClassLoader.toString 行 441-443 直接吐 pathList） |

### 9.2 断点走读建议

- App 冷启动时在 `LoadedApk#createOrUpdateClassLoaderLocked` 与 `ApplicationLoaders#getClassLoaderWithSharedLibraries` 下断点，看 zip/librarySearchPath 的实际值；
- 第一次触发某个业务类加载时在 `DexPathList#findClass` 下条件断点 `name.equals("com.example.Foo")`，单步进 Element → DexFile.loadClassBinaryName → native；
- 在 `BaseDexClassLoader#addDexPath` / `DexPathList#addNativePath` 下断点可捕获运行期所有动态加载行为（自家插件框架 + 三方 SDK 全都会现形）。

### 9.3 常见报错 → 病灶对照表

| 报错/现象                                                                     | 病灶在链条的哪一环                                                              |
|---------------------------------------------------------------------------|------------------------------------------------------------------------|
| `ClassNotFoundException: Didn't find class ... on path: DexPathList[[]]`  | dexElements 为空：dexPath 拼错 / apk 无 classes.dex；看 makePaths 输出           |
| CNFE 的 **suppressed** 里有 `IOException`                                    | 某个 Element 打开失败：zip 损坏、权限、SELinux 拒读——读 suppressed 才见真因                |
| 补丁装了但 crash 仍是旧代码                                                         | 类已被 `findLoadedClass` 缓存，或补丁 Element 插在尾部没前置                           |
| `ClassCastException` / `instanceof == false`（同类名）                         | 双 ClassLoader 各 define 了一份：公共类被插件包重复携带，parent 链没接管                     |
| `UnsatisfiedLinkError: No implementation found` 或 so not found            | loadLibrary 走错了 ClassLoader：调用方 CL 的 nativeLibraryPathElements 无此目录    |
| `dlopen failed: not accessible for the namespace "classloader-namespace"` | 路径找到了但 linker namespace 白名单（libraryPermittedPath）不允许——so 挪进数据目录或 apk 内 |
| 反射 `pathList`/`dexElements` 报 `NoSuchFieldException` 或访问拒绝                | hidden API 管控命中：换元反射豁免、AppComponentFactory，或改插件流派                      |

### 9.4 编译产物侧：ART dump

- `cmd package compile -m speed-profile -f <pkg>`：按 profile 触发 AOT；`-m speed` 全量编译插件 dex 验证"能否被编译"；
- `pm dump <pkg> | grep -A5 "dexopt"` / `dumpsys package dexopt`：看 DexLoadReporter 上报的 secondary dex 是否进入后台编译队列；
- `oatdump --oat=<odex 路径>`（调试版系统/模拟器）：反出 odex 内的方法编译状态，确认插件类是否真被 AOT；
- App 内打印：`Log.d("CL", context.getClassLoader().toString())` 一行即可吐出 `DexPathList[[文件列表], nativeLibraryDirectories=...]`，比猜路径快。

### 9.5 源码坐标（2026-11 main 快照）

| 文件                                      | 关键行                           | 内容                                                  |
|-----------------------------------------|-------------------------------|-----------------------------------------------------|
| `ojluni/.../java/lang/ClassLoader.java` | 624                           | loadClass 双亲委派模板                                    |
| 同上                                      | 2681-2799                     | BootClassLoader 单例 / DCL / loadClass 覆写             |
| `dalvik/.../BaseDexClassLoader.java`    | 150-169 / 232-267             | 构造（pathList+共享库）/ findClass 三段查找                    |
| `dalvik/.../DexPathList.java`           | 166 / 368-426 / 530-542 / 653 | 构造 / makeDexElements / findClass 遍历 / Element 类     |
| `frameworks/base/.../LoadedApk.java`    | 480 / 923 / 1042 / 1135       | makePaths / classpath 拼装 / 建 CL / getClassLoader 缓存 |

## 10 一页速查

```text
┌─ 类加载请求 Class.forName / new ──────────────────────────────────────────┐
│ ClassLoader.loadClass(name, resolve=false)
│   ① findLoadedClass          // ART 已加载表：命中即回（热修复失效根因）
│   ② parent.loadClass         // 递归委派；parent==null → findBootstrapClassOrNull
│   ④ findClass                // BaseDexClassLoader 覆写：
│        sharedLibraryLoaders  //   uses-library，先于 pathList
│        pathList.findClass    //   for (Element e : dexElements) 先命中先回 ★
│        sharedLibraryLoadersAfter
│        → ClassNotFoundException（suppressed 合并）
└──────────────────────────────────────────────────────────────────────────┘

// 委派链（App 进程）
业务 CL / 插件 CL → PathClassLoader(base.apk+splits, by LoadedApk)
                 → BootClassLoader(单例, parent=null, framework.jar) → null

// DexPathList 双数组
dexElements              : Element{ DexFile, File path }   // 类 + 资源
nativeLibraryPathElements: NativeLibraryElement{ dir 或 zip!/lib/arm64 } // so
// 热修复 = 反射把补丁 Element 插到 dexElements[0]，趁早！
// so 插件化 = 同理动 nativeLibraryPathElements，且 loadLibrary 跟调用方 CL 走

// 家族
BootClassLoader        加载 framework，DCL 单例（volatile + @NeverInline 冷路径）
PathClassLoader ≡ DexClassLoader   // API 26 后 optimizedDirectory 已废弃传 null
InMemoryDexClassLoader // ByteBuffer dex 不落盘，dexElements 单元素直造
DelegateLastClassLoader // 先自己后 parent（WebView 系）

// LoadedApk
getClassLoader() 双检锁缓存 mClassLoader
makePaths: sourceDir(/data/app/~~rnd/pkg/base.apk) + splitSourceDirs + apk!/lib/<abi>
ApplicationLoaders(缓存) → new PathClassLoader → AppComponentFactory 可包装
```

带走三句话① 委派是顺序、数组也是顺序——谁在前谁说了算；② `findLoadedClass` 缓存是热修复时间窗存在的原因；③ 一切"地基"最终收敛到 `DexPathList` 的两个数组上。

### 10.1 延伸走读（下一册候选）

- `ApplicationLoaders`：进程级 ClassLoader 缓存表与 getClassLoader 多参重载；
- `art/runtime/class_linker.cc`：`DefineClass` 与 boot classpath 的类查找顺序；
- `libnativeloader`：linker namespace 创建、classloader-namespace 的 so 白名单实现；
- `dex2oat`：compiler filter 与 `DexLoadReporter` 触发的后台编译闭环。
{% endraw %}
