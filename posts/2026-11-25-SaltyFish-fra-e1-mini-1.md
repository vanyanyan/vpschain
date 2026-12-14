# SaltyFish（咸鱼云）法兰克福 fra.e1.mini 测评

📅 发布：`2026-11-25` | 📂 分类：`评测` | 🏷️ 标签：`Elite Network` `SaltyFish` `咸鱼云` `德国VPS` `欧洲VPS` `法兰克福`

> [⬅️ 返回文章总目录](../README.md) · [🔗 阅读官网原文](https://vpschain.nemoy.de/test/2026/11/25/SaltyFish-fra-e1-mini-1.html) · [🌐 VPSChain 官网](https://vpschain.nemoy.de) · [📢 Telegram 补货监控频道](https://t.me/vpschain)

---

随着跨境业务和 AI 应用部署需求的增加，海外云服务器的价值不再只取决于基础配置，线路质量、晚高峰抗压能力与 IP 纯净度同样重要。SaltyFish（咸鱼云）旗下的 `fra.e1.mini` 基于德国法兰克福节点，主打 Elite Network 中国大陆优化线路与高达 2.5Gbps 的超大带宽端口。本文将从双程网络路由、忙闲时段测速表现、IP 纯净度以及硬件计算效能等方面展开实测，评估其在欧洲跨境访问、AI 应用接入和轻量级业务部署中的真实表现。
> 🔥 **热门机型缺货提醒 & 实时补货监控**
> SaltyFish `fra.e1.mini` 及旗下高性价比优化机型常年处于无货状态。不想错过下次放货或限时循环折扣？欢迎立即订阅 Telegram 补货监控频道：[**VPSChain 补货与优惠推送（t.me/vpschain）**](https://t.me/vpschain)，24 小时自动监控 SaltyFish 等热门厂商库存变动，补货秒级推送！
## 厂商简介
[SaltyFish（咸鱼云）](https://portal.saltyfish.io/aff.php?aff=790)是一家专注于中国大陆方向优化线路的海外云基础设施服务商，机房覆盖德国法兰克福、美国圣何塞、西雅图及荷兰阿姆斯特丹等核心节点。相比低价超售型主机商，SaltyFish 更侧重于精品网络接入与长期运行稳定性，支持中文工单及支付宝等便捷付款方式。
[SaltyFish 产品主页](https://portal.saltyfish.io/aff.php?aff=790)
## 产品线路体系
SaltyFish 官网商城直接按“地区 + 网络等级”划分产品分类，不同系列在回程骨干网与端口带宽上各有侧重，方便用户按目标区域与预算精准选择：
**SaltyFish 线路体系说明：**
需要说明的是，本文评测对象为 **Frankfurt - Elite Network** 下的入门款 [`fra.e1.mini`](https://portal.saltyfish.io/aff.php?aff=790&gid=25)。下方配置与价格信息以该套餐为参考，其核心亮点在于以季付入门价格提供了 **2.5Gbps** 大端口与双程大陆优化网络。
| 官网产品系列（地区与线路） | 网络定位 | 核心线路特征 | 查看该系列机型列表 |
| :--- | :--- | :--- | :--- |
| **Frankfurt - Premium Network** | 欧洲顶级优化 | 德国法兰克福，三网回程电信 CN2 GIA 专线 | [查看法兰克福 Premium 列表](https://portal.saltyfish.io/aff.php?aff=790&gid=14) |
| **Frankfurt - Elite Network（本次评测）** | **欧洲双程优化** | **德国法兰克福，去程 CN2/AS10099/CMI + 回程 AS9929/AS10099/CMI** | [查看法兰克福 Elite 列表](https://portal.saltyfish.io/aff.php?aff=790&gid=25) |
| **Amsterdam - Premium Network** | 欧洲顶级优化 | 荷兰阿姆斯特丹，三网回程电信 CN2 GIA 专线 | [查看阿姆斯特丹 Premium 列表](https://portal.saltyfish.io/aff.php?aff=790&gid=22) |
| **San Jose - Premium Network** | 美西顶级优化 | 美国圣何塞，三网回程电信 CN2 GIA 专线 | [查看圣何塞 Premium 列表](https://portal.saltyfish.io/aff.php?aff=790&gid=15) |
| **San Jose - Elite Network** | 美西高端优化 | 美国圣何塞，三网优化回程（AS9929 / CMIN2） | [查看圣何塞 Elite 列表](https://portal.saltyfish.io/aff.php?aff=790&gid=18) |
| **San Jose - Standard Network** | 美西常规优化 | 美国圣何塞，联通 AS4837 回程 + 大流量混合线路 | [查看圣何塞 Standard 列表](https://portal.saltyfish.io/aff.php?aff=790&gid=1) |
| **Seattle - Lite Network** | 美西轻量优化 | 美国西雅图，NTT + Cogent + ChinaNet 混合优化，高性价比 | [查看西雅图 Lite 列表](https://portal.saltyfish.io/aff.php?aff=790&gid=26) |
## 产品配置与价格参考
| 项目 | 产品信息 |
| :--- | :--- |
| 产品型号 | SaltyFish - `fra.e1.mini` |
| 地区 | 德国 法兰克福（Frankfurt） |
| CPU | 1 核（AMD EPYC 架构） |
| 内存 | 1GB |
| 硬盘 | 15GB SSD |
| 流量 | 1000GB / 月 |
| 带宽 | 2.5Gbps |
| 价格 | $22.50 USD / 季（折合 $7.50 / 月） |
| 线路情况 | Elite Network（China Mainland Optimized） |
| 当前库存 | 热门款缺货中 |
| 购买 / 蹲货 | [点击前往官网查看库存 / 同系现货](https://portal.saltyfish.io/aff.php?aff=790&gid=25) |
> 📢 **官网显示 `无货` 买不到？**
> * **订阅补货推送**：电报加入 [**t.me/vpschain**](https://t.me/vpschain) 并开启通知，放货第一时间抢购；
> * **查看同系现货**：也可直接通过 [SaltyFish 专属入口](https://portal.saltyfish.io/aff.php?aff=790) 查看法兰克福或圣何塞其他在售配置。
## 实测
**测试说明**：在进入具体测试之前，先说明本次评测的数据来源：网络部分结合 Globalping 分布式探针去程追踪、`mtr -z` 回程路由追踪、闲时（12:20 CST）与晚高峰（22:07 CST）双时段 Speedtest 测速、ITDog 全国多地 Ping 探测以及主流网站 TCP Ping 测试；IP 部分参考主流风险评级数据库与流媒体/AI 解锁检测结果；硬件部分采用 Geekbench 5 与 Sysbench 进行跑分，磁盘部分通过 fio 测试 4K 至 1M 混合读写 I/O。
### 一、网络拓扑与双程三网优化路由解析
服务器物理位置位于德国法兰克福，IP 归属 `AS41378 (Kirino LLC)`。结合 BGP 互联拓扑与双向路由追踪实测，该节点在中国大陆方向实现了去程与回程双向优化：
![BGPtools][1]
**三网去程实测（国内 → 法兰克福）**
* **中国电信**：省级出口切入 `59.43.*`（CN2）→ `CTCN2.DE.FRK.CTGNet`（`5.154.156.*`，AS23764）直连落地（北京 169–179 ms / 广州 168–183 ms）。
* **中国联通**：`219.158.*` 切入 **AS10099**（China Unicom Global）精品网直连落地（北京 120–132 ms / 上海 146.3 ms）。
* **中国移动**：`221.183.*` 转 `223.120.*`（移动 CMI 国际专线）直连落地（北京 120–143 ms）。
**三网回程实测（法兰克福 → 国内）**
* **中国电信**：上海、深圳回程走联通 **AS9929** 精品网；北京走 **AS10099** 直连转北京电信 AS4847 落地（161.2 ms）。
* **中国联通**：上海、深圳回程走联通 **AS9929** 精品网；北京走 **AS10099** 直连北京联通 AS4808 落地（113.9–122.1 ms）。
* **中国移动**：北京、上海、深圳全线走 **移动 CMI** 国际专线直连回国。
| 运营商 | 去程实测路径（国内 → 法兰克福） | 回程实测路径（法兰克福 → 国内） |
| :--- | :--- | :--- |
| **中国电信** | 59.43 CN2 + CTGNet 国际段直连 | 上海/深圳走联通 AS9929；北京走 AS10099 直连 |
| **中国联通** | 联通 AS10099 国际精品网直连 | 上海/深圳走联通 AS9929；北京走 AS10099 直连 |
| **中国移动** | 移动 CMI 国际精品专线直连 | 北京/上海/深圳全线走移动 CMI 直连 |
### 二、实测网络吞吐与国内连通性
为了验证这套欧洲双程优化路由及 2.5Gbps 大端口的真实抗压能力，本次评测分别在**非晚高峰（12:20 CST）**与**晚高峰（22:07 CST）**进行了对比测试。
#### 1. 晚高峰与非晚高峰吞吐量对比
晚高峰时段测速方面，该机型的端口吞吐表现不仅没有衰减，甚至跑出了略高于标称 2.5Gbps 的满血成绩。
* **非晚高峰测速（12:20 CST）**：法兰克福本地节点（Plusnet GmbH）下载带宽达到 **2895.53 Mbps**，上传带宽为 **3010.09 Mbps**，Ping 值为 0.36 毫秒，丢包率 0.0%（[Ookla 官方测速验证](https://www.speedtest.net/result/c/56fd2c3c-4f6f-45fe-a0ed-36a8351b7759)）。
![speedtest_daytime.png][2]
* **晚高峰测速（22:07 CST）**：下载带宽稳定保持在 **2894.78 Mbps**，上传带宽高达 **3010.53 Mbps**，Ping 值为 0.42 毫秒，丢包率依然为 0.0%（[Ookla 官方测速验证](https://www.speedtest.net/result/c/f6312a49-9985-4695-a614-a335901de778)）。
![speedtest_night.png][3]
这种全天候几乎零波动的 3Gbps 级双向吞吐，充分说明 SaltyFish 法兰克福核心节点的母鸡带宽冗余极为充沛。（注：使用第三方脚本直连国内测速点时因海外机房 IP 触发测速平台防刷限流未出结果，国内三网实际连通性请参考下方 ITDog 多地实测。）
#### 2. ITDog 全国多地 Ping 值概况
从 ITDog 在闲时与晚高峰两个时段的多地探测结果来看，全国绝大多数省份节点均呈现健康的绿色状态，晚高峰期间同样无大面积超时与丢包现象。
![ping_mini.png][4]
* **全网延迟表现**：整体延迟分布高度均衡，北方及沿海核心地区（如北京、上海、广州方向）实测往返延迟稳定在 **120ms – 180ms** 区间，完全符合德国法兰克福直连优化线路的理想水准。
**备注**：测速结果基于评测时的网络环境获取，仅供参考。实际使用体验会受到本地网络、运营商线路、访问时段、目标节点负载、国际出口拥塞情况以及路由策略变动等因素影响，不同地区和不同时段的测速表现可能存在差异。
### 三、IP 纯净度与流媒体本地化特征
* **地理属性与风险评分**：分配的 IP 归属 `AS41378 (Kirino LLC)`，使用地精准定位德国黑森州法兰克福（`[DE]`，注册地 `[AU]`），属于广播型机房 IP。尽管并非住宅原生 IP，但在各大风控数据库中评级极低——**Scamalytics 0 分（低风险）、AbuseIPDB 0%（低风险）、ipapi 0.00%（极低风险）、IP2Location 3 分（低风险）**，423 个黑名单库中 418 个保持正常（[查看完整 IP 检测报告](https://Report.Check.Place/ip/25A9P4ONQ.svg)）。
* **流媒体与 AI 解锁**：实现了 **ChatGPT 德国 `[DE]` 原生解锁**，同时支持 TikTok、YouTube、Amazon Prime Video 德国区原生解锁；Netflix 为 DNS 解锁（仅自制剧），Disney+ 暂不支持；Reddit 对未登录的机房 ASN 有常规屏蔽，登录账号后可正常使用。结合 TCP 443 端口连接测试来看，无论是闲时还是晚高峰，该节点连接 Google、Gemini、Claude、ChatGPT 等核心 AI 与开发服务的丢包率均为 **0%**，平均延迟稳定在 **2.5ms – 8.2ms** 之间。
为了更直观地展示网络连通性，以下提取了核心主流网站和 AI 服务在闲时（12:26 CST）与晚高峰（22:08 CST）的 TCP Ping 实测数据：
| 网站名称 | 目标域名 | 闲时平均延迟 (ms) | 晚高峰平均延迟 (ms) | 丢包率 |
| :--- | :--- | :--- | :--- | :--- |
| Google | www.google.com | 2.88 | 2.82 | 0% |
| Gemini | gemini.google.com | 4.99 | 4.78 | 0% |
| Claude | claude.ai | 3.41 | 3.77 | 0% |
| ChatGPT | chatgpt.com | 6.57 | 8.21 | 0% |
| Midjourney | www.midjourney.com | 4.15 | 6.20 | 0% |
| GitHub | github.com | 3.58 | 4.24 | 0% |
| GitLab | gitlab.com | 3.37 | 6.48 | 0% |
| Cloudflare | www.cloudflare.com | 2.49 | 5.31 | 0% |
| Google Cloud | cloud.google.com | 4.27 | 4.80 | 0% |
* **邮局**：本地 25 端口出站处于阻断状态，不适合直接部署自建邮件发信服务器。
> 💡 **抢购提示**：由于 `fra.e1.mini` 兼具双程优化线路与 2.5Gbps 大端口，每次补货往往在几分钟内售罄。建议提前关注 [**t.me/vpschain**](https://t.me/vpschain) 补货监控频道，不错过下一波上车机会。
### 四、核心硬件效能与计算基准
除了亮眼的双程网络与端口吞吐外，该机型在底层硬件素质上同样超出了常规入门小鸡的水准。其基于 KVM 全虚拟化架构，系统为 Debian 12（默认开启 `bbr + fq` 拥塞控制），配备 1 核 CPU、1GB 内存与 15GB SSD。
* **计算核心**：宿主机采用了 **AMD EPYC** 架构处理器，核心主频为 2.45GHz（支持 AES-NI 指令集）。在 Sysbench 单线程测试中跑出了 **3419.52 events/sec** 的高分（10 秒内完成 34,198 次事件，平均延迟仅 0.29 ms），单核性能大幅领先常见的老一代 Xeon 节点（[查看 Geekbench 5 官方测试报告](https://browser.geekbench.com/v5/cpu/24840928)）。
* **内存与磁盘**：973 MiB 可用物理内存配置下（建议日常开启 1GB–2GB Swap 以防内存溢出），Sysbench 内存读取速度为 **6696.88 MiB/s**，写入速度为 **5686.42 MiB/s**。15GB 硬盘安装系统后剩余约 8.4GB 可用空间，YABS fio 50/50 混合读写实测数据如下：
| 块大小 | 混合读取 (IOPS) | 混合写入 (IOPS) | 总吞吐量 (总 IOPS) |
| :--- | :--- | :--- | :--- |
| **4K** | 45.07 MB/s (11.0k) | 45.15 MB/s (11.0k) | 90.22 MB/s (22.0k) |
| **64K** | 549.75 MB/s (8.3k) | 552.64 MB/s (8.4k) | 1.10 GB/s (16.8k) |
| **512K** | 538.18 MB/s (1.0k) | 566.77 MB/s (1.0k) | 1.10 GB/s (2.1k) |
| **1M** | 532.34 MB/s (507) | 567.79 MB/s (541) | 1.10 GB/s (1.0k) |
整体来看，4K 随机混合读写达到 22k IOPS，64K 至 1M 大块顺序吞吐稳定在 1.10 GB/s，磁盘 I/O 素质非常扎实，足以轻松支撑代理转发、轻量级容器与 API 网关业务。
### 五、综合评价与适用场景
**优缺点速览：**
* 优势集中在 **三网去程 CN2/AS10099/CMI + 回程 AS9929/AS10099/CMI 双程优化**、**实测近 3Gbps 双向大端口且晚高峰零衰减**、**AMD EPYC 强劲单核性能**，以及极低的 IP 风险评分与 ChatGPT 原生解锁。
* 不足则是 1 核 1GB 内存与 15GB 硬盘偏紧凑（重负载下建议搭配 Swap），25 端口默认封禁不支持自建邮局，且常年处于缺货状态需要蹲守补货。
SaltyFish `fra.e1.mini` 是一款特征非常鲜明的“双程精品欧洲线路、超大端口、轻算力高主频”服务器。从实测结果来看，其双程优化线路与带宽冗余在晚高峰环境下依然展现出极强的稳定性与抗波动能力。
无论是用于搭建欧洲方向高速中转节点、跨境办公协同、AI API 聚合网关，还是承载轻量级 Webhook、自动化 Bot 与欧洲区业务展示站，这款机型都能提供出色的响应速度与在线率。如果你同时需要美西节点做对比或双线互补，也可以参考此前实测的《VMRACK L3测评》；若你正打算入手这台德国优化小钢炮，可通过下方入口查看库存或订阅频道等待补货：
* **SaltyFish 咸鱼云官网入口**：[点击前往官网查看最新配置与库存](https://portal.saltyfish.io/aff.php?aff=790)
* **Telegram 实时补货监控频道**：[**t.me/vpschain**](https://t.me/vpschain)（热门优化 VPS 补货监控、优惠码播报与真实测评

  [1]: https://vpschain.nemoy.de/usr/uploads/2026/11/3940527375.png
  [2]: https://vpschain.nemoy.de/usr/uploads/2026/11/1626073414.png
  [3]: https://vpschain.nemoy.de/usr/uploads/2026/11/4039817364.png
  [4]: https://vpschain.nemoy.de/usr/uploads/2026/11/1724034324.png

---

### 📬 关注 VPSChain

- 🌐 **官方网站**：[https://vpschain.nemoy.de](https://vpschain.nemoy.de) — 查看更多海外优化线路 VPS 深度评测与选购指南
- 📢 **Telegram 补货与优惠推送**：[https://t.me/vpschain](https://t.me/vpschain) — 24 小时监控 DMIT / 搬瓦工 / VMISS / SaltyFish 等热门优化机型库存
- ⭐ **GitHub 文章镜像**：如果本文对你有帮助，欢迎给 [vanyanyan/vpschain](https://github.com/vanyanyan/vpschain) 点一个 Star！
- ⬅️ [返回文章总目录](../README.md)
