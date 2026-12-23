---
title: "cpp-for-java-android.h"
date: 2026-12-23 08:01:00 +0800
layout: post
toc: true
description: "C++ 快速上手与深入"
categories: [CPP]
tags: [Knowledge, C, C++]
permalink: /kb/ccpp/cpp-for-java-android/
---
{% raw %}
C++ 快速上手与深入
写给熟悉 Java 的 Android 程序员（详细版）
每节先看骨架速览，点「查看详细讲解」展开深度内容：原理剖析、逐行注释、内存图、常见坑与自测题。右上角可一键展开全部。
1 周
能读写日常 C++ 代码（第 1~4 节）
1 月
掌握 RAII / STL / 模板常用写法（第 5~10 节）
3 月
理解移动语义，独立写 NDK 模块（第 11~14 节）
00写在前面
作为 Android 程序员，你其实已经接触过很多 C++ 的「下游产物」：JNI 是它的边界，NDK 是它的工具链，系统底层都是它写的。学 C++ 时你最大的资产是 OO 思维和语法直觉；最大的风险是 用 Java 的直觉去预测 C++ 的行为 —— 因为 C++ 的核心是「值语义 + 手动/确定性资源管理」，而 Java 是「引用语义 + GC」。
💡 核心心法学 C++ 时反复问自己三个问题：① 这个对象在栈上还是堆上？② 这行代码发生了拷贝还是引用？③ 这个资源（内存/句柄/锁）由谁、在什么时候释放？想清楚这三件事，C++ 就懂了 80%。

查看详细讲解▼
为什么 Android 程序员学 C++ 特别值
NDK 性能层：音视频（FFmpeg）、图形（OpenGL/Vulkan）、AI 推理（NCNN/TNN/PyTorch Mobile）全是 C++。会 C++ 意味着你能直接读懂并改动这些库。
跨平台复用：核心算法用 C++ 写一次，Android/iOS/桌面三端编译复用 —— 大厂音视频团队的标准做法。
读懂系统：ART 虚拟机本身、Linux 内核接口、Binder 驱动都是 C/C++。懂 C++ 后看 AOSP 源码不再发怵。
反哺 Java 功底：理解了内存布局、虚函数表，你对 JVM 的对象头、方法表、GC 分代的理解也会上一个台阶。
两个世界的哲学差异（贯穿全教程的主线）

Java 世界: C++ 世界: ┌─────────────────┐ ┌─────────────────┐ │ 你写的代码 │ │ 你写的代码 │ ├─────────────────┤ ├─────────────────┤ │ 字节码 │ │ 机器码（直接跑）│ ├─────────────────┤ ├─────────────────┤ │ JVM: │ │ 操作系统: │ │ · 解释/JIT │ │ · 加载执行 │ │ · GC 帮你管内存 │ │ · 内存自己管 │ │ · 异常帮你兜底 │ │ · 错了=未定义行为│ └─────────────────┘ └─────────────────┘ 自由换来的代价：性能上限、启动速度、确定性
C++ 的设计哲学是 「不为你不用的东西付费」（zero-overhead） 和 「你写的代码就是机器干的事」（no hidden machinery）。GC、动态分发、装箱，这些 Java 里「免费」的东西，C++ 里都要你明确选择、明确付费。这既是负担也是力量：你能精确控制每一次内存分配、每一次虚调用。
环境搭建（三条路任选）
零安装起步：打开 godbolt.org（Compiler Explorer），左边写代码右边看汇编，还能直接跑。适合前两周。
本地工具链：Windows 装 MSYS2/Visual Studio（社区版免费）或 WSL + g++；编译命令 g++ -std=c++20 -Wall -Wextra main.cpp -o main && ./main。-Wall -Wextra 一定要加，能提前抓住大量错误。
Android Studio + NDK：新建项目选「Native C++」模板，直接在真实工程里练，第 14 节会用到。
自测：「不为你不用的东西付费」是什么意思？举一个 Java 里「付了费」而 C++ 里「默认不付」的例子。 看答案例：虚函数调用。Java 里所有非 private 实例方法默认动态分发（查方法表）；C++ 里方法默认静态绑定，只有标了 virtual 才走虚表。再如 GC：Java 所有堆对象都要 GC 扫描，C++ 栈对象零开销、堆对象由你选管理方式。

01心智模型总览 ★入门
先建立全局差异地图，后面每节展开：
| 维度 | Java | C++ |
|---|---|---|
| 运行模型 | 编译成字节码，JVM 解释/JIT 执行 | 直接编译为机器码，静态链接/动态链接 |
| 内存管理 | GC 自动回收 | 手动 new/delete，现代 C++ 用 RAII + 智能指针自动管理 |
| 对象默认语义 | 变量永远是引用（除基本类型） | 变量是对象本身（值语义），引用/指针要显式声明 |
| 继承 | 单继承 + 多接口 | 多继承（还可以虚继承），接口=纯虚类 |
| 泛型 | 类型擦除，运行时才知道 | 模板，编译期实例化，零开销 |
| 空安全 | 可能 NPE（Kotlin 解决了） | 解引用空指针 = 未定义行为（UB），无异常抛出 |
| 资源释放时机 | 不确定（GC 决定） | 确定：离开作用域立刻析构 |
| 运算符 | 不能重载，String 用 + | 几乎全部可重载 |
| 字符串 | String 不可变，Unicode | std::string 可变字节序列，编码靠自己管 |
| 编译单元 | 一个 .java 文件即一个类 | 头文件(.h)声明 + 源文件(.cpp)定义，需处理链接 |
⚠️ 最大陷阱Java 中 Object a = b; 之后改 a 会影响 b（同一引用）。C++ 中 auto a = b; 是完整拷贝了一份，改 a 不影响 b。这一条理解错了，后面处处别扭。

查看详细讲解▼
逐行拆解：同一个操作在两边的真实执行过程
// Java: List<Integer> a = b; 1. a 是一个引用变量（64位指针） 2. a 指向和 b 相同的堆上 ArrayList 对象 3. 引用计数+1（GC 可达性分析） 4. 时间复杂度 O(1)，永远 O(1) // C++: auto a = b; // b 是 vector 1. 在栈上给 a 划出一块 sizeof(vector) 的空间 （3 个指针大小：数据头指针 + size + capacity） 2. 调用 vector 的【拷贝构造函数】 3. 拷贝构造函数内部 new 一块新内存 4. 把 b 的全部元素逐个拷贝过去 5. 时间复杂度 O(n)，n 是元素个数！
这就是为什么 C++ 代码里到处是 const& —— 传参、循环变量、返回值都想方设法避免第 3~5 步。Java 里你从没操心过这个，因为传递的永远是引用。

什么是「未定义行为」（UB）—— C++ 与 Java 最大的思维差异
Java 里你犯错，JVM 会用明确定义的方式告诉你：抛 NullPointerException、ArrayIndexOutOfBoundsException。C++ 里很多错误（越界、空指针解引用、有符号整数溢出、释放后再使用）是「未定义行为」——标准不规定结果，编译器可以假设它不发生。后果三种：
① 当场崩溃（你运气好）；
② 静默破坏内存中无关的数据，几分钟后在毫无关系的地方崩溃（最难查）；
③ 被编译器优化掉，发布版和调试版行为不同。
🚨 工程对策开发期开启工具兜底：ASan（AddressSanitizer，NDK 支持 -fsanitize=address）、UBSan、调试期断言 assert()。这些相当于给 C++ 装上「可选的越界检查」，上线时关闭零开销。IDE 的 clangd 静态分析也能在写代码时就标出大部分 UB。
C++ 程序的内存布局（背下来，后面全靠它）
高地址 ┌──────────────┐ │ 栈 Stack │ ← 局部变量、函数参数 │ ↓ │ 自动管理，函数返回即失效 │ (向下长) │ │ ↑ │ │ (向上长) │ │ 堆 Heap │ ← new/malloc 分配 ├──────────────┤ 你/智能指针管理 │ 全局/静态区 │ ← 全局变量、static 变量 ├──────────────┤ 程序启动构造，退出销毁 │ 只读数据段 │ ← 字符串字面量 "hello" ├──────────────┤ │ 代码段 .text│ ← 函数的机器指令 低地址 └──────────────┘
Java 程序员注意：栈上的对象是 C++ 独有福利 —— 分配就是移动栈指针（一条指令），析构也是。这也是 C++ 快的一大来源。
全局/static 变量的初始化顺序在不同编译单元间不确定 —— 「static initialization order fiasco」，后面讲单例时会给安全写法。

版本常识
C++11/14/17/20/23 是现代 C++ 的分界线。学就学 C++17 起步（NDK 完整支持）：结构化绑定、std::optional、if constexpr、文件系统库都是 17 的。C++20 加了 concepts、ranges、std::format（NDK 对 20 支持视版本）。看到 auto、智能指针、lambda 都随处可见的代码，就是 C++11 之后的现代代码；满屏裸指针、自己写 delete 的多是老代码，要能识别并迁移。
自测：函数里 int a[100]; 和 auto v = std::vector<int>(100); 数据分别存在哪？谁负责释放？ 看答案数组 a 在栈上，函数返回自动失效，无需释放；vector 对象本身在栈上，但它管理的 100 个 int 的内存在堆上，vector 析构函数自动释放。两者都不需要你手动 free —— 这就是 RAII 的日常形态。

02基础语法对照 ★入门
2.1 Hello World 与 main 函数
Java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello");
    }
}
// 文件名必须叫 Main.java

C++
#include <iostream>   // 类似 import，但是文本包含

int main() {          // 程序入口，全局唯一
    std::cout << "Hello" << std::endl;
    return 0;         // 0 = 成功
}
// 文件名随意：main.cpp


查看详细讲解▼
逐行拆解 C++ 版
#include <iostream>：预处理指令，把 iostream 头文件内容原样复制粘贴到这里（Java 的 import 只是个别名机制，不复制任何东西）。<> 找系统目录，"" 先找当前目录（自己的头文件用引号）。
std::cout：标准输出流对象。<< 是被重载的「流插入」运算符，可以链式调用。std:: 是命名空间前缀 ≈ 包名。
std::endl = 输出 '\n' + 强制刷新缓冲区。循环里高频输出时用 '\n' 更快（不刷缓冲）。
main 的返回值是进程退出码，return 0 表示成功 —— 和 Android 里 Activity 的 result code 无关，这是给操作系统/脚本看的。

输入：Java 的 Scanner vs C++ 的 cin
Java
Scanner sc = new Scanner(System.in);
int n = sc.nextInt();
String s = sc.next();
String line = sc.nextLine();

C++
#include <iostream>
#include <string>
int n;
std::string s;
std::cin >> n >> s;          // 按空白分隔读取
std::getline(std::cin, s);   // 读一整行
// 混用时注意：>> 会把换行留在缓冲区，
// 需 cin.ignore() 再 getline


编译并运行（本地练手最短路径）
$ g++ -std=c++20 -Wall -Wextra -g main.cpp -o main # │ │ │ │ # │ │ │ └ 输出可执行文件名 # │ │ └ 生成调试信息（gdb/lldb 用） # │ └ 开全部警告：初学者必开！ # └ 使用 C++20 标准 $ ./main Hello
常用调试打印（你将用得最多的代码）
C++
#include <iostream>

int x = 42;
std::cout << "x=" << x << '\n';                 // ≈ System.out.println
printf("x=%d, pi=%.2f\n", x, 3.14159);          // C 风格格式化，也常见
std::cerr << "错误信息\n";                       // ≈ System.err
// 调试技巧：__LINE__、__func__ 是编译器提供的宏
std::cout << "[" << __func__ << ":" << __LINE__ << "] here\n";

自测：std::endl 和 '\n' 有什么区别？循环打印 100 万行该用哪个？ 看答案endl 多做一次 flush（把缓冲区立刻写到屏幕/文件），系统调用代价大。循环里用 '\n'，让缓冲区攒满自动刷，可快数倍到数十倍。

2.2 变量、常量与类型推导
Java
int x = 42;
final int MAX = 100;
var list = new ArrayList<String>();  // Java 10+

// 没有 unsigned 类型！

C++
int x = 42;
const int MAX = 100;
constexpr int N = 1 << 10;  // 编译期常量
auto list = std::vector<std::string>{};  // 类型推导 ≈ var

unsigned int u = 4000000000u;  // 有 unsigned！
// 陷阱：unsigned 永远 >= 0
for (unsigned i = n - 1; i >= 0; --i) // 死循环！



查看详细讲解▼
const / constexpr / #define 三兄弟
|  | 含义 | Java 最近似物 |
|---|---|---|
| const int x | 运行期不可改（初始值可以是运行期算出来的） | final |
| constexpr int x | 编译期就能算出，可用于数组长度、模板参数 | static final 编译期常量 |
| #define MAX 100 | 预处理文本替换，无类型无作用域（老代码遗产） | 无（C++ 里基本淘汰） |
规则：能用 constexpr 用 constexpr，其次 const，永远别新写 #define 常量。
auto 推导规则（比 Java var 更强的点）
C++
auto i = 42;              // int
auto d = 42.0;            // double
auto s = "hello";         // ⚠️ const char*，不是 string！
auto s2 = std::string("hello");  // 这才是 string

auto v = std::vector<int>{1,2,3};   // vector<int>，完整类型
auto& ref = v;            // 推导为引用（var 做不到）
const auto& cref = v;     // 只读引用

auto p = std::make_unique<int>(5);  // unique_ptr<int>
// auto 总会初始化，不存在"未初始化的 auto"

注意 auto s = "hello" 这个坑：字符串字面量是 const char*（指向只读段的指针），不是对象。写惯 Kotlin/Java 后容易顺手写错。

unsigned 陷阱完整展开
C++
std::vector<int> v;   // 空
// for (int i = 0; i < v.size() - 1; ++i)
// 💥 v.size() 是 size_t（unsigned）。
// v.size()-1 = 0-1 下溢 = 18446744073709551615，
// 条件永远成立 → 越界 UB！

// ✅ 正确姿势 1：范围 for
for (int x : v) { ... }
// ✅ 正确姿势 2：size_t 同类型比较
for (std::size_t i = 0; i + 1 < v.size(); ++i) { ... }
// ✅ 正确姿势 3：先转有符号
for (int i = 0; i < static_cast<int>(v.size()) - 1; ++i) { ... }

另一坑：unsigned 与 int 混合运算时 int 被悄悄转成 unsigned，-1 < 1u 结果是 false！编译警告 -Wsign-compare 会提醒。团队规范常直接禁用 unsigned 做数量语义（Google C++ 规范如此），只用它做位运算。

强制类型转换：C++ 四种（比 Java 的 (T) 严谨）
C++
double d = 3.9;
int i = static_cast<int>(d);        // 3，≈ (int)d，常规转换
Base* b = new Derived();
Derived* dp = dynamic_cast<Derived*>(b);  // 多态向下转型，失败返回 nullptr
                                       // ≈ (Derived) x + instanceof 检查合体
const int* cp = &i;
int* mp = const_cast<int*>(cp);     // 去掉 const（危险，少用）
long addr = reinterpret_cast<long>(cp); // 指针↔整数，根本不该常用
// C 风格 (int)d 仍然合法但被团队规范普遍禁止——
// 因为它分不清该用哪种 cast，容易掩盖错误

自测：为什么 for (unsigned i = 5; i >= 0; --i) 是死循环？ 看答案i 减到 0 时条件成立执行循环体，然后 --i 下溢变成最大值（如 4294967295），永远 >= 0，因为 unsigned 不可能小于 0。正确写法是 for (int i = 5; i >= 0; --i) 或倒序范围算法。

2.3 基本类型宽度：C++ 不保证跨平台一致！
Java 的 int 永远是 32 位。C++ 只保证 char ≤ short ≤ int ≤ long ≤ long long，具体宽度由平台决定。所以现代 C++ 代码大量使用定宽类型：
C++
#include <cstdint>

int8_t   a;  // 精确 8 位有符号  ≈ Java byte
int16_t  b;  // 精确 16 位      ≈ Java short
int32_t  c;  // 精确 32 位      ≈ Java int
int64_t  d;  // 精确 64 位      ≈ Java long
uint32_t e;  // 无符号 32 位    // Java 没有

float  f;  // 32 位 IEEE754  ≈ Java float
double g;  // 64 位 IEEE754  ≈ Java double
bool   h;  // 注意：接收 int 时 0 为 false，非 0 为 true

查看详细讲解▼
类型宽度差异带来的经典事故
在 64 位 Linux 上 long 是 64 位，在 Windows 上是 32 位。如果代码里用 long 存时间戳或文件大小，Windows 版就悄悄溢出。这也是 Android NDK 交叉编译时经常爆出的诡异 bug 来源：同一份代码，Linux 服务器好好的，NDK 编出来就错。
序列化/网络协议/文件格式：必须用 int32_t/int64_t 等定宽类型。
与 Java/JNI 交互：jint=32位、jlong=64位，分别对应 Java 的 int/long。
整数提升：小于 int 的类型参与运算时先提升为 int，int8_t a=200; a+a; 结果是 400 不是溢出 —— 因为先变 int 算的。

字符类型差异（Java 程序员最容易懵的点）
| C++ 类型 | 宽度 | Java 对应 | 说明 |
|---|---|---|---|
| char | 1 字节 | byte（不是 char！） | Java 的 char 是 2 字节 UTF-16 |
| wchar_t | 平台相关 | — | Windows 宽字符，跨平台慎用 |
| char8_t/char16_t/char32_t | 1/2/4 字节 | — | C++20 起明确 UTF 编码类型 |
⚠️ 心智转换看到 C++ 的 char，脑子里要翻译成 Java 的 byte。C++ 里 'A' 是一个 1 字节整数 65，可以参与算术运算（'A' + 1 == 'B'）。

字面量后缀与进制
C++
auto a = 42;        // int
auto b = 42u;       // unsigned
auto c = 42L;       // long
auto d = 42LL;      // long long
auto e = 42ULL;     // unsigned long long
auto f = 3.14f;     // float（没有 f 是 double！）
auto g = 0xFF;      // 十六进制 255
auto h = 0b1010;    // 二进制 10（C++14）
auto i = 1'000'000; // 数字分隔符（C++14），只是可读性
auto s = "text"s;   // std::string 字面量（using namespace std::string_literals）

枚举：C++11 的 enum class 建议替代老 enum
Java
enum Color { RED, GREEN }

C++
enum class Color { Red, Green };
Color c = Color::Red;     // 必须 Color:: 限定
// int n = c;             // ❌ 不允许隐式转 int（更安全）
int n = static_cast<int>(c);  // 显式才行

enum Legacy { L_RED, L_GREEN };  // 老写法：
// 会把 L_RED 暴露在外层作用域，
// 且能隐式变 int —— 尽量别用


自测：在 64 位 Android（ARM64）上，int、long、long long、指针 各是多少位？ 看答案int=32，long=64，long long=64，指针=64。注意 Android/Linux 的 long 是 64 位而 Windows 是 32 位 —— 这就是必须用 int64_t 的原因。

2.4 控制流：几乎一样，多了几个好东西
Java
for (Item it : items) { ... }

switch (day) {
    case MON -> log("一");
    default -> log("?");
}

// goto 不存在

C++
for (Item& it : items) { ... }   // & 表示引用，避免拷贝

switch (day) {          // C++17 前没有箭头语法
    case MON: log("一"); break;   // 忘 break 会贯穿！
    default:  log("?");
}

goto exist_in_cpp;      // 存在，但别用


查看详细讲解▼
范围 for 的三种写法与取舍（面试和 review 高频）
C++
std::vector<std::string> v{"a", "b"};

for (auto s : v)          { }  // ① 每轮拷贝一个 string（分配内存！）
for (auto& s : v)         { }  // ② 引用，可修改元素，零拷贝
for (const auto& s : v)   { }  // ③ 只读引用，零拷贝 ← 90% 场景的最优解

// 记忆：容器里装"重"对象（string/自定义类）→ ③
//      要修改元素                          → ②
//      容器是 vector<int> 等小类型         → ① 无所谓
// ⚠️ 不要在范围 for 中 push_back/erase 修改容器本身 → 迭代器失效 UB


if 的小本领（Java 16 之前没有的）
C++
// ① 初始化语句（C++17）：变量作用域被限制在 if 内 ≈ Kotlin 的 let
if (auto it = m.find("key"); it != m.end()) {
    use(it->second);       // it 只在这可见，不污染外层
}
// ② if constexpr：编译期分支（模板元编程用，第 7 节细讲）

while / do-while / break / continue
与 Java 完全一致。一个差异：Java 有 break outer; 带标签跳出多层，C++ 没有，得用标志位、函数 return 或 goto。
switch 的贯穿（fallthrough）
C++
switch (level) {
    case 1:
    case 2:            // 故意贯穿：1 和 2 走同一分支（合法惯用法）
        easy();
        break;         // ★ 每个 case 结尾必须 break，否则继续执行下面的 case！
    case 3:
        hard();
        [[fallthrough]];  // C++17：显式声明"我就是要贯穿"，消除警告
    case 4:
        finish();
        break;
}

自测：写一个函数，统计 vector 里大于 100 的元素个数，要求不发生任何元素拷贝。 看答案int n = 0; for (const auto& x : v) if (x > 100) ++n; return n;（养成 const auto& 习惯对自定义类型免疫）。进阶：return std::count_if(v.begin(), v.end(), [](int x){ return x > 100; });

03类型系统与值语义 ★入门（最重要的一节）
3.1 一个例子看懂值语义 vs 引用语义
Java：全是引用
class Player {
    int hp = 100;
}

Player a = new Player();
Player b = a;        // b 和 a 指向同一对象
b.hp = 50;
System.out.println(a.hp);  // 50 ！

C++：默认是值拷贝
struct Player { int hp = 100; };

Player a;
Player b = a;        // 完整拷贝了一个新 Player
b.hp = 50;
std::cout << a.hp;   // 100，a 没变

Player& c = a;       // 显式要引用才共享
c.hp = 50;
std::cout << a.hp;   // 50



查看详细讲解▼
内存视角：两个世界各自的画法
Java: C++ (auto b = a): 栈/局部变量区 栈 ┌───────┐ ┌───────┐ │ a ────┼──┐ │ a │ hp=100 └───────┘ │ 堆 ├───────┤ ┌───────┐ │ ┌─────────┐ │ b │ hp=100 ← 独立副本 │ b ────┼──┼→ │hp = 100 │ └───────┘ └───────┘ │ └─────────┘ 两份数据，改 b 不影响 a └── 同一个对象，改 b 就是改 a
struct 和 class：几乎一样的两个关键字
C++ 里 struct 和 class 唯一区别是默认访问级别（struct 默认 public，class 默认 private）。惯用法：纯数据聚合（POD，像 Java 的 record/数据类）用 struct，有行为封装的用 class。
C++：struct 聚合初始化 ≈ Java record
struct Point { int x; int y; };       // 没写构造函数 → 聚合
Point p{3, 4};                        // ≈ record Point(int x, int y)
auto [x, y] = p;                      // 结构化绑定拆开用
// C++20 还能给 struct 加默认比较：
// bool operator==(const Point&) const = default;

值语义的深层好处（为什么 C++ 社区推崇它）
无需防御性拷贝：拿到值就是你的，没人能从背后改它 —— 天然线程安全，没有「aliasing bug」。
作用域即生命周期：对象死活跟着花括号走，不需要 GC 追踪可达性。
代价：大对象拷贝昂贵。解法不是改回引用语义，而是「移动语义」（第 11 节）+ 按引用传参 —— 拷贝的时刻由你显式选择。

Java 心智校准表（本节核心）
| 你脑中的 Java | C++ 对应物 |
|---|---|
| Player p（引用） | Player* p / Player& r / std::unique_ptr<Player> p |
| p = null | p = nullptr（指针） |
| new Player() | make_unique<Player>()（现代）或 new Player()（裸） |
| 方法默认虚 | 必须写 virtual |
| equals() | 重载 operator== |
| 浅拷贝 clone() | 默认就是逐成员拷贝（注意指针成员！第 5 节） |
自测：void addScore(Player p) { p.hp += 10; } 调用 addScore(hero); 后 hero.hp 变了吗？怎么改才能变？ 看答案没变 —— p 是拷贝。改成 void addScore(Player& p) 才会修改原对象。这对应 Java 的默认行为，也是 Java 程序员最常漏写的 &。

3.2 函数传参：这是 Java 程序员最容易翻车的地方
C++ 四种传参方式（Java 只有第一种）
void byValue(std::string s);            // 拷贝一份进去，改它不影响原对象（≈ Java）
void byRef(std::string& s);             // 引用，可修改原对象
void byConstRef(const std::string& s);  // 只读引用：不拷贝也不许改 ← 日常首选
void byPointer(std::string* s);         // 传地址，可空，调用方写 f(&str)

// 惯例总结：
// 小对象(int/double)      → 传值
// 大对象只读              → const T&   （≈ Java 默认行为 + 防修改保证）
// 要修改原对象            → T&
// 可能"没有对象"          → 指针或 std::optional

查看详细讲解▼
为什么「只读」也偏爱 const T& 而不是传值
传 std::string（内容 100 字节）： 传值 byValue(s): 调用方栈帧 ──拷贝100字节──→ 被调方栈帧（还可能触发堆分配） 成本：O(n) 拷贝 + 可能 malloc 传 const 引用 byConstRef(s): 被调方栈帧里只是一个 8 字节地址 成本：O(1)，且编译器保证你改不了 int/double 等小类型反而传值更快： 传引用 = 一次间接寻址，比直接传 4/8 字节寄存器值慢
这就是签名里的「行话」：const std::string& name 出现在接口里，老手一眼读出「我会读它，不拷贝、不修改」。现代补充：若函数内部要存一份拷贝（如 setter），C++11 后流行「传值 + move 进成员」（第 11 节讲为什么）。

输出参数的三代演进
C++
// 第一代：指针出参（C 遗产，最难看）
bool parse(const std::string& s, int* out);
int v; ok = parse(s, &v);

// 第二代：引用出参（好一点，但看不出调用处会被改）
bool parse(const std::string& s, int& out);

// 第三代（现代首选）：直接返回
std::optional<int> parse(const std::string& s);
std::pair<bool, int> parse2(const std::string& s);
auto [ok, v] = parse2(s);     // 结构化绑定接住

// 规则：能返回就返回，出参是最后手段

默认参数与重载
Java：只能重载
void log(String msg) { log(msg, Level.INFO); }
void log(String msg, Level lv) { ... }

C++：默认参数直接给
void log(const std::string& msg,
         Level lv = Level::Info);

log("hi");          // 用默认值
log("hi", Level::Warn);
// 重载也支持，但注意：
// 默认参数 + 重载可能产生二义性编译错误


自测：三个签名 f(std::vector<int> v)、f(const std::vector<int>& v)、f(std::vector<int>&& v) 分别适合什么调用场景？ 看答案① 调用方不在乎拷贝、或函数要保留一份私有拷贝（配合 move）；② 只读访问大容器的通用选择；③ 接收「临时对象/明确不要了的对象」，偷它的堆内存零拷贝（移动语义，第 11 节）。

3.3 多返回值与 optional
Java
// 只能包装类或记录类
record Result(int code, String msg) {}

Optional<User> find(String id) { ... }

C++
#include <optional>
#include <tuple>

std::pair<int, std::string> parse();  // 双返回值
auto [code, msg] = parse();           // 结构化绑定拆包

std::optional<User> find(std::string id);
if (auto u = find("42")) {    // 像 Kotlin 的 ?.
    use(u->name);             // u 内部就是 User
}



查看详细讲解▼
std::optional 完整用法（对应 Java Optional 但更轻）
C++
std::optional<int> findUserAge(int id) {
    if (id < 0) return std::nullopt;  // "没有值" ≈ Optional.empty()
    return 25;                         // 隐式构造
}

auto age = findUserAge(7);
if (age.has_value())   use(*age);     // 解引用取值
if (age)               use(age.value());
int fallback = age.value_or(0);       // ≈ orElse(0)

// C++17 惯用法：if 带初始化，作用域最小化
if (auto age = findUserAge(7)) {
    use(*age);        // 只在 if 内可见
}
// ⚠️ *age 在没有值时是 UB！不像 Java 抛
// NoSuchElementException —— 先判断再解

与 Java Optional 的差异：Java Optional 建议只做返回类型、禁止当字段/参数；C++ 的 optional 也一样用作返回值，但它没有堆分配（值内联存储 + 一个 bool），比 Java 装箱便宜得多。

结构化绑定（C++17）的各种姿势
C++
std::map<std::string, int> ages{{"tom", 18}, {"jerry", 20}};

for (const auto& [name, age] : ages)   // 直接拆 map 的 pair！
    std::cout << name << ":" << age << '\n';
// 对比 Java: for (var e : map.entrySet()) e.getKey() ... 繁琐

auto [it, ok] = ages.insert({"bob", 22});  // 拆返回的 pair
std::tie(a, b, c) = f();                   // C++17 前的老写法

自测：写一个函数 divide(int a, int b)，b 为 0 时表示"失败"，返回商和余数。 看答案std::optional<std::pair<int,int>> divide(int a, int b) { if (b == 0) return std::nullopt; return std::pair{a / b, a % b}; } 调用：if (auto r = divide(17, 5)) { auto [q, m] = *r; }

04指针、引用与内存 ★★进阶
Java 把指针藏起来了；C++ 把它摆上台面，因为你必须亲自决定每个对象活在哪、活多久。
4.1 栈 vs 堆：两种创建对象的方式
Java：对象永远在堆上
Player p = new Player();  // 堆分配
                          // p 是引用，GC 兜底
// 数组也是堆
int[] arr = new int[100];

C++：你来选
Player p;                 // 栈上！作用域结束自动析构
Player* q = new Player(); // 堆上，必须手动 delete
delete q;                 // 忘了 = 内存泄漏

auto arr = std::array<int, 100>{};  // 栈
std::vector<int> v(100);            // 堆，自动管理



查看详细讲解▼
栈分配 vs 堆分配的真实成本
栈分配: Player p; sub rsp, N ← 就是移动栈指针，1 条指令 构造函数跑一下 函数返回: add rsp, N + 析构 ≈ 几个纳秒，永不失败（除非栈溢出，默认约 1~8MB） 堆分配: auto p = new Player(); 调用内存分配器找空闲块（锁/链表/池…） 可能触发系统调用 brk/mmap 向 OS 要内存 用完必须记得 delete，否则泄漏 ≈ 几十到几百纳秒，可能因内存不足抛 bad_alloc
结论：栈分配快 10~100 倍。高性能 C++ 的第一优化思路常是「减少堆分配」（对象池、内存池、栈容器 std::array、SSO）。Java 因为对象都在堆，做不到这一点 —— 这也是为什么热点路径用 NDK。
栈对象的生命周期规则（必须刻进 DNA）
C++
Player* makePlayer() {
    Player p;            // 栈对象
    return &p;           // 💥 UB！函数返回 p 已销毁，
}                        // 返回了"悬垂指针"（≈ Java 里不可能出现的 bug）

Player& makePlayer2() {
    Player p;
    return p;            // 💥 同样 UB：返回局部对象的引用
}   // 编译器会警告 -Wreturn-local-addr，看到警告必须处理！

// ✅ 正确姿势：
Player makePlayer3() { Player p; return p; }  // 返回值，编译器会优化（RVO）
auto p = std::make_unique<Player>();          // 要逃逸就上堆 + 智能指针

为什么 Java 程序员反而容易写出栈返回 bug
Java 里 return new Player() 返回的是引用，对象在堆上活得好好的。C++ 的直觉必须是：对象的生命周期由它的"家"（栈帧/堆/成员/全局）决定，与变量名无关。拿到一个指针/引用时，永远先问：「它指向的对象的家在哪？会不会比我先死？」—— 这个问题叫生命周期分析，是 C++ 代码 review 的核心关注点。

自测：下面代码有什么问题？
std::string& greeting() {
    std::string s = "hi";
    return s;
}

看答案返回局部栈对象的引用，函数返回后 s 销毁，调用方拿到悬垂引用，使用即 UB。应返回值 std::string greeting()（有 RVO 零拷贝）。
4.2 指针三件套：地址、解引用、空指针
C++
int x = 10;
int* p = &x;      // p 存的是 x 的地址
int  v = *p;      // 解引用：顺着地址取值，v = 10
*p = 20;          // 通过指针修改 x，x 变成 20

p = nullptr;      // ≈ Java 的 null
// *p;            // 💥 解引用空指针 = 未定义行为(UB)！
                  // 不像 Java 抛 NullPointerException，
                  // 可能崩溃、可能静默写坏内存、可能"看起来正常"

int& r = x;       // 引用：x 的别名，语法上像 Java 变量
r = 30;           // x 变成 30，不需要 *
// 引用不能为"空"、必须初始化、不能改绑 —— 比指针安全


查看详细讲解▼
指针的内存图解
int x = 10; int* p = &x; 内存地址 内容 说明 0x7ffe..20 10 ← x 就住在这（栈上） 0x7ffe..28 0x7ffe..20 ← p 的"值"是 x 的地址 p ——读出来是地址→ *p ——顺着地址取内容→ 10 &x ——取 x 的地址→ 就是 0x7ffe..20
四种"坏指针"（C++ 面试与事故双高发）
| 类型 | 成因 | Java 类比 |
|---|---|---|
| 野指针（未初始化） | int* p; 没赋值就 *p | 不存在（Java 引用必初始化为 null） |
| 悬垂指针（dangling） | 指向的对象已销毁，指针还留着旧地址 | ≈ Android 的"对象已销毁还去访问"，但更隐蔽 |
| 空指针 | nullptr 解引用 | NPE，但 C++ 是 UB 不是异常 |
| 越界指针 | 指针算术跑出数组范围 | ArrayIndexOutOfBounds，C++ 是 UB |
🚨 防 UB 实操① 声明指针立刻初始化（int* p = nullptr;）；② delete 后立刻置 nullptr（防二次 delete 和悬垂）；③ 优先用引用/智能指针，让编译器帮你查；④ 调试版开 ASan，悬垂/越界当场抓现行。

指针运算（Java 完全没有）
C++
int arr[] = {10, 20, 30, 40};
int* p = arr;          // 数组名退化为首元素指针
std::cout << *p;       // 10
std::cout << *(p + 2); // 30 ← p+2 的"2"按元素大小跳：
                       //    地址实际加了 2 * sizeof(int)
p++;                   // 移到下一个元素
for (int* it = arr; it != arr + 4; ++it)
    std::cout << *it << ' ';
// 这就是 C++ 迭代器的原型！vector 的
// begin()/end() 就是广义化的指针

指针与 const 的四种组合（读签名必备）
C++
const int* p1;        // 指向常量：*p1 不可改，p1 可换目标
int const* p1b;       // 同上（写法等价）
int* const p2 = &x;   // 常量指针：p2 不能换目标，*p2 可改
const int* const p3 = &x;  // 都不可改（最严）

// 速记：const 在 * 左边 → 内容不可改；在 * 右边 → 指针本身不可改
// Java 类比：p1 ≈ 只读视图；p2 ≈ final 引用

引用的底层真相
引用在编译产物里通常就是一个指针（汇编层面无区别），但语言层面给了它更强的约束：非空、初始化后不变、无需解引用语法。可以理解为「编译器帮你保证安全的、语法更甜的指针」。正因如此，sizeof(引用) 返回的是目标类型大小，指针则恒为 8（64 位平台）。
自测：何时选指针而不是引用？ 看答案① 需要"空"的状态（可选依赖）；② 需要中途重新指向（如链表遍历、双缓冲切换）；③ 与 C API/数组打交道的边界。其余场景优先引用。

4.3 -> 与 . ：堆对象的成员访问
C++
Player p;          p.hp = 10;      // 对象用 .
Player* q = &p;    q->hp = 10;     // 指针用 ->   (≈ Java 的 q.hp)
(*q).hp = 10;                      // 与 q->hp 等价，少用

查看详细讲解▼
为什么 C++ 把 . 和 -> 分开
这不是语法噪音，而是把「我在访问对象本身」和「我在隔着指针间接访问」两种成本与风险显式写出来。看到 -> 就提醒你：这里可能有空指针，对象可能在别处。Java 的 . 永远不知道背后是本对象还是跨堆引用。
成员访问链在链表上的对比（经典理解练习）
Java
node.next.next.value
// 全是 .，JVM 替你处理所有间接

C++
node->next->value
// node 是指针 → next 是 Node* 成员 → value 直接访问
// 任何一环是 nullptr 就 UB，
// 所以谨慎检查：
if (node && node->next) use(node->next->value);


this 指针
C++
struct Counter {
    int n = 0;
    Counter& inc() { ++n; return *this; }  // *this 解引用自己
};                                          // ≈ Java 的 this，但 C++ 里
                                            // this 本身是指针，要 *this
Counter c;
c.inc().inc().inc();   // 链式调用，返回引用支持连贯

自测：p->a.b 和 p.a->b 哪个合法？什么含义？ 看答案p->a.b 合法：p 是指针，p->a 是成员对象 a，a.b 取 a 的成员 b。p.a->b 要求 p 是对象且成员 a 是指针。区别就是 . 和 -> 按左操作数类型选。

05类与面向对象 ★★进阶
5.1 类的定义：头文件里长什么样
Java
public class Stack {
    private int[] data;
    private int size;

    public Stack(int cap) {
        data = new int[cap];
    }

    public void push(int v) { ... }
}

C++
// stack.h —— 声明（对外可见）
#pragma once            // 防止重复包含
#include <vector>

class Stack {
public:                 // C++ 用段落式访问控制
    explicit Stack(size_t cap);
    void push(int v);
    ~Stack();           // 析构函数！Java 没有
private:
    std::vector<int> data_;
};

// stack.cpp —— 实现
#include "stack.h"
Stack::Stack(size_t cap) : data_(cap) {}   // 初始化列表
Stack::~Stack() = default;  // vector 自动清理自己


查看详细讲解▼
头文件/源文件分离的完整逻辑
为什么分：C++ 编译器逐个 .cpp 独立编译（不看你工程里其他文件）。要用别人的类，只需知道「长什么样」（声明）→ 放头文件；「怎么实现」放 .cpp，编译一次到处链接。
#pragma once / include guard：因为 #include 是文本复制，一个头文件被 include 两次会重复定义报错。守卫就是防重复粘贴的。
#include 放 .cpp 里：头文件只 include 它自己需要的头。头文件污染越少，编译越快（大项目的真实痛点，可到分钟级）。

构造函数全家桶
C++
class User {
public:
    User() = default;                       // 默认构造
    explicit User(std::string name) : name_(std::move(name)) {}
    User(std::string name, int age) : name_(std::move(name)), age_(age) {}
    // 委托构造（C++11）：一个构造函数复用另一个
    explicit User(const char* name) : User(std::string(name)) {}
private:
    std::string name_;
    int age_ = 0;          // 成员默认值（C++11），好用！
};

初始化列表 vs 函数体赋值（面试高频）
C++
// 写法 A：初始化列表 —— name_ 直接以 "tom" 构造
User::User() : name_("tom") {}

// 写法 B：函数体赋值 —— name_ 先默认构造（空串），
//          再赋值覆盖一遍 → 多一次浪费
User::User() { name_ = "tom"; }

// 更关键：const 成员、引用成员、无默认构造的成员
// 只能用写法 A！写法 B 直接编译错误。

初始化顺序按成员声明顺序执行，不是初始化列表里写的顺序 —— 所以列表顺序要与声明顺序一致，否则 -Wreorder 警告。

explicit 的必要性
C++
class Buffer {
public:
    Buffer(size_t n);          // 不加 explicit
};
void process(Buffer b);

process(1024);    // 💩 隐式把 1024 变成 Buffer(1024)！
                  // 编译器偷偷帮你"转了型"，读代码的人一脸懵

class Buffer2 {
public:
    explicit Buffer2(size_t n);
};
process(1024);    // ✅ 编译错误，必须写 process(Buffer2(1024))
// 规范：单参数构造函数默认加 explicit，真想要隐式转换再摘掉

static 成员 ≈ Java 的 static
C++
class IdGen {
public:
    static int next() { return ++counter_; }  // 静态方法
    static inline int counter_ = 0;  // C++17 类内初始化
};
// 老标准要在 .cpp 里写 int IdGen::counter_ = 0;
// 无关 this，用类名调用：IdGen::next()

自测：为什么头文件里的类定义要防重复包含？#pragma once 和 #ifndef X / #define X / #endif 哪个更常用？ 看答案#include 是文本复制，A.h include 了 common.h，B.h 也 include 了 common.h，某个 .cpp 同时包含 A.h 和 B.h 时 common.h 内容出现两次 → 类重复定义链接错误。两者都常用；#pragma once 简洁且所有主流编译器支持，include guard 是唯一 100% 标准的方式，很多团队两者都写。

5.2 拷贝控制：Java 程序员没见过的「三/五法则」
Java 对象没有「拷贝一个对象」的隐式行为。C++ 里拷贝一个类的实例时会自动逐成员拷贝，如果成员里有裸指针，默认拷贝会导致两个对象指向同一块内存，析构时双重释放崩溃。所以需要自定义拷贝行为：
C++：五法则（Rule of Five）
class Buffer {
public:
    explicit Buffer(size_t n) : size_(n), data_(new int[n]) {}
    ~Buffer() { delete[] data_; }

    // 拷贝构造：Buffer b = a; 深拷贝
    Buffer(const Buffer& o) : size_(o.size_), data_(new int[o.size_]) {
        std::copy(o.data_, o.data_ + size_, data_);
    }
    // 拷贝赋值：b = a;
    Buffer& operator=(const Buffer& o) {
        if (this != &o) {                    // 防自赋值
            delete[] data_;
            size_ = o.size_;
            data_ = new int[size_];
            std::copy(o.data_, o.data_ + size_, data_);
        }
        return *this;
    }
    // 移动构造 / 移动赋值：见第 11 节
    Buffer(Buffer&& o) noexcept
        : size_(o.size_), data_(o.data_) {   // 偷指针
        o.data_ = nullptr; o.size_ = 0;      // 置空源
    }
private:
    size_t size_;
    int* data_;
};


查看详细讲解▼
为什么默认拷贝是危险的：事故逐步还原
Buffer a(100); // a.data_ → 堆地址 0x1000 Buffer b = a; // 默认拷贝：b.data_ = 0x1000（浅拷贝！） 栈 堆 ┌────────┐ a ──→│data ptr│────→ ┌──────────┐ └────────┘ → │ 100 ints │← 0x1000 ┌────────┐ / └──────────┘ b ──→│data ptr│── └────────┘ a 析构: delete[] 0x1000 ✅ b 析构: delete[] 0x1000 💥 双重释放 → 崩溃/堆损坏

三法则 / 五法则 / 零法则（重点理解最后一个）
三法则（C++98）：写了析构/拷贝构造/拷贝赋值中任何一个，通常三个都要写。
五法则（C++11）：加上移动构造/移动赋值。
零法则（Rule of Zero，现代首选）：一个都不写！成员用 vector/string/smart_ptr 这些「自己会管资源」的类型，编译器生成的默认版本自动正确。
Rule of Zero：同样的类，现代写法
class Buffer {                     // 无析构、无拷贝控制
public:
    explicit Buffer(size_t n) : data_(n) {}
private:
    std::vector<int> data_;        // 资源管理交给成员
};
Buffer a(100), b = a;   // 自动深拷贝 ✅
// 编译器生成的拷贝 = 逐成员拷贝，vector 拷贝就是深拷贝
// 编译器生成的析构 = 逐成员析构，vector 自动释放堆内存

禁止拷贝：≈ Java 里把类设计成不可复制

C++
class Socket {           // 句柄类，复制没意义
public:
    Socket(const Socket&) = delete;             // C++11 写法
    Socket& operator=(const Socket&) = delete;
    Socket(Socket&&) = default;                 // 但允许移动
};
// 老代码写法：声明为 private 且不实现。
// = delete 更好：直接拷贝会得到清晰的编译错误
// （IO 对象、锁、互斥体都是典型不可拷贝类）

拷贝发生时机清单（都在你看不见的地方发生）
T b = a; / f(a) 传值形参 / return a;（无优化时） / v.push_back(a) / 范围 for 不带 &。
Review C++ 代码时，眼里要有「拷贝探测器」：每个对象经过的地方，问一句拷了没。
自测：一个类有一个 FILE* 成员，析构里 fclose。应该怎么处理拷贝？ 看答案二选一：① 禁止拷贝（= delete），允许移动（转移 FILE* 后置空源）；② 最现代：成员换成 std::unique_ptr<FILE, decltype(&fclose)> 自定义删除器，全类 Rule of Zero。核心思想：裸资源绝不经手拷贝语义。

5.3 继承与虚函数：能对上号，但细节不同
Java
interface Shape {
    double area();
}

class Circle implements Shape {
    private final double r;
    Circle(double r) { this.r = r; }
    @Override
    public double area() { return 3.14 * r * r; }
}

C++
class Shape {
public:
    virtual double area() const = 0;  // =0 即抽象方法
    virtual ~Shape() = default;       // ★基类必须有虚析构！
};

class Circle : public Shape {         // 注意 ": public"
public:
    explicit Circle(double r) : r_(r) {}
    double area() const override {    // override ≈ @Override
        return 3.14159 * r_ * r_;
    }
private:
    double r_;
};



查看详细讲解▼
虚函数的底层实现：虚函数表（vtable）
class Shape { virtual area(); virtual ~Shape(); } Shape 的 vtable（每个类一张，只读段）: [0] → Shape::area [1] → Shape::~Shape Circle 的 vtable: [0] → Circle::area ← 覆盖了 [1] → Shape::~Shape ← 继承的 每个对象头部藏一个指针: Circle 对象 → [vptr] → Circle 的 vtable shape_ptr->area() 实际执行: 1. 读对象头 vptr 2. 查 vtable[0] 3. 间接调用 （比 Java 的方法表几乎一样，但 C++ 让你选择不付这个钱）
非虚函数 = 编译期静态绑定，像 Java 的 private/final 方法，可内联、零开销。
虚函数 = 运行时查表，≈ Java 普通方法的默认行为。
构造/析构期间调用虚函数不会多态分发（对象「还是」基类阶段），与 Java 相同的坑但值得重申。

菱形继承：C++ 独有的深渊
C++
struct A { int v; };
struct B : A {};
struct C : A {};
struct D : B, C {};      // D 里有两份 A！d.v 二义性编译错误

struct B : virtual A {}; // 虚继承：共享一份 A 基类子对象
struct C : virtual A {};
struct D : B, C {};      // 现在只有一份 A
// ⚠️ 虚继承增加间接层且容易误用。
// 实践准则：多用组合/接口（纯虚类），
// 避免钻石结构；Java 的单继承+接口设计其实更健康

多态容器的正确写法（Java 程序员必看）
Java
List<Shape> shapes = new ArrayList<>();
shapes.add(new Circle(1));
for (Shape s : shapes)
    total += s.area();   // 对象 slicing 不存在

C++
std::vector<Shape> shapes;        // 💥 值容器会发生
对象切割！
// vector 存的是 Shape 本体大小，
// Circle 塞进去只保留 Shape 部分 → 多态失效

std::vector<std::unique_ptr<Shape>> shapes;  // ✅ 标准答案
shapes.push_back(std::make_unique<Circle>(1));
for (auto& s : shapes) total += s->area();
// ★ 记忆：多态对象集合 = 智能指针容器


🚨 对象切割（Object Slicing）Java 没有的概念：把子类对象按值赋给基类变量时，子类部分被「切掉」，只剩基类部分，虚函数也退化成基类版。编译器不报错！规则：多态只能通过指针或引用发生。
自测：基类指针 delete 时发生什么取决于什么？写出一个安全的接口类骨架。 看答案取决于基类析构是否 virtual：是则完整析构派生对象，否则 UB。安全骨架：class I { public: virtual ~I() = default; virtual void f() = 0; protected: I() = default; };

5.4 运算符重载
C++（Java 完全没有的能力）
struct Vec2 {
    double x, y;
    Vec2 operator+(const Vec2& o) const { return {x + o.x, y + o.y}; }
    bool operator==(const Vec2& o) const { return x == o.x && y == o.y; }
};

Vec2 a{1, 2}, b{3, 4};
Vec2 c = a + b;      // {4, 6}，像数学一样自然

查看详细讲解▼
常重载的运算符与守则
| 运算符 | 惯用语义 | 注意 |
|---|---|---|
| == != | 值相等 ≈ equals() | C++20 一行默认全部：bool operator==(const T&) const = default; |
| < <=> | 排序 ≈ compareTo | C++20 三路比较 auto operator<=>(const T&) const = default; 一步到位 |
| [] | 下标访问 | 通常给 const 和非 const 两个版本 |
| + - * / | 数学/容器拼接 | 保持自然直觉，别发明怪语义 |
| << >> | 流输出/输入 | 必须是非成员友元形式 |
| = | 拷贝/移动赋值 | 第 5.2 节五法则 |
| () | 仿函数（可调用对象） | 第 12 节 lambda 的前辈 |
守则：重载后语义必须与直觉一致（+ 就该是加法）；不要重载 && || ,（丢失短路求值）；对称运算符（如 2 + vec）写成非成员函数。

C++20 宇宙最省事：一行获得全部比较
struct Point {
    int x, y;
    auto operator<=>(const Point&) const = default;  // 生成 < <= > >=
    bool operator==(const Point&) const = default;   // 生成 == !=
};
Point{1,2} == Point{1,2};   // true
Point{1,2} <  Point{2,0};   // true（按成员字典序）
// ≈ Java record 自动生成的 equals/compareTo，还更强

自测：为什么 operator<<（打印）通常写成友元非成员函数？ 看答案调用形式是 os << obj，左操作数是 ostream 而非你的类 —— 成员函数版本的左操作数必须是本类对象，写不了。所以只能是非成员函数，需要访问私有成员时声明为 friend。

06RAII 与智能指针 ★★进阶（C++ 的灵魂）
6.1 RAII：C++ 版的 try-with-resources，但更彻底
Java 的 try-with-resources 靠 AutoCloseable；C++ 的答案是：把资源生命周期绑定到对象生命周期 —— 构造即获取，析构即释放。因为析构是确定性的（离开作用域立刻执行），所以不依赖 GC、不怕忘记 close、异常路径也安全：
C++：RAII 的样子
void process() {
    std::ifstream file("data.txt");     // 构造 = 打开文件
    std::lock_guard<std::mutex> lk(m);  // 构造 = 加锁
    // ... 使用 ...
    if (error) throw std::runtime_error("boom");
    // 不管正常返回还是异常，file 和锁都在离开作用域时
    // 自动关闭/解锁 —— 不需要 finally！


查看详细讲解▼
为什么「确定性析构」比 GC 更强
Java (GC): C++ (RAII): close() 何时执行？ 析构何时执行？ - try-with-resources: 离开 try - 离开作用域【立刻】 - 普通 GC finalize: 永不保证！ 文件句柄占多久？不确定 确定：花括号说了算 锁忘了解？synchronized 自动 lock_guard 自动 异常路径？finally 手动写 自动，一条路径都不漏
GC 只管内存，不管文件句柄、socket、锁、GPU 资源 —— Java 里这些都要手动 close（所以才有 try-with-resources）。RAII 把「内存」和「一切资源」统一成一个机制。这就是为什么很多 C++ 老手说：「RAII 不是技巧，是 C++ 的核心思想。」
自己写一个 RAII 类（掌握套路）

C++
class FileGuard {                   // 管理一个 C 风格资源
public:
    explicit FileGuard(const char* path)
        : f_(fopen(path, "rb")) {}  // 构造 = 获取资源
    ~FileGuard() {
        if (f_) fclose(f_);          // 析构 = 释放资源
    }
    FileGuard(const FileGuard&) = delete;            // 不可拷贝
    FileGuard& operator=(const FileGuard&) = delete; // （一夫当关）
    FILE* get() const { return f_; }   // 访问内部资源
private:
    FILE* f_ = nullptr;
};
void use() {
    FileGuard g("a.bin");       // 就算这里 throw，g 也必然析构
    fread(buf, 1, 100, g.get());
}   // 自动 fclose，永远不会忘

标准库自带的 RAII 工具清单
| 工具 | 管的资源 |
|---|---|
| std::unique_ptr / shared_ptr | 堆内存 |
| std::vector / std::string | 内部缓冲区 |
| std::lock_guard / unique_lock / scoped_lock | 互斥锁 |
| std::fstream / ofstream | 文件 |
| std::jthread（C++20） | 线程（析构自动 join） |
| std::unique_lock | 可延迟/可转移的锁 |
自测：Java 的 finalize() 为什么被废弃，而 C++ 析构却可靠？ 看答案finalize 的执行时机完全由 GC 决定，可能永远不执行、不保证顺序、还拖慢回收 —— 不确定性让它没法承担资源释放职责。C++ 析构由语言规则保证在作用域结束/容器销毁/异常栈展开时同步执行，时机确定、顺序确定，所以能托付资源。

6.2 智能指针：C++ 的「可控 GC」
Java
Object o = new Object();  // GC 追踪引用
// 循环引用 GC 也能处理

C++
#include <memory>

// unique_ptr：独占所有权（90% 场景）
auto u = std::make_unique<Player>();
// u 离开作用域自动 delete，零额外开销
// auto u2 = u;            // ❌ 编译错误：不能拷贝
auto u2 = std::move(u);     // ✅ 转移所有权

// shared_ptr：共享所有权（引用计数，≈ ObjC/Swift ARC）
auto s1 = std::make_shared<Player>();
auto s2 = s1;               // 计数 = 2，最后一个销毁时释放

// weak_ptr：观察者，不拥有，破循环引用
std::weak_ptr<Player> w = s1;
if (auto locked = w.lock()) { use(*locked); }


查看详细讲解▼
unique_ptr：图解所有权转移
auto u = make_unique<Player>(); 栈: u → 堆: Player auto u2 = u; // ❌ 编译期拦截！所有权唯一是类型系统的保证 auto u2 = move(u);// ✅ u2 → Player, u → nullptr // 老的 unique_ptr 变空壳，堆对象只有一个主人 // u2 出作用域 → 自动 delete Player，一个字节不漏
「编译期禁止拷贝」是妙处：所有权这种运行期概念被编码进类型，错误从「运行时崩溃」提前到「编译不过」。这就是 C++ 类型系统的力量 —— 用类型表达设计意图。

shared_ptr 的控制块（知道成本才敢用）
auto s1 = make_shared<Player>(); 栈: s1 ──┐ ▼ ┌──────────┐ ┌──────────────┐ │ 控制块 │ │ Player │ │ 强计数 = 1 │ → │ │ ← 对象和控制块 │ 弱计数 = 0 │ └──────────────┘ 一次分配（make_shared） └──────────┘ auto s2 = s1; → 强计数 = 2（原子操作，有线程安全成本） s1、s2 都析构 → 强计数归 0 → delete Player 弱计数归 0 → 释放控制块
成本：控制块一次堆分配 + 每次拷贝/析构一次原子计数（多核下不便宜）。所以「默认 unique，共享要理由」。
make_shared vs shared_ptr(new X)：前者把对象和控制块合并成一次分配，更快且异常安全；缺点是 weak_ptr 拖着不让整块内存释放时，对象内存也一起被拖。
循环引用事故还原（≈ Java 内存泄漏同款）
C++
struct Parent { std::shared_ptr<Child> child; };
struct Child  { std::shared_ptr<Parent> parent; };  // 💥 互引

auto p = std::make_shared<Parent>();
auto c = std::make_shared<Child>();
p->child = c;  c->parent = p;
// p、c 出作用域 → 局部计数归零，但堆上两个对象
// 互相持强引用 → 计数永远 ≥1 → 永不释放！

// ✅ 解法：Child 改为 weak_ptr —— 孩子引用父母用弱引用
struct Child  { std::weak_ptr<Parent> parent; };
// 使用时：
if (auto par = c->parent.lock()) use(*par);


什么时候用裸指针？（合法且常见的场景）
不拥有，只是观察/传参：void draw(Shape* s) 或 Shape& s —— 函数借用一下，不管生死。现代规范也接受 T* 或 T& 做「非拥有引用」，但绝不 delete 它。
所有权的表达全部交给智能指针类型签名：看到 unique_ptr 参数=「把所有权给我」，T* 参数=「借用」。
自测：设计一个「缓存最多 N 个大对象，外部可能还在用」的结构，各成员用什么指针？ 看答案缓存内用 shared_ptr（与使用者共享寿命）或存 weak_ptr（缓存不延长寿命，用前 lock）。外部长期持有用 shared_ptr。经典取舍：缓存要不要"续命"。Java 的对应物是强/软/弱引用分代缓存，原理同源。

07模板 vs 泛型 ★★进阶
两者形似神不似：Java 泛型是类型擦除（运行时全是 Object + 强转），C++ 模板是编译期代码生成（每个类型实例化出一份真实代码）。
Java
// 泛型：类型擦除
static <T extends Comparable<T>> T max(List<T> xs) {
    T m = xs.get(0);
    for (T x : xs) if (x.compareTo(m) > 0) m = x;
    return m;
}
// 运行时 List<String> 和 List<int>
// ( boxing 后) 是同一个 class
// 不能 List<int>，只能装箱

C++
template <typename T>
T maxOf(const std::vector<T>& xs) {
    T m = xs[0];
    for (const auto& x : xs)
        if (x > m) m = x;    // 直接用 >，不约束接口！
    return m;
}
// 每种 T 在编译期生成一份代码，int 就是
// 真实 int，无装箱开销
// T 不满足要求（没有 >）→ 编译错误，不拖到运行时



查看详细讲解▼
模板实例化的真实过程（理解了它，报错就不怕了）
template<typename T> T maxOf(const std::vector<T>&); maxOf(v_int); ──编译器看 T=int──→ int maxOf(const vector<int>&) {...} ← 生成代码 A maxOf(v_str); ──编译器看 T=string─→ string maxOf(const vector<string>&) {...} ← 生成代码 B （A、B 是两份真实的机器码，类似你手写了两遍） ⚠️ 推论 1：模板代码必须"看得见" → 实现放头文件（.h/.hpp）， 不然别的 .cpp 编译时无法实例化 → undefined reference ⚠️ 推论 2：每种 T 一份代码 → 代码膨胀（code bloat）， 滥用模板会撑大二进制 ⚠️ 推论 3：错误在实例化时才暴露 → 报错信息一屏长 （读错误先看最里层的 "required from" / 最近的 notes）
「鸭子类型」式约束：不需要 extends 声明
Java 泛型必须显式声明边界（<T extends Comparable<T>>）。C++ 模板是「编译期鸭子类型」：T 有没有 >，用了才知道，编译期检查。灵活但报错晚 —— C++20 的 concepts 就是为了把「边界」显式写出来、报人话错误：

C++20 concepts
#include <concepts>

template <typename T>
concept Numeric = std::integral<T> || std::floating_point<T>;

template <Numeric T>              // 用法 1：约束模板参数
T avg(T a, T b) { return (a + b) / 2; }

auto conv = [](Numeric auto v) { return v; };  // 用法 2：缩写模板

// avg(std::string, std::string) → 现在报错只有一行：
// "constraints not satisfied"，不再是三屏模板报错


类模板与成员函数模板
C++
template <typename T, size_t N>    // 类型参数 + 非类型参数
class Array {
public:
    T& operator[](size_t i) { return data_[i]; }
    constexpr size_t size() const { return N; }   // 编译期大小！
private:
    T data_[N];                    // 栈上定长数组
};

Array<int, 16> a;                  // ≈ Java 的 new int[16]
                                   // 但类型安全 + 零堆分配
// CTAD 类模板参数推导（C++17）：
std::pair p(1, 2.5);               // 自动推导 pair<int, double>

特化：给特殊类型走特殊路径
C++
template <typename T> struct HashOf {
    size_t calc(const T&) const;
};
template <> struct HashOf<std::string> {   // string 走专用实现
    size_t calc(const std::string& s) const { return std::hash<std::string>{}(s); }
};

// ≈ Java 里给特定泛型类型写定制逻辑 —— Java 做不到（擦除了）

选型结论
需要性能敏感的通用代码（容器、算法、数值计算）→ 模板。需要运行时统一类型（异构集合、插件）→ 虚函数/继承体系。C++ 的强大在于两者并存且可组合（类型擦除的 std::function、any 就是"运行时多态"容器）。
自测：为什么 vector<int> 在 Java 里是 List<Integer>（装箱），而 C++ 是零开销？ 看答案Java 泛型擦除后运行时全是 List<Object>，基本类型必须装箱成 Integer（每个都是堆对象）。C++ 模板为 int 生成专用代码，vector<int> 内部就是连续的裸 int 数组，缓存友好、无指针追逐 —— 这是 C++ 数值/游戏代码快的根本原因之一。
08STL vs Java 集合框架 ★入门
| 需求 | Java | C++ STL |
|---|---|---|
| 动态数组 | ArrayList<T> | std::vector<T>（最常用，默认选它） |
| 双端队列 | ArrayDeque<T> | std::deque<T> |
| 链表 | LinkedList<T> | std::list<T>（很少用） |
| 哈希表 | HashMap<K,V> | std::unordered_map<K,V> |
| 有序映射(树) | TreeMap<K,V> | std::map<K,V> |
| 哈希集合 | HashSet<T> | std::unordered_set<T> |
| 优先队列 | PriorityQueue<T> | std::priority_queue<T> |
| 不可变/视图 | List.of / subList | std::span（C++20）/ 迭代器区间 |

查看详细讲解▼
各容器底层结构与复杂度（选型依据）
| 容器 | 底层 | 随机访问 | 头尾/中间插删 | 查找 | 迭代器失效（重点） |
|---|---|---|---|---|---|
| vector | 连续数组 | O(1) ✓缓存友好 | 尾 O(1)摊还 / 中间 O(n) | O(n) | 扩容/插删后全部失效 |
| deque | 分段数组 | O(1) | 头尾 O(1) | O(n) | 中插删失效 |
| list | 双向链表 | O(n) | 任意 O(1) | O(n) | 插删不失效（除被删元素） |
| unordered_map | 哈希桶 | — | — | 均摊 O(1) | rehash 后全部失效 |
| map | 红黑树 | — | — | O(log n) 有序遍历 | 插删仅失效被删元素 |

迭代器：C++ 集合的统一访问协议（≈ Java Iterator 但更轻）
C++
std::vector<int> v{1, 2, 3};

auto it = v.begin();      // 指向首元素（像指针）
*it = 10;                 // 解引用
++it;                     // 前进
v.end();                  // 指向"最后一个元素的下一个"（哨兵）
// 循环通用形态：
for (auto it = v.begin(); it != v.end(); ++it)
    std::cout << *it;

// 查找返回迭代器，找不到返回 end()：
auto f = std::find(v.begin(), v.end(), 2);
if (f != v.end()) std::cout << "找到了，位置 " << (f - v.begin());
// ✅ 判断"找到没有"的标准模式是 != end()，
//    与 Java 的 == null 不同，注意肌肉记忆切换

迭代器失效：C++ 集合的第一大坑
C++
std::vector<int> v{1, 5, 2, 5, 3};
// 💥 错误：边遍历边删
for (auto it = v.begin(); it != v.end(); ++it)
    if (*it == 5) v.erase(it);      // erase 后 it 失效 → ++it 是 UB

// ✅ 正确：erase 返回下一个有效迭代器
for (auto it = v.begin(); it != v.end(); ) {
    if (*it == 5) it = v.erase(it);
    else ++it;
}

// ✅✅ 更好：erase-remove 惯用法（一行删光所有 5）
v.erase(std::remove(v.begin(), v.end(), 5), v.end());
// ✅✅✅ C++20 直接：std::erase(v, 5);

// 同理：遍历 map 时插入元素 → unordered_map 可能 rehash 全失效，
// map（红黑树）则安全 —— 见上表"迭代器失效"列

vector 增长机制（与 ArrayList 同源，细节不同）
满了 → 新分配 1.5~2 倍（实现定义）→ 逐个搬移（若元素可移动则 move，第 11 节）→ 释放旧块。与 ArrayList 的 1.5 倍扩容思路一致。
reserve(n) 一次性预留 ≈ new ArrayList<>(n)。已知规模务必 reserve。
推论：扩容会搬地址 → 之前拿的 T*/迭代器全部作废。Java 里对象搬家 GC 会改引用，C++ 没人帮你改 —— 这是"引用失效"类 bug 的源头。
自测：要按 key 顺序遍历一个「名字→分数」表，用哪个容器？要最快单点查询呢？ 看答案有序遍历用 std::map<string,int>（红黑树，O(log n)）；只求最快查询用 std::unordered_map（均摊 O(1)）。若还有范围查询需求（如查分数段），map 的 lower_bound/upper_bound 很好用。

8.1 典型操作对照
Java Stream
List<Integer> evens = nums.stream()
    .filter(n -> n % 2 == 0)
    .map(n -> n * 2)
    .collect(Collectors.toList());

int sum = nums.stream()
    .mapToInt(Integer::intValue).sum();

C++（算法+迭代器风格）
#include <algorithm>
#include <numeric>

std::vector<int> evens;
std::copy_if(nums.begin(), nums.end(),
             std::back_inserter(evens),
             [](int n){ return n % 2 == 0; });
std::transform(evens.begin(), evens.end(),
               evens.begin(), [](int n){ return n * 2; });

int sum = std::accumulate(nums.begin(), nums.end(), 0);

// C++20/23 还有 ranges，更像 Stream：
auto evens2 = nums | std::views::filter([](int n){ return n % 2 == 0; })
                   | std::views::transform([](int n){ return n * 2; });



查看详细讲解▼
<algorithm> 高频函数速查（背下这张表 = 会用一半 STL）
| 目的 | Java | C++ |
|---|---|---|
| 查找 | list.contains(x) | std::find(b, e, x) != e |
| 条件计数 | stream.filter().count() | std::count_if(b, e, pred) |
| 排序 | Collections.sort(l) | std::sort(b, e) / 带 cmp 三参 |
| 求和 | stream.sum() | std::accumulate(b, e, 0) |
| 最小/最大 | Collections.min | std::min_element(b, e) |
| 变换 | stream.map | std::transform(b, e, out, fn) |
| 去重 | distinct() | 先 sort 再 std::unique + erase |
| 判存在 | anyMatch | std::any_of(b, e, pred) |
| 归并双集合 | 手写 | std::inner_product / transform 两进一出 |

与 Stream 的区别：STL 算法立即执行、就地修改常见（transform 直接写回区间），Stream 是惰性管道。C++20 ranges/views 才有惰性。
ranges：现代写法（C++20，长得最像 Stream）
C++
#include <ranges>
namespace rv = std::views;

std::vector<int> nums{5, 2, 8, 1, 9, 3};

// 惰性管道：过滤 → 变换 → 取前 3
for (int x : nums | rv::filter([](int n){ return n > 2; })
                   | rv::transform([](int n){ return n * 10; })
                   | rv::take(3))
    std::cout << x << ' ';

// ⚠️ NDK 对 ranges 支持随 NDK 版本，旧工程用 algorithm 更稳

sort 的自定义比较（≈ Comparator）
C++
struct Player { std::string
 name; int score; };
std::vector<Player> ps;

// 分数降序（≈ Comparator.comparingInt(P::getScore).reversed()）
std::sort(ps.begin(), ps.end(),
          [](const Player& a, const Player& b) {
              return a.score > b.score;   // 注意：比较器必须是"严格弱序"
          });
// ⚠️ 经典错误：写 >= 会违反严格弱序 → sort 内部 UB/崩溃
// 判断标准：comp(a,a) 必须为 false

自测：从一个 100 万元素 vector 中找最大的 10 个，怎么写最高效？ 看答案不要全排序（O(n log n)）。用部分排序：std::partial_sort(v.begin(), v.begin()+10, v.end(), cmp) O(n log 10)；或 std::nth_element 后再排前 10。Java 里对应用大小为 10 的小顶堆维护，思路相同。

8.2 vector 的关键行为（务必知道）
C++
std::vector<int> v = {1, 2, 3};
v.push_back(4);          // ≈ add
v.size();                // unsigned，见第 2 节
v[10];                   // 💥 越界 = UB，不检查！
v.at(10);                // 抛异常（慢一点，但安全）

for (int x : v) std::cout << x;   // 范围 for

// 容量预分配 ≈ new ArrayList<>(1000)
v.reserve(1000);

查看详细讲解▼
operator[] 与 at 的取舍
v[i]：零检查，快，错了是 UB —— 内层热循环用它（索引已保证合法时）。
v.at(i)：越界抛 std::out_of_range ≈ Java 默认行为 —— 处理外部输入、不确定索引时用它。
工程折中：debug 版全局定义 -D_GLIBCXX_ASSERTIONS 给 [] 加检查，release 去掉。
vector<bool> 陷阱 与 二维 vector
C++
std::vector<bool> flags(10);
// ⚠️ 特例！它是位压缩特化，flags[0] 不是真 bool&，
// auto x = flags[0]; 得到代理对象，某些场景出诡异 bug
// 要普通布尔数组用 std::vector<char> 或 std::bitset

// 二维数组：
std::vector<std::vector<int>> grid(r, std::vector<int>(c, 0)); // 行列向量
// 更快的一维化：grid[i * c + j]，缓存友好（游戏/算法常用）


元素删除全家福
C++
v.pop_back();                    // 删尾
v.erase(v.begin() + 2);          // 按位置删
v.erase(std::remove(v.begin(), v.end(), 5), v.end());  // 按值删全部
std::erase(v, 5);                // C++20 简写
v.clear();                       // 清空（容量保留）
v.shrink_to_fit();               // 释放多余容量（非强制）

自测：遍历中删除偶数的完整安全写法（不用 C++20）？ 看答案v.erase(std::remove_if(v.begin(), v.end(), [](int x){ return x % 2 == 0; }), v.end()); 或手写循环 for (auto it = v.begin(); it != v.end();) { if (*it % 2 == 0) it = v.erase(it); else ++it; }

09字符串处理 ★入门
|  | Java String | std::string |
|---|---|---|
| 可变性 | 不可变（拼接产生新对象） | 可变，可原地修改 |
| 本质 | UTF-16 char 序列，带长度 | 字节序列，带长度，不关心编码 |
| 比较 | equals()（== 比地址！） | == 直接比值 ✓ |
| 格式化 | String.format | std::format(C++20) / snprintf |
| 互转数值 | Integer.parseInt | std::stoi / std::to_string |

查看详细讲解▼
std::string 的内存秘密：SSO 小字符串优化
std::string s = "short"; // ≤15 字节（多数实现） → 字符直接存在 string 对象内部的栈缓冲区里 → 零堆分配！拷贝它=拷贝栈上 32 字节 std::string s2 = "a very long string over 15 chars..."; → 超过阈值 → 堆分配缓冲区 → 拷贝 = 又一次堆分配 + 复制 推论：小字符串又快又省，别怕按值传短 string （函数内部还要留副本时，传值+move 反而最优）
编码真相：std::string 不管编码
"你好" 在源码里按编译器输入编码（UTF-8）存成 6 个字节，size()==6，s[0] 是 0xE4 —— 取"字符"没有意义。
需要字符级处理：自己按 UTF-8 解码，或用 ICU 等库。Java 的 String 天生 UTF-16，substring 是字符级的；C++ 全靠自己。
Android JNI 传输时统一走 UTF-8（GetStringUTFChars 是 Modified UTF-8，纯 ASCII 无差异，含 emoji（代理对）时要注意）。

string_view：C++17 的"字符串切片"（超好用）
C++
#include <string_view>

// 不拷贝任何数据的只读字符串视图 ≈ Java 的 CharSequence 视图
void print(std::string_view sv);   // 参数首选！能接 string、
                                   // 字面量、substring，零分配
std::string s = "hello world";
std::string_view sv = s;
sv.substr(0, 5);                   // 视图切片，不产生新串

// ⚠️ 大坑：view 不拥有数据！
std::string_view danger() {
    std::string s = "temp";
    return s;          // 💥 隐式转 view，返回后 s 死了 → 悬垂
}
// 规则：view 只做参数和局部临时，绝不做返回值/成员
//      （除非能保证被指数据活得比 view 久）


高频 API 对照清单
| 操作 | Java | C++ |
|---|---|---|
| 长度 | length() | size() / length()（字节） |
| 子串 | substring(0,5) | substr(0,5)（新串）或 view 切片 |
| 查找 | indexOf | find（返回下标，失败 npos） |
| 包含 | contains | find(sub) != npos（C++23 有 contains） |
| 替换 | replace | replace(pos, len, str) |
| 拼接 | + / concat | +、append、+= |
| 分割 | split | 无内置！手写或 std::getline 流分割 / C++20 ranges |
| 转数值 | Integer.parseInt | std::stoi / stoll / stod |
| 数值转串 | String.valueOf | std::to_string |
| 判空 | isEmpty | empty() |
自测：写一个按逗号分割字符串的函数，返回 vector<string>。 看答案
std::vector<std::string> split(std::string_view s, char delim) {
    std::vector<std::string> out;
    size_t start = 0;
    while (true) {
        size_t pos = s.find(delim, start);
        out.emplace_back(s.substr(start, pos - start));
        if (pos == std::string_view::npos) break;
        start = pos + 1;
    }
    return out;
}




10异常与错误处理 ★★进阶
Java：受检异常文化
try {
    parseFile(path);
} catch (IOException e) {
    log(e);
} finally {
    cleanup();     // 需要 finally
}
// throws 必须声明受检异常

C++：异常是可选的、不受检的
try {
    parseFile(path);
} catch (const std::exception& e) {
    // C++ 无受检异常，不声明 throws
    // catch 引用防拷贝
}   // RAII 代替 finally，不需要！
// catch(...) 捕获一切（JNI 边界必备）

// 但很多领域（游戏/嵌入式/部分大厂规范）
// 直接 -fno-exceptions 禁用异常！
// 错误用返回值表达：


查看详细讲解▼
C++ 异常的机制：栈展开（stack unwinding）
throw 后沿着调用链逐层退出，每层栈上对象依次析构（这就是 RAII 能兜住异常路径的原因），直到找到匹配 catch。没人接 → std::terminate 直接终止（≈ 未捕获异常杀进程，但无友好堆栈输出，要靠自己挂钩子）。

C++ 异常层次（std::exception 家族）
try {
    throw std::runtime_error("连接失败");      // 运行期错误
    throw std::out_of_range("index");          // ≈ IndexOutOfBounds
    throw std::bad_alloc();                    // new 失败 ≈ OutOfMemoryError
    throw std::invalid_argument("参数错");     // ≈ IllegalArgumentException
} catch (const std::out_of_range& e) {         // 捕子类
} catch (const std::exception& e) {            // 兜底：e.what() 取消息
} catch (...) {                                // 任何异常（JNI 边界必写）
}
// 抛什么：优先抛标准异常；自定义业务异常继承 std::exception
// ★ 抛≠抛指针：throw new Foo() 是错误写法（谁 delete？）

noexcept：契约与优化开关
C++
void fastPath() noexcept;        // 承诺不抛。违反 → std::terminate
// 作用 1：契约文档；作用 2：允许优化（移动构造常标 noexcept，
// vector 扩容才会用 move 而不是 copy —— 否则为了强异常保证退回拷贝）

// 顺便：析构函数默认就是 noexcept —— 所以析构里抛异常 = 直接 terminate，
// 绝对禁止（异常传播中再抛 = 双重异常）


三条错误处理路线怎么选
| 路线 | 优点 | 缺点 | 典型领域 |
|---|---|---|---|
| 异常 | 正常路径干净、不易忽略错误 | 二进制变大、异常不安全代码翻车、禁异常环境用不了 | 桌面/服务端业务 |
| 错误码/枚举 | 零开销、直观 | 容易被忽略返回值 | 嵌入式、内核、C 接口 |
| std::expected(C++23) / tl::expected | 错误成为类型一部分，≈ Rust Result | 较新 | 现代库新宠 |
💡 Android 实践NDK 默认开启异常（-fexceptions）。JNI 边界的铁律：C++ 异常绝不能穿过 JNI 边界飞进 Java —— 在每个 JNI 函数里 try { ... } catch (...) { env->ThrowNew(env->FindClass("java/lang/IllegalStateException"), e.what()); }。
自测：为什么「析构函数抛异常」是 C++ 大忌？ 看答案栈展开过程中会执行各对象析构；若析构又抛出，同一时刻存在两个活跃异常 → std::terminate 直接杀进程。而且 RAII 的可靠性建立在"析构必然完成"上。析构里的清理操作要吞掉/记录异常，不能外抛。

11移动语义 ★★★高级
Java 没有「把对象从一个变量搬给另一个还免拷贝」这个概念（GC 替你管）。C++ 为了性能发明了移动：把资源（比如堆缓冲区指针）从源对象「偷」过来，源对象置为空壳。
直观理解
std::vector<int> makeBig() {
    std::vector<int> v(10'000'000);  // 大数据
    return v;      // 编译器直接"移动"出去，不拷贝 1 亿个 int
}

std::vector<int> a = makeBig();       // 移动，O(1)
std::vector<int> b = a;               // 拷贝，O(n)
std::vector<int> c = std::move(a);    // 移动，O(1)
// 此刻 a 处于"有效但未定义"状态：别再读它的值，可以重赋值/销毁


查看详细讲解▼
左值 / 右值：移动语义的地基
左值（lvalue）：有名字、能取地址、表达式结束后还活着。如变量 a、*p、v[0]。
右值（rvalue）：临时的、马上消失的。如字面量 42、函数返回的临时值 makeBig()、std::move(x) 的结果。
绑定规则：T& 只绑左值；T&&（右值引用）只绑右值；const T& 万能（兼容临时对象）。
std::vector<int> a = {1,2,3}; f(a); // a 是左值 → 匹配 f(const vector&) 拷贝路径 f(std::move(a)); // move 后是右值 → 匹配 f(vector&&) 移动路径！ f(makeBig()); // 返回的临时对象是右值 → 自动走移动 // （你根本不用写 move：临时对象自动可偷） std::move 不 move 任何东西： 它只是一个"类型转换"——把左值强行标成右值（"此物可偷"的标签）。 真正搬运发生在 vector 的移动构造函数里。名字是历史包袱。
移动构造函数逐行解剖（接第 5 节五法则）
C++
Buffer(Buffer&& o) noexcept          // ① 参数是右值引用
    : size_(o.size_),                // ② 基本类型直接抄
      data_(o.data_) {               // ③ 指针直接偷过来！
    o.data_ = nullptr;               // ④ 关键：把源置空，
    o.size_ = 0;                     //    否则源析构时 delete 同一块 → 双重释放
}
// noexcept 为什么重要：
// vector 扩容搬元素时，若元素的移动构造标了 noexcept，
// 就用 move（O(n) 总搬运）；没标则保守用 copy（安全但慢）。
// 写移动构造/赋值，永远加 noexcept。


RVO / NRVO：比移动更狠的优化
C++
std::vector<int> make() {
    std::vector<int> v(1000);
    return v;      // NRVO：编译器直接在调用方的"家"构造 v，
}                  // 连移动都省了 —— 零拷贝零移动

return std::move(v);   // 💩 反而有害！阻止了 NRVO，
                       // 强制走移动。返回局部变量就裸 return！
// C++17 起纯临时对象返回（return Foo{};）保证零拷贝（强制 RVO）

移动语义实战守则
返回局部容器/字符串：裸 return，让 RVO 干活，别手滑写 move。
明确不再用的对象装进容器/传给偷资源的函数：v.push_back(std::move(s))。
setter 存副本的写法：void setName(std::string n) { name_ = std::move(n); } —— 调用方传左值时拷一次（无法避免），传右值/临时对象时零拷贝。比 const& 版本整体更优。
move 之后：对象处于"有效但未指定"状态 —— 只能析构或重新赋值，别读内容。
对 const 对象写 move 无效（const 挡住了偷窃，退化成拷贝）—— 想被 move 就别 const。
自测：std::string s1 = "aaa"; std::string s2 = s1 + "bbb"; std::string s3 = std::move(s1); 各发生了什么？之后 s1 还能用吗？ 看答案① s1 + "bbb" 产生临时右值串（operator+ 内部拼接），移动构造给 s2；② s3 偷走 s1 的内部缓冲区，s1 变空/未指定状态。s1 可以重新赋值或析构，但别假设它的值。短串还可能因 SSO 直接拷贝（无堆可偷），行为合法但无"移动"收益。

12Lambda 与并发 ★★进阶
12.1 Lambda：长得像 Java，捕获规则完全不同
Java
int base = 10;
Function<Integer, Integer> f =
    x -> x + base;      // 捕获 effectively final
                        // 不能修改捕获的局部变量

C++
int base = 10;
auto f = [base](int x) { return x + base; };  // 按值捕获（拷贝）
auto g = [&base](int x) { base += x; };       // 按引用捕获，可修改！
auto h = [=](int x) { return x + base; };     // 捕获全部（按值）
auto k = [&](int x) { base += x; };           // 捕获全部（按引用）
// [&] 在异步/线程里是大坑：局部变量可能已销毁 → 悬垂引用



查看详细讲解▼
Lambda 的本质：编译器生成的匿名类（和 Java 惊人地像）
auto f = [base](int x) { return x + base; }; 编译器生成（概念上）: class __lambda { int base; // 捕获的变量成为成员 public: __lambda(int b) : base(b) {} int operator()(int x) const { // 调用运算符 return x + base; } }; // 所以：按值捕获=拷贝成成员（lambda 可拷贝、可长期存活） // 按引用捕获=成员是指针 → 生命周期风险！ // mutable lambda = 去掉 operator() 的 const，可改按值捕获的副本
捕获模式完整表
| 写法 | 含义 | 风险/适用 |
|---|---|---|
| [] | 不捕获 | 可转函数指针，最安全 |
| [x] / [&x] | 按值 / 按引用捕获 x | 值=快照安全；引用=小心寿命 |
| [=] / [&] | 全部按值 / 全部按引用 | [=] 里藏 this 指针拷贝，要注意对象寿命！ |
| [x = expr] | 初始化捕获（C++14） | [p = std::move(ptr)] 把 move 进 lambda —— 异步转移所有权的标准姿势 |
| [this] | 捕获 this 指针 | 成员通过 this 访问 → 对象先死则悬垂（Android Handler this 泄漏同族问题） |

异步场景的标准安全写法
C++
// ❌ 危险：引用捕获逃逸
void schedule(WorkQueue& q) {
    int id = computeId();
    q.post([&]{ run(id); });   // 函数返回后 id 没了 → UB
}
// ✅ 按值捕获
q.post([id]{ run(id); });
// ✅ 移动捕获：把资源所有权交给异步任务
q.post([buf = std::move(bigBuffer)]{ process(std::move(buf)); });
// ✅ 捕获智能指针延长对象寿命（≈ Java 里持有强引用防回收）
q.post[self = shared_from_this()]{ self->doWork(); };

std::function：lambda 的"装箱"类型（≈ Java 函数式接口变量）
C++
#include <functional>

std::function<int(int)> f;          // 任何"int->int"的可调用物
f = [](int x){ return x * 2; };
f = someFreeFunction;               // 函数指针也行
// 内部有小缓冲优化，装不下就堆分配 —— 有成本
// 模板参数（如 template<typename F> void call(F f)）则零开销，
// 高性能场景优先模板，存储/跨接口用 std::function

自测：[this] 捕获和 [=] 捕获在成员函数里有什么隐藏关系？异步任务里怎么避免对象悬垂？ 看答案[=] 会隐式拷贝 this 指针（并非拷贝整个对象！），成员访问仍走 this —— 对象销毁后一样悬垂。异步安全做法：捕获 shared_ptr（self = shared_from_this() 或智能指针成员按值捕获），用引用计数续命到任务完成。

12.2 并发：std::thread vs Java Thread
Java
Thread t = new Thread(() -> {
    work();
});
t.start();
t.join();

// ExecutorService 线程池
// synchronized / ReentrantLock
// volatile / AtomicInteger

C++
#include <thread>
std::thread t([]{ work(); });
t.join();          // 必须 join 或 detach，
                   // 否则析构时程序直接终止！

std::mutex m;
std::lock_guard<std::mutex> lk(m);  // RAII 锁 ≈ try+unlock
std::atomic<int> cnt{0};            // ≈ AtomicInteger
// ⚠️ volatile 在 C++ 里不是线程同步工具！
// （Java volatile ≈ C++ std::atomic）



查看详细讲解▼
数据竞争：一眼看懂（Java 和 C++ 同样致命）
C++
int counter = 0;                    // 共享变量
auto worker = [&]{
    for (int i = 0; i < 100000; ++i) ++counter;   // 💥 读-改-写 三步非原子
};
std::thread t1(worker), t2(worker);
t1.join(); t2.join();
std::cout << counter;   // 大概率 < 200000，每次结果不同
// 修复（三选一，由弱到强）：
std::atomic<int> counter{0};                    // ① 原子计数
std::mutex m;  { std::lock_guard lk(m); ++c; }  // ② 锁保护
// ③ 重构为每线程局部累加，最后合并（性能最好）


锁的姿势进阶
C++
std::mutex m;

// 基础：lock_guard 作用域锁（不可中途解锁）
{ std::lock_guard<std::mutex> lk(m); /* 临界区 */ }

// 灵活：unique_lock（可延迟加锁、可提前解锁、配合条件变量）
{ std::unique_lock<std::mutex> lk(m);
  cv.wait(lk, []{ return ready; });   // 等条件 ≈ Condition.await
}

// 多锁防死锁：scoped_lock 一次锁多个，内部用避免死锁算法
{ std::scoped_lock lk(m1, m2); }
// ≈ Java 里要自己写锁排序，C++ 直接给你工具


Java → C++ 并发概念映射表
| Java | C++ | 备注 |
|---|---|---|
| Thread | std::thread / std::jthread | jthread（C++20）析构自动 join，更安全 |
| synchronized | std::mutex + lock_guard | C++ 无语法级同步块，全靠 RAII |
| volatile | std::atomic | 语义完全不同的两个词！ |
| AtomicInteger | std::atomic<int> |  |
| CountDownLatch | std::latch(C++20) |  |
| Semaphore | std::counting_semaphore(C++20) |  |
| Future | std::future | 配 std::async，类似 submit().get() |
| ExecutorService | 无标准线程池！ | 自建或第三方（如 BS::thread_pool） |
⚠️ C++ 内存模型一句话版默认 memory_order_seq_cst（顺序一致，和 Java volatile 语义接近）。性能极致时才用 memory_order_relaxed/acquire/release —— 入门阶段统一用默认值，别碰弱序。Java 程序员的优势：JMM 你已经懂了，C++ 内存模型就是它的"手动挡"。
自测：两个线程分别 ++x（非原子）100 万次，结果可能有哪些？为什么 Java 里也一样？ 看答案任何 ≤ 200 万的值（丢失更新），甚至更怪 —— 非原子的读改写在两线程交错时互相覆盖；C++ 里数据竞争直接是 UB，还可能读到撕裂值。Java 里同样丢更新（所以有 AtomicInteger），只是不升级为 UB。

13编译与链接 ★★进阶（Java 程序员的全新世界）
Java：javac 一次编译，classpath 找依赖，完事。C++ 是两阶段，很多莫名其妙的报错都出在这：
| 阶段 | 做什么 | Java 类比 |
|---|---|---|
| 预处理 | #include 复制粘贴头文件、#define 宏替换 | 无（import 不是文本操作） |
| 编译 | 每个 .cpp 独立编译成 .o 目标文件 | javac 编译 .java → .class |
| 链接 | 把所有 .o 和库(.a/.so/.dll)拼成最终可执行文件/so，检查符号是否存在 | ≈ 打包 + 类加载时符号解析 |
查看详细讲解▼
一次完整构建的流水线图
main.cpp ──预处理──→ main.i ──编译──→ main.s ──汇编──→ main.o util.cpp ──────────────────────────────────────────→ util.o │ libmath.a（静态库）────────────────────────────────────┤ ▼ 链接器 ld │ app（可执行文件）┘ 或 libapp.so（动态库，NDK 产物就是这个） 增量编译：只重编改过的 .cpp → 大项目构建提速的关键 （Java 程序员第一次体会"为什么 C++ 编译这么慢"，就是头文件改动 传染所有 include 它的 .cpp 全部重编）
静态库 vs 动态库（NDK 每天面对的选择）
|  | 静态库 .a | 动态库 .so |
|---|---|---|
| 链接时机 | 编译期复制进可执行文件 | 运行时由动态链接器加载 |
| 体积 | 每个使用方各带一份（大） | 共享一份（小） |
| 更新 | 重新链接 | 替换 .so 即可（ABI 兼容前提下） |
| Java 类比 | 把 jar 打进 fat apk | system 库运行时加载 |
undefined reference 排查三板斧
符号真没定义？函数只声明（.h）没实现（.cpp），或 .cpp 忘了加进构建列表。
库没链接？CMake 里 target_link_libraries(app log) 漏了 —— NDK 下 __android_log_print 没链 log 库就是这个经典错。

名字修饰不匹配？C++ 函数名被修饰成 _Z3addii 之类；和 C 代码/JNI 交互必须 extern "C" 包住，禁止修饰。声明与定义的签名不一致（差一个 const 都算）也会各生成一个符号。
// 用 nm 或 llvm-nm 看符号表，亲眼看"名字修饰"： $ nm libdemo.so | grep add 000... T _Z3addii ← C++ 修饰名（int add(int,int)） // extern "C" int add(int,int) 后： 000... T add ← 干净的 C 名字（JNI 入口必须这样）

CMake 最小工程（NDK 同款结构）
CMakeLists.txt
cmake_minimum_required(VERSION 3.22)
project(demo CXX)

add_library(native SHARED          # 产物 libnative.so
    native.cpp
    codec.cpp)
target_include_directories(native PRIVATE include)   # ≈ srcDirs
target_compile_features(native PRIVATE cxx_std_17)   # ≈ sourceCompatibility
target_compile_options(native PRIVATE -Wall -Wextra)
find_library(log-lib log)          # 找 NDK 系统库
target_link_libraries(native ${log-lib})

调试手段（你将天天用）
gdb/lldb 断点调试（NDK 是 lldb + Android Studio 图形界面）。
崩溃看 backtrace：NDK crash log 的 tombstone 文件，配合 addr2line/llvm-symbolizer 把地址翻译成源码行。
Sanitizer：ASan（内存错误）、TSan（数据竞争）、UBSan —— 调试版必开其一。
自测：改了一行头文件，为什么整个工程几乎全量重编？怎么缓解？ 看答案所有 include 该头文件的 .cpp 都要重新预处理+编译。缓解：① 头文件里尽量只放声明，用前置声明（class Foo;）代替 #include；② Pimpl 惯用法把实现细节藏进 .cpp；③ 预编译头、ccache 等工程手段。

14Android / NDK / JNI 实战 ★★进阶
这是你学 C++ 最直接的落点：性能敏感模块（音视频、图形、算法）用 C++ 写，通过 JNI 暴露给 Kotlin/Java。
14.1 最小 JNI 函数
Kotlin/Java 侧
object NativeLib {
    init { System.loadLibrary("native") }
    external fun process(input: ByteArray): ByteArray
}
// external ≈ native 声明

C++ 侧
#include <jni.h>
#include <vector>

extern "C"                      // 禁止 C++ 名字修饰，JNI 要求
JNIEXPORT jbyteArray JNICALL
Java_com_example_app_NativeLib_process(
        JNIEnv* env, jobject /*thiz*/,
        jbyteArray input) {
    jsize len = env->GetArrayLength(input);
    std::vector<jbyte> buf(len);
    env->GetByteArrayRegion(input, 0, len, buf.data());

    for (auto& b : buf) b = b ^ 0x5A;   // 你的 C++ 逻辑

    jbyteArray out = env->NewByteArray(len);
    env->SetByteArrayRegion(out, 0, len, buf.data());
    return out;   // 局部引用自动释放；异常前必须 ExceptionCheck/Clear
}



查看详细讲解▼
JNI 类型映射表（Java 世界 ↔ C++ 世界）
| Java | JNI 类型 | 大小/说明 |
|---|---|---|
| int | jint | 32 位有符号 |
| long | jlong | 64 位 |
| boolean | jboolean | 8 位（JNI_TRUE/JNI_FALSE） |
| double | jdouble | 64 位 |
| String | jstring | 句柄，经 GetStringUTFChars 转 UTF-8 |
| byte[] | jbyteArray | 句柄，Get/ReleaseArrayElements 访问 |
| 任意对象 | jobject | 不透明句柄，经 env 调用其方法 |
| this（实例方法） | jobject thiz | 静态方法第二个参数是 jclass |
函数名规则拆解
Java_com_example_app_NativeLib_process │ │ │ │ │ 包名(点换下划线) 类名 方法名 │ Java_ 固定前缀 坑：包/类/方法名里本来就有下划线 → 用 _1 转义 重载方法 → 追加双下划线 + 参数签名 懒人方案：JNI 层留壳，C++ 侧写 static 函数壳里一行转发， 真正逻辑起正常名字 —— 大型项目标准做法
跨越边界的三大纪律
异常不穿越：C++ 异常必须在 JNI 函数内 catch 住并翻译成 Java 异常（ThrowNew）；反向，Java 异常发生后（回调进来的）先 ExceptionCheck/ExceptionClear。
引用分两种：JNI 函数里创建的 jobject 是局部引用，函数返回自动失效（别存！）；要跨调用存（缓存类对象、回调接口），NewGlobalRef 拿全局引用，用完 DeleteGlobalRef —— ≈ Java 里 static 持有 Context 造成泄漏的同款问题。
线程要登记：C++ 自建线程回调 Java 前 AttachCurrentThread（拿到 JNIEnv；JNIEnv 不能跨线程传递！），结束 DetachCurrentThread。≈ Looper/Handler 的线程模型。

带异常翻译与全局引用的健壮模板
extern "C" JNIEXPORT void JNICALL
Java_com_example_NativeLib_start(JNIEnv* env, jobject thiz) {
    try {
        // 缓存回调接口（全局引用）
        static jobject gCallback = nullptr;
        if (!gCallback) {
            gCallback = env->NewGlobalRef(thiz);   // 全局引用续命
        }
        engine.start();      // 真实跨线程回调前要 AttachCurrentThread
    } catch (const std::exception& e) {
        jclass ex = env->FindClass("java/lang/IllegalStateException");
        env->ThrowNew(ex, e.what());    // C++ 异常 → Java 异常
    } catch (...) {
        env->ThrowNew(env->FindClass("java/lang/IllegalStateException"),
                      "unknown native error");
    }
}


大数据跨界的正确姿势：DirectByteBuffer
C++
// Java 侧: ByteBuffer buf = ByteBuffer.allocateDirect(1920*1080*4);
// JNI 侧零拷贝拿指针：
extern "C" JNIEXPORT void JNICALL
Java_com_example_NativeLib_render(JNIEnv* env, jobject, jobject buf) {
    auto* pixels = static_cast<uint8_t*>(
        env->GetDirectBufferAddress(buf));   // 拿到堆外内存裸指针
    jsize cap = env->GetDirectBufferCapacity(buf);
    renderInto(pixels, cap);                 // 直接读写，无拷贝无包装
}
// 对比 GetIntArrayElements：可能拷贝整个数组 —— 帧级数据必须 Direct

自测：为什么 JNIEnv 不能存到 C++ 全局变量、在工作线程里直接用？ 看答案JNIEnv 是"每线程一份"的线程局部结构（指向函数表），A 线程的指针在 B 线程用 = UB。工作线程要用 Java 能力必须 AttachCurrentThread 换取自己的 JNIEnv；跨线程共享的是 JavaVM（进程唯一），不是 JNIEnv。

15学习路线图 ★入门
阶段一：语法搬家（第 1~3 周）
把 Java 直觉翻译成 C++ 语法，避开值语义陷阱
目标：能写多文件小程序。重点啃透：第 3 节值语义、第 4 节指针/引用。
练习：用 std::vector + std::string 写一个通讯录 CLI（增删查改、排序）。工具：本地 g++/clang++ 或 Compiler Explorer(godbolt.org)。
阶段二：类与资源（第 4~6 周）
RAII、智能指针、五法则 —— C++ 和 Java 真正的分水岭
目标：写出无泄漏、异常安全的类。重点：第 5、6 节，理解 Rule of Zero。
练习：实现一个 RingBuffer 类（固定容量循环缓冲），支持拷贝、移动；用 unique_ptr 管理一个文件句柄包装类。
阶段三：STL 熟练 + 模板入门（第 7~10 周）
像用 Stream 一样用 algorithm 库
目标：日常业务代码全 STL 化。重点：第 7、8 节。
练习：用 unordered_map+priority_queue 写 Top-K 热词统计；给自己的类写一个函数模板 + 一个类模板。
阶段四：NDK 落地（第 11~14 周）
把技能接回 Android 主业
目标：独立交付一个 NDK 模块。重点：第 13、14 节。
练习：用 CMake 建 NDK 工程，把一个图片处理算法（灰度/卷积）做成 Kotlin 可调用的库，跑分对比 Java 版性能；再尝试 DirectByteBuffer 零拷贝版。

阶段五：深入与现代 C++（持续）
移动语义、并发、ranges、concepts
目标：读懂主流开源 C++ 库，面试级理解。
书：《C++ Primer》（查漏）/《Effective Modern C++》（精华，54 条逐条对应本教程知识点）/ cppreference.com 当字典。
项目：为开源库修一个 issue，或用 C++ 重写你项目里的某个热点模块。
查看详细讲解▼
资源地图（按用途选，别贪多）
| 用途 | 推荐 | 用法 |
|---|---|---|
| 当字典查语法 | cppreference.com | 每个标准库条目都有完整语义+示例，工程师的圣经 |
| 系统过一遍语言 | 《C++ Primer》（第5版，覆盖到C++11） | 不用通读，按本教程章节对应查漏 |
| 进阶精华 | 《Effective Modern C++》Scott Meyers | 42 条军规，智能指针/移动语义/并发全在里头，每条都是一次 code review |
| 在线练习 | godbolt.org + LeetCode 切 C++ | 用 C++ 重刷你做过的 Java 题，感受速度差 |
| Android 实战 | Google NDK 官方样例（GitHub android/ndk-samples） | hello-jni、sanitizers、bitmap-plasma 从易到难 |
| 风格规范 | Google C++ Style Guide / 你的团队规范 | 入职前扫一遍，避免写出"语法对但没人这么写"的代码 |
| 现代动态 | CppCon 演讲、Herb Sutter 博客 | 阶段五再看，掌握社区风向 |

Java 程序员的 12 个「戒条」（贴在显示器旁）
auto b = a; 是拷贝不是引用 —— 想共享写 &。
大对象传参用 const T&，别裸传值。
多态基类析构函数必须 virtual。
成员是裸指针 → 想清楚五法则；能换 vector/unique_ptr 就换。
范围 for 涉及自定义类型，默认写 const auto&。
遍历容器时不增删容器；要删用 erase-remove 或记失效规则。
[] 越界是 UB；不确定用 at()。
异步 lambda 禁用 [&]；按值或 move 捕获。
线程同步用 std::atomic/mutex，C++ volatile 不是干这个的。
返回局部对象裸 return（RVO），别画蛇添足 std::move。
字符串是字节序列，编码自理；跨 JNI 走 UTF-8。
开发期开 ASan + -Wall -Wextra，警告当错误修。
下一步的 30 分钟
打开 godbolt.org，把本教程第 3.1 节的 Java/C++ 对照代码各跑一遍，亲眼验证「拷贝 vs 共享」。
本地装好工具链，编译运行第 2 节的 main.cpp（记得 -Wall -Wextra）。

动手写阶段一练习：通讯录 CLI。卡住就回来翻对应章节的详细讲解。
Java → C++ 速查卡（收藏版）
| Java | C++ | 备注 |
|---|---|---|
| System.out.println | std::cout << ... << '\n' | endl 会刷缓冲，循环里用 '\n' |
| ArrayList | std::vector | 默认容器 |
| HashMap | std::unordered_map | 别和有序 map 混 |
| String.format | std::format | C++20 |
| synchronized | std::mutex + lock_guard | RAII 锁 |
| Optional<T> | std::optional<T> |  |
| try-with-resources | RAII（无需语法） | 析构即 close |
| WeakReference | std::weak_ptr | 破循环引用 |
| interface | 纯虚类 | 记得虚析构 |
| @Override | override |  |
| instanceof | dynamic_cast | 需多态类型；优先虚函数而非向下转型 |
| null 检查 | 指针判 nullptr | 解引用空指针是 UB 不是 NPE |
| volatile | std::atomic | C++ volatile 不是同步原语！ |
| Stream API | ranges / algorithm | C++20 ranges 更像 Stream |
{% endraw %}
