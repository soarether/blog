---
title: "Android 工程师网络进阶之路"
date: 2026-12-23 08:24:00 +0800
layout: post
toc: true
description: "网络是 Android 面试与实际业务中最容易拉开差距的领域之一。这份教程按「入门 → 熟悉 → 精通」三阶段组织，每个阶段对应明确的技能验收标准，配套代码、动手任务与面试要点。勾…"
categories: [Internet]
tags: [Knowledge, Android, Network]
permalink: /kb/internet/android-network-tutorial/
---
{% raw %}
# Android 工程师网络进阶之路

网络是 Android 面试与实际业务中最容易拉开差距的领域之一。这份教程按「入门 → 熟悉 → 精通」三阶段组织，每个阶段对应明确的技能验收标准，配套代码、动手任务与面试要点。勾选进度会自动保存在本地。

### 会用

- OSI / TCP/IP 模型
- HTTP 请求与响应
- OkHttp / Retrofit 基本使用
- JSON 解析与错误处理

### 懂原理

- TCP 握手挥手
- HTTPS / TLS 流程
- HTTP/2 与连接复用
- 拦截器、缓存、WebSocket


### 能优化 & 造轮子

- OkHttp 源码级理解
- 弱网 / DNS / 并发优化
- 网络安全与反抓包
- 自研网络层设计

## 会用：把网络请求跑起来

目标：理解网络请求的完整生命周期，熟练使用 OkHttp / Retrofit 完成业务请求，能读懂抓包结果。**验收标准：独立接入一个公开 API，完成请求、解析、错误处理与重试。**

### 第 1 章 网络模型与协议全景

#### 两种分层模型

面试必问，但更重要的是理解**为什么要分层**：每一层只关心自己的职责，通过接口向上一层提供服务，因此任何一层的技术更替（比如 IPv4 → IPv6）都不影响其他层。

| OSI 七层（理论）      | TCP/IP 四层（实际） | Android 相关技术                                    |
|-----------------|---------------|-------------------------------------------------|
| 应用层 / 表示层 / 会话层 | **应用层**       | HTTP、DNS、WebSocket、TLS                          |
| 传输层             | **应用层**       | **TCP / UDP / QUIC** —— OkHttp 的 socket、IM 的长连接 |
| 网络层             | **网络层**       | IP、路由 —— 决定数据发给谁                                |
| 数据链路层 / 物理层     | **链路层**       | WiFi、蜂窝网络、以太网                                   |


#### 一次网络请求的完整旅程

在 App 里调用 `client.newCall(request).execute()` 之后，数据大致经历：

1. **DNS 解析**：把域名翻译成 IP（先查缓存，再问 DNS 服务器）
2. **TCP 三次握手**：与服务器建立连接
3. **TLS 握手**（HTTPS）：协商加密算法、验证证书、交换密钥
4. **发送 HTTP 请求**：请求行 + 请求头 + 请求体，封装成 TCP 报文发出
5. **服务器处理并返回响应**
6. **接收响应**：TCP 层重组数据 → 应用层解析 HTTP → 回调到你的代码

用 Chrome 打开任意网页，F12 → Network 面板，点击一条请求查看 Timing 页签：能看到 DNS / Connect / TLS / Waiting / Download 各阶段耗时——这就是上面六步的真实计时，先混个眼熟，熟悉篇会反复用到。

「一次 HTTPS 请求发生了什么」是网络面试第一题，本教程第 6、7 章会把它拆到字节级。现在只需能按顺序说出六步。

##### ✅ 动手任务

- 手绘一张图：从 `onResponse()` 往下追到网线，标出每一层封装的报文名（HTTP 报文 → TCP 段 → IP 包 → 帧）。
- adb shell 里执行 `ping www.baidu.com` 和 `ping 14.215.177.38`，理解域名 vs IP。


### 第 2 章 HTTP 基础与请求 anatomy

#### HTTP 报文长什么样

一次真实的请求 / 响应text

```
# 请求
POST /api/v1/login HTTP/1.1          # 请求行：方法 + 路径 + 版本
Host: api.example.com                # 头部
Content-Type: application/json
Authorization: Bearer eyJhbGci...
Content-Length: 45

{"username":"tom","password":"***"}   # 请求体

# 响应
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: max-age=3600

{"code":0,"data":{"token":"..."}}
```

#### 必须熟练的知识点

- **常用方法**：GET（读）、POST（写）、PUT/PATCH（改）、DELETE（删），以及它们的幂等性差异。
- **状态码家族**：2xx 成功 / 3xx 重定向（301 vs 302 / 304 缓存） / 4xx 客户端错（401 未认证 vs 403 无权限） / 5xx 服务端错。
- **关键请求头**：`Content-Type`、`Accept`、`Authorization`、`User-Agent`、`Cache-Control`、`If-None-Match / ETag`。
- **无状态**：HTTP 本身不保存状态，所以登录态靠 Token / Cookie 传递——这也是 Android 端经常要手动管理 `Authorization` 头的原因。

GET 请求也可以有 body（HTTP 规范不禁止），但大部分服务器/代理会忽略它。传查询参数请老实用 URL query 或让 Retrofit 用 `@Query`。

高频面试题：① 301 与 302 区别（永久/临时重定向，浏览器缓存行为不同）；② 304 如何产生（协商缓存：ETag/If-None-Match、Last-Modified/If-Modified-Since）；③ 强缓存与协商缓存的区别。


##### ✅ 动手任务

- 用 `curl -v https://httpbin.org/get` 观察完整请求/响应头。
- 在同一接口上分别构造 404、401、500，记录响应差异。

### 第 3 章 Android 发起第一个网络请求

#### 先说清单

Android 9 起默认禁明文 HTTP。业务允许 HTTP 需在 Manifest 配置 `android:usesCleartextTraffic="true"` 或 network security config。新项目一律走 HTTPS。

#### 三种发起方式的演进

① HttpURLConnection（系统自带，不推荐再用）Kotlin

```
// 了解即可：面试会问"为什么不用它"
val url = URL("https://httpbin.org/get")
(url.openConnection() as HttpURLConnection).apply {
    requestMethod = "GET"
    connectTimeout = 10_000
    readTimeout = 10_000
    inputStream.use { resp = it.readBytes().decodeToString() }
    disconnect()
}
```

② OkHttp 同步请求Kotlin

```
val client = OkHttpClient()
val request = Request.Builder()
    .url("https://httpbin.org/get")
    .build()

// 同步：必须放在子线程（主线程直接抛 NetworkOnMainThreadException）
thread {
    client.newCall(request).execute().use { response ->
        println(response.body?.string())
    }
}

```

③ OkHttp 异步请求（业务常用）Kotlin

```
client.newCall(request).enqueue(object : Callback {
    override fun onResponse(call: Call, response: Response) {
        response.use { body?.string()?.let(::println) }  // 回调在子线程！
    }
    override fun onFailure(call: Call, e: IOException) { e.printStackTrace() }
})
```

#### 协程封装：现代 Android 的标准写法

用 suspendCancellableCoroutine 包一层Kotlin

```
suspend fun Call.await(): Response =
    suspendCancellableCoroutine { continuation ->
        enqueue(object : Callback {
       override fun onResponse(call: Call, response: Response) =
                continuation.resume(response)
            override fun onFailure(call: Call, e: IOException) =
                continuation.resumeWithException(e)
        })
        continuation.invokeOnCancellation { cancel() }  // 页面销毁时取消请求
    }

// 使用
lifecycleScope.launch {
    val resp = client.newCall(request).await()
}
```

三个新手必踩的坑：① 回调在子线程，直接改 UI 会崩；② `response.body.string()` 只能调用一次（流式读取）；③ 每个 App 全局共享一个 OkHttpClient 实例，不要每次请求 new 一个。


##### ✅ 动手任务

- 封装一个 `HttpService` 单例：持有全局 client，提供 GET/POST 方法，自动打日志。
- 请求 httpbin.org 的 /get、/post、/status/404，验证三种响应的处理方式。

### 第 4 章 OkHttp & Retrofit 入门

#### 三者的关系一句话说清

- **OkHttp**：干活的——连接管理、编解码、缓存、重试。
- **Retrofit**： OkHttp 之上的「接口翻译器」——把 Java/Kotlin 接口注解翻译成请求，负责组装与解析，底层网络仍是 OkHttp。
- **okhttp + Retrofit + Moshi/Kotlinx.Serialization** = 现代 Android 网络层标准三件套。

#### 标准接入模板

build.gradle.ktsKotlin DSL

```
dependencies {
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
    implementation("com.squareup.retrofit2:retrofit:2.11.0")
    implementation("com.squareup.retrofit2:converter-kotlinx-serialization:2.11.0")
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.6.3")
    implementation("com.squareup.okhttp3:logging-interceptor:4.12.0")
}

```

定义 API 接口Kotlin

```
interface GitHubApi {
    @GET("users/{user}/repos")
    suspend fun listRepos(
        @Path("user") user: String,
        @Query("sort") sort: String = "updated"
    ): List<Repo>

    @POST("user/repos")
    suspend fun createRepo(@Body body: RepoRequest): Repo
}

@Serializable
data class Repo(val id: Long, val name: String, val stars: Int = 0)
```

组装并调用Kotlin

```
val client = OkHttpClient.Builder()
    .connectTimeout(10, TimeUnit.SECONDS)
    .readTimeout(15, TimeUnit.SECONDS)
    .addInterceptor(HttpLoggingInterceptor().apply {
        level = HttpLoggingInterceptor.Level.BODY   // debug 包才开 BODY
    })
    .build()

val api = Retrofit.Builder()
    .baseUrl("https://api.github.com/")   // 必须以 / 结尾！
    .client(client)
    .addConverterFactory(KotlinxSerializationConverterFactory())
    .build()
    .create(GitHubApi::class.java)

lifecycleScope.launch {
    val repos = api.listRepos("square")
}

```

#### Retrofit 注解速查

| 注解                           | 作用        | 注意                      |
|------------------------------|-----------|-------------------------|
| `@GET/@POST/@PUT/@DELETE`    | 方法 + 相对路径 | 路径与 baseUrl 拼接规则        |
| `@Path`                      | 路径占位符     | 必须先声明再使用                |
| `@Query` / `@QueryMap`       | URL 参数    | null 会自动省略              |
| `@Body`                      | 请求体       | 由 Converter 序列化         |
| `@Field` + `@FormUrlEncoded` | 表单提交      | 对应 form-urlencoded      |
| `@Header` / `@HeaderMap`     | 请求头       | 也可动态传 `okhttp3.Headers` |
| `@Multipart` + `@Part`       | 文件上传      | 配合 MultipartBody.Part   |
| `@Streaming`                 | 响应不载入内存   | **大文件下载必须加**，否则 OOM     |

Retrofit 接口里 suspend 函数 + kotlinx.serialization 是当前最佳实践：无 Gson 反射开销、空类型安全（Kotlin 空安全直接映射 HTTP 的 200/404）。


##### ✅ 动手任务

- 用 GitHub API 完成一个「查看用户仓库列表」小页面：ViewModel + Repository 分层，处理加载/空/错误三种状态。
- 故意写错 baseUrl（少个 /），观察报错信息，记住这条坑。

### 第 5 章 JSON 解析与统一错误处理

#### 选型：别再用 Gson 了

| 库                         | 方式         | 评价                                    |
|---------------------------|------------|---------------------------------------|
| **kotlinx.serialization** | 编译期生成      | ✅ 首选：无反射、快、Kotlin 空安全友好               |
| **Moshi**                 | codegen/反射 | ✅ 备选：Kotlin data class 支持好            |
| Gson                      | 反射         | ⚠️ 遗留项目可容忍；Kotlin 非空字段会被塞 null、泛型擦除坑多 |


#### 业务错误 ≠ 网络错误：统一封装

两种失败必须分开处理Kotlin

```
sealed interface NetworkResult<out T> {
    data class Success<T>(val data: T) : NetworkResult<T>
    data class HttpError(val code: Int, val message: String?) : NetworkResult<Nothing>
    data class NetworkError(val e: IOException) : NetworkResult<Nothing>
}

suspend fun <T> safeCall(block: suspend () -> Response<T>): NetworkResult<T> =
    try {
        val resp = block()
        if (resp.isSuccessful) NetworkResult.Success(resp.body()!!)
        else NetworkResult.HttpError(resp.code(), resp.errorBody()?.string())
    } catch (e: IOException) {          // 断网、超时、DNS 失败
        NetworkResult.NetworkError(e)
    } catch (e: HttpException) {        // 非预期异常兜底
        NetworkResult.HttpError(e.code(), null)
    }

```

IOException 是个筐：超时（SocketTimeoutException）、断网（UnknownHostException / ConnectException）、连接中断（SSLException）全在里面。**产品上"断网重试"与"超时降级"是两种完全不同的策略**，封装时至少把 SocketTimeoutException 单独识别出来。

入场级验收项目：做一个天气 App——OkHttp + Retrofit + kotlinx.serialization +sealed 封装 + 下拉刷新 + 断网提示。做完这一节，入门篇就毕业了。

##### ✅ 动手任务

- 把第 4 章的项目改造成 `NetworkResult` 体系。
- 用飞行模式 / 断开 WiFi 各触发一次，验证两条错误路径都能被正确捕获。

## 懂原理：知其所以然

目标：能讲清 TCP/HTTPS/HTTP2 的核心机制，理解 OkHttp 每一个组件的存在意义，能独立抓包定位线上网络问题。**验收标准：白板画出 TLS 握手全流程；给 OkHttp 加一个自定义拦截器并解释它执行的时机。**

### 第 6 章 TCP：握手、挥手与可靠传输

#### 三次握手 —— 为什么是三次不是两次？

1. 客户端 → SYN，seq=x（"我要建连接"）
2. 服务端 → SYN+ACK，seq=y, ack=x+1（"收到，我也准备好了"）
3. 客户端 → ACK，ack=y+1（"确认，开干"）

**本质原因：双方都需要确认「我的发送能力与对方的接收能力」同时可达**。两次握手无法防止历史失效的 SYN 建立错误连接（旧请求迟到，服务端单方面开连接，白白浪费资源）。


#### 四次挥手

1. 主动方 → FIN（"我没有数据了"）
2. 被动方 → ACK（"知道了"，此时它还能继续发数据 —— 所以中间多一步）
3. 被动方 → FIN（"我也没有数据了"）
4. 主动方 → ACK，进入 **TIME_WAIT**，等 2MSL

TIME_WAIT 存在的意义：① 确保最后一个 ACK 能重传送达；② 让旧连接的报文在网络中自然消亡，避免污染新连接。

#### 可靠传输三件套

- **序列号 + 确认应答**：每个字节有编号，接收方 ack 确认。
- **超时重传 + 快速重传**：丢包时触发；连续 3 个重复 ack 即重传（不等超时）。
- **滑动窗口 + 流量控制**：接收方通告窗口大小，防止发得太快把对端压垮。

再加**拥塞控制**（慢启动 → 拥塞避免 → 快重传/快恢复），控制的是网络整体压力。

高频题：① 三次握手/四次挥手每一步的 seq/ack 值变化；② 为什么挥手要四次而握手只要三次（被动关闭方可能还有数据要发）；③ TIME_WAIT 为什么等 2MSL；④ TCP 粘包拆包为什么存在（TCP 是字节流，没有消息边界）——粘包的直接对策就是第 11 章的应用层协议设计。


##### ✅ 动手任务

- Wireshark 过滤 `tcp.handshake`，抓一次完整握手，逐包核对 seq/ack。
- adb shell 执行 `cat /proc/net/tcp | head`，找出 TIME_WAIT 状态的连接。

### 第 7 章 HTTPS 与 TLS 握手

#### 三个问题与三个答案

HTTPS = HTTP + TLS，解决明文 HTTP 的三大问题：**窃听**（加密）、**篡改**（完整性校验）、**冒充**（数字证书）。

#### TLS 1.2 握手流程（面试主流考法）

TLS 1.2 握手 · 2-RTTsequence

```
Client                                    Server
  | --- ClientHello ------------------------> |   ① 支持的TLS版本/加密套件 + 客户端随机数
  | <----------------- ServerHello ----------- |   ② 选定套件 + 服务器随机数
  | <---------------- Certificate ----------- |   ③ 服务器证书（含公钥）
  | <---------------- ServerHelloDone -------- |
  | --- ClientKeyExchange ------------------> |   ④ 客户端生成预主密钥，用服务器公钥加密发送
  | --- ChangeCipherSpec + Finished ---------> |   ⑤ 双方用 (随机数1+2+预主密钥) 派生会话密钥
  | <------ ChangeCipherSpec + Finished ------ |      之后全部对称加密通信
```

#### 核心设计：非对称只用来交换密钥，数据全走对称加密

- **非对称（RSA/ECDHE）**：安全但慢，只用于握手阶段。
- **对称（AES-GCM 等）**：快，加密真正的业务数据。
- **ECDHE vs RSA 密钥交换**：ECDHE 支持「前向安全」——服务器私钥日后泄露也无法解密历史流量。TLS 1.3 已强制要求。


#### 证书链验证：为什么自签证书会报错

系统内置一组受信任的根 CA 公钥 → 校验服务器证书的签名 → 逐级验证证书链 → 检查域名（SAN）与有效期。任何一环失败即握手终止——你在 App 里看到 `SSLHandshakeException`，八成是这里。

在 App 里信任用户安装的证书等于关闭 HTTPS 防护。Charles 抓包能看 HTTPS，正是因为它在手机里装了自签 CA——生产环境务必限制（见第 15 章 network security config）。

TLS 1.3 关键改进：握手压缩到 **1-RTT**（ClientHello 直接带上密钥交换参数），支持 **0-RTT 会话恢复**；废弃 RSA 静态密钥交换，全面前向安全；精简加密套件。面试对比「TLS1.2 vs 1.3」是熟悉篇的分水岭题。


##### ✅ 动手任务

- Charles + 自签证书抓包 https://httpbin.org，观察 TLS 代理的建立过程。
- 用 `openssl s_client -connect httpbin.org:443 -tls1_2` 查看真实握手输出。

### 第 8 章 HTTP 版本演进：1.1 → 2 → 3

| 版本           | 核心改进                                                       | 遗留问题                                                      |
|--------------|------------------------------------------------------------|-----------------------------------------------------------|
| **HTTP/1.1** | 持久连接（keep-alive）、管线化（形同虚设）、分块传输 chunked                    | 同一连接同时只能一个请求（队头阻塞）；文本协议体积大                                |
| **HTTP/2**   | 二进制分帧、多路复用（一个连接并发多请求）、头部压缩 HPACK、服务器推送                     | 建立在 TCP 上 —— TCP 层丢包会阻塞所有流（TCP 队头阻塞）；握手仍要 TCP+TLS 2~3 RTT |
| **HTTP/3**   | 基于 **QUIC**（UDP）：彻底解决队头阻塞、0/1-RTT 建连、连接迁移（换 WiFi 不掉线）、内建加密 | UDP 被部分网络封锁；服务器/运维成本                                      |


#### 为什么 Android 端关心这个

- OkHttp 4.x/5.x 已原生支持 HTTP/2；HTTP/3 需要 [OkHttp 5 的 QuicTransport](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/bd1da3008aacf5ba84c1b566281f544c-3aa246e1db7d4cb1a572d4377a7d8b28.html?t=6b1ba4df&sign=7d127a6107a0799f3d6ea68fb2ebd95c01b1c2fc#c13) 或 Cronet（Google Play Services 提供）。
- **多路复用直接影响了你设计请求并发策略**：HTTP/1.1 下并发 6 个请求 ≈ 6 条连接；HTTP/2 下一条连接跑满即可，客户端连接池行为完全不同。
- 弱网下 HTTP/3 的 0-RTT 与连接迁移是 App「秒开」的关键武器。

高频题：① HTTP/1.1 的队头阻塞在 HTTP/2 里解决了吗？（应用层解决了，TCP 层没有——所以才有 HTTP/3）；② HPACK 压缩为什么能省流量（静态表 + 动态表 + Huffman 编码）；③ QUIC 的连接迁移为什么可能（用 Connection ID 标识连接而不是四元组）。


##### ✅ 动手任务

- curl -v --http2 和 --http3 访问 https://cloudflare-quic.com，对比建连耗时。
- Charles 查看你 App 的响应头是否有 `h2` 协议标识。

### 第 9 章 OkHttp 原理：拦截器链与连接池

#### 拦截器责任链 —— OkHttp 的骨架

请求的执行顺序（自上而下，响应反向返回）text

```
用户拦截器(application interceptors)
  → RetryAndFollowUpInterceptor     # 重试与重定向（最多20次）
  → BridgeInterceptor               # 补全请求头（Host/UA/Content-Length/cookie）、处理gzip
  → CacheInterceptor                # 强缓存/协商缓存命中判断
  → ConnectInterceptor              # 从连接池取/建真实连接（不计算请求耗时中的等待）
  → 网络拦截器(network interceptors)  # 只在真实发起网络请求时执行
  → CallServerInterceptor           # 真正写请求、读响应
```

#### application interceptor vs network interceptor

|      | addInterceptor        | addNetworkInterceptor |
|------|-----------------------|-----------------------|
| 执行次数 | 整个请求生命周期 1 次（重定向不再执行） | 每次真实网络访问都执行（含重定向后）    |
| 能拿到  | 用户原始请求                | 经 Bridge 补全后的最终请求     |
| 典型用途 | 加 Token、公共参数、日志、埋点    | 观察缓存命中、网络层调试          |


#### 连接池（ConnectionPool）

- 默认保留 **5 个空闲连接，存活 5 分钟**；HTTP/2 下一条连接可承载多路请求。
- 同 Host 复用连接 = 省去 TCP+TLS 握手的几百毫秒。这就是"为什么全局一个 client"的底层原因。
- 路由失败自动切换（自动重连备选 IP）+ `retryOnConnectionFailure` 开关。

#### 缓存（Cache）

OkHttp 内置磁盘缓存（默认无，需手动开启）。命中逻辑遵循 HTTP 缓存语义：强缓存直接返回（不发请求）→ 过期则带 `If-None-Match/If-Modified-Since` 发协商请求 → 304 则复用本地。

开启缓存Kotlin

```
val client = OkHttpClient.Builder()
    .cache(Cache(File(context.cacheDir, "http_cache"), 20L * 1024 * 1024))
    .build()

// 离线兜底：断网时强制走缓存
val offline = request.newBuilder()
    .cacheControl(CacheControl.FORCE_CACHE).build()
```

实战频率最高的自定义拦截器：① 统一加 Token + 401 自动刷新重发；② 公共参数（设备号/版本号/时间戳）注入；③ 响应日志脱敏。第 13 章源码剖析时你会看到每一步在源码里的位置。


##### ✅ 动手任务

- 写一个 `AuthInterceptor`：请求头注入 Token，捕获 401 后调用刷新接口并重发原请求（用 synchronized 防并发刷新）。
- 写一个统计拦截器：记录每条请求的 DNS/连接/请求/响应耗时并输出 logcat。

### 第 10 章 Retrofit 原理与注解体系

#### Retrofit.create() 到底做了什么

1. 运行时**动态代理**（Proxy.newProxyInstance）拦截接口方法调用。
2. 首次调用某方法时，解析其注解（@GET、@Path…），构建 `ServiceMethod` 并缓存。
3. 注解信息 → OkHttp 的 `Request`（路径拼接、参数替换、body 序列化）。
4. suspend 函数通过 `suspend + 返回值泛型` 被翻译成一次 `enqueue`，协程挂起等待结果。
5. 响应由 `ConverterFactory` 反序列化后返回。


#### 必须理解的细节

- **baseUrl 与路径拼接**：baseUrl 以 / 结尾 + 相对路径不以 / 开头 = 正确拼接；两处都带 / 会以 baseUrl 根为准（丢路径前缀），这是线上事故级坑。
- **@Url 全量替换**：动态完整 URL 用 `@Url` 参数，适合 CDN 地址变化的场景。
- **CallAdapter**：决定方法返回类型——`Call<T>`、`suspend fun`、`Observable<T>`（RxJava）都是不同 CallAdapter 的产物。自定义 CallAdapter 可以直接返回 `NetworkResult<T>`。
- **Converter**：只管序列化。Moshi/kotlinx/Gson 可按数据源混合注册。

高频题：① Retrofit 用了什么设计模式（动态代理 + 建造者 + 适配器 + 装饰器责任链透传给 OkHttp）；② suspend 为什么不需要传 callback（CPS 变换，编译器生成 Continuation，Retrofit 内部识别 suspend 参数表）；③ 一个接口方法被调用两次会不会重复解析（不会，ServiceMethod 有缓存）。

##### ✅ 动手任务

- 自定义 CallAdapter：让所有接口直接返回 `NetworkResult<T>`，消灭重复的 try/catch 模板代码。
- 用反射打印某个 API 方法的注解解析结果，验证 ServiceMethod 缓存。


### 第 11 章 Socket、WebSocket 与长连接

#### TCP Socket：一切长连接的地基

最小可用客户端Kotlin

```
val socket = Socket("10.0.0.2", 9000)     // TCP 连接建立（三次握手在此发生）
val out = socket.getOutputStream()
val input = BufferedReader(InputStreamReader(socket.getInputStream()))

out.write("hello\n".toByteArray())   // \n 即自定义的"消息边界"
out.flush()
println(input.readLine())             // 按行读 = 解决 TCP 粘包
```

TCP 是字节流，**没有消息边界**。应用层必须自己定义：定长帧 / 分隔符（\n）/ 长度前缀（推荐，如 [4字节length][payload]）/ 协议化格式（Protobuf+length）。


#### WebSocket：HTTP 握手 + 全双工长连接

握手借用 HTTP（101 Switching Protocols + Upgrade 头），之后切换到 WebSocket 帧协议，双端都可主动推送。适合 IM、实时通知、协同编辑。Android 端首选 **OkHttp 内置的 WebSocket**：

OkHttp WebSocket + 心跳重连Kotlin

```
val ws = client.newWebSocket(
    Request.Builder().url("wss://echo.websocket.org").build(),
    object : WebSocketListener() {
        override fun onOpen(ws: WebSocket, resp: Response) { startHeartbeat() }
        override fun onMessage(ws: WebSocket, text: String) { dispatch(text) }
        override fun onFailure(ws: WebSocket, t: Throwable, resp: Response?) {
            scheduleReconnect()      // 指数退避重连：1s → 2s → 4s → ... 上限60s
        }
    })

// 心跳：App 切后台降频，切回前台立即探测（ProcessLifecycleOwner 监听）

```

#### 生产级长连接必答的四个问题

- **NAT 超时**：运营商网关对空闲 TCP/UDP 连接的保活时间不等（WiFi 可能几分钟），所以必须心跳，且心跳间隔 < NAT 超时。
- **进程保活**：Android 无常驻后台可靠方案 → 前台服务 + 高优先级通知是合规底线；推送类消息应优先使用厂商推送通道（FCM/厂商通道）兜底。
- **消息可靠性**：客户端 ACK + 服务端重推 + 本地消息表去重。
- **协议选择**：数据量大用 Protobuf（体积小、解析快），调试方便用 JSON。

高频题：① WebSocket 与 Socket 的区别（WebSocket 是应用层协议，借 HTTP 握手；Socket 是传输层 API 抽象）；② 心跳为什么必须（NAT 超时 + 探活）；③ 断线重连怎么做（指数退避 + 网络状态监听 ConnectivityManager）。

##### ✅ 动手任务

- 用 OkHttp WebSocket 做一个双人聊天 Demo（本地起一个 ws 服务器即可）。
- 实现心跳 + 指数退避重连 + App 前后台切换降频，验证锁屏 10 分钟后恢复网络连接。

### 第 12 章 DNS、CDN 与抓包调试

#### DNS：域名到 IP 的全过程

1. 浏览器/App 缓存 → 系统 DNS 缓存 → 本地 DNS 服务器（运营商）→ 根域 → 顶级域 → 权威域，逐级查询。
2. 痛点：**DNS 劫持**（运营商返回错误 IP）、**解析慢**（UDP 递归查询百毫秒级）、**调度不准**（CDN 按本地 DNS 判断位置，可能误判）。
3. 解决方案：**HTTPDNS** —— 用 HTTP 请求直接向 DNS 服务商（阿里/腾讯 HTTPDNS）拿解析结果，绕过运营商 DNS；配合 IP 直连 + SNI 处理实现精准调度与防劫持（精通篇实战）。

#### CDN 与静态资源

- 边缘节点就近返回，源站压力下降；命中率的敌人是 `Cache-Control` 配置与回源策略。
- App 场景：图片/视频/H5 资源走 CDN，API 走源站，URL 上带版本号做资源更新。


#### 调试三件套

| 工具                          | 定位什么                                        |
|-----------------------------|---------------------------------------------|
| **Charles**                 | 日常接口调试：改包重发、断点、弱网模拟（Throttling）、HTTPS 明文查看  |
| **Wireshark**               | TCP/TLS 层问题：握手耗时、重传、RST。注意 HTTPS 内容加密，只能看时序 |
| **adb / logcat + 应用内日志拦截器** | 线上复现：okhttp 日志 + 自定义耗时埋点 + crash 上报         |

抓不到 HTTPS 包的自查清单：① 证书没装进「用户证书」且 targetSdk ≥ 24 需 network security config 放行；② App 开了 SSL Pinning；③ HTTP/3(QUIC) 流量 Charles 抓不到（先关掉或让 App 禁用 QUIC）。


##### ✅ 动手任务

- Charles 开启 Throttling 模拟「3G 弱网」，跑一遍你的 App，找出超时未降级的功能。
- 用 `adb shell getprop net.dns1` 查看当前 DNS，与 HTTPDNS 返回结果对比。

## 能优化 & 造轮子：解决别人解决不了的问题

目标：读懂 OkHttp 关键源码，主导 App 的网络性能优化专项，设计安全防护与自研网络层。**验收标准：给团队产出一份网络优化方案（含指标基线、优化项与收益预估），并能落地上线。**

### 第 13 章 OkHttp 源码级剖析

#### 核心类关系图

一次 newCall 从创建到执行的调用链text

```
OkHttpClient                       # 全局配置：连接池/缓存/调度器/拦截器
 └─ RealCall                       # Call 的实现：一次请求的载体
     ├─ (同步) execute()  → client.dispatcher.executed() → run() 拦截器链直接跑
     └─ (异步) enqueue()  → client.dispatcher.enqueue(AsyncCall)
                             │        # Dispatcher：维护 ready/running 双队列
                             │        # maxRequests=64, maxRequestsPerHost=5
                             └─ 线程池执行 → 同步逻辑复用 run()
```


#### 逐层拆解关键源码要点

- **Dispatcher**：并发闸门。超过 `maxRequestsPerHost=5` 的同 Host 请求进 ready 队列排队——图片列表并发加载时这就是吞吐瓶颈，可按业务调大。
- **RetryAndFollowUpInterceptor**：while(true) 循环，处理重定向（3xx）、认证质询（401）、连接失败重试，上限 20 次。理解它能解释"为什么 networkInterceptor 会执行多次"。
- **ConnectInterceptor**：`ExchangeFinder` → 从 `RealConnectionPool` 找可用连接 → 没有则建 `RealConnection`（DNS 解析 + socket + TLS 全在这）。HTTP/2 的多路复用 = 多个 Exchange 挂在同一个 RealConnection 上。
- **Exchange / Codec**：抽象出「一次请求-响应交换」。HTTP/1.1 的 Http1ExchangeCodec vs HTTP/2 的 Http2ExchangeCodec——版本差异被封装在 Codec 里，上层无感。
- **CacheInterceptor**：对照 RFC 7234 实现。`CacheStrategy` 决定「用缓存 / 发网络 / 都要」三选一。


#### 为什么建议带着问题读

读完你应该能回答的问题清单checklist

```
1. 同步请求会占用 Dispatcher 的 maxRequests 名额吗？ # 不会
2. 为什么重试后 application interceptor 不再执行？    # 在责任链之外
3. 连接复用的判定条件是什么？                        # route 相同 + 连接健康 + 多路复用容量
4. 请求超时在哪一层生效（callTimeout/connectTimeout/readTimeout/writeTimeout 各自管辖哪段）？
5. gzip 是谁解的？Content-Encoding 在哪被消费？
6. 事件监听 EventListener 如何用于全局网络埋点？
```

源码面试三板斧：① 画拦截器责任链完整流程图（含每个节点职责）；② Dispatcher 的队列与线程池设计；③ 连接池复用与 HTTP/2 多路复用的关系。能结合源码行号讲，就是精通的证明。

##### ✅ 动手任务

- clone okhttp 仓库，从 RealCall.execute() 断点跟读一遍拦截
器链，产出流程笔记。
- 实现自定义 `EventListener`：dnsStart/End、connectStart/End、requestHeadersStart/End 全埋点，接入公司 APM。

### 第 14 章 网络优化体系化实战

#### 先建指标，再谈优化

| 指标                 | 口径               | 健康值参考               |
|--------------------|------------------|---------------------|
| 请求成功率              | HTTP 成功 / 全部请求   | > 99.5%          |
| P50 / P90 / P99 耗时 | 首包 + 全响应时间分位数    | P90 < 800ms（看业务） |
| 建连耗时占比             | TCP+TLS 时间 / 总时间 | < 30%（过高说明复用差）   |
| 弱网成功率              | 弱网模拟下的成功率        | 专项基线                |


#### 优化清单（按投入产出排序）

1. **连接复用**：全局单例 client、避免不必要的 Host 分裂（域名收敛）、HTTP/2。
2. **DNS 优化**：HTTPDNS 缓存 + 预解析（启动时预拉热域名）、IP 直连。
3. **请求合并与优先级**：启动期请求并发限制与分批、非关键请求延迟/降级；Dispatcher 队列调优先级。
4. **缓存策略**：接口级缓存（HTTP Cache）+ 业务级本地缓存（MMKV/DB）双层兜底；图片走 Glide 三级缓存。
5. **弱网与重试**：指数退避 + 抖动（防止服务端重试风暴）、幂等设计、超时分级（弱网调大 readTimeout 而不是无脑全局改）。
6. **数据压缩**：响应 gzip/brotli、大 JSON 换 Protobuf、图片 WebP/AVIF。
7. **协议升级**：HTTP/3(QUIC) 灰度，弱网地区优先；QUIC 网络库 Cronet / OkHttp5。
8. **预加载**：列表图片预取、首页数据预热（注意不要过度拉取浪费流量）。


#### HTTPDNS + IP 直连 实战样例

核心思路：DNS 拿 IP → 换 URL host → 注入 SNI 保住 HTTPSKotlin

```
val ip = httpDns.getIpByHostAsync("api.example.com")   // HTTPDNS 服务
val url = original.replace("api.example.com", ip)        // URL 用 IP
val req = Request.Builder()
    .url(url)
    .header("Host", "api.example.com")                  // 旧方案：头里带 host
    .build()
// TLS 场景更稳妥：自定义 Dns 接口，让 OkHttp 自己做 IP 直连
val client = OkHttpClient.Builder()
    .dns(object : Dns {
        override fun lookup(hostname: String): List<InetAddress> {
            val cached = httpDnsCache[hostname]
            return cached ?: Dns.SYSTEM.lookup(hostname)  // 失败回退系统 DNS
        }
    })
    .build()
```

优化最大的坑：没有对照实验。任何优化项上线前必须用 AB 或灰度验证，指标没涨就回滚——网络优化 70% 的工作量在度量与验证，30% 在改代码。


##### ✅ 动手任务（小型专项演练）

- 给第 5 章的天气 App 做「弱网专项」：Charles 模拟 100kbps/200ms 丢包 5%，记录基线 → 落地缓存 + 重试 + 超时分级 → 复测对比，写成一页优化报告。
- 接入 EventListener 埋点，统计自家 App 建连耗时占比，判断是否值得做域名收敛。

### 第 15 章 网络安全：防抓包、SSL Pinning 与数据防护

#### Network Security Config：安全基线

res/xml/network_security_config.xmlXML

```
<network-security-config>
    <!-- 全局禁明文 -->
    <base-config cleartextTrafficPermitted="false">
        <trust-anchors>
            <certificates src="system" />        


  第 16 章 大文件下载与断点续传

    断点续传的三块基石

    Range 请求：Range: bytes=1000000-，服务器响应 206 Partial Content + Content-Range。
      分片下载：把文件切成 N 段并发请求（多线程下载的核心），最后合并。
      本地记录：DB/文件记录每段已下载字节数，重试从中断处继续。
    

      
单线程断点续传最小实现Kotlin
      fun download(url: String, file: File) {
    val downloaded = if (file.exists()) file.length() else 0L
    val req = Request.Builder()
        .url(url)
        .header("Range", "bytes=$downloaded-")    // 从已下载位置继续
        .build()
    client.newCall(req).execute().use { resp ->
        check(resp.code == 206 || resp.code == 200)
        // 关键：@Streaming 语义 —— 不读进内存，直接落盘
        resp.body!!.byteStream().use { input ->
            RandomAccessFile(file, "rw").use { raf ->
                raf.seek(downloaded)
                val buf = ByteArray(8192)
                while (true) {
                    val len = input.read(buf)
                    if (len == -1) break
                    raf.write(buf, 0, len)   // 边读边写，内存占用恒定 8KB
                }
            }
        }
    }
}

    

    生产级要点

    Retrofit 大文件：接口方法返回 @Streaming ResponseBody，否则 OkHttp 会把整个文件读进内存（OOM 事故高发点）。
      多线程分片：参考开源库（如 Aria / FileDownloader）或自研：每段一个 Call + 进度 DB + 合并校验（MD5/SHA-256）。
      服务端配合：必须支持 Range 且返回稳定的 ETag/Last-Modified（文件变了续传就是脏数据——续传前先 HEAD 校验一致性）。
      移动网络礼仪：蜂窝网络下默认禁止自动下载大文件，仅 WiFi 触发（ConnectivityManager 约束）。
    
校验下载完整性用哈希而不是 Content-Length——代理/网关可能注入内容或改变传输编码。

    

      ✅ 动手任务

      实现一个下载器：支持暂停/恢复/断点续传/进度回调，下载一个 50MB 文件，中途杀进程重启验证续传。
        升级为 4 线程分片版本，对比单线程在弱网下的总耗时。

      
    第 17 章 自研网络层设计（架构思维）

    为什么不是「重写 OkHttp」，而是「面向业务的门面」

    成熟的网络层 = 传输层（OkHttp/Cronet 可替换）+ 业务语义层（重试/加密/埋点/协议约定）+ 治理层（开关/灰度/降级）。直接裸调 Retrofit 的团队，最后都会长出一堆散落的 try/catch 和重复拦截器。

    

      
分层参考架构text
      ┌─────────────────────────────────────────────┐
│  业务层：Feature 模块调用 apiService.xxx()     │
├─────────────────────────────────────────────┤
│  网络门面 NetworkService（统一入口）             │
│   · 请求编排：优先级/去重/合并                  │
│   · 结果封装：NetworkResult / 全局错误映射       │
│   · 治理开关：按接口维度灰度/降级/熔断            │
├─────────────────────────────────────────────┤
│  能力插件层（全部以 Interceptor/Adapter 注入）    │
│   · 认证与签名 · HTTPDNS · 加密 · 埋点 · 重试策略 │
├─────────────────────────────────────────────┤
│  传输引擎（可替换）：OkHttp ── Cronet/QUIC       │
│  序列化（可替换）：kotlinx.serialization        │
└─────────────────────────────────────────────┘

    

    设计核心决策点

    面向接口而非实现：业务只依赖 NetworkService 接口，底层从 OkHttp 换 Cronet 不改业务代码。
      一切可配置下发：超时、重试次数、域名列表、开关全部服务端可调——线上事故的止血速度取决于配置生效速度。
      可观测优先：埋点在设计期就定义（每个阶段耗时、错误分类码），不要事后补。
      失败语义明确：区分「可重试错误」（超时、5xx）与「不可重试错误」（4xx、签名失败），让重试策略有据可依。
    
架构面试题：① 如果让你从零设计公司网络层，分层怎么画、哪些可替换、哪些必须全局唯一；② 为什么要做域名收敛与治理开关；③ 拦截器顺序对功能的影响（签名拦截器必须在加密之后/之前取决于签名对象——先想清楚签名的是密文还是明文）。

    

      ✅ 动手任务

      把第 4/5/9/10 章的产出整合成一个 lib-network module：门面 + 插件化拦截器 + NetworkResult + 可下发配置。
        写一份 README 说明分层与扩展方式——架构能力的证明是「别人能照着接」。

      
    第 18 章 网络监控与指标体系

    监控什么

    性能：DNS/建连/TLS/首包/响应五段耗时（EventListener 全覆盖），分网络类型、地域、运营商维度聚合。
      质量：成功率、错误分类（超时/断网/DNS 失败/SSL 失败/HTTP 码）、重试率。
      体验：页面首屏接口完成时间、弱网识别（RTT/丢包率）触发的降级率。
    EventListener：一次埋点全带走

    

      
关键回调与对应阶段Kotlin
      class ApmEventListener : EventListener() {
    override fun callStart(call: Call) { record(call, "callStart") }
    override fun dnsStart(call: Call, name: String) { record(call, "dnsStart") }
    override fun dnsEnd(call: Call, name: String, ips: List<InetAddress>) {
        calc(call, "dns")          // DNS 耗时
    }
    override fun secureConnectEnd(call: Call, handshake: Handshake?) {
        calc(call, "tls")          // TLS 耗时
    }
    override fun responseHeadersEnd(call: Call, response: Response) {
        calc(call, "ttfb")         // 首包
    }
    override fun callEnd(call: Call) { calc(call, "total") }
    override fun callFailed(call: Call, e: IOException) {
        reportError(call, classify(e))   // 错误分类上报
    }
}

    

    闭环：告警 → 定位 → 止血

    告警：成功率环比跌 2% / P90 涨 50% 触发分级告警。
      定位：多维下钻（运营商 × 地域 × 域名 × 客户端版本），配合 traceId 关联服务端日志。
      止血：切换备用域名 / 开启本地缓存降级 / 调大超时——全部要求配置化秒级生效。
    
精通篇毕业项目：把你 App 的网络监控从 0 到 1 建起来（EventListener 埋点 + 上报 + 看板），然后挑一个指标做优化专项并复测。这份经历放在简历上是硬通货。

    

      ✅ 动手任务

      实现 ApmEventListener，接入任意后端（哪怕只是打到一个本地文件），产出一份耗时分布报告。
        设计一张监控看板草图：核心指标、维度、告警阈值。
      
    
```

## 学习资源与书单

| 资源                             | 适用阶段    | 说明                    |
|--------------------------------|---------|-----------------------|
| 《图解 HTTP》《图解 TCP/IP》           | 入门      | 两天翻完，建立全景认知           |
| 《TCP/IP 详解 卷1》                 | 熟悉      | 协议圣经，配合 Wireshark 实践  |
| OkHttp / Retrofit 官方文档与源码      | 熟悉 → 精通 | 源码是 Android 网络面试的最强弹药 |
| RFC 7230-7235 / RFC 9000(QUIC) | 精通      | 有争议细节时，一手来源永远是对的      |
| Charles / Wireshark / adb      | 全程      | 工具能力 = 定位问题的速度        |


#### 推荐节奏（按每周 8~10 小时投入估算）

- **第 1~2 周**：入门篇 5 章 + 天气 App 毕业项目。
- **第 3~6 周**：熟悉篇 7 章，每章动手任务不跳过；期间把公司项目的拦截器、缓存、长连接读一遍对照。
- **第 7~12 周**：精通篇 6 章，产出三样东西：源码笔记、一份优化报告、一个 lib-network 模块。
{% endraw %}
