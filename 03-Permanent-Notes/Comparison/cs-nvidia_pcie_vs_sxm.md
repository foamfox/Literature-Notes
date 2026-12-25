---
type: permanent
subtype: comparison
status: 🟢成熟
created: 2026-12-22
tags: [hpc, gpu, cuda, 计算机体系结构, 并行计算]
domain: [高性能计算, 计算机体系结构]
aliases: [NVIDIA GPU 服务器选型, A100 PCIe 与 SXM4, H100 PCIe 与 SXM5]
compared-entities: [NVIDIA PCIe 插卡, NVIDIA SXM 模块]
comparison-type: concept
source-literature: [NVIDIA A100 规格, NVIDIA HGX A100, NVIDIA Fabric Manager User Guide, NVIDIA Hopper Tuning Guide, Lenovo Press LP1734, Lenovo Press LP1732, NVIDIA CUDA Programming Guide, NVIDIA MIG User Guide, NVIDIA System Management Interface, 高品质服务器找我 2025, BooBoo 2025]
---

# NVIDIA GPU 服务器选型：PCIe 插卡与 SXM 模块

**同样标着 600 GB/s，八张 A100 PCIe 卡配四组 NVLink 桥，能替代一块 HGX A100 八卡底板吗？** 如果任务只在固定的两张卡之间交换数据，两种配置都能提供这个双向峰值。但在桥接方案中，GPU 0 与 GPU 1 配对后，就不能再通过这组桥访问 GPU 2。HGX A100 八卡底板用 NVSwitch 交换芯片连接所有 GPU，GPU 0 可以通过 NVLink 与其余七张卡中的任意一张通信。[A100 规格][a100] · [HGX A100 拓扑][hgx]

选型时先看**一个任务需要几张卡、哪些卡要频繁交换数据**。八个独立算例可以各用一张卡。把一个算例拆到八张卡上，才需要进一步查清分区之间的通信路径和等待时间。

## 1. 插卡和模块分别装在哪里？

PCIe（PCI Express）既是总线标准，也常用来指插入标准插槽的扩展卡。SXM 指安装在专用 GPU 底板上的模块。**SXM GPU 仍可通过 PCIe 与主机通信**。NVLink 是 GPU 之间的高速链路，NVSwitch 负责在多条 NVLink 之间转发数据。是否配有交换芯片取决于底板设计。[A100 规格][a100] · [HGX A100 底板][hgx]

| 比较维度 | PCIe 插卡 | SXM 模块 |
| --- | --- | --- |
| 安装与扩容 | 核对服务器支持清单、插槽间距、通道数、辅助供电和风道 | 核对模块代际与底板。A100 SXM4、H100 SXM5 各有配套平台，不能直接装进 PCIe x16 插槽 |
| 散热 | 常见双槽被动散热卡依靠机箱风扇送风，空出两个槽位仍需核对散热能力 | 按整机配置核对风冷或液冷、供电和机柜散热预算 |
| 机内多卡通信 | 支持桥接的型号可两两配对，跨组通信要另查 PCIe 路径和对等访问能力 | 有些底板让 GPU 彼此直连，有些通过 NVSwitch 互连。看具体拓扑图 |

例如，联想列出的 A100 PCIe 配置每对卡要装齐 **3 个桥接器**。这三件共同连接同一对 GPU。采购时应按机型核对桥接器数量和间距。[ThinkSystem A100 产品指南][len-a] · [ThinkSystem H100 产品指南][len-h]

## 2. 同为 80 GB，单卡规格差多少？

下表限定为每卡 80 GB 的型号。A100 采用 NVIDIA 标准配置，H100 采用 Lenovo ThinkSystem 指南中的 80 GB 型号，排除 94 GB 的 H100 NVL。数值为厂商规格，FP32 指普通单精度计算峰值。功耗列用于核对供电与散热，运行时功耗随负载变化。[A100 规格][a100] · [H100 规格对照][len-h]

| GPU | 显存 | 本卡显存带宽 | FP32 峰值 | 单卡功耗规格 | PCIe x16 双向合计 | 单卡 NVLink 双向合计 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| A100 PCIe | HBM2e | 1,935 GB/s | 19.5 TFLOPS | 300 W | Gen4，64 GB/s | 600 GB/s，双卡桥接 |
| A100 SXM4 | HBM2e | 2,039 GB/s | 19.5 TFLOPS | 400 W | Gen4，64 GB/s | 600 GB/s |
| H100 PCIe | HBM2e | 2,000 GB/s | 51 TFLOPS | 350 W | Gen5，128 GB/s | 600 GB/s，双卡桥接 |
| H100 SXM5 | HBM3 | 3,350 GB/s | 67 TFLOPS | 700 W | Gen5，128 GB/s | 900 GB/s |

两款 A100 的 FP32 峰值相同，SXM4 的本卡显存带宽高约 5.4%（2,039 ÷ 1,935 − 1）。换到 H100，显存类型、带宽和 FP32 峰值都变了。即便只跑单卡，也要按具体型号比较。A100 SXM4 的 400 W 是标准热设计功耗（TDP），定制散热版本可达 500 W。[A100 规格脚注][a100]

### 三种带宽分别用在哪一步？

以 GPU 更新一块流场网格为例，假定输入已从主机复制到本卡高带宽显存（HBM），相邻分区位于另一张 GPU 上。

| 数据从哪里到哪里 | 发生的操作 | 应查的指标 |
| --- | --- | --- |
| 主机内存 → GPU 0 | 初次上传网格和初值 | 主机到设备的单向吞吐。Gen4 x16 的 64 GB/s 是收发合计，单向理论值约 32 GB/s |
| GPU 0 的 HBM ↔ GPU 0 的计算单元 | 每步读取本地流场、写回更新值 | 本卡显存带宽。PCIe 插卡访问自己的 HBM 无须绕经主机 |
| GPU 0 → GPU 1 | 交换分区交界处的网格值（halo） | 这对 GPU 的实际传输路径、消息大小、时延及并发争用 |

如果初值只上传一次，随后流场一直留在显存里，PCIe 的 64 GB/s 就不会限制内核每步读取本地流场的速度。若每步都把全场复制回主机再传回 GPU，应把这两次传输单独计时。[CUDA 主机与设备间的数据传输][transfer]

## 3. 200、600 和 900 GB/s 各指什么？

先固定统计范围。A100 的 12 条 NVLink 每条双向合计 50 GB/s，单卡共 600 GB/s。H100 SXM5 的 18 条合计 900 GB/s。**单卡总带宽由所有通信伙伴共享**，不能再乘以伙伴数量。[Hopper 调优指南 §1.4.3][hopper] · [H100 各型号配置][len-h]

| A100 连接方式 | 从 GPU 0 看出去 | 如何读双向峰值 |
| --- | --- | --- |
| 两张 PCIe 卡配齐 NVLink 桥 | 只直连 GPU 1 | 这一对合计 600 GB/s |
| HGX A100 四卡底板 | 分别直连 GPU 1、2、3 | 每对 200 GB/s，GPU 0 的三组连接合计 600 GB/s |
| HGX A100 八卡底板 | 经 6 颗 NVSwitch 到达其余 7 张卡 | 任意一对可用到 600 GB/s。GPU 0 同时与多卡通信时，仍合计最多 600 GB/s |

### 从 GPU 0 看三种连接方式

下面三图都以 A100 为例，绿色高亮从 GPU 0 出发的 NVLink 路径。沿线看第一个接到的器件，就能分清 GPU 直连与交换互连。图中带宽均为理论双向合计，线条交叉处没有连接。图 2、图 3 省略了主机侧 PCIe。

![图 1　A100 PCIe 双卡桥接，GPU 0 和 GPU 1 各自连接主机，卡间通过一组 NVLink 桥通信](../../06-Assets/cs-a100_pcie_bridge.svg)

**图 1 · 双卡桥接。** 三条绿线表示配套的三个桥接器。若再加一组桥连接 GPU 2 和 GPU 3，GPU 0 仍然只能通过自己的桥到达 GPU 1。[A100 双卡桥接规格][a100] · [桥接器配置][len-a]

![图 2　HGX A100 四卡两两直连，六组连接中有三组从 GPU 0 出发，每组双向 200 GB/s](../../06-Assets/cs-a100_sxm_mesh.svg)

**图 2 · 四卡直连。** GPU 0 的 12 条链路按 4 + 4 + 4 分给三张卡。即使 GPU 1 和 GPU 2 空闲，GPU 0 与 GPU 3 也只能用两者之间的 4 条链路，双向峰值为 200 GB/s。[HGX A100 四卡底板][hgx]

![图 3　HGX A100 八卡各自连接全部六颗 NVSwitch，绿色标出 GPU 0 经六颗交换芯片并行到达 GPU 7 的路径](../../06-Assets/cs-a100_sxm_nvswitch.svg)

**图 3 · 八卡交换互连。** 每张 GPU 向每颗 NVSwitch 接入 2 条链路。沿绿色从 GPU 0 到 GPU 7 看，六颗交换芯片并行转发，每条路径只经过一颗。换成 GPU 3 接收时，也可以用上这六组链路。如果 GPU 0 同时与 GPU 3、GPU 7 通信，两组传输就要共享 GPU 0 的 600 GB/s。[HGX A100 八卡底板][hgx] · [NVIDIA Fabric Manager 接线表 11][fabric]

### 八张 80 GB 卡能一次分配 640 GB 吗？

八张卡合计有 640 GB 标称显存。普通 `cudaMalloc` 在当前设备上分配内存，无法靠 NVSwitch 让 GPU 0 直接分配一个 100 GB 的本地数组。可将数组按网格分区放到不同 GPU 上，各卡更新自己的分区，再交换边界数据。若内核需要直接读另一张卡的分配，先用 `cudaDeviceCanAccessPeer` 检查访问方向，再由访问方调用 `cudaDeviceEnablePeerAccess` 开启对等访问（P2P）。[CUDA 多 GPU 编程指南 §3.4][cuda]

多实例 GPU（MIG）还受驱动限制。例如，NVIDIA 对 R570 的说明只支持同一物理 GPU 上的 MIG 实例间 P2P，跨物理 GPU 的实例间 P2P 不受支持。部署前应查对应驱动版本的限制。[MIG 部署说明][mig]

## 4. 怎样判断换平台值不值？

| 任务与观测 | 优先评估 | 验证方法 |
| --- | --- | --- |
| 多个独立仿真或推理副本，各自能放进单卡 | 兼容的 PCIe 服务器 | 固定精度和输入，比较整机每小时完成的任务数、成本和耗电 |
| 一个任务只用两张卡，频繁交换大块数据 | 支持桥接的 PCIe 卡对与 SXM 平台 | 核实进程绑定到哪两张卡，按实际消息大小测双向交换时间 |
| 一个任务跨多对 GPU，邻区交换或全局归约拖慢每步 | 有 NVSwitch 的多卡平台 | 核对哪些分区跨桥接组，比较相同分区下最慢进程完成每步的时间 |
| 时间主要花在主机拷贝或跨节点通信 | 先查主机数据传输或节点间网络 | 分开计时，确认更换机内互连能影响哪一段 |

**先查连线。** 在目标服务器运行 `nvidia-smi topo -m`。矩阵中的 `NV#` 表示由若干条 NVLink 组成的路径，`PIX`、`PXB` 表示经过 PCIe 交换路径，`SYS` 还要跨 NUMA 节点。再用 `nvidia-smi topo -p2p n` 检查各卡对的 NVLink P2P 能力。两项查询都不能给出业务吞吐量。[NVIDIA SMI 拓扑命令][smi]

**再算能省多少时间。** 假设固定网格、分区、精度和 GPU 数，CFD 求解器每步耗时 100 ms。边界交换持续 30 ms，其中 20 ms 与内部网格计算重叠，最后只等 10 ms 就能更新边界。若换互连后这 10 ms 等待降到 5 ms，其余耗时不变，每步变为 95 ms，加速约 1.05 倍。即使完全消除等待，也只能降到 90 ms，加速约 1.11 倍。

这是按 [[cs-moore_dennard_amdahl|Amdahl 定律]] 推算的例子。关键是量出**计算结束后仍在等通信的时间**。实测时应在两台机器上对齐计时范围，记录预热后多步耗时及波动，并核对残差和关键物理量。

**证据边界。** 知乎转载文提到的训练和 CFD 加速幅度缺少可复核的算例配置、基线与计时范围，价格溢价也缺少同期同配置报价。本文未采用这些数字，未在实机上运行基准测试。

## 5. 延伸阅读与来源

- [[cs-gpu_memory_hierarchy#12. 主机内存、统一内存和多 GPU|主机内存、统一内存和多 GPU]] 进一步区分地址可见性、物理存放位置与对等访问。
- [[HPC#MPI、多 GPU 与 CFD 求解器|MPI、多 GPU 与 CFD 求解器]] 可沿源码定位边界交换、归约与同步等待。

### 规格与机制核查

- NVIDIA，[A100 Tensor Core GPU 规格与脚注][a100]。William Tsu，[Introducing NVIDIA HGX A100][hgx]，2020-05-14。分别用于核对单卡参数和底板拓扑。
- NVIDIA，[Fabric Manager User Guide][fabric]，表 11「NVLink Topology of the NVIDIA HGX A100 GPU Baseboard」。图 3 按表中的连接关系绘制，GPU 编号沿用本文的 0–7。
- David Watts，Lenovo Press，[ThinkSystem NVIDIA A100 PCIe 4.0 GPU][len-a]，2024-09-10 更新，已退市产品资料。[ThinkSystem NVIDIA H100 PCIe Gen5 GPUs][len-h]，2026-02-19 更新。用于区分具体板卡、桥接器和散热配置。
- NVIDIA，[Hopper Tuning Guide][hopper]、[CUDA C++ Best Practices Guide][transfer]、[CUDA Programming Guide][cuda]、[MIG User Guide][mig]、[NVIDIA System Management Interface][smi]。在线文档核对日期为 2026-12-22。

### 用户提供的网页

- 高品质服务器找我，[NVIDIA GPU 服务器：PCIe 版 vs SXM 版，到底有什么区别？](https://blog.csdn.net/mike_leeso/article/details/155733755)，CSDN，2025-12-09。
- BooBoo，[NVIDIA A100 SXM4版本和PCIe版本的解析与对比](https://zhuanlan.zhihu.com/p/1981673467217741652)，知乎，2025-12-09 编辑。文末标注转载自 [51CTO](https://blog.51cto.com/u_14457/14217162)。

[a100]: https://www.nvidia.com/en-us/data-center/a100/
[hgx]: https://developer.nvidia.com/blog/introducing-hgx-a100-most-powerful-accelerated-server-platform-for-ai-hpc
[fabric]: https://docs.nvidia.com/datacenter/tesla/fabric-manager-user-guide/
[len-a]: https://lenovopress.lenovo.com/lp1734-thinksystem-nvidia-a100-pcie-40-gpu
[len-h]: https://lenovopress.lenovo.com/lp1732-thinksystem-nvidia-h100-pcie-gen5-gpu
[hopper]: https://docs.nvidia.com/cuda/hopper-tuning-guide/
[transfer]: https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#data-transfer-between-host-and-device
[cuda]: https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/multi-gpu-systems.html
[mig]: https://docs.nvidia.com/datacenter/tesla/mig-user-guide/620/deployment-considerations.html
[smi]: https://docs.nvidia.com/deploy/nvidia-smi/
