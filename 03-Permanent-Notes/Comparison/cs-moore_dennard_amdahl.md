---
type: permanent
subtype: comparison
status: 🟢成熟
created: 2026-12-04
tags: [计算机体系结构, 半导体, 并行计算, hpc]
domain: [计算机科学, 高性能计算]
compared-entities: [Moore 定律, Dennard 缩放定律, Amdahl 定律]
comparison-type: mixed
source-literature: [Moore 1965, Moore 1975, Dennard 等 1974, Amdahl 1967, Esmaeilzadeh 等 2011]
---

# Moore 定律、Dennard 缩放定律与 Amdahl 定律

**一颗芯片能集成两倍的晶体管，同一个算例能快多少？** Moore 定律描述单片可经济集成的元件数怎样增长。要把新增元件用起来，还要看每次开关消耗多少能量，以及程序有多少工作可以同时执行。这两个问题分别对应 Dennard 缩放和 Amdahl 定律。

| 比较维度 | Moore 定律（摩尔定律） | Dennard 缩放定律（恒电场缩放） | Amdahl 定律（阿姆达尔定律） |
| --- | --- | --- | --- |
| 观察什么变化 | 跨工艺世代，单片元件数怎样增长 | 器件尺寸和电压同步缩小时，延迟与功耗怎样变化 | 加速程序的一部分后，总耗时怎样变化 |
| 关系的性质 | 根据制造成本和集成规模观察到的经验趋势 | 在电场近似恒定等假设下推导的器件模型 | 固定工作量下，按各部分耗时推导的加速比 |
| 套用前先确认 | 统计的是每片总数还是单位面积密度，比较的芯片面积与成本口径是什么 | 电压能否随尺寸下降，比较的是单个电路功耗还是单位面积功耗 | 可加速部分在原运行时间中占多少，实际能加速几倍 |

## Moore 定律里的“翻倍”指什么？

1965 年，Moore 比较了每片集成电路包含的元件数与**平均每个元件的制造成本**。在当时的工艺下，多集成一些元件起初能摊薄成本，但芯片继续增大时，制造缺陷会降低良率，使单位元件成本回升。Moore 追踪的是这条成本曲线**最低点对应的单片元件数**。这个数当时约每年翻一倍，他据此外推，1975 年可能达到每片约 65,000 个元件。[1965 年原文及成本曲线](https://web.stanford.edu/class/cs114/readings/moore.pdf#page=2)

1975 年，Moore 把单片元件数增长分解为芯片面积增大、线宽和间距缩小，以及器件与电路布局更紧凑等贡献。他预计，布局改进带来的额外收益会减小，到 1970 年代末，增长速度可能放缓至**约每两年翻一倍**。因此，比较两代芯片时，面积增长本身也能贡献单片总数的增长。要推算某个程序能快多少，还需要知道新增晶体管被用于核心、缓存还是其他电路。[1975 年原文，图 4、图 5](https://www.lithoguru.com/scientist/CHE323/Moore1975.pdf)

## Dennard 缩放为何能在提高密度时控制功耗？

设缩放因子 $\kappa>1$。在理想恒电场模型中，晶体管沟道长度、宽度和栅氧厚度均缩至原来的 $1/\kappa$，电压也缩至 $1/\kappa$，并相应调整掺杂浓度。由于电场强度近似取决于电压与长度之比，器件缩小后，内部电场仍与原来相近。[Dennard 等，1974，器件缩放与表 I](https://www.ece.ucdavis.edu/~bbaas/116/docs/paper.dennard1974.scaling.pdf)

| 理想缩放下的量 | 新值 / 原值 |
| --- | --- |
| 单个电路占用面积 | $1/\kappa^2$ |
| 单位面积可容纳的同类电路数 | $\kappa^2$ |
| 门延迟 | $1/\kappa$ |
| 单个电路的开关能量 | $1/\kappa^3$ |
| 单个电路的动态功耗（开关频率升至 $\kappa$ 倍） | $1/\kappa^2$ |
| 单位面积动态功耗（开关活动比例相同） | $1$ |

表中关系可以从开关能量看出来。一次开关消耗的能量与 $CV^2$ 成正比，其中 $C$ 是负载电容，$V$ 是电压。理想缩放使两者都缩至原来的 $1/\kappa$，一次开关的能量便降至 $1/\kappa^3$。即使开关频率提高到 $\kappa$ 倍，单个电路的动态功耗仍降至 $1/\kappa^2$，恰好抵消同面积内电路数量的增长。[Dennard 等，表 I](https://www.ece.ucdavis.edu/~bbaas/116/docs/paper.dennard1974.scaling.pdf#page=10)

**实际边界在电压。** 当供电电压的下降跟不上尺寸缩小，开关能量也就难以按上述比例下降。在给定功耗和散热预算下，一颗芯片能放下的核心数，可能多于它能同时以目标频率运行的核心数。2011 年的多核缩放研究把面积、功耗和应用并行度放进同一模型，分析了这一约束。[Esmaeilzadeh 等，ISCA 2011](https://users.cs.duke.edu/~lkw34/papers/darksilicon-isca2011.pdf)

## Amdahl 定律怎样从局部提速算出总提速？

把一项固定任务的原耗时记为 $T_1$。某一部分占原耗时的比例为 $p$，将这一部分加速 $k$ 倍，其余部分耗时照旧。新耗时为 $T_1(1-p)+T_1p/k$，因此总加速比为

$$
S=\frac{T_1}{T_{\mathrm{new}}}=\frac{1}{(1-p)+p/k}.
$$

Amdahl 在 1967 年讨论了顺序工作对并行处理收益的限制。上式把这个论点写成可直接代入耗时的形式。用于多核并行时，若 $N$ 个同速核心能均分并行工作，且忽略通信、同步等额外耗时，可取 $k=N$。只要串行耗时占比 $1-p>0$，无论增加多少核心，总加速比都受 $1/(1-p)$ 约束。这里的 $p$ 要从**原始单核运行时间**估计；若增加核心时也扩大问题规模，就需要重新确定各部分耗时。[Amdahl，1967 年原文](https://www-inst.eecs.berkeley.edu/~n252/paper/Amdahl.pdf)

## 算例：同一套 CFD 网格，从 8 核换到 16 核

假设网格、算法与迭代次数固定，一次单核求解耗时 100 秒。其中 90 秒的单元计算能理想均分，另有 10 秒必须顺序执行。假设两代芯片的单核速度相同，所有核心都能以该速度同时运行。以下是按模型推算的耗时。

| 核心数 | 单元计算 | 顺序执行 | 总耗时 | 相对单核的加速比 |
| --- | ---: | ---: | ---: | ---: |
| 1 | 90 秒 | 10 秒 | 100 秒 | 1.00 |
| 8 | 11.25 秒 | 10 秒 | 21.25 秒 | 4.71 |
| 16 | 5.625 秒 | 10 秒 | 15.625 秒 | 6.40 |

从 8 核换到 16 核，单元计算时间减半，一次求解却只节省 **5.625 秒**，相对 8 核的加速比为 **1.36**。此时顺序部分已占总耗时的 $10/15.625=64\%$。即使继续加核，按这个模型也只能逐渐逼近 10 秒。

把这个算例放回芯片设计中，Moore 定律解释了增加核心所需的晶体管从何而来；Dennard 缩放揭示了“16 个核心都能维持原频率”背后的功耗条件；满足这些硬件条件后，Amdahl 定律才给出表中的时间收益。在实际的 [[HPC|高性能计算]] 强缩放测试中，可以固定同一套网格，分别计时单元计算、串行步骤与 MPI 通信，检查理论上省下的时间最终体现在哪里。

## 原始文献

1. Gordon E. Moore，1965，*Electronics* 38(8)。[Cramming More Components onto Integrated Circuits](https://web.stanford.edu/class/cs114/readings/moore.pdf)
2. Gordon E. Moore，1975，IEEE International Electron Devices Meeting，第 11–13 页。[Progress in Digital Integrated Electronics](https://www.lithoguru.com/scientist/CHE323/Moore1975.pdf)
3. Robert H. Dennard 等，1974，*IEEE Journal of Solid-State Circuits* 9(5)，第 256–268 页。[Design of Ion-Implanted MOSFET’s with Very Small Physical Dimensions](https://www.ece.ucdavis.edu/~bbaas/116/docs/paper.dennard1974.scaling.pdf)
4. Gene M. Amdahl，1967，AFIPS Spring Joint Computer Conference，第 483–485 页。[Validity of the Single Processor Approach to Achieving Large Scale Computing Capabilities](https://www-inst.eecs.berkeley.edu/~n252/paper/Amdahl.pdf)
5. Hadi Esmaeilzadeh 等，2011，International Symposium on Computer Architecture。[Dark Silicon and the End of Multicore Scaling](https://users.cs.duke.edu/~lkw34/papers/darksilicon-isca2011.pdf)
