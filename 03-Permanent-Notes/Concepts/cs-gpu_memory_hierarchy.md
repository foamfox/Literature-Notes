---
type: permanent
subtype: concept
source: web/ai
status: 🟢成熟
created: "2026-12-21"
tags: [hpc, cuda, gpu, 计算机体系结构, 内存管理, 并行计算]
domain: [高性能计算, 计算机体系结构, 图形学]
aliases: [GPU 内存层级, GPU 存储层次, GPU Memory Hierarchy, CUDA 内存模型与访问路径]
related-concepts: [显存, 共享内存, 纹理内存, 表面内存, 合并访问, 缓存, 统一内存]
source-literature: [NVIDIA CUDA Programming Guide, NVIDIA PTX ISA, NVIDIA Nsight Compute Profiling Guide, AMD ROCm, Khronos Vulkan Guide]
---

# GPU 内存层级（Memory Hierarchy）——从显存到纹理与表面访问

**一张 24 GB 显卡分配了 1 GB 图像，又为图像创建纹理对象和表面对象，一共要占用多少显存？** 如果两个对象引用同一份 CUDA Array，图像数据仍然只有一份。实际占用还包括布局填充、描述符等开销。如果先用 `cudaMalloc` 分配线性数组，再把数据复制进新建的 CUDA Array，保留两个分配才会有两份图像。

这道题可以从四个方向拆开。

| 想知道什么 | 应查的概念 | 例子 |
| --- | --- | --- |
| 字节实际放在哪里？ | 物理存储结构 | SM 寄存器文件、片上 SRAM、GDDR、HBM、系统 RAM |
| 谁能读写，能保留多久？ | 逻辑空间和对象生存期 | 线程私有的 local、块内的 shared、跨内核的 global |
| 怎么计算地址、解释和取得数值？ | 布局、对象与指令 | 线性指针、带行距的数组、CUDA Array、texture、surface |
| 这个地址由谁映射到哪块物理内存？ | 虚拟地址与内存管理 | 页表、UVA、统一内存、对等访问 |

下文以 NVIDIA 独立 GPU 的 CUDA C++ 为主。容量举例以 H100 SXM 为基准，另列有明确架构限制的功能。文中的时序和图表示数据依赖，实际芯片可以流水执行多步操作。片内专用队列只介绍公开用途。代码按独立片段阅读，默认包含 `<cuda_runtime.h>` 等必要头文件，省略常规错误检查。读取次数和容量按公式推导。卷积索引另有 CPU 对照，未在本地编译或运行 CUDA 代码。

**快速查阅**　[[#1. 从线程到显存的访问路径|架构图和速查表]] · [[#3. 全局内存与合并访问|全局访存]] · [[#5. 共享内存和分布式共享内存|共享内存]] · [[#8. 纹理内存与硬件采样|纹理]] · [[#9. 表面内存与读写一致性|表面]] · [[#12. 主机内存、统一内存和多 GPU|跨设备]] · [[#14. NVIDIA 与 AMD 术语对照|AMD 对照]] · [[#15. 算例：二维高斯卷积|卷积算例]] · [[#17. 参考资料|资料索引]]

## 1. 从线程到显存的访问路径

### 1.1 谁在执行，谁在共享？

一次 CUDA 内核启动产生一个 grid。一个 grid 包含多个线程块（block，PTX 中称 CTA），一个线程块在一个流式多处理器（Streaming Multiprocessor，SM）上执行。SM 可以同时驻留多个块。硬件把线程分成 warp，每个 NVIDIA warp 有 32 个线程位置，称为 lane。二维块里，`threadIdx.x` 变化最快。

例如 `dim3 block(16, 16)` 有 256 个线程，正好 8 个 warp。第一个 warp 覆盖前两行，每行 16 个线程。把一个 warp 当作一整行来分析时，须先确认块的形状。**线程块决定共享内存归属，warp 决定一次指令中哪些地址一起发出，SM 决定哪些驻留线程竞争同一组片上资源。**

![图 1　每个 SM 的寄存器、共享内存和 L1，以及跨 SM 的 L2 和本卡显存](../../06-Assets/cs-gpu_memory_architecture.svg)

图 1 按 [CUDA 编程模型](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html) 和 [Nsight Compute 的 Memory Chart](https://docs.nvidia.com/nsight-compute/ProfilingGuide/) 简化重绘。左、右两块 SM 代表重复的计算单元。虚线表示支持线程块集群时可用的远程共享内存通路。片上 SRAM（静态随机存取存储器）供高速缓存和共享内存等使用。显存中的 DRAM（动态随机存取存储器）容量更大，离执行单元更远。图中省略了专用张量内存、地址转换和外部互连。

### 1.2 随一次加载追踪数据

假定读取本卡显存中的数据，未使用特殊缓存策略。下表列出可能经过的层级。命中某级缓存，便无需为了这次读取继续取下一级数据。

| 操作 | 请求经过哪里 | 谁管理数据 |
| --- | --- | --- |
| `sum += v`，两个数已在寄存器 | 寄存器文件 → 算术单元 → 寄存器 | 编译器分配 |
| `tile[i]`，已装入本块共享内存 | SM 内的 shared banks → 寄存器 | 程序负责装入与同步 |
| `input[i]`，线性全局数组 | 加载存储单元 → L1/TEX → L2 → 本卡 DRAM | 程序分配，硬件缓存 |
| `tmp[j]`，已编译为 local 访问 | 加载存储单元 → L1/TEX → L2 → 线程私有后备区 | 编译器和运行时 |
| `weights[k]`，声明为 `__constant__` | 常量加载通路 → 专用缓存层级 → L2 → 设备内存 | 主机更新，设备只读 |
| `tex2D<float>(tex, 2.5f, 1.5f)` | TEX 处理采样 → L1/TEX → L2 → 数组 A | 对象指定采样规则 |
| `surf2Dread<float>(surf, 8, 1)` | 表面读取通路 → L1/TEX → L2 → 同一数组 A | 程序指定元素及字节偏移 |

最后两行假定 A 的元素为单通道 `float`，纹理采用非归一化点采样。两者都取索引 `(2, 1)`。缓存命中改变取数距离，未改变对象归属。共享内存第一次装入时仍可能需要读取显存。

### 1.3 存储空间、可见范围与生存期

| 名称 | 常见物理位置或实现 | 可见范围和生存期 | 设备端访问 |
| --- | --- | --- | --- |
| Register、Predicate | SM 寄存器资源 | 单线程，值活跃期间 | 通用值读写、谓词控制 |
| Special Register | 执行状态等硬件资源 | 依寄存器定义 | 多为读出 |
| Local Memory、线程栈 | 常由显存后备，可缓存 | 单线程，随线程或函数调用 | 读写 |
| Shared Memory | SM，片上 SRAM | 线程块生存期 | 块内读写 |
| Distributed Shared Memory | 集群内各块的共享内存 | 同一集群中仍存活的块 | 远程读写及支持的原子操作 |
| Tensor Memory | 支持该功能的 SM | 按专用指令分配和回收 | 专用加载、存储、矩阵指令 |
| Global Memory、设备堆 | 常为本卡显存，也可访问其他映射 | 持有有效地址和权限的线程，可跨内核 | 读写及支持的原子操作 |
| Constant Memory | 设备后备存储和专用缓存 | 设备上下文中对应的常量符号 | 内核只读 |
| Parameter Memory | 常量通路、寄存器、栈等 | 一次 grid 启动或一次设备函数调用 | 依参数种类 |
| Texture / Surface | 绑定或引用的底层资源 | 有效对象及资源的共同生存期 | 纹理采样只读，表面可读写 |
| L1/TEX、常量缓存、指令缓存、L2 | 片上硬件缓存 | SM、SM 子分区、TPC、GPC 或整卡等 | 硬件管理替换 |
| Managed / Mapped / Peer | 系统内存、本卡或其他 GPU 的存储 | 访问权限、映射和分配有效期间 | 依平台及同步条件 |

全局可见只说明线程有权寻址。生产者完成写入、消费者何时可以安全读取，仍要由同步和内存顺序保证。尤其不要把 L2 共享当成跨块屏障。

## 2. 显存、带宽与容量

### 2.1 GDDR 和 HBM

显存（Video RAM，VRAM）在独立 GPU 上通常指本卡配备的 DRAM。神经网络的权重、激活值、CUDA 数组、纹理、颜色和深度目标、顶点数据、光线追踪加速结构、程序代码、线程栈、溢出数据及驱动分配都可能占用它。SM 的寄存器和片上缓存另计。集成 GPU 则常与 CPU 共享物理内存。

```text
GDDR：板上的存储芯片                    HBM：同一封装内的多层 DRAM
     GDDR    GDDR                      DRAM        DRAM
       │       │                       DRAM        DRAM
GDDR ── GPU 核心 ── GDDR                DRAM   GPU  DRAM
       │       │                        └─── 中介层 ───┘
     GDDR    GDDR                       垂直堆叠，宽接口
```

- **GDDR（Graphics Double Data Rate）** 通过板上布线连接多颗独立芯片，以较高的单引脚数据率传输。常见代际包括 GDDR5、GDDR5X、GDDR6、GDDR6X 和 GDDR7。例子有 [GTX 1060 3 GB 版的 GDDR5](https://www.nvidia.com/content/nvidiaGDC/zz/en_ZZ/geforce/products/10series/geforce-gtx-1060.html)、[GTX 1080 的 GDDR5X](https://www.nvidia.com/content/nvidiaGDC/zz/en_ZZ/geforce/products/10series/geforce-gtx-1080.html)、[RTX 4060 的 GDDR6](https://www.nvidia.com/en-us/geforce/graphics-cards/40-series/rtx-4060-4060ti/)、[RTX 4090 的 24 GB GDDR6X](https://www.nvidia.com/en-us/geforce/graphics-cards/40-series/rtx-4090/) 和 [RTX 5090 的 32 GB GDDR7](https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5090.html)。
- **HBM（High Bandwidth Memory）** 通常使用硅通孔（TSV）连接堆叠的 DRAM 层，再通过先进封装引出很宽的总线。并行线路多，有利于提高总带宽、降低每比特传输能耗，封装更复杂。即便和 GPU 裸片在同一封装内，HBM 仍属于 DRAM 层级。[Micron 的 HBM 封装介绍](https://www.micron.com/products/memory/hbm)

| NVIDIA 设备 | 每 GPU 显存 | 标称峰值带宽 |
| --- | --- | ---: |
| H100 SXM | 80 GB HBM3 | 3.35 TB/s |
| H200 SXM | 141 GB HBM3e | 4.8 TB/s |
| B200 SXM | 180 GB HBM3e | 最高 8 TB/s |

数据取自 [NVIDIA HGX 参考架构的组件表](https://docs.nvidia.com/reference-architectures/hgx-ai-factory-h100-h200-b200/components)，不同封装和 SKU 要分别核对。

### 2.2 带宽不等于单次请求的速度

设总线宽度为 $W$ bit，每引脚有效数据率为 $R$ Gbit/s。理论带宽为

$$
B_{\text{peak}} = WR/8 \quad \text{GB/s}.
$$

例如 $384\times21/8=1008$ GB/s。这里的 21 已是有效数据率。带宽描述单位时间能传多少字节，延迟描述一条依赖链等多久才能用到结果。GPU 可以让其他已就绪的 warp 在当前 warp 等待时发射指令。如果所有 warp 都在等数据，或者代码逐次沿指针追踪地址，峰值带宽很难兑现。

### 2.3 用 H100 建立容量直觉

| 资源 | 规格或上限 | 统计范围 |
| --- | ---: | --- |
| 32 位通用寄存器 | 65,536 个，共 256 KiB | 每 SM |
| 单线程寄存器 | 255 个 | 每线程上限 |
| L1、纹理缓存及共享内存统一资源 | 256 KB | 每 SM 合计 |
| 共享内存 | 228 KB | 每 SM 最大配置 |
| 共享内存 | 227 KB | 每块显式配置上限 |
| 常量缓存工作集 | 8 KB | 每 SM |
| 常量空间 | 64 KB | 设备上的逻辑空间 |
| local 空间 | 512 KB | 每线程上限，按需使用 |
| L2 | 50 MB | 整个 H100 |
| HBM3 | 80 GB | H100 SXM 整卡 |

表格保留官方规格的 KB、MB 写法。按字节自行计算时以 KiB、MiB 表示二进制单位。**228 KB 包含在统一的 256 KB 资源中**。每线程 512 KB 是上限，不能乘以驻留线程总数来估算已占显存。常规每块 48 KB 以上的共享内存分配需要动态共享内存和显式 opt-in，还须满足设备上限。[计算能力表](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html) · [Hopper 调优指南](https://docs.nvidia.com/cuda/hopper-tuning-guide/)

## 3. 全局内存与合并访问

### 3.1 从指针到设备数组

`cudaMalloc` 分配的设备存储可以在多个内核之间保留，直到释放。`__device__` 符号也可提供设备级全局变量。`data` 是参数中的地址值，指针指向的数据有自己的生存期。

```cpp
__device__ float globalData[1024];

__global__ void scale2(float* data, int n)
{
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n) data[i] = data[i] * 2.0f;
}

// 主机函数片段，N > 0，h_data 指向 N 个已初始化的 float
float* d_data = nullptr;
size_t bytes = size_t(N) * sizeof(float);
cudaMalloc(&d_data, bytes);
cudaMemcpy(d_data, h_data, bytes, cudaMemcpyHostToDevice);
scale2<<<(N + 255) / 256, 256>>>(d_data, N);
cudaMemcpy(h_data, d_data, bytes, cudaMemcpyDeviceToHost);
cudaFree(d_data);
```

### 3.2 同样读取 128 B，为什么请求量可能相差八倍？

假定一个完整 warp 执行同一条 32 位加载指令。`data` 的首地址按 32 B 对齐，`lane` 从 0 到 31，数组长度足够。现代 NVIDIA GPU 可按被覆盖的 32 B sector 理解合并访问（coalescing）。

```cpp
float a = data[lane];       // 0, 1, 2, ..., 31
float b = data[lane * 32];  // 0, 32, 64, ..., 992
float c = data[lane + 1];   // 1, 2, 3, ..., 32
```

| 模式 | 有效数据 | 覆盖 sector | 覆盖字节 | 有效占比 |
| --- | ---: | ---: | ---: | ---: |
| 对齐、连续 | 128 B | 4 | 128 B | 100% |
| 跨步 32 个 float | 128 B | 32 | 1,024 B | 12.5% |
| 连续但起点偏 4 B | 128 B | 5 | 160 B | 80% |

计算方法是把每个地址除以 32 向下取整，数有多少个不同的结果。第二行每个 lane 相隔 128 B，每个 sector 只用了 4 B。第三行可能和相邻 warp 复用边缘 sector。**表中是这次请求覆盖的范围**，实际 DRAM 流量还取决于缓存、复用和压缩。二维行优先数组一般让相邻的 `threadIdx.x` 访问相邻列。对齐和行距一起检查。[CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)

## 4. 寄存器与线程私有的 local 空间

### 4.1 寄存器文件和占用率

寄存器文件（register file）紧邻执行单元。算术指令通常从寄存器取操作数，结果也回到寄存器。每线程的普通寄存器值相互独立，驻留线程共同消耗 SM 的有限寄存器容量。

```cpp
// 内核片段，确保 i < n
int i = blockIdx.x * blockDim.x + threadIdx.x;
float a = data[i];
float b = 2.0f;
float c = a * b;
data[i] = c;
```

编译器可以复用寄存器、折叠常量，把 `2.0f` 编成立即数，甚至消去中间变量。源代码里的变量数不能直接当作硬件寄存器数。

以 65,536 个寄存器为例，只按寄存器容量估算，每线程用 64 个时允许至多 1,024 个线程，用 128 个时至多 512 个。实际还要按分配粒度、块大小、每 SM 最大块数和共享内存约束向下取整。占用率（occupancy）衡量驻留 warp 数相对于硬件上限的比例。更多就绪 warp 有助于隐藏延迟，强行压低寄存器用量却可能增加访存。

### 4.2 特殊寄存器、谓词与统一值

| PTX 名称或硬件资源 | 用途 |
| --- | --- |
| `%tid`、`%ctaid` | 线程在块中的编号、块在 grid 中的编号 |
| `%ntid`、`%nctaid` | 线程块及 grid 的各维尺寸 |
| `%laneid` | 当前 lane 在 warp 内的位置 |
| `%warpid`、`%smid` | 当前驻留 warp 和 SM 的硬件标识，不能充当稳定的全局线程编号 |
| `%clock64` | 设备时钟计数，不能直接当作跨 SM 统一墙钟 |
| Predicate register | 保存判断结果，用于条件执行 |
| Uniform register | 在支持的架构上保存一个 warp 内统一的值 |

PTX 是虚拟指令集，`.reg` 声明也需要经过后端分配才落实到物理寄存器。[PTX ISA，State Spaces 与 Special Registers](https://docs.nvidia.com/cuda/parallel-thread-execution/)

### 4.3 局部内存与寄存器溢出

CUDA 的 local 描述**线程私有**。大数组、编译期难以确定的索引、较大的结构体、函数栈帧和部分数学函数临时量可能进入 local。寄存器分配不足时产生的 spill 也常落到这里。

```cpp
// 每线程独立的数组，index 和 j 均在 [0, 255] 内
float temp[256] = {};
temp[index] = 1.0f;
out[i] = temp[j];
```

这是可能触发 local 的写法，编译器也可能把整个表达式化简。确认时可用 `nvcc -Xptxas=-v` 查寄存器、栈帧、spill loads/stores，再结合最终机器指令和 Nsight Compute 的 local 访问统计。**local 访问不一定源于 spill**。相反，CUDA 13.0 起还可在满足条件时显式启用 [共享内存承接寄存器溢出](https://developer.nvidia.com/blog/how-to-improve-cuda-kernel-performance-with-shared-memory-register-spilling/)，代价是占用原本可以给线程块使用的共享内存。

local 数据通常以显存为后备，能经过缓存。布局有利于相邻线程访问自己私有数组的相同相对位置。例如全 warp 同时读取各自的 `localArray[5]`，访问可以合并。若每个线程索引不同，就要重新检查合并情况。

## 5. 共享内存和分布式共享内存

### 5.1 先装入，再同步，再复用

共享内存（shared memory，SMEM）是程序显式管理的片上暂存区（scratchpad）。每个线程块获得独立区域。相邻线程可在其中交换数据、做分块矩阵乘法、归约、前缀和、矩阵转置、卷积或为 Tensor Core 重排输入。

```cpp
// 每块恰好 256 个线程，数组长度为 256 的整数倍。逐块反转。
__global__ void reverse(float* data)
{
    __shared__ float temp[256];
    int tid = threadIdx.x;
    int i = blockIdx.x * 256 + tid;
    temp[tid] = data[i];
    __syncthreads();
    data[i] = temp[255 - tid];
}
```

线程 0 写入 `temp[0]`，线程 255 要读取它。`__syncthreads()` 让整个块到达同一屏障，并使此前的相关写入对块内线程可见。若循环中下一轮还要覆盖同一块暂存区，应保证上一轮的读者都已完成，通常再放一次屏障。不要让部分线程在其他线程仍需参加块级屏障时走入不一致的同步分支。

动态共享内存在内核内声明，启动时按**每块字节数**指定。

```cpp
__global__ void useTile(float* data)
{
    extern __shared__ float tile[];
    int t = threadIdx.x;
    int i = blockIdx.x * blockDim.x + t;
    tile[t] = data[i];
    __syncthreads();
    data[i] = tile[blockDim.x - 1 - t];
}

// 假设数据正好覆盖 grid 个完整一维块，block <= 1024
useTile<<<grid, block, 4096>>>(d_data);  // 每块 4096 B，可容纳 1024 个 float
```

| 问题 | Shared Memory | L1 Cache |
| --- | --- | --- |
| 谁决定放什么？ | 程序显式装入或由异步复制完成 | 硬件按访问和缓存策略填充 |
| 何时被替换？ | 程序覆盖或所属块结束 | 硬件驱逐 |
| 数据能否用于线程通信？ | 可以，需正确同步 | 缓存命中本身不建立线程间顺序 |
| 代价 | 额外加载、同步、bank 冲突、驻留块数下降 | 容量竞争、命中率和驱逐行为不易控制 |

若原来就能高效合并访问且数据复用很少，先写一次 shared 再读一次可能更慢。在共享容量池的架构上，还要考虑分给 shared 的空间增多后留给缓存的空间。

### 5.2 Bank conflict、广播与 padding

对常见 NVIDIA 架构的 32 位标量访问，共享内存分成 32 个可并行服务的 bank。连续的 32 位字轮流映射到不同 bank。以字节地址 $A$ 表示，有

$$
\operatorname{bank}(A)=\left\lfloor A/4\right\rfloor\bmod32.
$$

```cpp
// 假设 s 至少有 1024 个 float，lane = 0 ... 31
float a = s[lane];       // 32 个不同的 bank
float b = s[lane * 32];  // 同一 bank 的 32 个不同字
float c = s[0];          // 读取同一个字，可广播
```

第二行需要拆分服务。第三行可以广播。广播规则适用于读。让多个线程无序写同一个字仍可能造成数据竞争。向量化访问或元素宽度变化时，应按硬件实际拆出的事务再分析。

![图 2　按列读取时 32 列与 33 列的元素偏移和 bank 分布](../../06-Assets/cs-gpu_memory_banks.svg)

例如把 `__shared__ float tile[32][32]` 改为 `__shared__ float tile[32][33]`。按列读 `tile[lane][0]` 时，假定起点为 bank 0，原来 $(32\,lane)\bmod32=0$，现在 $(33\,lane)\bmod32=lane$。代价是多占 $32\times4=128$ B。**全局访存看请求覆盖多少 sector，共享访存看每个 bank 需要服务多少不同的字。** 两种问题要分别检查。[CUDA Best Practices，Shared Memory](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html?highlight=bank+conflict)

### 5.3 分布式共享内存（DSM / DSMEM）

Hopper 的计算能力 9.0 引入线程块集群（thread block cluster）。集群中的块可在同一个图形处理集群（GPC）内协同驻留。每块仍在驻留的 SM 上获得独立的共享内存，集群内的其他块可以通过映射访问它，执行受支持的远程读取、写入和原子操作。

```text
Grid
└─ Cluster
   ├─ Block 0 的 shared 64 KiB ─┐
   ├─ Block 1 的 shared 64 KiB ─┤ 合计可寻址 256 KiB
   ├─ Block 2 的 shared 64 KiB ─┤ 每段仍归对应的块所有
   └─ Block 3 的 shared 64 KiB ─┘
```

以大直方图为例，各块各存一段桶。先初始化自己的桶，执行 `cluster.sync()` 让各块就绪，再用 `cluster.map_shared_rank` 计算目标块中的地址，按需远程原子更新。最终读出或退出前要保证远程操作完成，避免目标块先退出。远程 shared 有互连成本，块数及每块资源需求也限制集群驻留。其他用途包括跨块归约和矩阵分块协作。[Hopper Tuning Guide，Thread Block Clusters](https://docs.nvidia.com/cuda/hopper-tuning-guide/)

## 6. 常量、参数、栈与堆

### 6.1 常量内存的关键是同一条指令读几个地址

```cpp
__constant__ float weights[9];

// 主机函数片段，准备 3 × 3 高斯模板，系数和为 16
float h_weights[9] = {1, 2, 1, 2, 4, 2, 1, 2, 1};
cudaMemcpyToSymbol(weights, h_weights, sizeof(h_weights));

// 设备代码片段
float value = weights[3];
```

主机在使用前更新符号，内核只读。避免在仍有内核读取时并发改写该符号。若一个 warp 同时读 `weights[5]`，硬件能广播同一个值。若对一个至少有 32 个元素的常量表执行 `table[lane]`，则请求可能按 32 个不同地址拆分。常量缓存命中也不能消除按地址拆分的代价。

卷积核、变换矩阵、物理模拟系数等常适合常量内存，因为各线程在循环同一步会读同一个系数。随机索引表要比较普通全局访问。`const float* p` 只限制通过 p 修改数据，`__constant__ float table[256]` 才声明 CUDA 常量空间。[CUDA Guide，Constant Memory](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html)

### 6.2 参数空间和线程栈

```cpp
__global__ void transform(float* data, int width, int height, float scale)
{
    int x = blockIdx.x * blockDim.x + threadIdx.x;
    int y = blockIdx.y * blockDim.y + threadIdx.y;
    if (x < width && y < height) data[y * width + x] *= scale;
}
```

PTX 用 `.param` 表示内核参数或函数调用参数。上例传入的指针、宽、高和缩放系数属于本次 grid 启动，可经常量路径读取。设备函数的传参和返回值也可能落在寄存器或栈上。非内联调用、递归或需要取地址的对象会影响每线程栈帧大小。栈通常以 local 为后备。

```cpp
// 主机端设置，单位为字节，设置后可查询实际限制
cudaDeviceSetLimit(cudaLimitStackSize, stackBytes);
cudaDeviceGetLimit(&actualStackBytes, cudaLimitStackSize);
```

### 6.3 设备堆（device heap）

```cpp
// 主机端，在使用设备动态分配的模块加载前配置
cudaDeviceSetLimit(cudaLimitMallocHeapSize, heapBytes);
```

```cpp
__global__ void heapExample(float* out)
{
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    float* ptr = static_cast<float*>(malloc(128 * sizeof(float)));
    if (ptr != nullptr) {
        ptr[0] = float(i);
        out[i] = ptr[0];
        free(ptr);
    }
}
```

设备端 `malloc` 使用设备堆。分配可以跨内核保留，其他线程持有效指针且正确同步时可以访问。由设备端 `free` 释放，避免和主机侧的 `cudaFree` 混用。大量线程同时申请与释放会引入管理成本，固定大小的工作区通常可以在主机端预分配。上例只演示接口，假定输出足够大，实际程序还应记录分配失败。[CUDA Device Management](https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__DEVICE.html) · [CUDA C++ Guide，Dynamic Global Memory Allocation](https://docs.nvidia.com/cuda/archive/13.2.0/cuda-c-programming-guide/index.html)

## 7. 图像怎样存放：线性、带行距、CUDA Array 和稀疏布局

考虑宽 $W$、高 $H$ 的单通道图像，元素为 `float`。先决定如何分配，再决定使用什么方式访问。

```cpp
// 1. 紧密排列的线性内存。设备端第 (x,y) 个元素为 ptr[y * width + x]
float* ptr = nullptr;
cudaMalloc(&ptr, size_t(width) * height * sizeof(float));

// 2. 带行距的二维分配，pitch 的单位为字节
float* pitched = nullptr;
size_t pitch = 0;
cudaMallocPitch(&pitched, &pitch, size_t(width) * sizeof(float), height);
```

```text
线性    [第 0 行有效元素][第 1 行有效元素][第 2 行有效元素]
带行距  [第 0 行有效元素][填充]
        [第 1 行有效元素][填充]
        [第 2 行有效元素][填充]
        └──── 一个 pitch ────┘
```

```cpp
// 设备端先按字节移动到行首，再按元素访问
float* row = reinterpret_cast<float*>(
    reinterpret_cast<char*>(pitched) + size_t(y) * pitch);
float value = row[x];
```

`cudaMemcpy2D` 拷贝时，源和目标各有自己的行距，每行有效复制宽度单独按字节给出。三维可用 `cudaMalloc3D`，层间还要计入一层跨过的行数。上述线性分配在最后使用后分别调用 `cudaFree`。

**CUDA Array** 是由驱动管理、布局不透明的多维资源，程序持有 `cudaArray_t` 句柄，不能像 `float*` 那样解引用。实现可以按空间邻域进行分块重排，便于二维或三维纹素访问。下图仅说明分块动机，不代表某代 GPU 的实际地址公式。

```text
逻辑图像         行优先线性排列        一种可能的 2 × 2 分块顺序
A B C D          A B C D              A B E F
E F G H          E F G H              C D G H
I J K L          I J K L              I J M N
M N O P          M N O P              K L O P
```

**稀疏数组（sparse array）** 把逻辑范围和物理映射分开。在支持的设备上可按区域映射存储，只让所需的纹理块或体数据块驻留。适合虚拟纹理、超大地形和稀疏三维场。要查询设备能力、映射粒度和驻留状态，不能假定每个逻辑区域都有物理页。分层数组、立方图和多级纹理则描述维度或层次的组织方式。[CUDA Runtime，Memory Management](https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__MEMORY.html)

## 8. 纹理内存与硬件采样

### 8.1 数据、纹理对象与采样单元

纹理（texture）中的一个元素称为纹素（texel）。像素（pixel）通常指输出图像或屏幕的一个位置。一个输出像素可能依赖多个输入纹素。常见资源包括一维查找表、二维图像、法线贴图、深度纹理、环境贴图以及三维体密度场。

纹理对象 `cudaTextureObject_t` 把底层资源和采样规则组合起来。`cudaResourceDesc` 指定数据、维度和格式，`cudaTextureDesc` 指定坐标、寻址、读取与过滤模式，可选的 `cudaResourceViewDesc` 在受支持的数组资源上指定视图。采样时 TEX 单元处理地址和格式，通过 L1/TEX、L2 等获得数据，再按配置返回结果。

| 资源类型 | 使用条件 |
| --- | --- |
| `cudaResourceTypeLinear` | 一维线性资源，满足指针对齐和大小限制，常用 `tex1Dfetch`，不提供普通二维过滤 |
| `cudaResourceTypePitch2D` | 指针、行距、宽高满足设备要求的二维资源 |
| `cudaResourceTypeArray` | CUDA Array，适合多维采样，也能与表面对象共用 |
| `cudaResourceTypeMipmappedArray` | 多级 CUDA Array，要求开启归一化坐标 |

具体限制见 [Texture Object Management](https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__TEXTURE__OBJECT.html)。

### 8.2 坐标和纹素中心

对 $W\times H$ 的二维数组，索引从零开始。非归一化坐标的纹素中心为 $(x+0.5,y+0.5)$。归一化后为

$$
u=(x+0.5)/W,\qquad v=(y+0.5)/H.
$$

使用 `tex2D<float>(tex, u, v)` 时，先查看 `normalizedCoords`。同一数字在两套坐标中可指向完全不同的位置。做图像缩放和旋转时，还要决定从输出中心怎样逆映射回输入图像。

### 8.3 点采样和硬件插值

`cudaFilterModePoint` 取单个纹素。对支持线性过滤的浮点返回格式，`cudaFilterModeLinear` 在一维、二维、三维分别涉及 2、4、8 个邻近纹素。二维时设 $u,v$ 为采样点在相邻**纹素中心之间**的局部比例，则

$$
f=(1-u)(1-v)f_{00}+u(1-v)f_{10}+(1-u)vf_{01}+uvf_{11}.
$$

```text
10 ─── 20        局部比例 u = v = 0.5
 │  ?   │        以左上纹素索引为 (0,0) 时
30 ─── 40        非归一化采样点为 (1.0, 1.0)
```

```cpp
float manual = (v00 + v01 + v10 + v11) * 0.25f;  // 本例为 25
float sampled = tex2D<float>(linearTex, 1.0f, 1.0f);
```

这里 `linearTex` 配置为非归一化、线性过滤的浮点纹理。硬件插值权重精度有限。对 CFD 场插值等精度敏感任务，应用代表性输入和高精度参考实现比较误差，尤其检查边界、坐标约定和守恒要求。

### 8.4 边界与格式

用一维纹理 `A B C D` 演示从边界外取样的延拓规则。以下在相邻纹素中心采样。

```text
Clamp    A A A | A B C D | D D D     钳制到边沿
Wrap     B C D | A B C D | A B C     周期重复
Mirror   C B A | A B C D | D C B     镜像重复
Border   0 0 0 | A B C D | 0 0 0     此处边界颜色取零
```

CUDA 分别提供 `cudaAddressModeClamp`、`cudaAddressModeWrap`、`cudaAddressModeMirror`、`cudaAddressModeBorder`。Wrap 和 Mirror 要求归一化坐标。选择边界模式时要保证它符合算法要求，例如图像钳制边缘和周期边界代表两种不同的数值问题。

`cudaReadModeElementType` 按元素类型读取。对受支持的 8 位或 16 位整数格式，`cudaReadModeNormalizedFloat` 可以自动归一化。无符号 8 位的 `0, 64, 128, 255` 分别对应约 `0, 0.251, 0.502, 1`。这有利于紧凑存储，但不能恢复量化时丢失的精度。

### 8.5 Mipmap、分层纹理与立方体贴图

Mipmap 为同一图像保存多个逐级缩小的版本，例如 `1024² → 512² → 256² → … → 1²`。当屏幕上一个像素覆盖原图很大区域时，可按细节层级（LOD）取较低分辨率，减少走样。对每边为 2 的幂、同一像素格式的方形图像，忽略对齐与最小层开销，完整二维链的容量约为

$$
S_0(1+1/4+1/16+\cdots)\approx 4S_0/3.
$$

额外约 33.3% 来自新增图像层。分层纹理（layered）按层索引选择一幅图，三维纹理可在第三维做空间插值。Cubemap 用六个面表示按方向访问的环境，layered cubemap 再组织多组立方图。稀疏纹理控制哪些区域有实际映射。

### 8.6 什么时候值得使用纹理？

旧教程常借助独立的纹理缓存加速只读数组。现代架构已经整合许多缓存资源。[现行 CUDA 编程指南 第 2.3.3.7 节](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html) 对普通非纹理加载建议直接使用内存指令。需要硬件采样、特定格式转换、边界模式或与渲染共享资源时，再选择纹理。比较两种实现时要保证采样语义、精度和边界相同，并计入额外布局转换和复制的成本。

## 9. 表面内存与读写一致性

### 9.1 同一份数组的两种用法

CUDA surface 用于按指定位置读写符合条件的数组，常用于生成纹理、更新体数据、计算后交给图形管线。纹理对象描述如何采样，表面对象提供精确的数组读写。两者可引用同一底层资源。

![图 3　同一个 CUDA Array 的纹理坐标、表面字节偏移和有序读写](../../06-Assets/cs-gpu_memory_array.svg)

| 项目 | Texture | Surface |
| --- | --- | --- |
| 句柄 | `cudaTextureObject_t` | `cudaSurfaceObject_t` |
| 权限 | 采样只读 | 可读写 |
| 二维坐标 | 浮点纹素坐标或归一化坐标 | 横向字节偏移，纵向行号 |
| 过滤与格式 | 可选硬件插值和支持的转换 | 精确读取或写入，不提供纹理过滤 |
| 越界规则 | Clamp、Wrap、Mirror、Border | Trap、Clamp、Zero，随访问函数指定 |
| 底层资源 | 见第 8 节四类 | 支持表面读写的 CUDA Array |

若存储 `float4`，第 2 列的横向偏移为 $2\times16=32$ B。若存储单通道 `float`，同一列为 8 B。两者的 y 都仍是行号。[Surface Object Management](https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__SURFACE__OBJECT.html)

### 9.2 创建、写入、读取和销毁

下面的片段可以放在同一 CUDA 翻译单元中。数组为 4 列、3 行，每个内核只启动一个线程。只访问已写入的 `(2,1)`，点采样不会读取相邻未初始化纹素。

```cpp
__global__ void putPixel(cudaSurfaceObject_t surf)
{
    int x = 2, y = 1;
    surf2Dwrite(123.0f, surf, x * int(sizeof(float)), y);
}

__global__ void readPixel(cudaTextureObject_t tex,
                          cudaSurfaceObject_t surf, float* out)
{
    out[0] = tex2D<float>(tex, 2.5f, 1.5f);
    out[1] = surf2Dread<float>(surf, 8, 1);
}

void compareViews(float* hostOut)  // hostOut 至少容纳两个 float
{
    cudaArray_t array = nullptr;
    auto desc = cudaCreateChannelDesc<float>();
    cudaMallocArray(&array, &desc, 4, 3, cudaArraySurfaceLoadStore);

    cudaResourceDesc res{};
    res.resType = cudaResourceTypeArray;
    res.res.array.array = array;

    cudaSurfaceObject_t surf{};
    cudaCreateSurfaceObject(&surf, &res);

    cudaTextureDesc td{};
    td.addressMode[0] = td.addressMode[1] = cudaAddressModeClamp;
    td.filterMode = cudaFilterModePoint;
    td.readMode = cudaReadModeElementType;
    td.normalizedCoords = 0;
    cudaTextureObject_t tex{};
    cudaCreateTextureObject(&tex, &res, &td, nullptr);

    float* out = nullptr;
    cudaMalloc(&out, 2 * sizeof(float));
    putPixel<<<1, 1>>>(surf);
    readPixel<<<1, 1>>>(tex, surf, out);
    cudaMemcpy(hostOut, out, 2 * sizeof(float), cudaMemcpyDeviceToHost);

    cudaFree(out);
    cudaDestroyTextureObject(tex);
    cudaDestroySurfaceObject(surf);
    cudaFreeArray(array);
}
```

预期两个值均为 `123.0f`。生产者和消费者在同一流中依次执行，回传完成后再销毁对象和底层分配。销毁纹理对象不会代替 `cudaFreeArray`。若使用不同流，可用生产流记录事件、消费流等待事件建立顺序。

### 9.3 反例：块内屏障无法刷新纹理读取结果

```cpp
// 错误示范：同一内核、同一资源、同一地址，不能依赖返回值
surf2Dwrite(123.0f, surf, x * int(sizeof(float)), y);
__syncthreads();
float result = tex2D<float>(tex, x + 0.5f, y + 0.5f);
```

CUDA 的规则是，同一次内核调用内，对已经通过全局写或表面写修改的地址再做纹理采样或表面读取，返回数据未定义。即便写者和读者是同一个线程，也不能依赖它读回刚写的数。块级屏障不能补足这条缓存一致性保证。[CUDA C++ Programming Guide 13.2，第 6.2.14.4 节 Read/Write Coherency](https://docs.nvidia.com/cuda/archive/13.2.0/cuda-c-programming-guide/index.html#texture-and-surface-memory)

迭代算法常用两份不重叠的资源做双缓冲。每步只读旧场、写新场，等前一步完成才互换角色。

```text
第 n 步      Texture A  →  Kernel n    →  Surface B
                               ↓ 同一流顺序或事件依赖
第 n+1 步    Texture B  →  Kernel n+1  →  Surface A
```

## 10. 缓存、指令与地址转换

### 10.1 L1/TEX、只读路径和专用缓存

现代 NVIDIA SM 中，普通 global/local 请求从加载存储单元进入，纹理和表面请求经 TEX 进入。Nsight Compute 把相关一级硬件记作 **L1TEX**。缓存主要利用时间局部性和空间局部性。不同 SM 的 L1 状态独立，缓存策略也可能让特定加载绕过 L1。

旧代码常见 `float v = __ldg(&data[i])`，表示经只读路径加载。使用时需满足相应只读约束。现代编译器能识别部分只读机会，应对照生成的指令及实测结果。架构图上看到 read-only cache、texture cache、L1 data cache 三个名词，也要检查它们在目标架构是否共享资源。

指令缓存（I-cache）为调度器提供将要执行的机器指令。某些实现还有更靠近执行单元的 L0 指令缓存。过度循环展开，如 `#pragma unroll 1024`，可能扩大代码工作集，增加取指压力，也可能延长变量活跃区间。调优时同时检查指令数、取指停顿、寄存器数和总时间。

[Nsight Compute 的硬件单元词汇表](https://docs.nvidia.com/nsight-compute/ProfilingGuide/) 还列出以下名称。表中结构来自具体硬件实现，无法通过 CUDA C++ 分别分配。

| 名称 | 功能 |
| --- | --- |
| IMC，Immediate Constant Cache | SM 子分区中供指令直接引用的常量 |
| DCC，Data Constant Cache | 部分加载到 warp 统一寄存器的常量 |
| IDC，Indexed Constant Cache | 支持按线程提供索引的常量加载 |
| ICC，Instruction Constant Cache | 纹理处理集群（TPC）层次的指令缓存 |
| GCC，GPC Constant Cache | GPC 内供常量和指令路径使用的中间层，也称 L1.5 常量缓存 |

### 10.2 L2、驻留策略与末级缓存

整卡共享的 L2 由多个 slice 和分区组成，通过互连服务不同 SM，并连接显存控制器。它支持跨 SM 的数据复用，也参与部分原子操作、归约和其他设备访问。容量例子有 V100 的 6 MB、A100 的 40 MB、H100 的 50 MB。[NVIDIA CUDA Refresher](https://developer.nvidia.com/blog/cuda-refresher-cuda-programming-model) · [Hopper Tuning Guide](https://docs.nvidia.com/cuda/hopper-tuning-guide/)

从 Ampere 起，受支持的配置允许为 L2 保留部分容量，并对一个地址区间设置 access policy window。`Persisting` 提高保留倾向，`Streaming` 倾向较早逐出，`Normal` 恢复普通策略。窗口中的 `hitRatio` 是应用该属性的比例提示，不能直接理解成实际命中率。多个流会竞争同一容量。重复使用的系数表可能受益，工作集远超容量时可能相互驱逐，复用阶段结束后应恢复适当策略。[CUDA L2 Cache Control](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/l2-cache-control.html)

对本文讨论的 NVIDIA 设备，普通数据路径通常以 L2 作为最后一级片上缓存。部分 AMD Radeon 和 Instinct MI300、MI350 系列还有 Infinity Cache（L3）。跨厂商比较应按共享范围和数据通路核对缓存名称。

### 10.3 MMU、页表与 TLB

GPU 看到的是虚拟地址。内存管理单元（MMU）负责地址转换和权限检查，页表记录页映射。TLB（Translation Lookaside Buffer，地址转换缓存）保存近期用过的转换结果。

```text
虚拟地址 = 虚拟页号 + 页内偏移
              │
              ├─ TLB 命中 ────────────────────┐
              └─ TLB 未命中 → 查页表 ── 映射有效 ─┤
                              └─ 缺页或无权限   │
                                 按平台处理    ↓
                                   物理页号 + 页内偏移
```

例如连续三个虚拟页可以分别映射到本卡的第 312、815 页和可访问的主机页。TLB 未命中后如果页表中已有有效映射，只需完成地址转换，不必迁移页面。数据缓存未命中意味着还要从下一级取数据。缺页则可能触发映射建立、迁移或访问错误。三者应分别观察。大范围随机遍历即使每页只读几个字，也可能超出 TLB 覆盖范围。[CUDA Unified Memory](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/unified-memory.html)

## 11. Tensor Memory 与异步数据搬运

矩阵乘加 $D=A B+C$ 需要存放输入块和不断更新的累加结果。传统路径常把输入分块搬入 shared，再由寄存器或共享内存向矩阵指令供数，累加值占用普通寄存器。支持第五代 Tensor Core 相关指令的部分 Blackwell 设备增加了专用的 **Tensor Memory（TMEM）**，可放置矩阵累加值及部分操作数，缓解通用寄存器压力。

```text
普通搬运示意       global → 寄存器 → shared
异步搬运示意       global ── cp.async 或 TMA ──→ shared
矩阵运算示意       shared / TMEM → Tensor Core → TMEM → 寄存器 → 输出
```

以 `sm_100a` 为例，PTX 给出的完整二维组织是 128 行、512 列，每格 32 bit，合计 $128\times512\times4=262\,144$ B，即 256 KiB。按列分配，依赖 `tcgen05.alloc`、`tcgen05.dealloc`、`tcgen05.ld`、`tcgen05.st`、`tcgen05.mma` 等专用指令。不能通过普通 `float*` 随意索引，也不能把该容量推给所有标有 Blackwell 的产品。[PTX ISA，Tensor Memory](https://docs.nvidia.com/cuda/parallel-thread-execution/)

| 项目 | TMEM | Tensor Memory Accelerator（TMA） |
| --- | --- | --- |
| 负责什么 | 暂存矩阵运算数据 | 执行受支持的异步数据搬运 |
| 典型硬件 | 部分 Blackwell 目标 | Hopper 引入，后续支持设备也有 |
| 编程约束 | 专用指令分配、访问与回收 | 张量描述、布局、对齐、完成通知和同步 |

Ampere 的 `cp.async` 可把全局数据异步送入共享内存，减少用普通寄存器中转。Hopper 的 TMA 进一步支持多维块的搬运，包括 global 与 shared 之间的传输。应用可以在计算第 $k$ 块时预取第 $k+1$ 块。双缓冲必须分别保证“读之前搬完”和“覆盖之前用完”，多一份 shared 还可能降低驻留块数。异步发起只说明搬运已提交。[CUDA Asynchronous Data Copies](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/async-copies.html)

## 12. 主机内存、统一内存和多 GPU

### 12.1 普通页、锁页和映射

```text
显式复制     主机 RAM ── DMA / 互连 ──→ 本卡 VRAM ← SM 反复访问
映射访问     主机 RAM ←──── PCIe 等互连 ────────── SM 直接发起访问
对等访问     另一张 GPU 的显存 ←── NVLink / PCIe ─ 本卡 SM
```

| 存储方式 | 典型分配或注册 | 适用情况及成本 |
| --- | --- | --- |
| Pageable Host Memory | `new float[N]`、`malloc` | 普通可分页系统内存，传统传输可能经过临时锁页缓冲区 |
| Pinned / Page-Locked | `cudaMallocHost`、`cudaHostAlloc`、`cudaHostRegister` | 便于 DMA 和异步拷贝，固定过多页面会挤占系统可用内存 |
| Write-Combined | `cudaHostAllocWriteCombined` | CPU 以写为主、GPU 读，CPU 回读可能很慢 |
| Mapped / Zero-Copy | `cudaHostAllocMapped` 及有效设备映射 | GPU 直接请求主机数据，适合少量、低复用或集成系统的访问 |

```cpp
// 以下展示不同选择，每一段都在所有相关 GPU 操作完成后释放
size_t bytes = size_t(N) * sizeof(float);
float* hostData = new float[N];
cudaHostRegister(hostData, bytes, cudaHostRegisterDefault);
// 在此安排传输并等到完成
cudaHostUnregister(hostData);
delete[] hostData;

float* pinned = nullptr;
cudaMallocHost(&pinned, bytes);
// 在此使用 pinned
cudaFreeHost(pinned);

float* wc = nullptr;
cudaHostAlloc(&wc, bytes, cudaHostAllocWriteCombined);
// 在此由 CPU 顺序写入
cudaFreeHost(wc);

float* hostPtr = nullptr;
float* deviceAlias = nullptr;
cudaHostAlloc(&hostPtr, bytes, cudaHostAllocMapped);
cudaHostGetDevicePointer(&deviceAlias, hostPtr, 0);
// 在支持映射的平台上把 deviceAlias 传给内核，按依赖同步 CPU 和 GPU
cudaFreeHost(hostPtr);
```

锁页描述页面是否可被正常换出，映射描述设备有没有可访问地址。Zero-Copy 省去显式整份预复制，在独立显卡上读系统内存仍有互连流量。反复访问的数组一般值得与“先搬到本卡，之后多次复用”的方案对照。仅使用锁页也不会自动让传输和计算重叠，仍需硬件能力、流安排及无冲突的依赖。[CUDA Unified and System Memory](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/understanding-memory.html)

### 12.2 UVA 与 Unified Memory

**统一虚拟寻址（UVA）** 让受支持的 CPU 和 GPU 分配使用统一的虚拟地址体系。指针值能唯一指向某分配，并不保证每个处理器都能直接解引用它。

**统一内存（Unified Memory，UM）** 让主机和设备共同使用一份逻辑分配。页面可能留在系统内存、本卡或其他设备上，可按平台能力迁移、远程访问，或使用硬件一致性。在完整支持系统分配的机器上，普通分配也可能具备统一内存能力。应查询 `cudaDevAttrManagedMemory`、`cudaDevAttrConcurrentManagedAccess` 和 `cudaDevAttrPageableMemoryAccess`，不可把某个系统上的表现直接移到另一台机器。

```cpp
// 使用第 3 节的 scale2，N > 0
float* data = nullptr;
cudaMallocManaged(&data, size_t(N) * sizeof(float));
for (int i = 0; i < N; ++i) data[i] = 1.0f;
scale2<<<(N + 255) / 256, 256>>>(data, N);
cudaDeviceSynchronize();
printf("%f\n", data[0]);  // 预期 2.0
cudaFree(data);
```

可以用 `cudaMemPrefetchAsync` 提前安排数据移动，具体参数以所用 Toolkit 的运行时 API 为准。CPU 和 GPU 轮流写同一批页面时，应检查是否出现往返迁移。预取要与计算建立适当顺序，比较时把预取成本单列。

### 12.3 Peer、Fabric、VMM 与 EGM

```cpp
// 让当前设备 dev 在支持且尚未启用时访问 peerDevice 的分配
int canAccess = 0;
cudaSetDevice(dev);
cudaDeviceCanAccessPeer(&canAccess, dev, peerDevice);
if (canAccess) {
    cudaDeviceEnablePeerAccess(peerDevice, 0);
    // 完成生产者与消费者同步后，在 dev 上使用对端地址
}
```

- **Peer Memory** 允许一张 GPU 经 NVLink 或 PCIe 等互连访问另一张 GPU 的分配。启用是有方向的，双向访问需分别检查。两张 24 GB 卡仍有两套本地显存和两种访问距离。远端写入完成、消费者启动和分配释放都要有依赖。
- **Fabric Memory** 强调通过 NVLink、NVSwitch 等互连结构可达的存储。实际能力取决于拓扑、权限和软件栈。
- **VMM（Virtual Memory Management）** 可分开保留虚拟地址、创建物理分配、建立映射和授予访问权限，适合按需扩展或跨设备组织存储。
- **EGM（Extended GPU Memory）** 是特定平台借助 NVLink-C2C 扩展 GPU 可访问系统内存的机制。Grace Hopper 一类系统的 CPU–GPU 互连特性不能套用到普通 PCIe 独立显卡。

资料见 [CUDA VMM](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/virtual-memory-management.html) 与 [CUDA EGM](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/extended-gpu-memory.html)。

## 13. 图形管线中的存储资源

图形 API 的名称经常说明资源扮演的角色。同一图像在不同阶段可以先作为渲染附件写入，再作为纹理采样。创建时需具备对应的使用标志，阶段之间需满足 API 的布局与同步规则。

| 资源 | 内容、用途和典型例子 |
| --- | --- |
| Framebuffer，帧缓冲 | 在传统渲染流程中组织颜色、深度和模板附件。某些性能工具中的 FB Memory 泛指设备显存 |
| Color Buffer | 颜色和透明度，常见 RGBA8、RGB10A2、RGBA16F、RGBA32F。HDR 常使用浮点格式 |
| Depth / Z Buffer | 保存深度测试值。比较规则为 LESS 时，已有 0.3，新值 0.7 不通过。反向深度要改用对应规则 |
| Stencil Buffer | 保存整数模板值，实现遮罩、镜面、轮廓和阴影体。D24S8 组合深度和模板 |
| Vertex Buffer | 位置、法线、切线、UV、颜色、骨骼权重等顶点属性 |
| Index Buffer | 顶点引用顺序。四点 A、B、C、D 可用 `0 1 2` 和 `2 3 0` 组成两个三角形 |
| Uniform / Constant Buffer | 相机、投影、光照和材质参数。OpenGL UBO、Vulkan uniform buffer、Direct3D constant buffer 与 CUDA 常量在用途上相近 |
| Storage Buffer / UAV | 可读写数据。OpenGL SSBO、Vulkan storage buffer、Direct3D RWStructuredBuffer 等与全局指针访问有相似用途 |
| Sampled Image + Sampler | 采样视图和采样规则，接近 CUDA 纹理对象 |
| Storage Image | 可按位置读写的图像，功能近似 CUDA surface、OpenGL image load/store、Direct3D RWTexture2D |
| BVH、BLAS、TLAS | 光追的包围体层次结构、底层几何和顶层实例加速结构，另有构建暂存区、Shader Binding Table 和追踪状态 |

以 3840 × 2160 的 RGBA8 颜色目标为例，每像素 4 B，单份裸数据为 $3840\times2160\times4=33\,177\,600$ B，约 31.64 MiB。双缓冲、三缓冲、额外深度附件和多重采样会改变总量，还要考虑行距、压缩及元数据。不能从显示分辨率直接推断整个渲染器占用。

硬件内部还可能有分层深度（Hi-Z）、颜色与深度压缩元数据、顶点复用缓存、图元和光栅化缓冲、ROP（光栅操作）相关缓冲、命令队列、加载存储队列及未完成请求记录。视频编解码器使用参考帧，显示控制器读取扫描输出缓冲。部分资源由驱动放在显存，部分由片上专用硬件管理，具体容量随实现变化。

参见 Khronos 的 [Render Pass](https://docs.vulkan.org/spec/latest/chapters/renderpass.html)、[Resource Descriptors](https://docs.vulkan.org/spec/latest/chapters/descriptors.html)、[Storage Image](https://docs.vulkan.org/guide/latest/storage_image_and_texel_buffers.html) 与 [Ray Tracing](https://docs.vulkan.org/guide/latest/extensions/ray_tracing.html)。

## 14. NVIDIA 与 AMD 术语对照

| NVIDIA / CUDA | AMD / HIP、AMDGPU | 移植时要核对什么 |
| --- | --- | --- |
| CUDA Core、SM | 向量 ALU、CU 或 WGP | 计算单元的组成、调度和共享资源边界不同 |
| Warp | Wavefront | NVIDIA 通常 32 个 lane，AMD 随目标可能为 32 或 64 |
| 普通线程寄存器 | VGPR | 每个 lane 的独立向量数据 |
| Uniform register | SGPR | wave 内统一的标量值，标量 ALU 和加载路径另有特点 |
| Shared Memory | LDS（Local Data Share） | 块内显式共享，检查 bank 数、宽度与访问指令 |
| Local Memory | Private / Scratch Memory | 每个 lane 私有，可能承载溢出与栈 |
| Global Memory | Global Memory | 检查合并粒度及底层 HBM、GDDR、系统内存映射 |
| Constant Memory | 常量地址空间、标量读取路径 | 统一索引是否可用标量指令，缓存规则不同 |
| L1/TEX、常量缓存 | 向量、纹理或标量缓存，部分称 L0 | 按数据路径与 CU、WGP 的共享范围比较 |
| L2 | L2，部分产品另有 Infinity Cache / L3 | 在多芯粒产品中 L2 可能只在 GCD 或 XCD 内共享 |
| Texture、Surface | HIP 纹理和表面对象、image 指令 | 比较格式、寻址、过滤和写入支持 |
| Tensor Core | Matrix Core、MFMA / WMMA 指令 | 片段映射、指令支持和累加格式 |
| Tensor Memory | 部分设备的 AccVGPR / AGPR 承担累加用途 | 两者的寻址和分配模型不同，不能直接互换 |
| TMA | 部分 Instinct GPU 的 DME | 多维搬运能力、完成通知和适用设备 |
| NVLink | Infinity Fabric / xGMI | 对等连接、带宽和远端原子支持 |

AMD 语境需要特别小心 **local**。OpenCL 或 AMDGPU 的 local 地址空间表示工作组共享的 LDS，对应 CUDA shared。CUDA local 对应每线程 private / scratch。HIP C++ 仍可用 `__shared__` 声明块内共享区域。

HIP 性能指南列出的 LDS 配置包括 CDNA 至 CDNA 3 的 32 个 bank、CDNA 4 及更新架构和 RDNA 2 及更新架构的 64 个 bank，常见宽度为 4 B。移植 `tile[32][33]` 时应重新按指令、wave 宽度和目标硬件检查冲突。[AMD HIP 性能指南](https://rocm.docs.amd.com/projects/HIP/en/latest/understand/performance_optimization.html) · [ROCm 硬件词汇表](https://rocm.docs.amd.com/en/docs-7.14.1/reference/glossary/device-hardware.html) · [LLVM AMDGPU 地址空间](https://rocm.docs.amd.com/projects/llvm-project/en/latest/LLVM/llvm/html/AMDGPUUsage.html)

## 15. 算例：二维高斯卷积

### 15.1 先画输入范围

输入是一张 $4096\times4096$ 的单通道 `float` 图像。每块负责 $16\times16$ 个输出，每个线程算一个像素。模板为第 6 节的 9 个常量，最终除以 16。边界按 Clamp 延拓。输入输出使用两块独立的、紧密排列的全局数组。每幅图裸数据占 64 MiB。

![图 4　18×18 输入区域包含 16×16 个中心和一圈相邻值，线程块复用输入](../../06-Assets/cs-gpu_memory_tile.svg)

一个完整内部块的直接版本发出 $16\times16\times9=2304$ 次标量输入读取。不同的输入位置只有 $(16+2)^2=324$ 个。线程合作装入这 324 个位置后，通过共享内存读取每个邻域。每块暂存 $324\times4=1296$ B。内部块的显式全局输入读取次数之比为 $2304/324\approx7.11$。

这个比值没有计入缓存对直接版本的帮助、块间 halo 重叠、共享内存读写、地址计算、屏障及占用率变化，不能用来预测运行时间会缩短几倍。边缘钳制还会让多个逻辑输入位置落在同一个真实像素上。

### 15.2 分块内核

使用第 6 节的 `__constant__ float weights[9]` 和主机端系数上传片段。设宽高为正、行优先、各索引计算在 `int` 范围内。下面的 `min` 和 `max` 使用 CUDA 设备整数重载。

```cpp
__global__ void blur3x3(const float* in, float* out, int w, int h)
{
    __shared__ float tile[18][18];
    int tx = threadIdx.x, ty = threadIdx.y;
    int x0 = blockIdx.x * 16, y0 = blockIdx.y * 16;
    int tid = ty * 16 + tx;

    // 256 个线程先各搬一个位置，前 68 个线程再各搬一个
    for (int k = tid; k < 18 * 18; k += 256) {
        int sx = k % 18, sy = k / 18;
        int gx = min(max(x0 + sx - 1, 0), w - 1);
        int gy = min(max(y0 + sy - 1, 0), h - 1);
        tile[sy][sx] = in[gy * w + gx];
    }
    __syncthreads();

    int x = x0 + tx, y = y0 + ty;
    if (x >= w || y >= h) return;
    float sum = 0.0f;
    for (int j = 0; j < 3; ++j)
        for (int i = 0; i < 3; ++i)
            sum += tile[ty + j][tx + i] * weights[3 * j + i];
    out[y * w + x] = sum * (1.0f / 16.0f);
}

// 主机端，先上传 weights，确保 d_in 和 d_out 分配足够且互不重叠
dim3 block(16, 16);
dim3 grid((w + 15) / 16, (h + 15) / 16);
blur3x3<<<grid, block>>>(d_in, d_out, w, h);
```

这里的核为对称高斯核，按当前顺序读取和翻转卷积核的结果相同。一般非对称模板还要区分互相关和卷积。

- **装入**。`k` 唯一写入 `tile[k/18][k%18]`。边缘块中即使某线程不对应有效输出，也可能负责搬入有效输出所需的邻居。
- **同步**。装入完成后全块同步，再让无效输出线程返回。`tx+2` 和 `ty+2` 最大为 17。每个有效线程都能访问完整邻域。
- **计算**。每个线程的 `sum` 通常留在寄存器。每轮活跃线程读取同一 `weights[3*j+i]`，符合常量广播模式。相邻线程在 tile 中复用像素。
- **写回**。每个输出只有一个写者。若原地覆盖输入，一个块可能在相邻块搬入 halo 之前写坏旧值，块内屏障解决不了。连续多步可交替使用两个数组。
- **替代实现**。若算法本来就要求亚像素重采样，可从纹理采样。若结果要直接成为图形资源，可写 surface。若只需上述九点整数邻域，应先保留普通指针版本作基线。

### 15.3 索引与边界的 CPU 对照

用 NumPy 复现上面的线程编号、步长 256 的合作装入、钳制和邻域求和。参考值独立地用 `np.pad(src, 1, mode="edge")` 延拓，再用 `sliding_window_view` 提取每个 3 × 3 窗口，按相同权重求和并除以 16。

按高 × 宽测试了 1×1、1×23、19×1、16×16、17×31、32×48、61×55。每种尺寸各用全 1、中心单位脉冲和随机整数图像（`default_rng(123)` 依次取 $[-128,127]$，转为 float32）。21 组输出逐元素相等。每块 324 个暂存位置均恰好装入一次，每个有效输出也恰好写入一次。这里选用可精确表示的数值来隔离索引错误，未验证 CUDA 编译、设备端同步、任意浮点输入的舍入误差或实际性能。

### 15.4 怎样判断值得优化

1. 固定输入、权重、精度、边界、布局和输出数量。先写 CPU 直接逐点版本，测试常数图、单点脉冲、随机图、`1×1` 和尺寸不能整除 16 的图。常数图应保持不变。内部单位脉冲的中心应为 $4/16$，四个轴向邻点各为 $2/16$，四个角各为 $1/16$。
2. GPU 侧比较直接九次读取、共享内存分块两版。需要纹理时另加等价采样版。查看全部结果，分别记录最大绝对误差和相对误差，接近零的参考值要单独处理。检查 API 返回值和内核启动错误，等待完成后再核对异步错误。
3. 记录 GPU 型号、编译目标、工具链、时钟条件和输入规模。预热后用同一 CUDA 流中的事件包围待测内核，多次重复记录中位数和离散程度。另报包含分配、上传、下载的端到端时间。
4. 用 Nsight Compute 的 Memory Workload Analysis 检查 global sectors、L1/TEX 与 L2 的命中和流量、DRAM 字节数、shared bank conflicts、local 访问、寄存器数及 occupancy。分析器采样或重放会干扰计时，单独运行正常计时。若 global 指令减少而 DRAM 字节没变，先查基线是否已通过缓存复用。若 DRAM 字节下降而时间没变，再查同步、计算量和驻留资源。
5. 迁移到热传导或 CFD 时，先确认离散格式的边界条件和 halo 宽度。Clamp 只代表这里定义的图像延拓。周期、定温、给定热流和多 GPU 分区接口各自需要相应的边界或通信处理。

## 16. 选型速查与知识网络

对已有数据，寄存器和片上共享资源通常最靠近计算。L1 或常量缓存命中可减少下行请求，L2 命中可避免去本卡 DRAM，跨 PCIe 或 NVLink 访问还要考虑互连延迟和带宽。共享内存冲突、常量地址分散、缓存状态和请求并发度会改变实际先后次序。用“一次 global 访问固定多少周期”估算整段程序往往误差很大。

| 需求或观测 | 优先检查的方案 | 最容易漏掉的代价 |
| --- | --- | --- |
| 每线程少量频繁使用的标量 | 寄存器，小数组尝试编译期固定索引 | 寄存器压力和 spill |
| 私有大数组、动态索引 | local 或按线程重排全局工作区 | 合并访问和实际工作集 |
| 同块通信、邻域复用、重排 | shared | bank 冲突、屏障、驻留块数 |
| 集群中多块共同维护状态 | DSM | 集群支持、远程访问与块生存期 |
| 大矩阵、张量、普通只读数组 | 先做合并的 global 访问 | 行距、对齐、跨步和复用 |
| 同一步读相同系数 | constant | 每条指令涉及的不同地址数 |
| 插值、自动边界、格式转换 | texture | 采样精度和资源转换 |
| 精确更新 CUDA Array | surface | x 的字节偏移和有序读写 |
| 矩阵指令累加、搬运重叠 | 受支持的 TMEM、异步拷贝或 TMA | 目标架构、布局和完成通知 |
| 大批量主机传输 | pinned 和异步拷贝 | 固定页成本及主机缓冲区生存期 |
| 少量访问主机数据、自动驻留 | mapped 或 managed，按访问频率比较 | 远程流量、缺页和迁移 |
| 多设备分配、超大稀疏空间 | peer、VMM、稀疏数组 | 拓扑、权限和映射粒度 |

### 相关笔记

- [[HPC|高性能计算]] — 从二维网格的线程映射进入 GPU 编程、跨平台移植和多 GPU 计算。
- [[cs-buffer|缓冲区]] — 区分用于交接生产者与消费者数据的缓冲区，以及自动保留副本的缓存。双缓冲尤其要关注旧数据何时可以覆盖。
- [[cs-moore_dennard_amdahl|Moore、Dennard 与 Amdahl]] — 把单个内核节省的时间换算成固定网格算例的端到端收益时，要用原始耗时占比。
- [[cs-tla_formal_verification|并行 CFD 与代理模型优化程序的形式化验证]] — 把 halo 接收、GPU 计算完成和缓冲区复用写成可以检查的事件顺序。

## 17. 参考资料

文档查阅日期为 2026-12-21。现行版链接随厂商更新，复现实验时还需记录实际 Toolkit、驱动和计算能力。图 1–4 为按公开架构、地址公式和文中算例绘制的示意图，尺寸不代表芯片面积。

| 作者或机构与资料 | 适合核查的问题 |
| --- | --- |
| NVIDIA，[CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/index.html)，[SIMT 内核](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html)，[计算能力表](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html) | 线程和存储范围、local 布局、现代纹理建议、每代资源上限 |
| NVIDIA，[CUDA C++ Programming Guide 13.2，第 6.2.14 节](https://docs.nvidia.com/cuda/archive/13.2.0/cuda-c-programming-guide/index.html#texture-and-surface-memory) | 纹素中心、过滤、特殊纹理、表面字节寻址、同一次内核内的一致性 |
| NVIDIA，[CUDA Runtime API：纹理对象](https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__TEXTURE__OBJECT.html) · [表面对象](https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__SURFACE__OBJECT.html) · [内存管理](https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__MEMORY.html) | 资源约束、创建、复制和释放接口 |
| NVIDIA，[CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/) · [Nsight Compute Profiling Guide](https://docs.nvidia.com/nsight-compute/ProfilingGuide/) | 合并、bank 冲突、缓存通路、计数器解释及测量注意事项 |
| NVIDIA，[Hopper Tuning Guide](https://docs.nvidia.com/cuda/hopper-tuning-guide/) · [HGX 参考架构组件表](https://docs.nvidia.com/reference-architectures/hgx-ai-factory-h100-h200-b200/components) | H100 容量、集群、TMA，各 SXM 型号的显存和带宽 |
| NVIDIA，[PTX ISA 9.5](https://docs.nvidia.com/cuda/parallel-thread-execution/) · [PTX ISA 8.7 归档版](https://docs.nvidia.com/cuda/archive/12.8.0/parallel-thread-execution/index.html) | 地址空间、特殊寄存器、第五代矩阵指令和 TMEM 形状 |
| Pradeep Gupta，NVIDIA，[CUDA Refresher: The CUDA Programming Model](https://developer.nvidia.com/blog/cuda-refresher-cuda-programming-model)，2020-06-26 | 早期架构、执行层级和 V100、A100 缓存对比 |
| Divya Shanmughan，NVIDIA，[How to Improve CUDA Kernel Performance with Shared Memory Register Spilling](https://developer.nvidia.com/blog/how-to-improve-cuda-kernel-performance-with-shared-memory-register-spilling/)，2025-08-27 | CUDA 13.0 的可选 shared spill 和适用条件 |
| NVIDIA，[统一与系统内存](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/understanding-memory.html) · [统一内存细节](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/unified-memory.html) · [虚拟内存管理](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/virtual-memory-management.html) | CPU/GPU 地址、平台能力、页面迁移和物理映射 |
| AMD，[ROCm 7.14.1 硬件词汇](https://rocm.docs.amd.com/en/docs-7.14.1/reference/glossary/device-hardware.html) · [HIP 性能指南](https://rocm.docs.amd.com/projects/HIP/en/latest/understand/performance_optimization.html) · LLVM，[AMDGPU Backend](https://rocm.docs.amd.com/projects/llvm-project/en/latest/LLVM/llvm/html/AMDGPUUsage.html) | VGPR、SGPR、LDS、scratch、各级缓存和波前访问 |
| Khronos Group，[Vulkan 资源描述符](https://docs.vulkan.org/spec/latest/chapters/descriptors.html) · [Storage Image and Texel Buffers](https://docs.vulkan.org/guide/latest/storage_image_and_texel_buffers.html) · [光线追踪](https://docs.vulkan.org/guide/latest/extensions/ray_tracing.html) | 图形资源用途，采样、存储图像与光追加速结构 |
