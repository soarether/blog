---
title: "Linux 网络协议栈：sk_buff 与 TCP 内核路径"
date: 2026-12-23 08:34:00 +0800
layout: post
toc: true
description: "中断篇讲到包进入 NET_RX softirq，本篇接着往下走：sk_buff 如何承载一个包穿层飞行、netfilter 五钩子如何拦截、三次握手与状态机在内核里的真实样子，以及…"
categories: [Linux]
tags: [Knowledge, Linux]
permalink: /kb/linux/linux-network-stack/
---
{% raw %}

# Linux 网络协议栈：sk_buff 与 TCP 内核路径

中断篇讲到包进入 NET_RX softirq，本篇接着往下走：sk_buff 如何承载一个包穿层飞行、netfilter 五钩子如何拦截、三次握手与状态机在内核里的真实样子，以及 backlog 溢出、TIME_WAIT 洪水、缓冲区背压这些线上事故的内核根源。

## 📑 目录

01. [分层地图：协议栈在内核的位置](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/c72218efc5c0cee558d148b44c1a7ba2-ae2e5f72e59e498e9e42e7e5bf065f18.html?t=6afd5376&sign=a528c7b7cb133008747be786e0efeffb4fd368d0#s1)
02. [sk_buff：包的万能快递车](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/c72218efc5c0cee558d148b44c1a7ba2-ae2e5f72e59e498e9e42e7e5bf065f18.html?t=6afd5376&sign=a528c7b7cb133008747be786e0efeffb4fd368d0#s2)

03. [收包后半程与 GRO/LRO](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/c72218efc5c0cee558d148b44c1a7ba2-ae2e5f72e59e498e9e42e7e5bf065f18.html?t=6afd5376&sign=a528c7b7cb133008747be786e0efeffb4fd368d0#s3)
04. [发包路径：qdisc 排队与 TSO](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/c72218efc5c0cee558d148b44c1a7ba2-ae2e5f72e59e498e9e42e7e5bf065f18.html?t=6afd5376&sign=a528c7b7cb133008747be786e0efeffb4fd368d0#s4)
05. [netfilter：五钩子流水线](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/c72218efc5c0cee558d148b44c1a7ba2-ae2e5f72e59e498e9e42e7e5bf065f18.html?t=6afd5376&sign=a528c7b7cb133008747be786e0efeffb4fd368d0#s5)
06. [三次握手的内核实现](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/c72218efc5c0cee558d148b44c1a7ba2-ae2e5f72e59e498e9e42e7e5bf065f18.html?t=6afd5376&sign=a528c7b7cb133008747be786e0efeffb4fd368d0#s6)

07. [连接管理：backlog 与 TIME_WAIT](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/c72218efc5c0cee558d148b44c1a7ba2-ae2e5f72e59e498e9e42e7e5bf065f18.html?t=6afd5376&sign=a528c7b7cb133008747be786e0efeffb4fd368d0#s7)
08. [拥塞控制与缓冲区背压](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/c72218efc5c0cee558d148b44c1a7ba2-ae2e5f72e59e498e9e42e7e5bf065f18.html?t=6afd5376&sign=a528c7b7cb133008747be786e0efeffb4fd368d0#s8)
09. [调优参数速查](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/c72218efc5c0cee558d148b44c1a7ba2-ae2e5f72e59e498e9e42e7e5bf065f18.html?t=6afd5376&sign=a528c7b7cb133008747be786e0efeffb4fd368d0#s9)

10. [实战工具箱](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/c72218efc5c0cee558d148b44c1a7ba2-ae2e5f72e59e498e9e42e7e5bf065f18.html?t=6afd5376&sign=a528c7b7cb133008747be786e0efeffb4fd368d0#s10)
11. [陷阱清单](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/c72218efc5c0cee558d148b44c1a7ba2-ae2e5f72e59e498e9e42e7e5bf065f18.html?t=6afd5376&sign=a528c7b7cb133008747be786e0efeffb4fd368d0#s11)
12. [全图总结](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/c72218efc5c0cee558d148b44c1a7ba2-ae2e5f72e59e498e9e42e7e5bf065f18.html?t=6afd5376&sign=a528c7b7cb133008747be786e0efeffb4fd368d0#s12)

## 01 分层地图：协议栈在内核的位置 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/c72218efc5c0cee558d148b44c1a7ba2-ae2e5f72e59e498e9e42e7e5bf065f18.html?t=6afd5376&sign=a528c7b7cb133008747be786e0efeffb4fd368d0#top)

应用层：socket(read/write/sendmsg) —— I/O 栈篇的接口TCP / UDP 层（传输）IP 层（路由 / 转发 / netfilter）邻居子系统 ARP · 流量控制 qdisc（发送排队）网卡驱动 + DMA ring（中断篇：NAPI 轮询从这里开始）收包 ↑发包 ↓

图 1-1：协议栈分层与收/发两条路径

## 02 sk_buff：包的万能快递车 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/c72218efc5c0cee558d148b44c1a7ba2-ae2e5f72e59e498e9e42e7e5bf065f18.html?t=6afd5376&sign=a528c7b7cb133008747be786e0efeffb4fd368d0#top)

内核网络世界的通用货币：一个包从网卡到应用、从应用到网卡，全程被装在 `sk_buff`（简称 skb）里穿层传递。

head（缓冲区起点）已剥离的头部IP 头data 指针 →TCP 头+数据tail → end 空闲区穿层 = 移动 data/tail 指针 + 头插头删，数据本体不拷贝ip 收包剥以太网头：skb_pull；发包加 IP 头：skb_push —— 指针舞蹈，O(1)skb 本体 + 线性数据区 + 分页区（frag）+ frag_list —— 大包不强制连续

图 2-1：sk_buff 的指针舞蹈——穿层只动指针不搬数据

- **零拷贝穿层**：各层协议头通过 `skb_push/pull/reserve` 在同一块缓冲区上前后移动，这是"分层但高效"的关键；
- **clone 与 copy**：多消费者共享时 `skb_clone`（共享数据区，各自指针）——抓包 tcpdump 就是这样旁路偷看的；
- 管理开销大是出了名的（每包一个 skb 分配/释放），所以有 GRO/TSO 把"小包合并成大 skb"来摊薄。

## 03 收包后半程与 GRO/LRO [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/c72218efc5c0cee558d148b44c1a7ba2-ae2e5f72e59e498e9e42e7e5bf065f18.html?t=6afd5376&sign=a528c7b7cb133008747be786e0efeffb4fd368d0#top)

中断篇讲到 NAPI poll 把包从 ring 搬出来，之后：

1. **GRO（Generic Receive Offload）**：同一流的多个小包在协议栈前合并成一个超大 skb——1 万个小包变 100 个大包，协议栈处理次数降百倍。这是高吞吐的第一功臣；
2. `ip_rcv`：校验头、查路由（本机收 or 转发）、过 netfilter PREROUTING；
3. `tcp_v4_rcv`：按 (sip,sport,dip,dport) 四元组哈希找到 socket，数据挂进接收队列，`sk_data_ready` 唤醒 epoll（I/O 栈篇闭环）；
4. **RPS/RFS**：把包算力分散到多核并追着应用所在核走（中断篇已述）。

**📌 LRO vs GRO**LRO 是网卡自己合并（更快但破坏 TCP 端到端语义，不能开在转发设备上）；GRO 是内核通用合并（安全，默认开）。`ethtool -k` 里看两者开关。

## 04 发包路径：qdisc 排队与 TSO [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/c72218efc5c0cee558d148b44c1a7ba2-ae2e5f72e59e498e9e42e7e5bf065f18.html?t=6afd5376&sign=a528c7b7cb133008747be786e0efeffb4fd368d0#top)

- **TSO/GSO（发送端分段卸载）**：TCP 直接把 64KB 大块交给网卡，由网卡切成 MSS 大小的包——CPU 每包开销摊薄 40 倍。与 GRO 是收发对称的孪生兄弟；
- **qdisc（排队规则）**：包最终发出前的排队策略。默认 `fq_codel`（公平排队+主动丢包治 bufferbloat）；低延迟场景选 `fq`（BBR 的官方搭档）；
- **XPS**：发送侧的 CPU 选择（对应收包 RSS），让发送锁/队列亲和一致。

```bash
$ tc qdisc show dev eth0
qdisc fq_codel 8001: root refcnt 2 limit 10240p flows 1024 quantum 1514 target 5ms interval 100ms

# 换 fq（配合 BBR）：

$ sudo tc qdisc replace dev eth0 root fq
```

## 05 netfilter：五钩子流水线 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/c72218efc5c0cee558d148b44c1a7ba2-ae2e5f72e59e498e9e42e7e5bf065f18.html?t=6afd5376&sign=a528c7b7cb133008747be786e0efeffb4fd368d0#top)

iptables/nftables/连接跟踪全建在 netfilter 的五个检查点上：

入网卡PREROUTINGINPUTFORWARDOUTPUTPOSTROUTING到本机转发路径本机发出conntrack（连接跟踪）在 PREROUTING/OUTPUT 注册 —— NAT、有状态防火墙、K8s Service 的根基

图 5-1：netfilter 五钩子与连接跟踪

**⚠️ conntrack 表满**K8s 节点高连接量下 `nf_conntrack: table full, dropping packet`——静默丢包。查 `conntrack -C` vs `nf_conntrack_max`，调大上限或缩超时。

## 06 三次握手的内核实现 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/c72218efc5c0cee558d148b44c1a7ba2-ae2e5f72e59e498e9e42e7e5bf065f18.html?t=6afd5376&sign=a528c7b7cb133008747be786e0efeffb4fd368d0#top)

- **SYN 到达**：进入 **SYN 队列（半连接队列）**，回 SYN+ACK。防 SYN Flood：`tcp_syncookies` 用编码 cookie 免队列应答；
- **ACK 到达**：连接迁入 **accept 队列（全连接队列）**，等应用 `accept()` 取走；
- 队列溢出的表现：全连接满 → 丢弃 ACK/回 RST；客户端视角"connect 偶发超时或 connection reset"——服务器日志却风平浪静（丢包无日志！）；
- 内核并行处理握手（多核扩展），4.4+ 有了 `TFO`（TCP Fast Open，SYN 捎带数据）。

**💡 两条队列两个参数**半连接：`tcp_max_syn_backlog`；全连接：`listen(backlog)` 与 `net.core.somaxconn` 取小者。**应用 listen(5) + somaxconn 4096 = 有效 5**——很多框架默认值小得惊人（Redis/旧版 Python），高峰期"偶发拒绝"先查它。

## 07 连接管理：backlog 与 TIME_WAIT [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/c72218efc5c0cee558d148b44c1a7ba2-ae2e5f72e59e498e9e42e7e5bf065f18.html?t=6afd5376&sign=a528c7b7cb133008747be786e0efeffb4fd368d0#top)

| 话题             | 内核真相                                          | 运维要点                                                |
|----------------|-----------------------------------------------|-----------------------------------------------------|
| TIME_WAIT      | 主动关闭方停留 2MSL（60s），防止旧包污染新连接                   | 是**正常且有保护意义**的状态；洪水的根因是"客户端短连接高频率"，解法是连接池/长连接，而非调参数 |
| tcp_tw_reuse   | 允许复用出站 TIME_WAIT 端口（需时间戳）                     | 只对**主动连接方**有效；Linux 4.12+ 默认更智能                     |
| tcp_tw_recycle | 已删除！NAT 下会造成丢包                                | 老文档还在教——别再用                                         |
| 端口耗尽           | 出站连同一目标受 65535 限制（四元组实际是 (源IP,源端口,目标IP,目标端口)） | 多目标 IP 天然分散；紧急时 `ip_local_port_range` 扩到 1024-65535 |

## 08 拥塞控制与缓冲区背压 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/c72218efc5c0cee558d148b44c1a7ba2-ae2e5f72e59e498e9e42e7e5bf065f18.html?t=6afd5376&sign=a528c7b7cb133008747be786e0efeffb4fd368d0#top)

- **cubic**（默认）：丢包驱动——丢了才降速，深队列时"填满缓冲才反应"，制造延迟（bufferbloat）；
- **bbr**：Google 的基于带宽/RTT 测量的模型，不填满缓冲，同丢包率下延迟大幅降低——长肥管道与弱网利器；
- **接收窗口自动调节**：`tcp_rmem` 三元组动态伸缩；缓冲区满时内核**直接丢弃新数据或让对端停发**——应用不 read 就是背压源头（I/O 栈篇"等"的又一形态）；
- `SO_RCVBUF/SO_SNDBUF` 应用可设，但内核会翻倍并封顶于 tcp_rmem[2]/tcp_wmem[2]。

```bash

# 启用 BBR（配合 fq qdisc）

$ echo tcp_bbr > /etc/modules-load.d/bbr.conf
$ sysctl -w net.ipv4.tcp_congestion_control=bbr
$ sysctl -w net.core.default_qdisc=fq
```

## 09 调优参数速查 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/c72218efc5c0cee558d148b44c1a7ba2-ae2e5f72e59e498e9e42e7e5bf065f18.html?t=6afd5376&sign=a528c7b7cb133008747be786e0efeffb4fd368d0#top)

| 参数                                   | 默认→建议                    | 说明                  |
|--------------------------------------|--------------------------|---------------------|
| `net.core.somaxconn`                 | 4096 → 保持，但检查应用 listen 值 | 全连接队列上限             |
| `net.ipv4.tcp_max_syn_backlog`       | 按负载调大                    | 半连接队列               |
| `net.ipv4.ip_local_port_range`       | 1024 65535               | 出站端口池               |
| `net.ipv4.tcp_slow_start_after_idle` | 0                        | 长连接空闲后不做慢启动（RPC 场景） |
| `net.core.rmem_max / wmem_max`       | 16M+（高 BDP 网络）           | 窗口上限，跨洋传输必调         |
| `net.ipv4.tcp_congestion_control`    | bbr                      | 弱网/长肥管道收益大          |
| `net.core.netdev_budget`             | 配合中断篇调优                  | 软中断每轮配额             |

## 10 实战工具箱 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/c72218efc5c0cee558d148b44c1a7ba2-ae2e5f72e59e498e9e42e7e5bf065f18.html?t=6afd5376&sign=a528c7b7cb133008747be786e0efeffb4fd368d0#top)

| 工具                                 | 用途                                     |
|------------------------------------|----------------------------------------|
| `ss -s` / `ss -ti dst :443`        | 全景统计；单连接 RTT/cwnd/重传详情                 |
| `ss -lnt` 的 Recv-Q/Send-Q          | 监听 socket：Recv-Q≈accept 队列积压，逼近上限=溢出边缘 |
| `netstat -s \| grep -i listen`      | overflowed / SYN cookies dropped 计数    |
| `tcpdump -i eth0 tcp port 443`     | 旁路抓包（skb_clone 机制）；-w 存 pcap 离线分析      |
| `conntrack -L / -C`                | 连接跟踪表内容与规模                             |
| `nstat -az \| grep ListenOverflows` | 内核计数器增量                                |

## 11 陷阱清单 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/c72218efc5c0cee558d148b44c1a7ba2-ae2e5f72e59e498e9e42e7e5bf065f18.html?t=6afd5376&sign=a528c7b7cb133008747be786e0efeffb4fd368d0#top)

🚪

#### listen backlog 太小

应用 listen(5) 顶配也就 5。突发流量 connect 偶发失败而服务端无日志——先查 somaxconn 与框架默认值。

🔁

#### 迷信 tcp_tw_recycle

已从内核删除，NAT 环境制造诡异丢包。TIME_WAIT 的正确解法是长连接与连接池。

🧊

#### 缓冲区设大就好？

巨缓冲加剧 bufferbloat（延迟堆在队列里）。正确姿势：BBR + fq，或按 BDP 计算而非无脑调大。

🕳️

#### conntrack 表满静默丢包

高连接 K8s 节点必监控 conntrack 使用率，打满的丢包不留任何应用日志。

## 12 全图总结 [↑](https://default.kinfra.myqcloud.com/2/S7kMBeYFe3mLbfen2pRfj9A/c72218efc5c0cee558d148b44c1a7ba2-ae2e5f72e59e498e9e42e7e5bf065f18.html?t=6afd5376&sign=a528c7b7cb133008747be786e0efeffb4fd368d0#top)

<div class="dg-card dg-flow">
<div class="dg-chain">
<div class="dg-node">收包：NIC DMA</div>
<div class="dg-down">↓</div>
<div class="dg-node">NAPI poll（中断篇）</div>
<div class="dg-down">↓</div>
<div class="dg-node">GRO 合并sk_buff 指针舞蹈穿层IP 层：路由决策 + netfilter PREROUTING/INPUT + conntrack转发走 FORWARD/POSTROUTINGTCP 层：三次握手（SYN 队列</div>
<div class="dg-down">↓</div>
<div class="dg-node">accept 队列）</div>
<div class="dg-down">↓</div>
<div class="dg-node">状态机</div>
<div class="dg-down">↓</div>
<div class="dg-node">接收队列</div>
<div class="dg-down">↓</div>
<div class="dg-node">唤醒 epoll拥塞控制 cubic/bbr · 窗口自动调节 · 背压发包：TSO/GSO 大块下发</div>
<div class="dg-down">↓</div>
<div class="dg-node">qdisc 排队（fq_codel/fq）</div>
<div class="dg-down">↓</div>
<div class="dg-node">XPS 选核</div>
<div class="dg-down">↓</div>
<div class="dg-node">NIC与收包对称，netfilter OUTPUT/POSTROUTING 在此经过事故四件套：backlog 溢出 · TIME_WAIT 洪水 · conntrack 满 · throttle 式背压</div>
</div>
</div>

图 12-1：协议栈收发全路径与经典事故点

### 一句话记忆

- **sk_buff**：快递车不换车厢，穿层全靠指针前后挪；
- **GRO/TSO**：收发对称的"大包化"减负工程，高吞吐第一功臣；
- **两条队列**：SYN 队列防洪水，accept 队列看应用——"偶发 connect 失败无日志"= 溢出丢包；
- **TIME_WAIT**：正常且有保护意义，洪水根因是短连接，解法是连接池；
- **BBR + fq**：延迟敏感与大带宽场景的现代答案，cubic+大缓冲是老病根；
- **conntrack**：NAT/K8s Service 的地基，也是静默丢包的隐形坑。
{% endraw %}
