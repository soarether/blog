---
title: "C 语言速成与深入 // 写给熟悉 Java 的 Android 程序员"
date: 2026-12-23 08:00:00 +0800
layout: post
toc: true
description: "你已经会 Java —— 语法层面 C 对你几乎无障碍。真正的鸿沟在于：指针、手动内存管理、没有 JVM 的世界。"
categories: [CPP]
tags: [Knowledge, C, C++]
permalink: /kb/ccpp/c-tutorial-for-java-developers/
---
{% raw %}

# C 语言速成与深入 // 写给熟悉 Java 的 Android 程序员

你已经会 Java —— 语法层面 C 对你几乎无障碍。真正的鸿沟在于：**指针、手动内存管理、没有 JVM 的世界**。

这份教程用「Java 对照法」帮你快速上手，再带你深入内存模型与底层机制，并厘清 C 与 C++ 的边界。

## 01 为什么 Android 程序员要学 C

你其实每天都在和 C 打交道，只是被封装屏蔽了：

- **Android 系统本身**：Linux 内核、HAL、Art 虚拟机的底层、Bionic libc —— 全是 C/C++。
- **NDK / JNI**：性能敏感模块（音视频、图形、加密、游戏引擎）用 C/C++ 编写，通过 JNI 与 Java 层交互。学 C 是看懂 `native` 代码的前提。
- **读得懂源码**：AOSP、FFmpeg、OpenSSL、SQLite、Redis、Linux 内核 —— 世界上最伟大的开源项目大多是 C 写的。
- **理解 Java 的"黑盒"**：JVM 的 GC、对象头、栈帧、synchronized 的实现……不懂 C，你对 Java 的理解永远隔着一层玻璃。

**💡 学习策略**语法部分对你来说只需"翻译"，可以飞速略过；请把 80% 的精力放在第 4、5、10 章 —— 指针与内存，这才是 C 的灵魂，也是 Java 从未让你接触的世界。

## 02 三语言总览：一张表看懂 Java / C / C++

| 维度    | Java                    | C                             | C++                                           |
|-------|-------------------------|-------------------------------|-----------------------------------------------|
| 诞生    | 1995，Sun                | 1972，Bell 实验室（Ritchie）        | 1983，Bell 实验室（Stroustrup），原名 "C with Classes" |
| 定位    | 跨平台应用、企业开发、Android      | 贴近硬件的系统编程：内核、驱动、嵌入式           | C 的超集 + 抽象能力：游戏引擎、浏览器、数据库、高频交易                |
| 运行方式  | 编译为字节码，跑在 JVM 上         | 直接编译为机器码                      | 直接编译为机器码                                      |
| 内存管理  | GC 自动回收                 | 完全手动 `malloc / free`          | 手动 + `RAII` / 智能指针半自动                         |
| 范式    | 面向对象（一切皆对象*）            | 面向过程（过程式）                     | 多范式：过程 + OO + 泛型 + 函数式                        |
| 继承/多态 | class / interface，运行时多态 | ❌ 无（可用 struct + 函数指针模拟）       | ✅ 有，且有编译期多态（模板/重载）                            |
| 指针    | ❌ 屏蔽了（只有引用）             | ✅ 裸指针，可运算                     | ✅ 裸指针 + 引用 `&` + 智能指针                         |
| 字符串   | `String` 对象，不可变，Unicode | `char` 数组 + `'\0'` 结尾         | `std::string`（也有 C 风格字符串）                     |
| 数组边界  | 运行时检查，越界抛异常             | ❌ 不检查，越界 = 未定义行为              | ❌ 原生数组不检查（`.at()` 会检查）                        |
| 异常    | ✅ checked / unchecked   | ❌ 无（靠返回值/errno）               | ✅ 有但很多团队禁用                                    |
| 泛型    | ✅ 类型擦除式泛型               | ❌ 无（宏模拟）                      | ✅ 模板（编译期实例化，更强）                               |
| 编译产物  | .class / .dex 字节码       | .o → 可执行文件 / .so 静态动态库        | 同 C                                           |
| 典型用途  | Android App、后端服务        | Linux 内核、Redis、Git、SQLite、嵌入式 | Chrome、Unreal、TensorFlow、游戏/图形                |

**🔎 一句话记住三者关系** C 是"离机器最近的高级语言"，牺牲安全性换性能与控制力；C++ 在 C 之上构建了完整的抽象体系（类/模板/RAII），理念是"你不为你不用的东西付费"；Java 则把 C++ 里危险的部分（指针、手动内存、多重继承）全部砍掉或改造，用 VM 和 GC 换取安全与生产力。**C++ ≈ C + OOP + 泛型 + 更安全的资源管理**，但 C++ 不是 C 的简单升级 —— 现代 C++ 的写法和 C 差异很大。

## 03 快速上手：语法映射（30 分钟）

逐个对照，看完这节你就能读写简单的 C 了。

### 3.1 Hello World 与程序入口

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello");
    }
}
```

```c
#include <stdio.h>   // 类似 import，但是文本复制

int main(int argc, char *argv[]) {  // 程序从 main 开始，返回 int 表示退出码
    printf("Hello %d\n", 42);        // %d 占位符，\n 手动换行
    return 0;                         // 0 = 成功，非 0 = 出错（对应 $? / ERRORLEVEL）
}
```

**💡 差异速记**① 没有 class 包裹，函数直接写在文件顶层；② `printf` 用格式占位符（`%d` 整数、`%s` 字符串、`%f` 浮点、`%p` 指针、`%zu` size_t）；③ `main` 的返回值就是进程退出码；④ 语句末尾必须有分号，代码块同样用 `{}`。

### 3.2 变量与基本类型

```c
int     a = 10;            // 有符号整数（通常 4 字节，标准只保证 ≥16 位！）
long long b = 9000000000LL;  // 64 位，注意 LL 后缀
unsigned int u = 4000000000u; // 无符号：永远 ≥ 0，溢出会回绕（Java 没有无符号！）
float   f = 3.14f;          // 32 位浮点
double  d = 3.1415926;      // 64 位浮点
char    c = 'A';            // 1 字节！不是 Java 的 2 字节 char，存的是 ASCII 码
_Bool / bool ok = 1;         // C99 起（需 #include <stdbool.h>），本质是 0/1
size_t  n = sizeof(a);       // 无符号类型，专存大小/长度，用 %zu 打印
```

| 对比      | Java             | C                                                                            |
|---------|------------------|------------------------------------------------------------------------------|
| 类型宽度    | 严格固定：int 永远 32 位 | 标准只定"最小宽度"，实际依平台（查 `limits.h`；需要固定宽度用 `<stdint.h>` 的 `int32_t` / `uint64_t`） |
| 隐式转换    | 窄化需强转，否则编译错      | 大量**隐式窄化与提升**，静默截断！`int → char` 编译器可能只给警告                                    |
| char 语义 | UTF-16 码元，2 字节   | 就是一个小整数（1 字节），`'A' == 65`                                                    |
| 声明位置    | 随意               | C89 要求块首；C99 起随意（现代写法）                                                       |

### 3.3 控制流 —— 几乎一样，除了这些

```c
// if / else / while / do-while / for / switch 与 Java 语法一致
// 差异点：

for (int i = 0; i < n; i++) { ... }        // C99 起可在 for 内声明 ✅
// 没有 for-each！遍历靠下标或指针

switch (x) {
    case 1: ... break;      // 同 Java：忘写 break 会"贯穿"
    default: ...;
}

// C 没有 boolean 短路的区别 —— 但任何非零值都为"真"：
int *p = NULL;
if (p) { }          // 惯用法：等价于 p != NULL，Java 里不合法
while (*s) s++;     // 遍历到字符串结尾 '\0'（值为 0）为止
```

### 3.4 函数

**Java 方法 vs C 函数**

```c
public static int add(int a, int b) { return a + b; }
↓ 翻译成 C：
int add(int a, int b) { return a + b; }
// 没有 public/static/访问修饰符 —— C 没有"类"，可见性靠 static 关键字（另一层含义，见 3.6）

// ⚠️ C 的参数是"值传递"，且没有 Java 的"引用类型"兜底：
void trySwap(int a, int b) { int t = a; a = b; b = t; }  // 无效！只改了副本
// 想真交换必须传地址（第 4 章详解）：
void swap(int *a, int *b) { int t = *a; *a = *b; *b = t; }
// 调用：swap(&x, &y);

// 函数必须先声明后使用 —— 函数原型（类似接口方法签名）：
int add(int, int);   // 放在头文件 .h 里，实现在 .c 里
```

### 3.5 编译运行第一个程序

```bash

# 在 Linux / macOS / Android NDK 环境：

gcc hello.c -o hello      # 编译（-o 指定输出名）
./hello                   # 运行
gcc -Wall -Wextra -g hello.c -o hello   # 务必开警告！-g 带调试信息
gcc -std=c11 -O2 hello.c -o hello       # 指定标准 + 优化

# Windows 可装 MinGW-w64 / MSYS2，或直接用 WSL / 在线编译器

```

### 3.6 一个必须提前说清的坑：`static` 的三副面孔

```c
static int counter;            // ① 修饰全局变量：限定为本文件内可见（≈ Java 的包私有，但更强）
static void helper(void) {}   // ② 修饰函数：同样限定本文件内可见
void f(void) {
    static int count = 0;     // ③ 修饰局部变量：只初始化一次，函数多次调用间保值！
    count++;                    //    （≈ Java 的静态字段，但作用域仅限本函数）
}

```

## 04 核心鸿沟 ①：指针

Java 里你用过 `Object ref = new Object()` —— 那其实就是一个被阉割的指针：不能看它的值、不能加减、不能转换。C 把指针完全交给你。

### 4.1 什么是指针

**指针就是一个存"内存地址"的变量。**就这么多。

```c
int x = 42;
int *p = &x;      // p 存的是 x 的地址。& 取地址，* 声明指针

printf("%p\n", (void*)p);  // 打印地址，如 0x7ffee4c2a8
printf("%d\n", *p);         // 解引用：顺着地址找值 → 42
*p = 100;                    // 通过指针改 x → x 变成 100

int *q = NULL;   // 空指针 ≈ Java 的 null，解引用 = 崩溃（段错误）

```

```text
内存示意：
地址        内容
┌──────────────┬─────────┐
│ 0x1000       │   42    │ ← x
├──────────────┼─────────┤
│ 0x2000       │ 0x1000  │ ← p （存的值是 x 的地址）
└──────────────┴─────────┘
&x = 0x1000      p = 0x1000     *p = 42
```

### 4.2 指针与函数 —— Java 永远做不到的事

```c
// Java 里基本类型参数永远传值。C 里传指针 = 传"可写的引用"：
void increment(int *n) { (*n)++; }

int main(void) {
    int v = 5;
    increment(&v);          // v 变成 6 —— 传地址进去
}
```

```c
// 指针实现"输出参数"（≈ Java 里传一个可变容器进去装结果）：
// 返回值已占用（返回错误码），结果通过指针带出 —— 系统编程的惯用法
int parse_int(const char *s, int *out) {
    if (s == NULL || out == NULL) return -1;   // 防御性检查
    *out = atoi(s);
    return 0;                                  // 0 = 成功
}

```

### 4.3 指针与数组 —— 同一枚硬币的两面

```c
int arr[5] = {1,2,3,4,5};
int *p = arr;          // 数组名在表达式中"退化"为首元素地址！arr ≡ &arr[0]

*p;      // 1   （等价 arr[0]）
*(p+2);  // 3   （等价 arr[2]）
p[2];    // 3   （下标语法对指针同样有效：p[i] ≡ *(p+i)）
p++;     // 指针移动！按 sizeof(int)=4 字节前进 —— 这是指针运算，Java 引用做不了

// 遍历数组的 C 惯用法：
for (int *q = arr; q < arr + 5; q++)
    printf("%d ", *q);
```

**⚠️ 数组 ≠ 指针（重要）** `sizeof(arr)` 是整个数组的字节数（20），而 `sizeof(p)` 永远是 8（64 位指针大小）。数组作为**函数参数**时会退化为指针 —— 所以 `void f(int arr[])` 里拿不到数组长度，**长度必须作为额外参数传入**。这是 C API 遍地都是 `(buf, len)` 成对参数的原因。

### 4.4 二级指针与动态二维结构

```c
// 指针的指针：常见于"要修改指针本身"的场合
void allocate(int **pp) {
    *pp = malloc(sizeof(int) * 10);   // 通过二级指针让调用方的指针指向新内存
}
int *data = NULL;
allocate(&data);   // 类比 Java：传一个 List 进去，方法内部往里 add
```

### 4.5 Java 引用 vs C 指针 对照表

| 能力               | Java 引用                  | C 指针                                |
|------------------|--------------------------|-------------------------------------|
| 指向对象             | ✅                        | ✅（还可以指向栈变量、函数、任意内存）                 |
| 查看地址值            | ❌（`hashCode()` 不是地址）     | ✅ `printf("%p", p)`                 |
| 算术运算（p++）        | ❌                        | ✅                                   |
| 类型转换（int*→char*） | ❌                        | ✅ 强转即可（危险但常用，如序列化/网络字节序）            |
| 指向局部变量并返回        | ❌ 想都别想                   | ❌ 同样禁止！返回悬垂指针 = 未定义行为               |
| GC 兜底            | ✅ 悬垂引用不存在                | ❌ free 后原指针就是悬垂指针（dangling pointer） |
| 空安全              | NullPointerException，可捕获 | 解引用 NULL → SIGSEGV 段错误，进程直接死        |

## 05 核心鸿沟 ②：手动内存管理

Java 的世界： `new` 出来，GC 拖走。
C 的世界： 你 `malloc`，你 `free`。**忘了 free = 内存泄漏，free 了还用 = 悬垂指针**，没有 GC 替你收拾。

### 5.1 两个世界：栈与堆

```c
int demo(void) {
    int a = 10;              // 栈：函数返回自动销毁，快，容量小（默认约 1~8MB）
    int arr[100];            // 栈数组：大小需编译期确定

    int *p = malloc(100 * sizeof(int));  // 堆：手动申请，函数返回后依然存活
    if (p == NULL) return -1;            // malloc 可能失败，必须检查！（≈ Java 的 OutOfMemoryError）

    free(p);                 // 用完必须还。free 之后 p 仍是旧地址（悬垂指针），置空是好习惯
    p = NULL;
    return 0;
}   // a 和 arr 在这里自动消亡；堆上的内存不会 —— 忘了 free 就泄漏
```

|         | 栈（Stack）       | 堆（Heap）                                  |
|---------|----------------|------------------------------------------|
| 分配方式    | 自动（进函数分配，返回销毁） | 手动 `malloc / calloc / realloc`，`free` 释放 |
| 速度      | 极快（挪动栈指针）      | 较慢（查找空闲块、可能系统调用）                         |
| 大小      | 小（线程默认 1MB 左右） | 大（受物理内存限制）                               |
| 生命周期    | 函数作用域          | 从 malloc 到 free，跨函数存活                    |
| Java 对应 | 局部变量、方法栈帧      | `new` 出来的对象（但由 GC 回收）                    |

### 5.2 malloc 全家桶

```c
#include <stdlib.h>

int *p1 = malloc(10 * sizeof(*p1));  // 申请未初始化内存（内容是垃圾值！）
int *p2 = calloc(10, sizeof(*p2));   // 申请并清零（≈ Java 数组默认 0）
p2 = realloc(p2, 20 * sizeof(*p2));  // 扩容（可能搬家，旧内容自动拷贝）
free(p1); free(p2);

// 习惯写法：sizeof(*p) 而不是 sizeof(int) —— 改类型时不易漏改
// ⚠️ malloc 的参数是"字节数"，不是元素个数！10 * sizeof(int) ≠ malloc(10)
```

### 5.3 四大经典内存错误（面试和线上事故双料冠军）

```c
// ① 内存泄漏：申请了没释放
void leak(void) { malloc(100); }              // 指针丢了，内存永远还不回去

// ② 悬垂指针（use-after-free）：释放后继续用
int *p = malloc(sizeof(int));
free(p);
*p = 1;                                        // 💥 未定义行为：可能崩溃、可能"看起来正常"

// ③ 重复释放（double free）
free(p); free(p);                              // 💥 堆结构被破坏，glibc 直接 abort

// ④ 缓冲区溢出：写越界
char buf[8];
strcpy(buf, "0123456789abcdef");               // 💥 覆盖栈上相邻数据 —— 经典安全漏洞来源
```

**⚠️ 和 Java 最大的心智差异** Java 里数组越界抛 `ArrayIndexOutOfBoundsException`，你 catch 了改 bug 就行。C 里越界读写是**未定义行为**：可能静默破坏其他变量、可能被攻击者利用、可能测试时正常上线后爆炸。**UB 的后果不受语言标准约束** —— 编译器甚至可以假设"它不会发生"从而优化掉你的检查代码。防御方法：开 `-Wall -Wextra`，用 `valgrind`、`AddressSanitizer (-fsanitize=address)` 检测。

**💡 谁负责 free？所有权约定** C 没有 GC，所以 API 文档必须写清"内存所有权"。惯例：谁 malloc 谁 free；函数返回堆内存时文档注明 *"caller must free"*（调用方负责释放）。读 JNI 代码时你会经常看到这套约定。

## 06 字符串与数组：没有 String 和 ArrayList 的日子

### 6.1 C 字符串的本质

```c
char s1[] = "hello";        // 栈上数组，6 字节：'h' 'e' 'l' 'l' 'o' '\0'，可修改
char *s2 = "hello";         // 指向只读常量区（.rodata），修改 = 💥 段错误
char *s3 = malloc(6);       // 堆上，可修改，用完 free

strlen(s1);                  // 5 —— 数 '\0' 之前的字符数，O(n)！没有 .length 字段
strcmp(s1, s2);              // ⚠️ 比较 s1 == s2 比的是地址！内容比较用 strcmp：0 为相等
strcpy(dst, src);            // 拷贝（含 '\0'）—— ⚠️ 不检查目标大小，溢出源头
strncpy(dst, src, n);        // 更安全（注意：可能不补 '\0'，需手动 dst[n-1]=0）
strcat(dst, src);            // 拼接；strncat 更安全
snprintf(dst, sizeof(dst), "%s-%d", s, 42);  // ✅ 格式化拼接，推荐，自动截断
```

| 操作         | Java                            | C                                                                  |
|------------|---------------------------------|--------------------------------------------------------------------|
| 创建         | `String s = "hi";` 不可变对象        | `char s[] = "hi";` 就是字节数组                                          |
| 长度         | `s.length()` O(1)               | `strlen(s)` O(n)，扫到 '\0' 为止                                        |
| 比较         | `s1.equals(s2)`                 | `strcmp(s1,s2) == 0`（== 比地址）                                       |
| 拼接         | `s1 + s2`（编译器优化成 StringBuilder） | `strcat` / `snprintf`，需自备足够大的目标缓冲区                                 |
| 中文/Unicode | 原生 Unicode                      | char 是单字节 —— 中文需 UTF-8 多字节或宽字符 `wchar_t`（新手建议：把 char* 当"字节数组"理解即可） |
| 可变性        | 不可变（线程安全友好）                     | 完全可变 —— 也因此更容易越界                                                   |

### 6.2 没有 ArrayList / HashMap 怎么活？

```c
// 动态数组：自己用 realloc 实现"扩容" —— 这就是 ArrayList 的底层原理
typedef struct {
    int *data;      // 堆上数组
    size_t len;     // 当前元素个数（≈ size）
    size_t cap;     // 容量（≈ ArrayList 内部的 capacity）
} IntList;

int push(IntList *l, int v) {
    if (l->len == l->cap) {                          // 满了
        size_t nc = l->cap ? l->cap * 2 : 8;        // 2 倍扩容，和 ArrayList 一样
        int *nd = realloc(l->data, nc * sizeof(int));
        if (!nd) return -1;
        l->data = nd; l->cap = nc;
    }
    l->data[l->len++] = v;
    return 0;
}

```

**💡 领悟时刻**你在 Java 里天天用的 `ArrayList`、`StringBuilder`、`HashMap`，在 C 里没有标准库版本 —— 要么手写（面试常考），要么用第三方库。**理解了这个 push 函数，你就理解了 ArrayList 扩容的全部真相。**

## 07 struct、头文件与编译链接模型

### 7.1 struct：C 的"贫民版 class"

```c
struct Point {
    int x;
    int y;
};                              // ⚠️ 定义 struct 结束的分号不能少！

struct Point p1 = {1, 2};       // 使用时必须带 struct 关键字（不像 Java）

typedef struct {                // typedef 起别名后就不必写 struct 了 —— 主流写法
    size_t len;
    char name[32];
} Person;

Person p = { .len = 3, .name = "tom" };  // 指定初始化器（C99），≈ 命名参数

p.len;           // 结构体变量用 . 访问，同 Java
Person *pp = &p;
pp->len;         // ⭐ 指针访问用 ->（等价 (*pp).len）—— C 高频符号，必须形成肌肉记忆

printf("%zu\n", sizeof(Person));  // 可能是 40 而不是 36 —— 内存对齐！见第 10 章
```

**🔎 struct vs class 本质区别** C 的 struct 只是"数据的打包"，**没有方法、没有构造函数、没有继承、没有访问控制**。所有成员默认公开。行为要靠"接收 struct 指针的函数"来附加： `void person_greet(Person *p)` —— 这就是 C 的"方法"写法。C++ 的 class 才把数据和函数绑在一起。

### 7.2 头文件 .h 与源文件 .c —— C 的模块系统

**person.h —— 对外接口（≈ Java 的 interface + public 签名）**

```c
#ifndef PERSON_H          // 头文件保护（include guard），防止重复包含
#define PERSON_H

typedef struct { int x; } Person;   // 类型定义放头文件
Person *person_create(const char *name);       // 函数原型（声明）
void person_destroy(Person *p);

#endif
```

**person.c —— 实现（≈ Java 的实现类）**

```c
#include "person.h"       // 引自己的头文件（"" 先找当前目录，<> 找系统目录）
#include <stdlib.h>
#include <string.h>

Person *person_create(const char *name) {
    Person *p = malloc(sizeof(Person));   // ≈ Java 的 new，但没人帮你 GC
    if (!p) return NULL;               // 申请失败要检查
    p->x = 0;                              // 初始化字段
    return p;                               // 返回堆内存，文档注明 caller must free
}
void person_destroy(Person *p) { free(p); }  // ≈ finalize()，但必须显式调用

```

**main.c —— 使用**

```c
#include "person.h"
int main(void) {
    Person *p = person_create("tom");
    person_destroy(p);
}
```

**编译与链接 —— 没有 Maven/Gradle 的世界**

```bash
gcc -c person.c -o person.o    # 编译：.c → .o 目标文件（只检查自己的声明）
gcc -c main.c -o main.o
gcc main.o person.o -o app     # 链接：把 .o 拼成可执行文件，解析函数地址

# 一步到位也行：gcc main.c person.c -o app

# 多文件管理用 Makefile / CMake（≈ C 世界的构建工具）

```

**💡 与 Java 的根本差异**Java 编译器自动扫描 classpath 找到所有类。C 编译器**每次只看当前文件 + 它 include 的头文件** —— 所以函数必须先声明（原型）后使用；链接期才把名字对应到地址。这就是为什么头文件里放声明、.c 里放实现。链接错误 `undefined reference` ≈ Java 的 `ClassNotFoundException`。

## 08 预处理器与宏

编译前先跑一个"文本替换器"，这是 Java 完全没有的概念。

```c
#include <stdio.h>     // 把 stdio.h 的内容原文粘贴到此处
#define MAX_USERS 100       // 宏常量：纯文本替换，无类型（Java 的 final int 有类型检查）
#define SQUARE(x) ((x)*(x))  // 宏"函数"：也是文本替换！

// ⚠️ 宏的经典陷阱 —— 它不做任何计算，只做替换：
int a = SQUARE(1+2);    // 展开为 ((1+2)*(1+2)) = 9 ✓（因为加了括号）
// 如果定义成 #define SQUARE(x) x*x，上面会展开成 1+2*1+2 = 5 💥
int i = 3;
int b = SQUARE(i++);     // 展开 ((i++)*(i++)) —— i 被加两次，UB！

// 条件编译 —— 跨平台 / 调试开关的标配（Android NDK 里随处可见）：
#ifdef DEBUG
    printf("debug info\n");
#endif

#if defined(__ANDROID__)
    // Android 平台专属代码
#elif defined(_WIN32)
    // Windows 专属
#endif
```

**💡 现代建议**能用 `const` / `enum` / `static inline` 函数替代的，就别用宏 —— 宏没有类型、没有作用域、调试时不可见。Java 程序员的直觉（常量要类型安全）在这里同样适用。

## 09 函数指针：C 里的"多态"

C 没有 interface 和 lambda，但可以把**函数的地址**存进变量传来传去 —— 回调、策略模式、事件系统全靠它。

```c
typedef int (*Comparator)(const void *a, const void *b);  // 定义函数指针类型
// 读法：指向 "接收两个 const void*、返回 int" 的函数的指针

int cmp_int(const void *a, const void *b) {
    int x = *(const int*)a, y = *(const int*)b;   // void* 万能指针 → 强转回真实类型
    return (x > y) - (x < y);                      // 负/0/正，和 Java Comparator 一致
}

int arr[5] = {5,3,1,4,2};
qsort(arr, 5, sizeof(int), cmp_int);   // 标准库排序：传入比较函数 —— 就是 Java 的 list.sort(comparator)!
// 或者显式写 &cmp_int，两者等价（函数名本身就是地址）
```

```c
// 结构体 + 函数指针 = 手工实现"面向对象"（Linux 内核的标准玩法）：
typedef struct {
    void (*open)(void);          // "接口方法"
    void (*close)(void);
    int  (*read)(char *buf, int len);
} DeviceOps;

// 不同的"实现类"提供不同的 ops 实例 —— 这就是 C 的多态。
// Java: interface Device { void open(); }  →  C: struct 里放函数指针

```

## 10 深入：内存布局与未定义行为

### 10.1 程序的内存布局 —— 面试高频，理解 UB 的钥匙

```text
高地址
┌─────────────────────────┐
│  栈 Stack  ↓ 向下增长     │ ← 局部变量、函数参数、返回地址
│         ...              │
│  （中间是空洞）            │
│         ...              │
│  堆 Heap   ↑ 向上增长     │ ← malloc/free 的地盘
├─────────────────────────┤
│  BSS 段                  │ ← 未初始化的全局/static 变量（自动清零）
├─────────────────────────┤
│  数据段 Data              │ ← 已初始化的全局/static 变量
├─────────────────────────┤
│  代码段 Text（只读）       │ ← 机器码；字符串字面量也常放旁边的 .rodata
└─────────────────────────┘
低地址
```

```c
int g_init = 1;         // Data 段
int g_zero;              // BSS 段（自动为 0，所以全局变量不初始化也能用）
static int s = 2;        // Data 段，仅本文件可见

int main(void) {
    int local = 3;                       // 栈
    static int local_s = 4;              // Data 段！（static 局部变量不在栈上）
    int *heap = malloc(4);               // 堆；指针变量本身在栈上
    char *lit = "hello";                 // lit 在栈上，"hello" 在 .rodata（只读！）
}
```

### 10.2 结构体内存对齐

```c
struct {
    char  c;      // 1 字节
                  // ← 编译器偷偷塞 3 字节填充（padding）
    int   i;      // 4 字节（要求 4 字节对齐）
    char  d;      // 1 字节
                  // ← 填充 3 字节（结构体总大小需为最大对齐值的倍数）
} S;              // sizeof(S) == 12，不是 6！

// 调整成员顺序可以省内存（数据库/网络协议/嵌入式必知）：
struct { int i; char c; char d; } S2;   // sizeof == 8，省了 4 字节
```

### 10.3 未定义行为（UB）清单 —— C 与 Java 安全感的分界线

| 操作                  | Java 的表现            | C 的表现                 |
|---------------------|---------------------|-----------------------|
| 数组越界                | 抛异常                 | UB：可能读到/写坏任何内存        |
| 解引用 null            | NPE，可捕获             | UB：通常段错误，也可能"正常跑"     |
| 有符号整数溢出             | 确定地回绕               | **UB**！编译器可利用它做激进优化   |
| 解引用悬垂指针             | 不存在（GC 保证）          | UB                    |
| 移位超过位宽（1<<32） | 确定结果                | UB                    |
| 除零（整数）              | ArithmeticException | UB（硬件层面通常是 SIGFPE 崩溃） |

**⚠️ "能跑 ≠ 正确"**UB 不等于"会崩"，它等于"标准不保证任何结果"。同样的代码，-O0 下正常、-O2 下崩溃、换个编译器结果不同 —— 都是 UB 的正常表现。写 C 要养成"先证明没有 UB，再谈功能"的习惯。工具：`gcc -fsanitize=address,undefined`、`valgrind`、`clang-tidy`。

## 11 C++ 是什么：在 C 之上加了什么

一句话：**C++ = C + 类与 OOP + 引用 + 模板（泛型）+ 异常 + 命名空间 + STL + RAII 资源管理**。理念是"抽象不付出运行时代价"。以下是与 C 的关键差异，也是你从 C 跨到 C++ 的路线图。

| 能力        | C                            | C++                                                                 | Java 对照                      |
|-----------|------------------------------|---------------------------------------------------------------------|------------------------------|
| 类与方法      | struct 只放数据，函数游离在外           | `class` 把数据+方法+访问控制（public/private）打包                               | 同 C++，但 Java 一切皆对象           |
| 构造/析构     | 手写 create/destroy 函数         | 编译器自动调用的构造/析构函数                                                     | 只有构造器；析构靠 GC + finalize（不可靠） |
| RAII ★    | 无                            | 资源生命周期绑定对象生命周期：栈对象离开作用域自动析构 → **内存/锁/文件自动释放**                       | try-with-resources 是它的弱化版    |
| 引用 `int&` | 只有指针                         | 别名语义，语法上像值传递、语义上是引用（不能为空、不能改指向）                                     | ≈ Java 引用的安全性 + C 指针的传递语义    |
| 函数重载      | ❌ 同名函数冲突                     | ✅ 按参数类型重载                                                           | ✅                            |
| 继承与虚函数    | ❌（函数指针模拟）                    | ✅ `virtual` 运行时多态，vtable 机制                                         | ✅ 默认就是虚方法（C++ 恰好相反，默认非虚）     |
| 模板（泛型）    | ❌                            | ✅ 编译期实例化，零开销，能力远超 Java 泛型                                           | 类型擦除泛型，运行时无类型信息              |
| 标准库       | 只有 libc：stdio/stdlib/string… | STL：`vector / map / unordered_map / string / algorithm`             | JDK 集合框架（STL ≈ java.util）    |
| 内存管理      | malloc/free                  | `new/delete`，但现代 C++ 用 `unique_ptr / shared_ptr`（智能指针 = 无 GC 的自动回收） | GC                           |
| 字符串       | `char*`                      | `std::string`（可变、自动管理、有 length）                                     | `String`（不可变）                |
| 空指针       | `NULL`                       | `nullptr`（类型安全）                                                     | `null`                       |
| 命名空间      | 前缀约定（如 `sqlite3_`）           | `namespace`                                                         | `package`                    |
| 异常        | ❌                            | ✅ `throw/try/catch`（不少团队禁用）                                         | ✅（且泛用）                       |

**同一段代码的三种写法 —— 感受差异**

```cpp
// ── C：手动一切 ──
Person *p = malloc(sizeof(Person));
person_init(p, "tom");
/* ... 使用 ... */
person_destroy(p);            // 忘了就泄漏

// ── C++：RAII 自动一切 ──
#include <string>
class Person {
    std::string name_;                       // 成员对象自己管理内存
public:
    Person(std::string name) : name_(std::move(name)) {}   // 构造函数
    // 不需要析构函数 —— string 自己会清理自己
    const std::string& name() const { return name_; }
};

Person p("tom");              // 栈对象，离开作用域自动析构 —— 没有 new 就没有 delete

// ── 现代 C++（C++11 起）：堆对象也自动 ──
#include <memory>
auto p2 = std::make_unique<Person>("jerry");  // unique_ptr 独占所有权
// 出作用域自动 delete —— 智能指针 ≈ 编译期插入了 "free"，零 GC 停顿
```

**🔎 C 和 C++ 该先学哪个？** 建议：**先学 C**。理由：① C 是子集，语法必学；② 指针、内存、编译链接这些底层功夫只有 C 会逼你练扎实；③ 学完 C 再上 C++，你会真正理解 `vector` 底下就是 realloc 扩容的数组、`unique_ptr` 就是对 free 的 RAII 包装 —— 而不是只会调 API。Android 领域尤其如此：JNI 层、NDK 生态里 C 和 C++ 混用是常态。

## 12 Java vs C++：两个 OOP 世界的对比

| 主题     | Java                    | C++                                             |
|--------|-------------------------|-------------------------------------------------|
| 对象默认在哪 | 永远在堆上（`new`），变量只是引用     | `Person p(...)` 在栈上；`new Person(...)` 才在堆上且返回指针 |
| 虚方法    | 默认虚（都可被重写）              | 默认非虚，**显式写 `virtual`** 才有多态 —— 忘写 = 静态绑定，经典坑    |
| 多重继承   | ❌ 只能多实现接口               | ✅ 多继承类（钻石问题需虚继承解决 —— 所以 Java 砍了它）               |
| 泛型实现   | 类型擦除，运行时全是 Object       | 每个实例化生成独立代码，零装箱开销                               |
| 值语义    | 基本类型有值语义，对象全是引用语义       | 对象默认值语义（赋值即拷贝）—— 最大的思维转变                        |
| 资源释放   | GC + try-with-resources | RAII + 智能指针，确定性释放（离开作用域立刻执行）                    |
| 运算符    | 不能重载                    | 可重载（`+`、`[]`、`()` 都能自定义）                        |
| 编译速度   | 快（增量编译友好）               | 慢（模板实例化、头文件展开），C++20 才有模块                       |
| 运行时    | 需要 JVM，反射丰富             | 无运行时（概念上），反射很弱，更贴近硬件                            |

## 13 实战路线图与练习

### 13.1 四周学习路线（针对你的 Java 背景）

| 阶段    | 目标           | 材料                                                                                          |
|-------|--------------|---------------------------------------------------------------------------------------------|
| 第 1 周 | 语法翻译 + 工具链   | 本文第 3、7、8 章；用 gcc 编译多文件项目，写一个 Makefile                                                      |
| 第 2 周 | 指针与内存（重点）    | 本文第 4、5、6 章；手写动态数组、链表、字符串库                                                                  |
| 第 3 周 | 工程与调试        | gdb 基本操作、valgrind / ASan 查泄漏、读 [简化版项目源码](https://github.com/kiritaiju/build-your-own-redis) |
| 第 4 周 | JNI / NDK 实战 | 把一个纯计算函数用 NDK 实现，Java 层通过 `native` 调用；理解 `JNIEnv` 就是函数表（函数指针！）                              |

### 13.2 经典练习题（由易到难）

```text
1. 实现自己的 strlen / strcpy / strcmp（不用 string.h）—— 深刻理解 '\0' 与指针遍历
2. 实现动态数组（int 版 + void* 泛型版）—— 理解 realloc 扩容与所有权
3. 实现单向链表：插入/删除/反转/判环 —— 全指针操作，C 面试第一题
4. 用 struct + 函数指针实现一个简单的"动物说话"多态示例
5. 读一个真实项目：Redis 的 sds 字符串（约 500 行）—— 工业级 C 字符串设计
6. NDK：写一个 native 方法，把 Java 传来的 byte[] 处理后返回 —— 走通 JNI 全流程
```

### 13.3 工具与资源

- **编译器**：GCC / Clang（NDK 用 Clang）；Windows 推荐 WSL 或 MSYS2
- **查标准库**：[cppreference (C)](https://en.cppreference.com/w/c) —— C/C++ 的"官方 Javadoc"
- **书**：《C 程序设计语言》（K&R，薄而经典）、《C 和指针》、《C 专家编程》、《C Prime Plus》（入门厚书）
- **深入内存**：《深入理解计算机系统》（CSAPP）第 2、3、9 章 —— 学完你对 JVM 的理解也会上一个台阶
- **调试**：gdb / lldb；内存检测 valgrind、AddressSanitizer；Android 上用 NDK 的 ASan
- **风格**：Google C Style Guide；宏名全大写；指针声明贴变量（`int *p`）

**🎯 最后一句忠告** 从 Java 到 C，语法一周能"会"，指针与内存的心智模型需要刻意练习才能"懂"。每写一行涉及指针/内存的代码，都默念三问：**这块内存在哪个区？谁负责释放？这个指针还有效吗？**—— 三问过关，你就真正入门 C 了。
{% endraw %}
