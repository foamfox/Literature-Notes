---
type: permanent
subtype: equation
source: web
status: 🟢成熟
created: "2026-12-03"
aliases: [Liouville 方程, 刘维尔方程, Liouville equation]
tags: [Liouville, 相空间, 概率守恒, 气体动理学]
domain: [统计物理, 经典力学, 流体力学]
related-equations: ["[[cfd-boltzmann_equation#2. BBGKY 层级推导|BBGKY 层级方程]]", Hamilton 正则方程, 连续性方程]
---

# Liouville 方程（刘维尔方程）

在有限体积法里，统计一个网格内的质量，要看有多少质量穿过它的边界。Liouville 方程沿用同一个守恒思路，只需换一下网格的含义。以一维粒子为例，横轴是位置 $x$，纵轴是动量 $p$。一个格子代表“位置和动量同时落在给定范围内”，格子里统计的是这种情况发生的**概率**。

**经典 Liouville 方程描述这张概率分布图如何随时间移动和变形。** 对遵循 Hamilton 方程的系统，跟着同一小团状态走，它占据的相空间体积保持不变，沿轨迹的概率密度也保持不变。若盯住一个固定格子，里面的概率仍会随着状态流入流出而改变。[Mehran Kardar，MIT 8.333，第 7 讲，式 III.2、III.8–9](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/resources/lecture-7/)

## 1. 一个能算清楚的例子

在无外力的直线上，重复释放一个质量为 $1\,\mathrm{kg}$ 的粒子。每次释放都记录初始位置和动量。设初始状态**均匀**分布在 $0\le x\le 1\,\mathrm m$、$0\le p\le 1\,\mathrm{kg\,m/s}$ 的方格内。图上的每个点代表一次实验中粒子的完整状态，整片着色区域代表所有可能的状态。

![自由粒子的相空间分布。左图是初始方格，右图是运动一秒后的平行四边形，深色三角形标出仍在原方格内的部分。](../../06-Assets/cfd-liouville_free_streaming.png)

自由粒子的动量恒定，位置满足 $x(t)=x_0+p_0t/m$。一秒后，图中底边上的粒子动量为零，仍在原处；顶边上的粒子速度为 $1\,\mathrm{m/s}$，都向右走了 $1\,\mathrm m$。中间各行按各自的速度平移。由此可以直接读出三个结果。

| 观察对象 | 一秒后看到什么？ |
| --- | --- |
| 跟着全部着色区域走 | 方格变成平行四边形，每一横行的宽度相同，高度也相同，所以面积守恒。每一行都只是平移，原本均匀的概率密度在着色区域内仍取原值。 |
| 盯住原来的方格 | 与平行四边形重叠的深色三角形只占原面积的一半。由于密度均匀，方格里的概率从 1 降到 $1/2$。 |
| 只看位置轴 | 初始位置只覆盖 $0$ 到 $1\,\mathrm m$，现在可以覆盖 $0$ 到 $2\,\mathrm m$。相空间面积守恒，位置分布却可以展宽。 |

因此，即使研究的是**可压缩气体**，仍可以用 Liouville 定理描述其微观 Hamilton 运动。定理约束的是位置与动量合起来的体积。宏观 N–S 方程中的 $\nabla_{\mathbf x}\cdot\mathbf u$ 则衡量流体微团在物理空间中的体积变化。上图是根据自由粒子轨迹绘制的示例。[David Tong，*Classical Dynamics*，§4.2](https://www.damtp.cam.ac.uk/user/tong/dynamics/dynhtml/S4.html#S4.S2)

## 2. 从控制体守恒写出方程

令 $P(x,p,t)$ 表示相空间概率密度，则 $P\,dx\,dp$ 是在小格 $dx\,dp$ 内找到系统的概率，对整个相空间积分等于 1。用上点表示对时间求导，状态点的运动有两个分量：

- $\dot x$ 是位置的变化率。粒子向右运动，状态点就穿过格子的右边界。
- $\dot p$ 是动量的变化率，在笛卡尔坐标下等于合力。粒子在原位置附近获得正向冲量，状态点就可能穿过格子的上边界。

把“格内概率的变化率等于各边界的净流入率”写成微分形式，就得到相空间中的连续性方程：

$$
\underbrace{\frac{\partial P}{\partial t}}_{\text{固定格内的局部变化}}
+\underbrace{\frac{\partial(P\dot x)}{\partial x}}_{\text{位置方向的通量散度}}
+\underbrace{\frac{\partial(P\dot p)}{\partial p}}_{\text{动量方向的通量散度}}=0 .
$$

展开乘积，把前三个沿轨迹的变化项合在一起，就能看到密度何时会改变：

$$
\frac{DP}{Dt}
\equiv \frac{\partial P}{\partial t}
+\dot x\frac{\partial P}{\partial x}
+\dot p\frac{\partial P}{\partial p}
=-P\left(\frac{\partial\dot x}{\partial x}
+\frac{\partial\dot p}{\partial p}\right).
$$

这和质量连续性方程 $D\rho/Dt=-\rho\,\nabla\cdot\mathbf u$ 结构相同。此处括号内是**相空间速度场** $(\dot x,\dot p)$ 的散度。要让右侧为零，还需知道粒子遵循怎样的运动规律。[Tong，§4.2.1，Liouville’s Equation](https://www.damtp.cam.ac.uk/user/tong/dynamics/dynhtml/S4.html)

## 3. 为什么 Hamilton 运动的散度恰好是零？

先看一个熟悉的力学模型。粒子在势能 $U(x)$ 中运动时，把总能量写成位置和动量的函数 $H(x,p)=p^2/(2m)+U(x)$。对动量求导得到速度 $\dot x=p/m$，对位置求导再加负号得到力 $\dot p=-U'(x)$。这正是 **Hamilton 正则方程**的写法：

$$
\dot x=\frac{\partial H}{\partial p},
\qquad \dot p=-\frac{\partial H}{\partial x}.
$$

把这两个表达式代入相空间散度。只要 $H$ 足够光滑，下面两个混合偏导数就相等：

$$
\frac{\partial\dot x}{\partial x}+\frac{\partial\dot p}{\partial p}
=\frac{\partial}{\partial x}\frac{\partial H}{\partial p}
-\frac{\partial}{\partial p}\frac{\partial H}{\partial x}=0 .
$$

这给出了 **Liouville 定理**的几何内容：Hamilton 流保持正则相空间体积。结合概率守恒，密度满足 **Liouville 方程** $DP/Dt=0$。它的解可以沿轨迹读出。如果当前状态 $(x,p)$ 是从 $(x_0,p_0)$ 演化而来，就有 $P(x,p,t)=P(x_0,p_0,0)$。回到自由粒子的图，给定终点后向左回溯 $pt/m$，便能在初始图上查出当前密度。[MIT 第 7 讲，式 III.7–9](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/resources/lecture-7/)

**适用条件可以用阻力检验。** 若在同一张 $(x,p)$ 图上给自由粒子加入线性阻力，取 $\dot x=p/m,\ \dot p=-\gamma p$，其中 $\gamma>0$，则相空间散度为 $-\gamma$。各条轨迹的动量都趋近于零，随动区域收缩，区内概率密度随之上升。概率收支仍服从第 2 节的守恒式。这个简化阻力模型说明，单凭总概率为 1，推不出相空间体积守恒。

## 4. 为什么它是 BBGKY 的起点？

现在把一次实验换成一盒 $N$ 个分子。若每个分子都在三维空间自由移动，确定整盒气体的一个微观状态，需要 $3N$ 个位置分量和 $3N$ 个动量分量。于是**一个相空间点代表整盒气体的一种状态**。记 $\Gamma=(q_1,\ldots,q_{3N},p_1,\ldots,p_{3N})$，其中 $q_i,p_i$ 是一对正则坐标和动量，$P_N(\Gamma,t)$ 是全体分子的联合概率密度。将第 3 节的输运项对所有坐标对相加，得到

$$
\frac{\partial P_N}{\partial t}
+\sum_{i=1}^{3N}\left(
\frac{\partial H}{\partial p_i}\frac{\partial P_N}{\partial q_i}
-\frac{\partial H}{\partial q_i}\frac{\partial P_N}{\partial p_i}
\right)=0 .
$$

讲义中常见的 $\partial_tP_N+\{P_N,H\}=0$ 就是这一行的简写，大括号叫**泊松括号**，在这里代表上式中的求和项。分子之间的相互作用已经包含在 $H$ 中。以光滑的两体势能为例，总相互作用势能对某分子位置的负梯度，就是其他分子作用在它身上的合力。[MIT 第 7 讲，式 III.9–10](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/resources/lecture-7/)

若只关心分子 1，就把其他 $N-1$ 个分子的位置和动量积分掉，得到单分子边缘分布 $P_1$。难点在于分子 2 对分子 1 的力取决于**两者**的位置。积分以后，这项力需要用两者同时出现的概率 $P_2$ 来加权，所以 $P_1$ 的方程会含有 $P_2$。按同样办法保留两个、三个或更多分子的状态，就得到 [[cfd-boltzmann_equation#2. BBGKY 层级推导|BBGKY 层级方程]]。在这一步，仍然没有假设分子独立。[MIT 第 8 讲，§III.C，式 III.23–28](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/resources/lecture-8/)

两篇笔记使用的坐标稍有不同。这里用的是笛卡尔位置和正则动量，《Boltzmann 方程推导》用的是位置和速度。在普通的定质量分子模型中 $\mathbf p=m\mathbf v$，因此 $d^3\mathbf p=m^3d^3\mathbf v$。换坐标时，密度也要换算，使“密度乘以体积元”给出的概率相同。

## 资料来源

- Mehran Kardar，*Statistical Mechanics I: Statistical Mechanics of Particles*，MIT 8.333，2013。第 7 讲从系综和相空间体积元推到 Liouville 方程，第 8 讲推导多粒子边缘分布的方程。[第 7 讲](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/resources/lecture-7/) · [第 8 讲](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/resources/lecture-8/)
- David Tong，*Classical Dynamics*，剑桥大学。§4.2 从随动区域的几何变形证明体积守恒，§4.2.1 说明它与概率密度输运的关系。[第 4 章 The Hamiltonian Formalism](https://www.damtp.cam.ac.uk/user/tong/dynamics/dynhtml/S4.html)
