---
title: NCCL双卡P2P带宽调优实录-ACS重定向
Author: Mango
top_img: transparent
tags:
  - AI
  - Research
  - AI Infra
categories:
  - AIInfra
abbrlink: 4d8cc5b9
date: 2026-12-16 12:36:31
cover:
---
最近在调试一台双卡服务器：两张 NVIDIA RTX PRO 4500 Blackwell（32GB，无 NVLink）挂在同一颗 Broadcom PEX890xx PCIe Gen5 交换机下。装好驱动执行 `nvidia-smi topo -m`，两卡拓扑关系显示为 `PIX`（经由单颗 PCIe Switch 互联）。按照这一拓扑，GPU 之间的 P2P 流量应当在交换机内部直接转发，不需要经过 CPU 根复合体（Root Complex，简称 RC）。

但实测 `nccl-tests` 时，数据明显偏低：`sendrecv` 和 `all_reduce` 的总线带宽（busbw）只有 **5.16 GB/s** 左右。对比社区里同款 PEX890xx 交换机搭配 RTX PRO 6000 的公开测试数据（busbw 37–41 GB/s），当前带宽只有正常水平的 12% 左右。

排查后确认，硬件与物理链路本身没有问题，原因是主板固件默认开启了 **PCIe ACS（Access Control Services）重定向**，导致交换机下的 P2P 流量全部被强制上送到根复合体折返。将 GPU 路径上三个桥设备的 ACS 控制寄存器清零后，裸 P2P 单向带宽从 14.5 GB/s 提升至 **53.6 GB/s**（双向合计 **~105 GB/s**），NCCL `sendrecv` 平均带宽恢复到 **41.05 GB/s**。

如果遇到类似的“`topo` 显示 `PIX`，但多卡通信带宽远低于预期”的情况，可以先用下面两条命令排查和在线验证（无需重启，立即生效）：

```bash
# 1. 检查桥设备是否开启了 ReqRedir+ 或 CmpltRedir+
sudo lspci -vvv | grep -E "^[0-9a-f]{2}:|ACSCtl:"

# 2. 将 GPU 路径上的根端口与交换机下行口 ACS Control 清零（BDF 替换为实际地址）
sudo setpci -s <根端口BDF> ECAP_ACS+0x6.w=0000
sudo setpci -s <交换机下行口BDF> ECAP_ACS+0x6.w=0000
```

下文记录完整的定位过程。中间因为自研的配置空间解析脚本漏检了 PCIe 扩展能力区，在 IOMMU 方向上走了一段弯路，也一并记录供参考。

---

## 测试环境与初始基线

机器的基础软硬件配置如下：

- **硬件平台**：浪潮/超擎 CQ7458-L 主板，Intel Xeon Silver 4510，Broadcom PEX890xx PCIe Gen5 交换机（`1000:c030`，rev b0），2× RTX PRO 4500 Blackwell 32GB（Dell 子系统 ID `0x1028`）。
- **系统与软件栈**：Ubuntu 24.04.5（内核 `6.8.0-41`，UEFI 启动），NVIDIA 开源内核模块驱动 `620.73.04`。CUDA `13.5.1`、NCCL `2.32.7` 和 `nccl-tests 2.22.0` 均以免 root 方式安装在 `$HOME` 目录下。

通过 `lspci -tv` 梳理出的 GPU 局部拓扑如下，全路径均协商在 PCIe Gen5（32 GT/s）x16：

```text
[CPU Root Complex]
  └── 15:01.0  Root Port (Gen5 x16)
        └── 16:00.0  PEX890xx Upstream Port
              ├── 17:01.0  PEX890xx Downstream Port ── GPU0
              └── 17:03.0  PEX890xx Downstream Port ── GPU1
```

初始运行 `nccl-tests`（`-b 1M -e 4G -f 2 -g 2 -n 50 -w 10`）时，`sendrecv` 平均 busbw 为 5.16 GB/s，`all_reduce` 为 5.02–5.43 GB/s。为了排除 NCCL 自身的协议、通道数或共享内存策略影响，先用 `cudaMemcpyPeerAsync` 测了一组裸 P2P 带宽基线：

```text
size     GPU0->1 (GB/s)   GPU1->0 (GB/s)
1MB          14.56            14.35
16MB         14.55            14.42
256MB        14.53            14.50
1GB          14.20            14.05
4GB          13.55            13.02

双向同时传输:  合计 ≈ 14.5 GB/s（单向各降至 ~7.2 GB/s）
```

这组数据有两个值得注意的特征：

第一，**单向带宽固定在 14.5 GB/s 左右**，约为 Gen5 x16 实际有效带宽（55–58 GB/s）的四分之一，且从 1MB 到 1GB 曲线十分平坦。这种形态通常不像队列深度不足或 BAR1 窗口映射开销（这类问题一般随传输尺寸变化明显），更像是受限于某条固定容量的通道。

第二，**双向并发的总带宽与单向基本相同**。PCIe 是全双工链路，如果两张卡确实在 PEX890xx 内部直接交换 TLP（事务层数据包），`GPU0 → GPU1` 和 `GPU1 → GPU0` 走的是各自独立的收发通道，双向合计带宽应接近单向的两倍（100+ GB/s）。双向各降一半，说明两个方向的流量在共享同一处单向带宽瓶颈。

---

## 常规链路检查与 IOMMU 排查弯路

先对照 `lspci -vvv` 和 `dmesg` 核查了常规的 PCIe 链路状态：负载下全路径保持 32 GT/s x16 无降速；AER 可纠正/不可纠正错误计数以及内核 `NVRM/Xid` 日志均无报错；GPU 与交换机端口均已开启 `RlxdOrd+`（Relaxed Ordering）；MaxPayload 为 GPU 硬件上限 256B；PEX 端口的 MaxReadReq 为 128B（GPU 为 4096B，该参数仅影响交换机自身发起的读请求，与 GPU 发起的 P2P 无关）；桥设备的 Memory Window 也完整覆盖了对端 GPU 的 BAR 地址区间。

排除物理链路异常后，优先怀疑的是 **PCIe ACS 或 IOMMU** 影响了 P2P 转发路径。

当时为了快速批量查看寄存器，我运行了一个之前自研的 Python 脚本 `pcie_decode.py` 扫描配置空间，脚本输出的结论是“全系统未发现 ACS 能力”。基于这个误报，排查方向被集中到了 IOMMU 地址翻译和电源管理上，随即添加了以下内核启动参数与模块配置：

```bash
# /etc/default/grub.d/99-z-iommu-pcie.cfg
GRUB_CMDLINE_LINUX="iommu=pt pcie_aspm=off pcie_port_pm=off"

# /etc/modprobe.d/nvidia-uvm-hmm.conf
options nvidia_uvm uvm_disable_hmm=1
```

重启系统后，确认所有 IOMMU Group 均已切换至直通的 `identity` 域，但复测 P2P 带宽依然维持在 14.5 GB/s，没有任何变化。

事后分析原因也很明确：`iommu=pt` 只是省去了 DMA 页表翻译开销。如果交换机直接在内部转发 TLP，流量本来就不会经过 IOMMU；反之，如果底层硬件强制将包上送到 RC，仅开启 `iommu=pt` 并不会改变数据的物理走向。

---

## 并发流量测试：确认数据实际路径

既然调整 IOMMU 没有效果，下一步需要确认 14.5 GB/s 的上限究竟来自哪段链路。验证方法很简单：同时注入路径已知的主机 DMA 流量（`H2D` / `D2H`），观察它与 P2P 是否存在带宽竞争。

为此编写了一个持续打流工具 `hold.cu`，每秒输出实时吞吐，将 GPU P2P 与主机 DMA 并行运行：

| 测试场景                      | 单独运行带宽   | 与 P2P 并发时带宽                            | 结果说明                        |
| ----------------------------- | -------------- | -------------------------------------------- | ------------------------------- |
| P2P（`GPU0 ↔ GPU1`）          | **14.44 GB/s** | —                                            | 基准上限                        |
| 主机上行 `D2H`（GPU1 → Host） | 10.98 GB/s     | P2P **7.15** + D2H **7.18** = **14.33 GB/s** | 两者平分 14.4 GB/s 的上行总容量 |
| 主机下行 `H2D`（Host → GPU0） | 20.50 GB/s     | P2P **11.4** + H2D **11.4** = **22.80 GB/s** | 两者共享下行通道容量            |

`D2H` 走的是“GPU → PEX 交换机 → 上行口 `16:00.0` → 根端口 `15:01.0` → CPU 内存控制器”这条上行链路。当它与 P2P 并发时，两者的带宽之和稳定维持在 14.4 GB/s。

这一结果直接说明了流量的实际走向：**P2P 流量并没有在 PEX890xx 交换机内部直接转发，而是占用了上行链路，绕经 CPU 根复合体折返（RC Hairpin）后再回到目标 GPU。**

```text
期望的 PIX 路径（交换机内直通）:
  GPU0 ──► 17:01.0 ──► [PEX890xx 内部转发] ──► 17:03.0 ──► GPU1

实际发生的折返路径（上送 RC）:
  GPU0 ──► 17:01.0 ──► 16:00.0 ──► 15:01.0 (经 CPU RC 折返，受限于 ~14.4 GB/s)
                                      │
  GPU1 ◄── 17:03.0 ◄── 16:00.0 ◄──────┘
```

注：该平台的 CPU RC 主机访问路径本身存在另一处独立瓶颈（单测主机 DMA 为 H2D 20.5 GB/s、D2H 12.2 GB/s，不属于本次 P2P 问题范畴），因此绕行 RC 的 P2P 流量也被限制在 14.4 GB/s；这也解释了前面“双向 P2P 合计等于单向”的现象——两个方向的 P2P 请求都需要经过 `16:00.0 → 15:01.0` 这一段上行链路。

---

## 定位根因：扩展配置空间中的 ACS 重定向

确认流量绕经了 RC 之后，说明硬件层面确实存在阻止交换机内部转发的配置。回过头直接用系统自带的 `lspci -vvv` 逐个核对桥设备，很快就找到了原因：

```text
15:01.0 (CPU 根端口):
    ACSCap:  SrcValid+ TransBlk+ ReqRedir+ CmpltRedir+ UpstreamFwd+ EgressCtrl- DirectTrans-
    ACSCtl:  SrcValid+ TransBlk- ReqRedir+ CmpltRedir+ UpstreamFwd+ EgressCtrl- DirectTrans-

16:00.0 (PEX 上行口):
    无 ACS 能力

17:01.0 (GPU0 所在 PEX 下行口):
    ACSCtl:  SrcValid+ TransBlk- ReqRedir+ CmpltRedir+ UpstreamFwd+ EgressCtrl- DirectTrans-

17:03.0 (GPU1 所在 PEX 下行口):
    ACSCtl:  SrcValid+ TransBlk- ReqRedir+ CmpltRedir+ UpstreamFwd+ EgressCtrl- DirectTrans-
```

路径上三个桥设备的 `ACSCtl` 寄存器原始值均为 `0x001d`，其中 **`ReqRedir+`（Request Redirect）和 `CmpltRedir+`（Completion Redirect）均处于开启状态**。

再检查此前 `pcie_decode.py` 的实现，发现该脚本只遍历了传统 PCI 配置空间（`0x00–0xFF`）的标准 Capability 链表，而 **ACS 位于 PCIe 扩展配置空间（`0x100–0xFFF`）的 Extended Capability（ECAP）链表中**，因此被脚本整体漏检。

按照 PCIe 规范，当交换机下行口的 `ReqRedir` 和 `CmpltRedir` 置位时，端口收到发往同交换机其他下行口的 P2P 请求后不能在内部直接路由，必须统一上送至根复合体交由上游裁决（主要用于虚拟化和 SR-IOV 场景下的 IOMMU 隔离与地址检查）。这正是 NCCL 官方排障指南中提到的 *"PIX topology behaves like PHB"* 对应的硬件机制。

至于为什么同一款 PEX890xx 交换机在不同机器上表现不同，主要取决于主板固件的默认策略：消费级或部分工作站 BIOS 默认不启用 ACS 重定向，而服务器主板为了保证虚拟化设备直通的隔离安全性，固件初始化时通常会默认开启所有端口的 ACS Control。

---

## 修复与持久化配置

### 1. 在线修改验证

无需进 BIOS 或重启机器，直接使用 `setpci` 将 GPU 路径上三个桥设备的 ACS Control 寄存器（`ECAP_ACS` 偏移 `+0x6` 处的 16-bit 寄存器）清零即可：

```bash
sudo setpci -s 15:01.0 ECAP_ACS+0x6.w=0000   # CPU 根端口
sudo setpci -s 17:01.0 ECAP_ACS+0x6.w=0000   # GPU0 对应的 PEX 下行口
sudo setpci -s 17:03.0 ECAP_ACS+0x6.w=0000   # GPU1 对应的 PEX 下行口
```

实际操作时需根据本机拓扑替换 BDF 地址：先通过 `nvidia-smi topo -m` 或 `lspci -tv` 确认 GPU 所在分支，**仅清理 GPU 路径上的根端口与交换机下行口**，网卡、存储等其他分支设备的 ACS 保持默认，避免影响其他设备的隔离属性。

执行完毕后立即重跑 `hold.cu`，单向 P2P 带宽恢复至 **53.63 GB/s**（持续测试 8 秒，稳定在 53.5–53.7 GB/s），双向并发合计达到 **~105 GB/s**。同时复测主机 DMA（H2D 20.5 GB/s，D2H 12.4 GB/s），表现与修改前一致，未产生副作用。

### 2. 开机持久化

`setpci` 对寄存器的修改在重启后会被主板固件重置回 `0x001d`（若不做持久化，节点重启后性能会静默回退）。可以通过配置一个 `systemd` oneshot 服务在开机阶段自动应用：

```ini
# /etc/systemd/system/pci-acs-p2p-off.service
[Unit]
Description=Disable PCIe ACS P2P redirection on GPU switch path
After=sysinit.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/bin/setpci -s 15:01.0 ECAP_ACS+0x6.w=0000
ExecStart=/usr/bin/setpci -s 17:01.0 ECAP_ACS+0x6.w=0000
ExecStart=/usr/bin/setpci -s 17:03.0 ECAP_ACS+0x6.w=0000

[Install]
WantedBy=multi-user.target
```

启用该服务：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now pci-acs-p2p-off
```

前面排查过程中添加的内核参数（`iommu=pt pcie_aspm=off pcie_port_pm=off`）及 `nvidia_uvm` 配置（`uvm_disable_hmm=1`）虽非本次问题的根因，但属于多卡环境下的常规配置，实测无负面影响，因此予以保留。此外，在默认 256MB BAR1 大小下测试 4GB 数据传输仍能保持 53+ GB/s，说明 BAR1 / ReBAR 在当前场景下不构成瓶颈，无需额外调整。

后续如需回滚上述全部修改，执行以下命令并重启即可恢复默认状态：

```bash
sudo systemctl disable --now pci-acs-p2p-off
sudo rm -f /etc/default/grub.d/99-z-iommu-pcie.cfg /etc/modprobe.d/nvidia-uvm-hmm.conf
sudo update-grub
```

---

## 修复后的 NCCL 测试结果

修复完成后，基于 NCCL 2.32.7 重新运行了完整的 `nccl-tests`（单进程双卡 `-g 2`，每项 100 次迭代，覆盖 1MB–4GB 大消息吞吐和 8B–64MB 小消息延迟），数据校验均无错误。

大消息总线带宽（busbw，单位 GB/s）如下：

| 消息大小   |  sendrecv | all_reduce | all_gather | reduce_scatter |
| ---------- | --------: | ---------: | ---------: | -------------: |
| 1MB        |     30.43 |      25.56 |      18.30 |          14.14 |
| 16MB       |     42.26 |      37.32 |      32.25 |          29.71 |
| 256MB      |     43.42 |      39.95 |      34.61 |          34.97 |
| 1GB        |     43.61 |      41.43 |      36.81 |          36.97 |
| 2GB        |     43.47 |      41.81 |      37.65 |          37.87 |
| 4GB        | **43.63** |  **42.47** |      37.29 |      **38.93** |
| **平均值** | **41.05** |  **37.48** |  **32.60** |      **31.01** |

（注：双卡场景下 `all_gather` 与 `reduce_scatter` 的 `busbw = algbw / 2`，两者对应的 `algbw` 峰值分别为 80.18 GB/s 和 77.87 GB/s。）

小消息延迟方面，8 字节 `sendrecv` 延迟为 **8.69 µs**（`all_reduce` 包含 reduce + broadcast 两阶段，延迟为 35.44 µs），64KB 消息延迟在 **~12 µs** 量级，64MB 时 `sendrecv` busbw 达到 42.66 GB/s，符合 PCIe Gen5 交换机直连的正常表现。

修复前后的主要指标对比汇总如下：

| 测试项                      | 修复前（ACS 开启） |           修复后（ACS 关闭） | 提升倍数 |
| --------------------------- | -----------------: | ---------------------------: | -------- |
| 裸 P2P 单向（1MB–1GB）      |   14.35–14.56 GB/s |           **53.3–56.5 GB/s** | ~3.7×    |
| 裸 P2P 双向合计             |         ~14.5 GB/s |                **~105 GB/s** | ~7.2×    |
| NCCL `sendrecv` busbw       |          5.16 GB/s | **41.05 GB/s**（峰值 43.68） | ~8.0×    |
| NCCL `all_reduce` busbw     |     5.02–5.43 GB/s | **37.48 GB/s**（峰值 42.47） | ~7.5×    |
| NCCL `all_gather` busbw     |          5.08 GB/s | **32.60 GB/s**（峰值 40.09） | ~6.4×    |
| NCCL `reduce_scatter` busbw |          5.02 GB/s | **31.01 GB/s**（峰值 38.93） | ~6.2×    |
| 主机 DMA（H2D / D2H）       |   20.5 / 12.2 GB/s |             20.5 / 12.4 GB/s | 无变化   |

修复后的各项数据与社区同款 PEX890xx 平台（8 卡 RTX PRO 6000 关闭 ACS 后 busbw 37–41 GB/s、裸 P2P 单向 ~54 GB/s / 双向 ~103 GB/s）基本一致。

---

## 小结与排查建议

结合本次排障过程，整理几条多卡 PCIe P2P 性能排查的实用经验：

1. **优先核查 `ACSCtl`，并用 `lspci -vvv` 交叉确认**。当 `nvidia-smi topo -m` 显示为 `PIX` 或 `PXB` 但实测带宽明显偏低时，第一步应执行 `lspci -vvv | grep -E "ACSCap|ACSCtl"` 检查桥设备的 `ReqRedir` 与 `CmpltRedir` 位。若自行编写脚本读取配置空间，需要注意解析 `0x100` 之后的 Extended Capability 链表（ACS、ARI、ATS、LTR 等均在此区域），避免因工具漏检误导排查方向。
2. **对比单向与双向带宽判断是否存在共享瓶颈**。全双工链路上的正常交换机内 P2P，双向并发总带宽应接近单向的两倍。如果测出“双向总和 ≈ 单向”，说明两个方向大概率共享了同一段单向通道（典型情况即流量上送至上行链路并经 RC 折返）。
3. **带宽固定封顶时，可通过并发流量测试确认实际路径**。相比反复修改内核参数重启验证，直接让路径已知的 `H2D`/`D2H` 负载与 P2P 并发运行，观察两者总带宽是否受限于同一上限，能更快判断流量的真实物理走向。

### 参考资料

- gpusmith, *PCIe Switch Topologies for 8-GPU Servers: P2P, ACS, IOMMU* (2026-10)
- NVIDIA NCCL Documentation: *Troubleshooting — PCI Access Control Services (ACS)*
- VoIPmonitor Hardware Notes: *RTX PRO 6000 + Broadcom PEX890xx P2P & BAR1 Benchmarks*