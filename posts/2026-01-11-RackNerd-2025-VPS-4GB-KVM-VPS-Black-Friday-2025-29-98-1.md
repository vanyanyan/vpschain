# RackNerd：2025黑五美西VPS测评4GB KVM VPS (Black Friday 2025) ＄29.98测评

📅 发布：`2026-01-11` | 🔄 更新：`2026-04-09` | 📂 分类：`评测` | 🏷️ 标签：`Racknerd` `vps` `建站` `性价比` `美西`

> [⬅️ 返回文章总目录](../README.md) · [🔗 阅读官网原文](https://vpschain.nemoy.de/test/2026/01/11/RackNerd-2025-VPS-4GB-KVM-VPS-Black-Friday-2025-29-98-1.html) · [🌐 VPSChain 官网](https://vpschain.nemoy.de) · [📢 Telegram 补货监控频道](https://t.me/vpschain)

---

## 简介

[RackNerd](https://my.racknerd.com/aff.php?aff=17768)是一家成立于 2019 年的国外 VPS 主机商，数据中心在美国洛杉矶、圣何塞、达拉斯、芝加哥和荷兰阿姆斯特丹、法国斯特拉斯堡等地。因其价格实惠、配置高、流量大、工单回复及时，已经获得了国内外众多 VPS 玩家的认可。由于经常搞促销优惠活动推出价格非常低且配置很高的套餐，曾经一度被怀疑过是一个要跑路的商家。它家虽然只是常规的中国大陆 BGP 直连线路，但实际体验很不错。而且优惠套餐卖完后不会补货，使其有成为传家宝的潜质。根据其近几年的发展和口碑来看，RackNerd[2] 是便宜 VPS 商家中最值得推荐的之一，也是建站及搭建测试环境的首选性能VPS服务商。

## 官网
[racknerd.com](https://my.racknerd.com/aff.php?aff=17768)

## 套餐内容

套餐|CPU|内存|硬盘|流量及带宽|IP
:--:|:--:|:--:|:--:|:--:
4 GB KVM VPS (Black Friday 2025)|3v CPU|4GB|65GB SSD|6.5TB@1Gbps|1xIPv4
从配置来看，几乎可以说是硬件量大管饱，大带宽的同时几乎是不限制流量，是个人博客及测试的不二之选。

## 线路优化
经过实际测试，国内路由为普通线路，电信、联通、移动分别走各自的骨干网络，电信为163，联通为4837，移动则是CMI，网络性能方面，这台vps网络很依赖于国内各地区及运营商的实际情况，有些地区非常稳定且优秀，有些则不然。运营商网络访问方面，电信联通优于移动。

## 特色亮点
Racknerd对于ip的政策是

> 如果您的IP在开通24小时内被中国墙了，我们可以免费更换IP，订单如果超出24小时，我们会收取$3每个IP的一次性更换收费。

## 基本配置

```
Basic System Information:
---------------------------------
Uptime     : 2 days, 49 hours, 0 minutes
Processor  : Intel(R) Xeon(R) CPU E5-2695 v2 @ 2.40GHz
CPU cores  : 3 @ 2399.998 MHz
AES-NI     : ✔ Enabled
VM-x/AMD-V : ❌ Disabled
RAM        : 3.8 GiB
Swap       : 2.0 GiB
Disk       : 66.0 GiB
Distro     : Debian GNU/Linux 12 (bookworm)
Kernel     : 6.8.0-90-generic
VM Type    : KVM
IPv4/IPv6  : ✔ Online / ❌ Offline

IPv4 Network Information:
---------------------------------
ISP        : Multacom Corporation
ASN        : AS35916 MULTACOM CORPORATION
Host       : Brander Group Inc
Location   : Los Angeles, California (CA)
Country    : United States

fio Disk Speed Tests (Mixed R/W 50/50) (Partition -):
---------------------------------
Block Size | 4k            (IOPS) | 64k           (IOPS)
  ------   | ---            ----  | ----           ---- 
Read       | 73.35 MB/s   (18.3k) | 893.86 MB/s  (13.9k)
Write      | 73.54 MB/s   (18.3k) | 898.57 MB/s  (14.0k)
Total      | 146.90 MB/s  (36.7k) | 1.79 GB/s    (28.0k)
           |                      |                     
Block Size | 512k          (IOPS) | 1m            (IOPS)
  ------   | ---            ----  | ----           ---- 
Read       | 812.27 MB/s   (1.5k) | 697.20 MB/s    (680)
Write      | 855.43 MB/s   (1.6k) | 743.63 MB/s    (726)
Total      | 1.66 GB/s     (3.2k) | 1.44 GB/s     (1.4k)

Geekbench 5 Benchmark Test:
---------------------------------
Test            | Value                         
                |                               
Single Core     | 527                           
Multi Core      | 1475                          
Full Test       | 
 SysBench CPU 测试 (Fast Mode, 1-Pass @ 5sec)
---------------------------------
 1 线程测试(单核)得分:          741 Scores
 3 线程测试(多核)得分:          2220 Scores
 SysBench 内存测试 (Fast Mode, 1-Pass @ 5sec)
---------------------------------
 单线程读测试:          14645.35 MB/s
 单线程写测试:          12992.21 MB/s
```

## IP质量
![image.png][1]
![image.png][2]
![image.png][3]

## 网络质量三网回程
![image.png][4]
![image.png][5]

## iperf3测试
![image.png][6]

*注意：本文以指导建站和搭建测试环境为测试方向，测试表现基于本地测试环境及现时表现，不构成购买依据，购买判断需以自行测试为准，购买vps并使用需注意购买者地区法律要求，不可用于法律限制的用途。*

  [1]: https://vpschain.nemoy.de/usr/uploads/2026/04/12458448.png
  [2]: https://vpschain.nemoy.de/usr/uploads/2026/04/393595046.png
  [3]: https://vpschain.nemoy.de/usr/uploads/2026/04/814104152.png
  [4]: https://vpschain.nemoy.de/usr/uploads/2026/04/2909679817.png
  [5]: https://vpschain.nemoy.de/usr/uploads/2026/04/1572524545.png
  [6]: https://vpschain.nemoy.de/usr/uploads/2026/04/4203753858.png

---

### 📬 关注 VPSChain

- 🌐 **官方网站**：[https://vpschain.nemoy.de](https://vpschain.nemoy.de) — 查看更多海外优化线路 VPS 深度评测与选购指南
- 📢 **Telegram 补货与优惠推送**：[https://t.me/vpschain](https://t.me/vpschain) — 24 小时监控 DMIT / 搬瓦工 / VMISS / SaltyFish 等热门优化机型库存
- ⭐ **GitHub 文章镜像**：如果本文对你有帮助，欢迎给 [vanyanyan/vpschain](https://github.com/vanyanyan/vpschain) 点一个 Star！
- ⬅️ [返回文章总目录](../README.md)
