---
type: permanent
subtype: equation
source: web
status: 🟢成熟
created: "2026-12-21"
aliases: [Lieblein 扩散因子, Lieblein 扩压因子, Lieblein diffusion factor, D-factor]
tags: [轴流压气机, 叶栅, 叶片负荷, 边界层分离, 扩散因子]
domain: [叶轮机械, 航空发动机, 气体动力学]
related-equations: [边界层动量积分方程, 欧拉叶轮机械方程, Lieblein 等效扩散比]
source-literature: ["Lieblein, Schwenk & Broderick (1953), NACA RM E53D01"]
---

# Lieblein 扩散因子

轴流压气机初步设计时，速度三角形已经确定，叶型可能还没画出来。**只知道叶排进出口的速度和叶栅稠度，能否提前判断吸力面的减速会不会过强？**

Lieblein 扩散因子（diffusion factor，$D$ 或 $DF$）用两个量估计设计攻角附近的吸力面扩散程度。第一项算气流穿过整排叶片后减速了多少，第二项估计叶片承担转折负荷时，吸力面前部还会额外加速多少。气流到达尾缘前，还得把这部分速度降下来。

$$
\boxed{D=
\underbrace{1-\frac{V_2}{V_1}}_{\text{叶排净减速}}
+\underbrace{\frac{\Delta V_\theta}{2\sigma V_1}}_{\text{环量引起的附加减速需求}}}
$$

这里的 $1,2$ 是**同一叶排、同一叶素流管**的进出口。$V$ 是相对叶片的速度大小，转子用相对速度 $W$，静子用绝对速度 $C$。$\Delta V_\theta$ 按常规压气机叶排的转折方向取正，$\sigma$ 为弦长与栅距之比。两项均无量纲。

> [!important] 如何读一个计算结果
> $D=0.5$ 只给出叶素的负荷指标。它既不能读作“损失了 50% 的总压”，也不能读作“距失速还剩 0.1”。常用的 $0.6$ 来自一组低速二维叶栅的损失曲线。用于航空轴流压气机时，要同时看叶高位置、进口相对马赫数和攻角。

## 1. 为什么只算进出口速度比还不够

1953 年，NACA Lewis 实验室的 Seymour Lieblein、Francis C. Schwenk 和 Robert L. Broderick 希望给轴流压气机设计者提供一个可在选定详细叶型前使用的负荷判据。孤立翼型常用升力系数衡量负荷，但压气机叶栅中，稠度和进口气流角都会改变损失随负荷上升的趋势。对可压缩且进出口轴向速度不等的流动，连升力系数所需的代表性动压也难以统一选取。[原报告，引言及第 5～6 页](https://digital.library.unt.edu/ark%3A/67531/metadc59727/m2/1/high_res_d/19930087737.pdf#page=4)

看[原图 1 的叶面速度分布](https://digital.library.unt.edu/ark%3A/67531/metadc59727/m2/1/high_res_d/19930087737.pdf#page=32)。典型叶型在设计攻角附近，吸力面边界层外缘速度先从 $V_1$ 附近升到 $V_{\max}$，再逐渐降到尾缘附近的 $V_2$。在二维不可压近似下，外缘速度降低对应静压沿程升高。近壁流体动量较低，遇到逆压梯度时更容易减速、回流，尾迹也随之增厚。

$$
V_1 \ \xrightarrow{\text{吸力面前部加速}}\ V_{\max}
\ \xrightarrow{\text{逆压梯度下减速}}\ V_2
$$

假设两片叶型的进出口速度均为 $100$ 和 $70\ \mathrm{m/s}$，吸力面峰值分别为 $120$ 和 $160\ \mathrm{m/s}$。两者净减速都是 $30\ \mathrm{m/s}$，峰值到出口的减速量却分别为 $50$ 和 $90\ \mathrm{m/s}$。在减速长度和初始边界层状态相近时，后者承受的平均逆压梯度更强。

**这个例子也暴露了 $D$ 的局限。** 如果两片叶型连进出口速度方向和稠度都相同，经典公式就会给出相同的 $D$。它通过环量估计一类常规叶型的峰值增量，无法区分弯度分布、前缘形状或峰值位置造成的全部差别。

## 2. 从分离判据到设计公式

以下式号沿用 [NACA RM E53D01 第 6～10 页](https://digital.library.unt.edu/ark%3A/67531/metadc59727/m2/1/high_res_d/19930087737.pdf#page=8)。原报告沿途几次用 $D$ 表示简化后的参数。为区分物理量和设计指标，下面把局部量写作 $K$，最后的设计扩散因子才记为 $D$。

### 2.1 逆压梯度如何影响动量厚度

令 $x$ 沿叶面流向增加，$V(x)$ 为边界层外缘速度，$\theta$ 为动量厚度，$H=\delta^*/\theta$ 为形状因子，$\delta^*$ 为位移厚度，$\tau_w$ 为壁面剪切应力，$\rho$ 为密度。二维定常不可压缩边界层的动量积分方程为

$$
\frac{\mathrm d\theta}{\mathrm dx}
=\frac{\tau_w}{\rho V^2}
-(H+2)\frac{\theta}{V}\frac{\mathrm dV}{\mathrm dx}.
\tag{2}
$$

减速段 $\mathrm dV/\mathrm dx<0$，右边第二项为正。临近分离时 $\tau_w\to0$，原文取此时的 $H$ 约为 $2.0\sim2.5$，于是

$$
\frac{\mathrm d\theta}{\mathrm dx}\simeq(H+2)K,\qquad
K\equiv-\frac{\theta}{V}\frac{\mathrm dV}{\mathrm dx}.
$$

同样的相对减速梯度，已有的边界层越厚，动量厚度增长越快。原式（1）的分离参数还包含 $Re_\theta^n$，其中 $Re_\theta=V\theta/\nu$，$\nu$ 为运动黏度。作者假定所研究叶片在减速起点的边界层雷诺数变化有限，用平均常数代表该因子的影响，得到式（4）的 $K$。这一步限制了模型跨雷诺数、转捩状态和粗糙度直接使用的能力。

### 2.2 用峰值到尾缘的速度降代替局部梯度

设弦长为 $c$，峰值位置距前缘约为 $ac$。以 $(1-a)c$ 近似减速长度，取减速段的代表速度 $V_{\mathrm{av}}\simeq V_1$，并用下游测站平均速度 $V_2$ 近似尾缘外缘速度。对近似线性的速度恢复段，原式（5）～（6）给出

$$
\begin{aligned}
-\frac{1}{V}\frac{\mathrm dV}{\mathrm dx}
&\simeq\frac{V_{\max}-V_2}{(1-a)c\,V_{\mathrm{av}}}\\
&\simeq\frac{1}{(1-a)c}
\left[\left(1-\frac{V_2}{V_1}\right)
+\left(\frac{V_{\max}}{V_1}-1\right)\right].
\end{aligned}
$$

括号内的拆分是恒等式，近似来自梯度、长度和代表速度的选取。第一项可由速度三角形直接得到。第二项还需要估计 $V_{\max}$。若峰值后移，即便总减速量相同，更短的恢复距离也可能使局部梯度更陡。

### 2.3 为什么第二项要除以稠度

原式（7）～（8）把峰值分成三部分，$V_{\max}=V_1+\Delta\bar V+\Delta V$。$\Delta\bar V$ 表示有限厚度等因素使周向平均速度发生的变化，$\Delta V$ 表示叶片环量使吸力面速度高于该平均值的部分。

可以用[二维叶栅的速度图](https://digital.library.unt.edu/ark%3A/67531/metadc59727/m2/1/high_res_d/19930087737.pdf#page=33)理解环量项。取一个栅距 $s$ 的周期控制回路，两条周期边的速度线积分相消，进出口边留下周向速度差。按负荷取幅值，单片环量满足

$$
|\Gamma|=s\,\Delta V_\theta,\qquad
\frac{|\Gamma|}{cV_1}
=\frac{s}{c}\frac{\Delta V_\theta}{V_1}
=\frac{\Delta V_\theta}{\sigma V_1},\qquad \sigma=\frac{c}{s}.
$$

同一半径、同一弦长下，叶片越多，栅距越小。保持总转折要求不变时，单片承担的环量随之减小。上式说明了该选哪个无量纲参数，峰值速度与它之间的关系仍需试验数据。

作者分析 NACA 65 系列低速二维叶栅的压力分布，在设计攻角附近采用

$$
\frac{V_{\max}}{V_1}-1
\simeq b\frac{\Delta V_\theta}{\sigma V_1}+d .
\tag{9}
$$

数据给出的 $b$ 约为 $0.4\sim0.5$，$d$ 约为 $0.1$。$b$ 描述环量对峰值的影响，截距 $d$ 主要反映有限厚度的影响。两者都可能随叶型、攻角和马赫数变化。

### 2.4 系数 1/2 从哪来，常数 0.1 去了哪里

把式（9）代回局部参数得到

$$
K\simeq\frac{\theta}{(1-a)c}
\left[1-\frac{V_2}{V_1}
+b\frac{\Delta V_\theta}{\sigma V_1}+d\right].
\tag{10}
$$

从这里到最终公式有三步，见[原文第 9 页](https://digital.library.unt.edu/ark%3A/67531/metadc59727/m2/1/high_res_d/19930087737.pdf#page=11)。

1. 假设常规叶片之间的代表性 $\theta/c$ 和峰值位置 $a$ 变化不大。比较负荷时去掉共同尺度因子 $\theta/[(1-a)c]$，保留方括号内的量。
2. 取 $b=0.5$、$d=0.1$，得到式（12）的 $1-V_2/V_1+\Delta V_\theta/(2\sigma V_1)+0.1$。**分母中的 2 来自试验关联斜率的选取**。
3. 对厚度和厚度分布相近的叶片，$d$ 近似为共同偏移量。作者去掉这项，用下式定义设计扩散因子，再用损失数据标定其范围。

$$
\boxed{D=1-\frac{V_2}{V_1}+\frac{\Delta V_\theta}{2\sigma V_1}}
\tag{13}
$$

因此 $D$ 保留了吸力面减速与负荷的主要变化趋势，却不再等于局部的 $K$，也不能精确还原 $(V_{\max}-V_2)/V_1$。使用原文的 $0.6$ 界限时应采用式（13），不能把 $0.1$ 加回去后仍用同一个界限。

## 3. 航空轴流压气机的常用写法

### 3.1 先选参考系，再取周向速度差

下面改用整级站号，**1 为转子进口，2 为转子出口兼静子进口，3 为静子出口**。周向正方向与转子旋转方向相同，$\mathbf W=\mathbf C-\mathbf U$。对近似定半径的轴流叶素，$U=\Omega r$，$W_\theta=C_\theta-U$，$W_x=C_x$。速度单位为 $\mathrm{m/s}$，弦长和栅距用相同长度单位。

| 叶排 | 速度大小 | 常规转折下取正的周向速度变化量 |
| --- | --- | --- |
| 转子，向气流加功 | $W=\sqrt{C_x^2+(C_\theta-U)^2}$ | $W_{\theta2}-W_{\theta1}=C_{\theta2}-C_{\theta1}$ |
| 静子，消除部分或全部正旋流 | $C=\sqrt{C_x^2+C_\theta^2}$ | $C_{\theta2}-C_{\theta3}$ |

上表略去径向分量。代入原式（13）得

$$
\boxed{\begin{aligned}
D_R&=1-\frac{W_2}{W_1}
+\frac{C_{\theta2}-C_{\theta1}}{2\sigma_R W_1},\\[3pt]
D_S&=1-\frac{C_3}{C_2}
+\frac{C_{\theta2}-C_{\theta3}}{2\sigma_S C_2}.
\end{aligned}}
$$

转子可以一边使绝对速度增加，一边使相对速度下降。若误用 $1-C_2/C_1$，连第一项的正负都可能算反。只有 $U_1=U_2$ 时，相对和绝对周向速度的差值才能直接互换。遇到强径向迁移、反向负荷或进口导叶预旋，应先核对流管、转折方向和所用关联式的适用条件。

### 3.2 已知气流角时怎样计算

回到单排局部站号 $1,2$。取气流角 $\beta$ 从轴向量起，按原图 2 的约定使常规减旋叶栅满足 $\beta_1>\beta_2\ge0$。例如上节转子可取 $\tan\beta=(U-C_\theta)/C_x$，静子取 $\tan\beta=C_\theta/C_x$。这里用**气流角**，直接代入叶片金属角会遗漏攻角和落后角。

若 $C_{x1}=C_{x2}=C_x$，则 $V_i=C_x/\cos\beta_i$，$\Delta V_\theta=C_x(\tan\beta_1-\tan\beta_2)$。约去 $C_x$ 得[原文式（14）](https://digital.library.unt.edu/ark%3A/67531/metadc59727/m2/1/high_res_d/19930087737.pdf#page=12)。

$$
D=1-\frac{\cos\beta_1}{\cos\beta_2}
+\frac{\cos\beta_1}{2\sigma}
(\tan\beta_1-\tan\beta_2).
\tag{14}
$$

若轴向速度比 $k=C_{x2}/C_{x1}\ne1$，在同一二维角度约定下从式（13）直接代数展开得

$$
D=1-k\frac{\cos\beta_1}{\cos\beta_2}
+\frac{\cos\beta_1}{2\sigma}
(\tan\beta_1-k\tan\beta_2).
$$

这只修正了速度三角形的换算。流管明显收缩时，仍要核查二维叶栅的经验关联能否代表真实流动。

### 3.3 与做功系数和速度比的联系

定半径转子由欧拉叶轮机械方程得到 $\Delta h_0=U(C_{\theta2}-C_{\theta1})$。定义级负荷系数 $\psi=\Delta h_0/U^2$，则

$$
D_R=1-\frac{W_2}{W_1}+\frac{\psi}{2\sigma_R}\frac{U}{W_1}.
$$

给定 $U$ 和入口三角形，增加级比功会直接抬高第二项，同时改变出口三角形和第一项。常用的 de Haller 数 $W_2/W_1$ 只反映相对速度比。两套方案即使速度比相同，稠度或转折不同，单片负荷仍可能相差很大。

## 4. 同一级的转子和静子谁更接近负荷上限

下面是一组**自设的中径速度三角形**，用于演算。假设轴向速度均为 $150\ \mathrm{m/s}$，转子圆周速度 $U=240\ \mathrm{m/s}$，$\sigma_R=1.20$，$\sigma_S=1.10$。

| 测站 | $C_\theta$ | $C$ | $W_\theta$（转子系） | $W$（转子系） |
| --- | ---: | ---: | ---: | ---: |
| 1　转子进口 | 30 | 152.97 | −210 | 258.07 |
| 2　转静交界 | 150 | 212.13 | −90 | 174.93 |
| 3　静子出口 | 30 | 152.97 | — | — |

表中速度均为 $\mathrm{m/s}$。转子做功 $\Delta h_0=240(150-30)=28.8\ \mathrm{kJ/kg}$。两排承担的周向速度变化量均为 $120\ \mathrm{m/s}$，方向相反。

$$
\begin{aligned}
D_R&=1-\frac{174.93}{258.07}+\frac{120}{2(1.20)(258.07)}
=0.322+0.194=\mathbf{0.516},\\
D_S&=1-\frac{152.97}{212.13}+\frac{120}{2(1.10)(212.13)}
=0.279+0.257=\mathbf{0.536}.
\end{aligned}
$$

转子的净减速项更大，静子的进口参考速度和稠度更小，使环量项更大，最后静子的 $D$ 略高。**若两排采用相同目标值，优先复核静子。** 仅凭这两个中径数值还无法判断哪一排先失速。

### 从目标扩散因子反求稠度

在速度三角形固定、$\Delta V_\theta>0$ 的前提下，要求 $D\le D_{\mathrm{tar}}$，可以反解

$$
\sigma_{\min}=
\frac{\Delta V_\theta}
{2V_1\left[D_{\mathrm{tar}}-(1-V_2/V_1)\right]} .
$$

这里恢复单排站号。**先看方括号的符号**。若净减速一项已达到或超过目标，任意有限稠度都无法满足要求，需要调整速度三角形，例如重新分配级间做功或转静子间的扩压任务。

以 $D_{\mathrm{tar}}=0.50$ 作为本例的设计目标，反算得 $\sigma_{R,\min}\approx1.307$、$\sigma_{S,\min}\approx1.279$。定半径下 $s=2\pi r/Z$，给定弦长即可从 $\sigma=cZ/(2\pi r)$ 估算叶片数下限，再向上取整。实际改变弦长或叶片数后，落后角、堵塞和摩擦面积也会变化，需要重新求解速度三角形并检查损失。[原图 4(a)](https://digital.library.unt.edu/ark%3A/67531/metadc59727/m2/1/high_res_d/19930087737.pdf#page=39)显示，在相同的亚临界 $D$ 下，增加稠度仍可能增大总压损失。

## 5. 工程上如何使用 0.6

### 5.1 先分清试验测量的是什么

| 数据来源与条件 | 观察结果 | 工程含义 |
| --- | --- | --- |
| [1953 年图 3(i)](https://digital.library.unt.edu/ark%3A/67531/metadc59727/m2/1/high_res_d/19930087737.pdf#page=38)，低速二维 NACA 65 系列叶栅，设计攻角取低阻区中点 | 总压损失系数随 $D$ 缓慢增大，到约 $0.6$ 后陡升 | 可用作相近叶栅的初筛警戒值。图中比较的是不同设计负荷下的损失，不能直接读出某台压气机沿节流线的失速点 |
| [图 6～7](https://digital.library.unt.edu/ark%3A/67531/metadc59727/m2/1/high_res_d/19930087737.pdf#page=41)，单级转子叶根和中径 | 在相对进口马赫数低于该叶型的限制时，数据到 $D\approx0.55$ 仍未显示清楚的损失突升。部分厚度比约 10% 的 65 系列叶型在 $D<0.6$ 时也出现了高马赫数损失 | 数据上限与物理极限要分开。比较不同叶高前先区分马赫数效应 |
| [图 8～9](https://digital.library.unt.edu/ark%3A/67531/metadc59727/m2/1/high_res_d/19930087737.pdf#page=42)，转子近叶尖，测点距机匣约 10%～12% 叶高 | 损失随 $D$ 近似线性上升。以局部叶素温升效率 $0.90$ 为参照，对应的 $D$ 约为 $0.45$ | $0.45$ 是该批转子的效率参照值。作者讨论了间隙泄漏、机匣边界层和二次流等影响，未将其确定为统一的失速界限 |
| [原报告第 16 页及图 12](https://digital.library.unt.edu/ark%3A/67531/metadc59727/m2/1/high_res_d/19930087737.pdf#page=18)，静子叶根、中径及叶尖 | 在可用的低损失数据范围内，至约 $D=0.6$ 未见明确的单调变化 | 该组数据测的是尾迹总压亏损，不包含自由流总压可能发生的变化。不能将其当作整排全部损失 |

### 5.2 跨声速叶排的两个实例

**设计点如何选负荷。** Shi 在航空发动机双流路跨声速风扇设计中，联合调整转子出口金属角和弦长，使径向总压比分布接近目标，同时检查各叶高的 $D$。其 Rotor 1 大部分叶高的设计值为 $0.45\sim0.50$。Stator 2 根部约为 $0.5$，大部分叶高低于 $0.45$。这些是该设计的计算结果，可参考其分配方法。[Shi，2021，图 15、18](https://www.mdpi.com/2226-4310/8/9/271)

**近失速时如何解释实测值。** NASA 比较四个跨声速轴流压气机级时，在设计转速、近失速工况，Rotor 37 距叶尖 10% 叶高处的 $D$ 达到 $0.645$。试验同时比较了相对进口马赫数、攻角、损失和机匣静压分布。报告特别指出，存在激波时，进出口速度构成的 $D$ 难以表示叶面局部扩散，但统一计算方法后仍可用于方案间比较。[Reid 与 Moore，NASA TM-79280，图 5～6](https://ntrs.nasa.gov/api/citations/19800002791/downloads/19800002791.pdf#page=5)

这两个案例分别回答“设计点把负荷放在哪里”和“近失速时这个叶素承受了多大负荷”。两组数值来自不同机器和工况，不能相减来估算失速裕度。即使在同一台机器上，$0.6-D$ 也不等于基于压比和流量定义的稳定裕度。

### 5.3 从一维初设到 CFD 复核

以下是依据上述推导和试验整理的使用步骤。

1. **逐排、逐叶高计算。** 先在中径分配级功和反动度，再沿叶高选取对应流管。每排分别记录净减速项、环量项、局部稠度、进口马赫数和攻角。转子记录相对马赫数。只报一个整级平均值会掩盖端区高负荷。
2. **按主导项调整。** 净减速过强时复核轴向速度变化、反动度和级间负荷分配。环量项过大时，评估减少单排转折或增加稠度的代价。转子出口旋流改变后，重算下游静子的进口三角形。
3. **对齐试验与 CFD 的取值方式。** 记录测站、叶高从哪端量起、周向和时间平均方式。可在同一薄环带先对速度分量作质量流量加权，再合成速度大小。非均匀流中，平均速度矢量的模与速度大小的平均值一般不同。比较方案时保持约定一致。
4. **回到叶面检查失效机制。** 对高 $D$ 区段，查看吸力面等熵马赫数或静压分布、峰值位置、激波后的压升、壁面剪切和尾迹损失。若 $D$ 不高而损失很大，检查激波与边界层干扰、叶尖泄漏和端壁角区分离。偏离设计攻角后，固定的峰值关联尤其容易失准。

## 6. 容易混用的几个量

- **实际扩散比与等效扩散比。** Lieblein 在 1957 年用 $V_{\max}/V_2$ 描述实际吸力面扩散比，并用速度三角形、稠度及攻角等估计等效扩散比 $D_{\mathrm{eq}}$。在该低速二维叶栅数据中，$D_{\mathrm{eq}}$ 达到约 2 时可能出现尾迹动量厚度陡增。它和 1953 年的 $D$ 使用不同的归一化与经验关联，不能互换阈值。[NACA RM E57A28，式（8）～（9）及第 23 页](https://ntrs.nasa.gov/api/citations/19930089507/downloads/19930089507.pdf#page=24)
- **离心叶轮的 Coppage 修正。** 离心压气机的叶片负荷损失模型另有考虑叶片数、进出口半径比等因素的扩散因子形式，见 [Khoshkalam 等，2019，式（12）～（13）](https://www.mdpi.com/1996-1073/12/14/2711)，此处不将其用于轴流叶排。

## 资料来源

1. S. Lieblein, F. C. Schwenk & R. L. Broderick. [*Diffusion Factor for Estimating Losses and Limiting Blade Loadings in Axial-Flow-Compressor Blade Elements*](https://digital.library.unt.edu/ark%3A/67531/metadc59727/). NACA RM E53D01，1953-06-08。第 6～10 页为推导，第 10～17 页为二维叶栅与单级转静子对照。文中页码按报告印刷页，链接已计入 PDF 前两页。
2. S. Lieblein. [*Analysis of Experimental Low-Speed Loss and Stall Characteristics of Two-Dimensional Compressor Blade Cascades*](https://ntrs.nasa.gov/citations/19930089507). NACA RM E57A28，1957-03-19。用于区分扩散因子与等效扩散比。
3. L. Reid & R. D. Moore. [*Experimental Study of Low Aspect Ratio Compressor Blading*](https://ntrs.nasa.gov/citations/19800002791). NASA TM-79280，1979。四个跨声速级的近失速数据。
4. Hengtao Shi. [*A Parametric Blade Design Method for High-Speed Axial Compressor*](https://doi.org/10.3390/aerospace8090271). *Aerospace*, 2021, 8(9), 271。航空风扇的叶高负荷分配实例。
5. N. Khoshkalam, M. Mojaddam & K. R. Pullen. [*Characterization of the Performance of a Turbocharger Centrifugal Compressor by Component Loss Contributions*](https://www.mdpi.com/1996-1073/12/14/2711). *Energies*, 2019, 12(14), 2711。仅用于辨别离心叶轮的扩散因子写法。

## 知识关联

- [[边界层动量积分方程]] 给出减速梯度与动量厚度增长的联系，说明局部判据的物理来源。
- [[欧拉叶轮机械方程]] 把转子的周向速度增量换算为级比功，连接做功分配与叶素扩散负荷。
- [[Internal Flow|压气机内流索引]] 汇总轴流压气机叶排、端区流动和失稳相关资料。
