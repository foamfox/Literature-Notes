---
type: permanent
subtype: equation
source: web
status: 🟢成熟
created: "2026-12-03"
aliases: [Boltzmann 方程推导, Boltzmann 方程, 玻尔兹曼方程, BBGKY, BBGKY 方程组, BBGKY 层级方程]
tags: [Boltzmann, BBGKY, 气体动理学, 方程封闭]
domain: [统计物理, 流体力学, CFD]
related-equations: ["[[cfd-liouville_equation|Liouville 方程]]", BBGKY 层级方程, Euler 方程, Navier–Stokes 方程]
related-methods: ["[[cfd-chapman_enskog|Chapman–Enskog 展开]]"]
---

# Boltzmann 方程推导

在同一个 CFD 网格里，气体的平均速度可以为零，分子却仍在向各个方向运动。把分子按速度分组，**下一刻每组有多少分子？** 分子飞进、飞出网格会改变计数。即使分子留在网格内，一次碰撞也可能让它从一个速度组转到另一个速度组。

用单分子分布函数 $f(\mathbf x,\mathbf v,t)$ 记录这张随时间变化的速度分布图。这里统一采用**数密度**约定，$f\,d^3\mathbf x\,d^3\mathbf v$ 是相空间小格内的期望分子数，对全部位置和速度积分得到分子总数 $N$。无外力时，稀薄气体的 Boltzmann 方程写成

$$
\underbrace{\partial_t f}_{\text{局部变化}}
+\underbrace{\mathbf v\cdot\nabla_{\mathbf x}f}_{\text{空间输运}}
=\underbrace{Q(f,f)}_{\text{碰撞增益减损失}} .
$$

管赵的两篇文章从不同方向得到同一个碰撞项。[经典推导](https://zhuanlan.zhihu.com/p/2387339710)直接计算分子怎样进出一个速度组。[BBGKY 推导](https://zhuanlan.zhihu.com/p/3450752034)从所有分子的联合分布出发，解释计算碰撞率时为什么需要两个分子的信息，以及何时可以只用 $f$。

## 1. 经典推导

[管赵的经典推导](https://zhuanlan.zhihu.com/p/2387339710)把分布的变化分为连续运动和碰撞。先算连续运动给小格带来的净流入，再数碰撞让多少分子换了速度组。两部分相加，才是固定小格内的总变化率。

### 1.1 从概率换到分子数

记 $d\Gamma=d^3\mathbf x\,d^3\mathbf v$，$P_1$ 为随机抽取一个分子时的概率密度。对全同且统计上可互换的分子，给每个分子定义指示量 $I_i$，落在小格内取 1，否则取 0。小格内的期望分子数为

$$
\mathbb E\!\left[\sum_{i=1}^N I_i\right]
=\sum_{i=1}^N\Pr(I_i=1)
=N P_1\,d\Gamma=f\,d\Gamma .
$$

因此 $f=NP_1$，$\int P_1\,d\Gamma=1$，$\int f\,d\Gamma=N$。对所有速度积分得到物理空间的数密度 $n(\mathbf x,t)=\int f\,d^3\mathbf v$。这一步只用到期望的可加性。**独立性假设要等到计算两个分子碰面的频率时才用。**

> [!note] 原文符号对照
> 经典篇在概率和分子数两种语境里都用了 $f$。这里固定用 $f$ 表示相空间数密度。若改用 $P_1$ 写同一个方程，双线性碰撞项满足 $Q(NP_1,NP_1)/N=NQ(P_1,P_1)$，这个系数不能省。原文的 $\mathbf r$ 记作 $\mathbf x$，碰撞伙伴速度 $\mathbf v_1$ 记作 $\mathbf v_*$，原文的微分截面 $\sigma$ 记作 $d\sigma/d\Omega$。

### 1.2 对固定相空间小格做收支平衡

分子在时间 $dt$ 内的连续位移为 $d\mathbf x=\mathbf v\,dt$、$d\mathbf v=\mathbf a\,dt$，其中 $\mathbf a$ 只计外力造成的加速度。先看小格在 $x_k$ 方向的一对面。记 $J_k=v_k f$，小格在该方向的宽度为 $\Delta x_k$，其余五个方向组成的面元为 $\Delta\Gamma/\Delta x_k$。两面的净流入为

$$
\left[J_k(x_k)-J_k(x_k+\Delta x_k)\right]
\frac{\Delta\Gamma}{\Delta x_k}\,dt
\simeq -\partial_{x_k}(v_k f)\,\Delta\Gamma\,dt .
$$

速度空间同理，穿过 $v_k$ 方向两面的通量为 $a_k f$。把六个方向加起来，再加上碰撞造成的净变化 $Q\,\Delta\Gamma\,dt$，除以 $\Delta\Gamma\,dt$ 并取极限，得到

$$
\begin{aligned}
\partial_t f
&=-\nabla_{\mathbf x}\cdot(\mathbf v f)
  -\nabla_{\mathbf v}\cdot(\mathbf a f)+Q,\\
\partial_t f+\mathbf v\cdot\nabla_{\mathbf x} f
  +\mathbf a\cdot\nabla_{\mathbf v} f
&=Q-f\,\nabla_{\mathbf v}\cdot\mathbf a .
\end{aligned}
$$

$\mathbf x$ 和 $\mathbf v$ 是独立坐标，所以 $\nabla_{\mathbf x}\cdot\mathbf v=0$。若外力只依赖位置和时间，则 $\nabla_{\mathbf v}\cdot\mathbf a=0$。洛伦兹力的磁场项也满足这一条件，因为 $\mathbf v\times\mathbf B$ 对 $\mathbf v$ 的导数是反对称矩阵，迹为零。一般的速度相关力需要保留散度项。

**对照原文的位移写法。** 在上述无散度条件下，固定小格的流入减流出可以用一阶差分表示。把同一时刻相邻位置的分布作 Taylor 展开，有

$$
\begin{aligned}
f(\mathbf x+d\mathbf x,\mathbf v+d\mathbf v,t)-f(\mathbf x,\mathbf v,t)
&=\nabla_{\mathbf x}f\cdot d\mathbf x
 +\nabla_{\mathbf v}f\cdot d\mathbf v+O(dt^2),\\
\partial_t f\,dt
&=-\big(\mathbf v\cdot\nabla_{\mathbf x}f+
  \mathbf a\cdot\nabla_{\mathbf v}f\big)dt+Q\,dt+O(dt^2).
\end{aligned}
$$

移项后，左边正好是沿两次碰撞之间的轨迹求导。以下把这个算子记为 $D$。

$$
Df\equiv
\left(\partial_t+\mathbf v\cdot\nabla_{\mathbf x}
+\mathbf a\cdot\nabla_{\mathbf v}\right)f=Q .
$$

### 1.3 一次弹性碰撞能改变什么？

考虑短程作用的稀薄气体。一次相遇的持续时间远短于两次相遇的平均间隔，可以把这段运动单独当作二体散射，忽略第三个分子和外力在碰撞期间造成的冲量。相互作用范围也远小于宏观变化尺度，因此计算碰撞率时把两个分子放在同一宏观位置 $\mathbf x$。原文还提到库仑相互作用，这里的短程二体模型限于下述散射条件，长程作用还需另行处理。

先按原文允许质量 $m_1,m_2$ 不同。此小节的下标 1、2 标记碰撞双方，撇号表示碰后。总动量和总动能守恒给出

$$
\begin{aligned}
m_1\mathbf v_1+m_2\mathbf v_2
&=m_1\mathbf v_1'+m_2\mathbf v_2',\\
\tfrac12m_1|\mathbf v_1|^2+\tfrac12m_2|\mathbf v_2|^2
&=\tfrac12m_1|\mathbf v_1'|^2+\tfrac12m_2|\mathbf v_2'|^2 .
\end{aligned}
$$

令 $M=m_1+m_2$、$\mu_i=m_i/M$，定义质心速度和相对速度

$$
\mathbf V=\mu_1\mathbf v_1+\mu_2\mathbf v_2,\qquad
\mathbf g=\mathbf v_2-\mathbf v_1,\qquad
\mathbf g'=\mathbf v_2'-\mathbf v_1' .
$$

动量守恒给出 $\mathbf V'=\mathbf V$。用 $\mathbf v_2=\mathbf v_1+\mathbf g$ 消去 $\mathbf v_2$，得 $\mathbf V=\mathbf v_1+\mu_2\mathbf g$。碰前、碰后各解一次，

$$
\begin{aligned}
\mathbf v_1&=\mathbf V-\mu_2\mathbf g,&
\mathbf v_2&=\mathbf V+\mu_1\mathbf g,\\
\mathbf v_1'&=\mathbf V-\mu_2\mathbf g',&
\mathbf v_2'&=\mathbf V+\mu_1\mathbf g'.
\end{aligned}
$$

**补算动能。** 展开两个平方，交叉项的系数 $-m_1\mu_2+m_2\mu_1=0$，相对运动项的系数 $m_1\mu_2^2+m_2\mu_1^2=m_1m_2/M$。所以

$$
\begin{aligned}
E&=\tfrac12 M|\mathbf V|^2+\tfrac12\frac{m_1m_2}{M}|\mathbf g|^2,\\
E'-E&=\tfrac12\frac{m_1m_2}{M}\left(|\mathbf g'|^2-|\mathbf g|^2\right)=0 .
\end{aligned}
$$

相对速率 $g=|\mathbf g|=|\mathbf g'|$ 不变。对等质量分子，取 $\mathbf v_1=\mathbf v$、$\mathbf v_2=\mathbf v_*$。给定出射方向 $\boldsymbol\omega=\mathbf g'/g$，碰后速度就确定了。

$$
\mathbf V=\frac{\mathbf v+\mathbf v_*}{2},\qquad
\mathbf v'=\mathbf V-\frac g2\boldsymbol\omega,\qquad
\mathbf v_*'=\mathbf V+\frac g2\boldsymbol\omega .
$$

### 1.4 从瞄准距离算到微分散射截面

![碰撞散射示意图。左端是按瞄准距离选定的入射截面，右端是相应的出射立体角。](../../06-Assets/cfd-boltzmann_scattering.jpg)

图源为管赵[《Boltzmann 方程（BE）的经典推导》](https://zhuanlan.zhihu.com/p/2387339710)。从左向右读，左端阴影代表入射面积 $d\sigma$，右端阴影标出相应的出射方向范围 $d\Omega$。图中的 $\delta b$ 对应下文的 $db$。

在随目标分子运动的入射参考系中，伙伴以 $\mathbf g=\mathbf v_*-\mathbf v$ 接近。取 $\mathbf g$ 的方向为 $z$ 轴。把入射直线延长，它到目标中心的最短距离叫**瞄准距离** $b$。方位角 $\phi$ 指定散射平面绕入射轴的朝向。在垂直于 $z$ 轴的入射平面上，半径从 $b$ 到 $b+db$、方位角从 $\phi$ 到 $\phi+d\phi$ 的小扇环，面积等于径向宽度乘弧长。

$$
d^2\mathbf b=b\,db\,d\phi,\qquad
dV_{\rm sweep}=g\,dt\,b\,db\,d\phi .
$$

设 $\theta$ 为 $\mathbf g$ 和 $\mathbf g'$ 的夹角。对中心力散射，给定 $g$ 和 $b$ 就能确定偏转角。出射方向的立体角元为 $d\Omega=\sin\theta\,d\theta\,d\phi$。把同一批轨迹分别按入射面积和出射方向计数，在单调分支上得到

$$
d\sigma=b\,|db|\,d\phi
=\frac{d\sigma}{d\Omega}\sin\theta\,d\theta\,d\phi,
\qquad
\frac{d\sigma}{d\Omega}
=\frac{b}{\sin\theta}\left|\frac{db}{d\theta}\right| .
$$

绝对值保证面积为正。若多个瞄准距离对应同一偏转角，需要把各分支的贡献相加。

> [!example] 补算一个硬球例子
> 两个相同硬球的直径为 $D_{\rm h}$，接触时球心距也是 $D_{\rm h}$。相对速度的法向分量反向、切向分量不变，由反射几何得 $b=D_{\rm h}\cos(\theta/2)$。代入上式得到 $d\sigma/d\Omega=D_{\rm h}^2/4$。对整个球面积分得 $\sigma_{\rm tot}=4\pi D_{\rm h}^2/4=\pi D_{\rm h}^2$，恰好是入射平面上 $b\le D_{\rm h}$ 的圆盘面积。[MIT 第 8 讲，式 III.39](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/b8c07404633cdba3217e434ac06569ad_MIT8_333F13_Lec8.pdf#page=8)

### 1.5 原碰撞怎样算出损失？

**这里第一次使用分子混沌假设。** 给定目标分子的入射状态，近似用 $f_*\,d^3\mathbf v_*$ 表示其碰前伙伴的数密度，其中 $f_*=f(\mathbf x,\mathbf v_*,t)$。乘以刚算出的扫掠体积，得到一个目标分子在 $dt$ 内遇到这类伙伴的期望次数

$$
d\nu\,dt=f_*\,d^3\mathbf v_*\,g\,dt\,b\,db\,d\phi .
$$

小格里有 $f\,d^3\mathbf x\,d^3\mathbf v$ 个目标分子。把两项相乘，得到这一类原碰撞带走的期望分子数

$$
\begin{aligned}
dN^-&=(f\,d^3\mathbf x\,d^3\mathbf v)\,d\nu\,dt\\
&=ff_*\,g\,\frac{d\sigma}{d\Omega}\,
d\Omega\,d^3\mathbf v_*\,d^3\mathbf x\,d^3\mathbf v\,dt .
\end{aligned}
$$

对所有伙伴速度和散射方向积分，除以 $d^3\mathbf x\,d^3\mathbf v\,dt$，得

$$
Q^-(f,f)=f\int_{\mathbb R^3}\int_{S^2}
f_*\,g\,\frac{d\sigma}{d\Omega}\,d\Omega\,d^3\mathbf v_* .
$$

这里按指定速度组中的目标分子计数，所以没有 $1/2$。若要统计全体分子中不区分先后的碰撞对数，才需要消除同一对的重复计数。

### 1.6 逆碰撞怎样算出增益？

损失计算的是 $(\mathbf v,\mathbf v_*)\to(\mathbf v',\mathbf v_*')$。要计算目标速度组得到的分子，就找能以 $(\mathbf v,\mathbf v_*)$ 离开的入射对。对可逆弹性散射，交换入射和出射方向即可配对这两个过程。**增益中的两个撇号标的是逆过程的入射速度。**

补看换元的依据。对等质量分子，$(\mathbf v,\mathbf v_*)$ 换成 $(\mathbf V,\mathbf g)$ 的雅可比绝对值为 1。令 $\boldsymbol\omega_{\rm in}=\mathbf g/g$，则

$$
d^3\mathbf v\,d^3\mathbf v_*\,d\Omega_{\rm out}
=d^3\mathbf V\,g^2dg\,d\Omega_{\rm in}\,d\Omega_{\rm out}.
$$

交换两个方向后，$g$ 和夹角 $\theta$ 不变，中心力弹性散射的权重 $g\,d\sigma/d\Omega$ 也不变。于是与损失相同的计数给出

$$
Q^+(f,f)=\int_{\mathbb R^3}\int_{S^2}
f'f_*'\,g\,\frac{d\sigma}{d\Omega}\,d\Omega\,d^3\mathbf v_* ,
\qquad
f'=f(\mathbf x,\mathbf v',t),\quad f_*'=f(\mathbf x,\mathbf v_*',t).
$$

### 1.7 合并漂移项和碰撞项

把净变化率 $Q=Q^+-Q^-$ 代回第 1.2 节，得到含外力的方程。取 $\mathbf a=0$ 就回到开头的形式。

$$
\boxed{
\begin{aligned}
\partial_t f+\mathbf v\cdot\nabla_{\mathbf x} f
+\mathbf a\cdot\nabla_{\mathbf v} f
&=Q(f,f)\\
&=\int_{\mathbb R^3}\int_{S^2}
(f'f_*'-ff_*)\,g\,\frac{d\sigma}{d\Omega}\,d\Omega\,d^3\mathbf v_* .
\end{aligned}}
$$

量纲也能检验这个结果。$f_*\,d^3\mathbf v_*$ 的单位是 $\mathrm{m}^{-3}$，$g\,d\sigma$ 的单位是 $\mathrm{m}^3/\mathrm s$，两者相乘是碰撞频率。再乘 $f$，正好得到 $f$ 对时间的变化率。

## 2. BBGKY 层级推导

经典推导在计算碰撞频率时直接用了 $ff_*$。**如果两个速度组的分子数都已知，能否确定它们相遇的频率？** [管赵的现代推导](https://zhuanlan.zhihu.com/p/3450752034)从 [[cfd-liouville_equation|Liouville 方程]] 出发，保留分子之间的关联，再找出引入近似的那一步。BBGKY 取自 Bogoliubov、Born、Green、Kirkwood 和 Yvon 五人的姓氏首字母。

### 2.1 单分子分布漏掉了什么？

想象一条直线上固定了两个起始位置，一左一右，各放一个分子。重复实验，每次都让两个分子以同样大小的速率运动。比较两种安排：

| 安排 | 一半实验 | 另一半实验 | 两者正在接近的概率 |
| --- | --- | --- | --- |
| 总是同向 | 左右两个都向右 | 左右两个都向左 | 0 |
| 总是反向 | 左边向右，右边向左 | 左边向左，右边向右 | 1/2 |

单看任一位置，向左和向右的概率都是一半。把所有实验汇总成该位置的速度直方图，两种安排完全一样。只有保留**同一次实验里两者怎样配对**，才能看出它们相遇的机会不同。这就是单分子分布 $P_1$ 和双分子联合分布 $P_2$ 的差别。

### 2.2 从 $6N$ 维相空间写出 Hamilton 方程

沿用[现代推导](https://zhuanlan.zhihu.com/p/3450752034)的动量坐标。令 $\xi_i=(\mathbf x_i,\mathbf p_i)$，$d\xi_i=d^3\mathbf x_i\,d^3\mathbf p_i$，$d\Xi_N=\prod_{i=1}^N d\xi_i$。每个分子有三个位置坐标和三个动量坐标。全体 $N$ 个分子的联合概率密度 $F_N$ 定义在 $6N$ 维相空间中。对统计上可互换的全同分子，任意置换 $\pi$ 不改变分布，

$$
F_N(\xi_{\pi(1)},\ldots,\xi_{\pi(N)},t)
=F_N(\xi_1,\ldots,\xi_N,t),\qquad
\int F_N\,d\Xi_N=1 .
$$

设每个分子质量为 $m$，外势为 $V_i=V(\mathbf x_i)$，两体势为 $U_{ij}=U(\mathbf x_i-\mathbf x_j)$。先用可微的短程势推导，硬球的瞬时冲击在第 2.9 节单独说明。记 $\nabla_i=\nabla_{\mathbf x_i}$、$\nabla_{p_i}=\nabla_{\mathbf p_i}$，并定义

$$
\begin{aligned}
h_i&=\frac{|\mathbf p_i|^2}{2m}+V_i,\qquad
H_N=\sum_{i=1}^N h_i+\sum_{1\le i<j\le N}U_{ij},\\
\mathbf K_i&=-\nabla_i V_i=m\mathbf a_i,\qquad
\mathbf F_{ij}=-\nabla_i U_{ij}=-\mathbf F_{ji}.
\end{aligned}
$$

$\mathbf K_i$ 是外力，$\mathbf F_{ij}$ 是分子 $j$ 对 $i$ 的力。每对势能只计一次。分别对动量和位置求偏导，Hamilton 正则方程给出

$$
\dot{\mathbf x}_i=\nabla_{p_i}H_N=\frac{\mathbf p_i}{m},\qquad
\dot{\mathbf p}_i=-\nabla_i H_N
=\mathbf K_i+\sum_{j\ne i}\mathbf F_{ij}.
$$

### 2.3 从概率守恒到 Liouville 方程

物理空间的质量守恒写成 $\partial_t\rho+\nabla\cdot(\rho\mathbf u)=0$。在全体分子的相空间中，守恒量换成概率，通量要同时计入位置和动量方向。

$$
\partial_t F_N+\sum_{i=1}^N\left[
\nabla_i\cdot(\dot{\mathbf x}_i F_N)
+\nabla_{p_i}\cdot(\dot{\mathbf p}_i F_N)\right]=0 .
$$

展开乘积，乘在 $F_N$ 前面的两项相消，因为
$\nabla_i\cdot\nabla_{p_i}H_N-\nabla_{p_i}\cdot\nabla_i H_N=0$。
剩下的项组成 Liouville 方程。取与原文相同的 Poisson 括号顺序，

$$
\begin{aligned}
\{A,B\}&=\sum_i\left(
\nabla_i A\cdot\nabla_{p_i}B-\nabla_{p_i}A\cdot\nabla_i B\right),\\
\partial_t F_N
&=\sum_i\left(\nabla_i H_N\cdot\nabla_{p_i}F_N
-\nabla_{p_i}H_N\cdot\nabla_i F_N\right)\\
&=\{H_N,F_N\}=-\{F_N,H_N\}.
\end{aligned}
$$

**两个直接推论。** 若 $H_N$ 不显含时间，任何可归一化的 $F_N=\Phi(H_N)$ 都满足 $\{H_N,F_N\}=\Phi'(H_N)\{H_N,H_N\}=0$。正则系综 $F_N=Z^{-1}e^{-\beta H_N}$ 是其中一例，$Z$ 是归一化因子，$\beta=1/(k_BT)$。这里只由方程推出分布定常，定常性本身不足以唯一确定热平衡分布。

若观测量 $A$ 不显含时间，在分部积分的边界项为零时，其系综平均满足

$$
\begin{aligned}
\langle A\rangle &=\int A F_N\,d\Xi_N,\\
\frac{d\langle A\rangle}{dt}
&=\int A\{H_N,F_N\}\,d\Xi_N\\
&=\int F_N\sum_i
\left(\nabla_i A\cdot\nabla_{p_i}H_N
-\nabla_{p_i}A\cdot\nabla_i H_N\right)d\Xi_N\\
&=\langle\{A,H_N\}\rangle .
\end{aligned}
$$

第二行到第三行把 $F_N$ 上的微分转给 $A$，落在 $H_N$ 上的混合二阶导数再次相消。

### 2.4 只保留 $s$ 个分子，哪些积分消失？

原文用 $R$ 表示保留的粒子数，这里记作 $s$。记 $\mathcal I_s$ 为对其余粒子的积分，约化分布就是边缘概率密度，

$$
F_s=\mathcal I_s F_N
=\int F_N\,d\xi_{s+1}\cdots d\xi_N,\qquad
\int F_s\,d\Xi_s=1,\qquad
F_s=\int F_{s+1}\,d\xi_{s+1}\quad(s<N).
$$

$F_s$ 继承了置换对称性。将时间微分移入积分，代入上节的 Liouville 方程，把单粒子项与两体势项分开，

$$
\begin{aligned}
\partial_t F_s&=\mathcal I_s\{H_N,F_N\}\\
&=\sum_{i=1}^N\mathcal I_s\{h_i,F_N\}
 +\sum_{i<j}\mathcal I_s\{U_{ij},F_N\}.
\end{aligned}
$$

先计算第一组。展开括号，

$$
\{h_i,F_N\}=\nabla_i V_i\cdot\nabla_{p_i}F_N
-\frac{\mathbf p_i}{m}\cdot\nabla_i F_N .
$$

对 $i>s$，两个微分都作用在将被积掉的变量上。逐个检查边界条件。

- **动量方向。** 假设 $F_N$ 在动量无穷远衰减得足够快。由于 $\nabla_i V_i$ 与动量无关，可以提出积分号。按分量积分得到

$$
\int_{\mathbb R^3}\partial_{p_{ik}} F_N\,d^3\mathbf p_i
=\int_{\mathbb R^2}
[F_N]_{p_{ik}=-\infty}^{p_{ik}=+\infty}\,d^2\mathbf p_{i,\perp}=0 .
$$

- **位置方向。** 用散度定理把体积分转成物理边界 $\partial\mathcal D$ 上的净通量，

$$
\int_{\mathbb R^3}\int_{\mathcal D}
\frac{\mathbf p_i}{m}\cdot\nabla_i F_N\,d^3\mathbf x_i\,d^3\mathbf p_i
=\int_{\partial\mathcal D}\int_{\mathbb R^3}
\frac{\mathbf p_i\cdot\mathbf n}{m}F_N\,d^3\mathbf p_i\,dS=0 .
$$

周期边界的对面通量相消。对镜面反射壁，法向动量相反的入射、出射项在动量积分后相消。这里为零的是净通量。对 $i\le s$，微分变量仍被保留，可把微分移至积分号外。于是

$$
\begin{aligned}
\left(\sum_{i=1}^s+\sum_{i=s+1}^N\right)\mathcal I_s\{h_i,F_N\}
&=\sum_{i=1}^s\{h_i,F_s\}\\
&=-\sum_{i=1}^s
\left(\frac{\mathbf p_i}{m}\cdot\nabla_i+
\mathbf K_i\cdot\nabla_{p_i}\right)F_s .
\end{aligned}
$$

### 2.5 两体势分三组，为什么只多出一层？

先固定一对 $i,j$。$U_{ij}$ 不依赖动量，且 $\nabla_j U_{ij}=-\nabla_i U_{ij}$。因此

$$
\begin{aligned}
\{U_{ij},F_N\}
&=\nabla_i U_{ij}\cdot\nabla_{p_i}F_N
 +\nabla_j U_{ij}\cdot\nabla_{p_j}F_N\\
&=-\mathbf F_{ij}\cdot(\nabla_{p_i}-\nabla_{p_j})F_N .
\end{aligned}
$$

> [!note] 对照原文时注意力的正负号
> 用两个不同的位置梯度 $\nabla_i U_{ij}$、$\nabla_j U_{ij}$ 时，两项相加。统一提取 $\nabla_i U_{ij}$ 后，动量微分之间才出现减号。下面始终用 $\mathbf F_{ij}=-\nabla_i U_{ij}$ 记力，避免重复改变符号。

把所有粒子对按是否保留分成三组，

$$
\sum_{1\le i<j\le N}
=\underbrace{\sum_{1\le i<j\le s}}_{\text{都在组内}}
+\underbrace{\sum_{i=1}^s\sum_{j=s+1}^N}_{\text{一个在组外}}
+\underbrace{\sum_{s<i<j\le N}}_{\text{都在组外}} .
$$

1. **都在组内。** 两个分子的位置和动量全部保留，直接得到 $\mathcal I_s\{U_{ij},F_N\}=\{U_{ij},F_s\}$。
2. **都在组外。** 两个动量微分分别对各自的动量积分，按第 2.4 节都为零。
3. **一个在组外。** 若 $i\le s<j$，对 $\mathbf p_j$ 的微分积分为零。对 $\mathbf p_i$ 的微分留下来，而且 $\mathbf F_{ij}$ 还依赖 $\mathbf x_j$。因此必须先保留这个邻居，再算它施加的力。

对固定的 $i$，组外的 $N-s$ 个分子统计上等价。把任意一个重标为 $s+1$，先积分掉 $s+2,\ldots,N$，最后才积分掉 $s+1$，就得到

$$
\begin{aligned}
\sum_{j=s+1}^N\mathcal I_s\{U_{ij},F_N\}
&=-(N-s)\int \mathbf F_{i,s+1}\cdot\nabla_{p_i}
  \left[\int F_N\,d\xi_{s+2}\cdots d\xi_N\right]d\xi_{s+1}\\
&=-(N-s)\int \mathbf F_{i,s+1}\cdot\nabla_{p_i}F_{s+1}\,d\xi_{s+1}.
\end{aligned}
$$

这就是 $N-s$ 的来源。一次两体作用只引入一个组外分子，所以第 $s$ 层直接耦合到第 $s+1$ 层。[MIT 第 8 讲，式 III.23–28](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/resources/lecture-8/)

### 2.6 写出一般式，再展开前两层

定义组内 Hamilton 量 $H_s=\sum_{i=1}^s h_i+\sum_{1\le i<j\le s}U_{ij}$。把前两节合在一起，恢复原文的 Poisson 括号形式，

$$
\partial_t F_s=\{H_s,F_s\}
+(N-s)\int\left\{\sum_{i=1}^s U_{i,s+1},F_{s+1}\right\}d\xi_{s+1}.
$$

第二个括号对 $s+1$ 个分子展开，其中对 $\mathbf p_{s+1}$ 的全导数积分为零。记
$L_i=(\mathbf p_i/m)\cdot\nabla_i+\mathbf K_i\cdot\nabla_{p_i}$，
$L_{ij}=\mathbf F_{ij}\cdot(\nabla_{p_i}-\nabla_{p_j})$，
把组内项移到左边，得到 **BBGKY 层级方程**

$$
\left(\partial_t+\sum_{i=1}^s L_i+
\sum_{1\le i<j\le s}L_{ij}\right)F_s
=-(N-s)\sum_{i=1}^s\int
\mathbf F_{i,s+1}\cdot\nabla_{p_i}F_{s+1}\,d\xi_{s+1}.
$$

第一层没有组内粒子对。分子 1 所有可能的伙伴都在右边，

$$
\left(\partial_t+\frac{\mathbf p_1}{m}\cdot\nabla_1+
\mathbf K_1\cdot\nabla_{p_1}\right)F_1
=-(N-1)\int\mathbf F_{12}\cdot\nabla_{p_1}F_2\,d\xi_2 .
$$

第二层中，分子 1 和 2 的相互作用已知，分子 3 则可能影响两者中的任意一个，

$$
\begin{aligned}
&\left[\partial_t+\sum_{i=1}^2\left(
\frac{\mathbf p_i}{m}\cdot\nabla_i+\mathbf K_i\cdot\nabla_{p_i}\right)
+\mathbf F_{12}\cdot(\nabla_{p_1}-\nabla_{p_2})\right]F_2\\
&\qquad=-(N-2)\int\left(
\mathbf F_{13}\cdot\nabla_{p_1}F_3+
\mathbf F_{23}\cdot\nabla_{p_2}F_3\right)d\xi_3 .
\end{aligned}
$$

到 $s=N$ 时没有组外粒子，右端为零，恢复 Liouville 方程。**到这里仍是精确的边缘化。** 要只解第一层，必须把右边所需的双分子信息用单分子分布表达，这才是封闭问题。

### 2.7 从动量概率密度换成速度数密度

**补算原文换元时省略的体积因子。** 令 $z_i=(\mathbf x_i,\mathbf v_i)$，$dz_i=d^3\mathbf x_i\,d^3\mathbf v_i$。因为 $\mathbf p_i=m\mathbf v_i$，所以 $d^3\mathbf p_i=m^3d^3\mathbf v_i$。同一个相空间区域的概率保持不变，

$$
\begin{aligned}
P_s(z_1,\ldots,z_s,t)\prod_{i=1}^s dz_i
&=F_s(\xi_1,\ldots,\xi_s,t)\prod_{i=1}^s d\xi_i,\\
P_s&=m^{3s}F_s\big|_{\mathbf p_i=m\mathbf v_i},\qquad
\nabla_{p_i}=\frac1m\nabla_{v_i}.
\end{aligned}
$$

用 $f=NP_1$ 表示单分子数密度，用 $G_2=N(N-1)P_2$ 表示**有序分子对**的数密度。第一层两边乘 $Nm^3$，右边的 $F_2$ 换成 $P_2/m^6$，$d\xi_2$ 换成 $m^3 dz_2$，还剩动量微分带来的 $1/m$。令 $\mathbf A_{ij}=\mathbf F_{ij}/m$，得到

$$
\begin{aligned}
D_1 f
&=-N(N-1)\int\frac{\mathbf F_{12}}m\cdot
\nabla_{v_1}P_2\,dz_2\\
&=-\nabla_{v_1}\cdot\int\mathbf A_{12}G_2\,dz_2 ,
\end{aligned}
$$

其中 $D_i=\partial_t+\mathbf v_i\cdot\nabla_i+\mathbf a_i\cdot\nabla_{v_i}$。右端是速度空间的通量散度，仍然符合第 1.2 节的收支平衡。若把分子间的力关掉，右边立即为零，分子只随外场运动。

### 2.8 一次碰撞期间，怎样用入射状态确定双分子分布？

把第二层也换成速度坐标。令 $G_3=N(N-1)(N-2)P_3$，将沿两体轨迹的导数记为

$$
\frac{d_{12}}{dt}=\partial_t+
\sum_{i=1}^2(\mathbf v_i\cdot\nabla_i+\mathbf a_i\cdot\nabla_{v_i})
+\mathbf A_{12}\cdot(\nabla_{v_1}-\nabla_{v_2}) .
$$

那么第二层等价于

$$
\frac{d_{12}G_2}{dt}
=-\int(\mathbf A_{13}\cdot\nabla_{v_1}
+\mathbf A_{23}\cdot\nabla_{v_2})G_3\,dz_3 .
$$

**第一步，估计第三个分子的影响。** 设作用范围为 $r_0$、平均分子间距为 $\ell\sim n^{-1/3}$、碰撞持续时间为 $\tau_c$、两次碰撞的平均间隔为 $\tau$。原文用作用体积与平均每个分子占据的体积之比估计第三者参与的机会。用局部数密度写就是

$$
n r_0^3\sim (r_0/\ell)^3\ll 1,\qquad \tau_c\ll\tau .
$$

这里 $n$ 已计入可选的邻居数。这个量级估计支持在一次短碰撞中忽略第三者，不能单靠它证明任意长时间内的关联都小。取碰前时刻 $t_0$，令 $z_{10},z_{20}$ 为从当前状态沿二体轨迹回溯到 $t_0$ 的状态。对上式沿轨迹积分，

$$
G_2(z_1,z_2,t)-G_2(z_{10},z_{20},t_0)
=\int_{t_0}^t\frac{d_{12}G_2}{dt'}\,dt'\approx0 .
$$

**第二步，只在碰前使用分子混沌。** 对尚未进入作用区的入射对，假定
$P_2(z_{10},z_{20},t_0)\approx P_1(z_{10},t_0)P_1(z_{20},t_0)$。
在有序对数密度的约定下，

$$
\begin{aligned}
G_2(z_1,z_2,t)
&\approx N(N-1)P_1(z_{10},t_0)P_1(z_{20},t_0)\\
&=(1-1/N)f(z_{10},t_0)f(z_{20},t_0).
\end{aligned}
$$

把这个结果代回第一层，得到原文在改用柱坐标之前的力积分，

$$
D_1 f\approx -(1-1/N)\int
\mathbf A_{12}\cdot\nabla_{v_1}
\left[f(z_{10},t_0)f(z_{20},t_0)\right]dz_2 .
$$

$z_{10},z_{20}$ 都依赖当前两粒子的状态。必须先追溯入射状态，不能直接把括号里的两个速度换成当前速度。以下取 $N\gg1$，省去 $1/N$ 的相对修正。

### 2.9 从力积分到相对坐标的通量

[现代推导的末段](https://zhuanlan.zhihu.com/p/3450752034)把这一步简写成沿相对速度积分。下面按 [MIT 第 8 讲，式 III.33–36](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/b8c07404633cdba3217e434ac06569ad_MIT8_333F13_Lec8.pdf#page=6)补全。为看清微分作用在哪里，先保留 $G_2$，到入射面再代入碰前乘积。

**先补一个积分为零的项。** $\mathbf A_{12}$ 与速度无关，且 $G_2$ 在 $|\mathbf v_2|\to\infty$ 时充分衰减，因此 $\int\mathbf A_{12}\cdot\nabla_{v_2}G_2\,d^3\mathbf v_2=0$。将它加到第 2.7 节第一层的右端，

$$
D_1 f=-\int\mathbf A_{12}\cdot
(\nabla_{v_1}-\nabla_{v_2})G_2\,d^3\mathbf x_2\,d^3\mathbf v_2 .
$$

括号中的算子正好也出现在第二层。改用等质量分子的质心位置 $\mathbf X=(\mathbf x_1+\mathbf x_2)/2$ 和相对位置 $\mathbf r=\mathbf x_2-\mathbf x_1$。链式法则给出

$$
\begin{aligned}
\nabla_1&=\tfrac12\nabla_{\mathbf X}-\nabla_{\mathbf r},&
\nabla_2&=\tfrac12\nabla_{\mathbf X}+\nabla_{\mathbf r},\\
\mathbf v_1\cdot\nabla_1+\mathbf v_2\cdot\nabla_2
&=\mathbf V\cdot\nabla_{\mathbf X}
+\mathbf g\cdot\nabla_{\mathbf r},
\end{aligned}
$$

其中 $\mathbf V=(\mathbf v_1+\mathbf v_2)/2$、$\mathbf g=\mathbf v_2-\mathbf v_1$，与第 1.3 节同向。**再用碰撞尺度上的准稳态近似。** 在作用区内，$G_2$ 随相对位置变化很快。若碰撞期间宏观时间变化、质心方向的空间变化和外力引起的速度变化都很小，第二层的主要平衡为

$$
\mathbf g\cdot\nabla_{\mathbf r}G_2+
\mathbf A_{12}\cdot(\nabla_{v_1}-\nabla_{v_2})G_2\approx0 .
$$

固定 $\mathbf x_1$ 时 $d^3\mathbf x_2=d^3\mathbf r$。在碰撞尺度上冻结慢变的质心坐标，将上式代入第一层，

$$
D_1 f\approx \int d^3\mathbf v_2
\int_{\text{碰撞区}}\mathbf g\cdot\nabla_{\mathbf r}G_2\,d^3\mathbf r .
$$

这个转换用到了两种近似。忽略第三者让一对分子可以沿两体轨迹演化，冻结慢变量才让相对位置导数单独留下来。对理想硬球，力是瞬时冲击，需要直接在球心距等于球直径的接触面上计算通量，不能把光滑势的导数逐点代成硬球力。[Menon，第 3 章](https://www.dam.brown.edu/people/menon/publications/notes/uc-notes.pdf)

### 2.10 沿柱坐标积分，得到增益减损失

固定 $\mathbf v_1,\mathbf v_2$，把 $z$ 轴沿 $\mathbf g$ 放置，$\mathbf b$ 为垂直于轴的横向位置。此处 $z$ 是一个长度坐标，前文带下标的 $z_i$ 表示粒子状态。于是

$$
\mathbf r=\mathbf b+z\,\frac{\mathbf g}{g},\qquad
\mathbf g\cdot\nabla_{\mathbf r}=g\,\partial_z,\qquad
d^3\mathbf r=b\,db\,d\phi\,dz .
$$

选取作用区外的入射截面 $z_-$ 和出射截面 $z_+$，两者距离仍远小于平均自由程和宏观变化尺度。沿 $z$ 积分得到两个端面的差，

$$
\begin{aligned}
D_1 f
&\approx\int d^3\mathbf v_2\int b\,db\,d\phi
\int_{z_-}^{z_+}g\,\partial_z G_2\,dz\\
&=\int d^3\mathbf v_2\int g\,b\,db\,d\phi
\left[G_2(\mathbf b,z_+)-G_2(\mathbf b,z_-)\right].
\end{aligned}
$$

**为什么第 2.8 节说沿轨迹近似不变，这里两端却能有差？** 这次积分固定了速度，只改变位置。真实碰撞轨迹上的速度会转向，因此固定速度的两个端点通常属于两条不同轨迹。

- 在 $z_-$，当前速度就是入射速度，$G_2^-\approx f(\mathbf x,\mathbf v,t)f(\mathbf x,\mathbf v_*,t)=ff_*$。
- 在 $z_+$，当前速度是出射速度。沿二体轨迹反推，找到能产生这对速度的入射速度 $(\mathbf v',\mathbf v_*')$，在那一侧作分子混沌近似，得到 $G_2^+\approx f'f_*'$。这里已把逆散射的横向参数换成等价的入射参数，利用了第 1.6 节的可逆性。

两个端面可共用宏观位置 $\mathbf x$ 和时刻 $t$，因为一次碰撞内的位移和时间差很小。最后令 $\mathbf v_1=\mathbf v$、$\mathbf v_2=\mathbf v_*$，用第 1.4 节的 $b\,|db|\,d\phi=(d\sigma/d\Omega)d\Omega$ 换元，

$$
\begin{aligned}
Df&\approx\int d^3\mathbf v_*\int
g\,(f'f_*'-ff_*)\,b\,db\,d\phi\\
&=\int_{\mathbb R^3}\int_{S^2}
(f'f_*'-ff_*)\,g\,\frac{d\sigma}{d\Omega}\,d\Omega\,d^3\mathbf v_* .
\end{aligned}
$$

**两条推导在此汇合。** 经典推导的 $g\,b\,db\,d\phi$ 来自单位时间扫过的体积，BBGKY 推导的同一个因子来自相对运动穿过截面的通量。两者都只对入射对作因子分解。上式保留近似号，提醒从有限粒子系统到封闭的动理学模型还用到了尺度假设。[MIT 第 8 讲，式 III.36–41](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/b8c07404633cdba3217e434ac06569ad_MIT8_333F13_Lec8.pdf#page=7)

## 3. 从 Boltzmann 方程到流体方程

### 3.1 先检查碰撞项守恒什么

**补算从碰撞积分到速度矩的一步。** 对单分子携带的量 $\psi(\mathbf v)$，先把增益中的入射、出射变量交换，再把两个分子交换后取平均。利用第 1.6 节的测度不变性，记 $B=g\,d\sigma/d\Omega$、$d\Lambda=d^3\mathbf v\,d^3\mathbf v_*\,d\Omega$，得到

$$
\begin{aligned}
\int\psi Q\,d^3\mathbf v
&=\int(\psi'-\psi)ff_*B\,d\Lambda\\
&=\frac12\int(\psi'+\psi_*'-\psi-\psi_*)ff_*B\,d\Lambda .
\end{aligned}
$$

取 $\psi=m$、$m\mathbf v$、$\tfrac12m|\mathbf v|^2$，括号分别是一次碰撞中双方总质量、总动量、总动能的变化。由第 1.3 节，三者都为零。因此弹性碰撞虽会改变每个速度组的分子数，在这三条宏观守恒方程里却没有净源项。[MIT 8.333，第 8–11 讲](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/pages/lecture-notes/)

### 3.2 回到 N–S 求解器里的动量通量

已知 $f(\mathbf x,\mathbf v,t)$，就能把同一位置上的分子按质量、动量等加权，对全部速度积分。这称为**取速度矩**。对于质量为 $m$ 的单组分稀薄气体，质量密度和动量密度分别为

$$
\rho=m\int f\,d^3\mathbf v,\qquad
\rho\mathbf u=m\int \mathbf v f\,d^3\mathbf v .
$$

在无外力情形，将 Boltzmann 方程分别乘 $m$ 和 $m\mathbf v$ 后积分，把时间、空间微分移到速度积分外，得到

$$
\begin{aligned}
\partial_t\rho+\nabla_{\mathbf x}\cdot(\rho\mathbf u)&=0,\\
\partial_t(\rho\mathbf u)+\nabla_{\mathbf x}\cdot
\left(m\int\mathbf v\otimes\mathbf v f\,d^3\mathbf v\right)&=0 .
\end{aligned}
$$

令 $\mathbf c=\mathbf v-\mathbf u$。由密度和动量的定义，
$m\int\mathbf c f\,d^3\mathbf v=\rho\mathbf u-\rho\mathbf u=0$。
所以展开 $(u_x+c_x)(u_y+c_y)$ 后，两个只含一次 $c$ 的交叉项积分为零。

再看法向为 $y$ 的一个面。一个分子携带的 $x$ 向动量是 $mv_x$，它穿过该面的速率带有因子 $v_y$，所以单位面积上的 $x$ 向动量通量为

$$
m\int v_xv_y f\,d^3\mathbf v
=\rho u_xu_y+\underbrace{m\int c_xc_y f\,d^3\mathbf v}_{\Pi_{xy}},
\qquad \mathbf c=\mathbf v-\mathbf u .
$$

第一项就是熟悉的对流通量。第二项来自分子相对平均流动的热运动，$\Pi_{xy}$ 是**压力张量的剪切分量**。用常见的 N–S 记号 $\boldsymbol\Pi=p\mathbf I-\boldsymbol\tau$，就有 $\Pi_{xy}=-\tau_{xy}$。例如在 $u_x$ 随 $y$ 增大的平行剪切流里，热运动使分子把较快一侧的 $x$ 向动量带向较慢一侧。牛顿流体本构把它写成 $\Pi_{xy}=-\mu\,\partial_y u_x$，其中 $\mu$ 是动力黏度。[MIT 8.333，第 11 讲，一阶流体力学](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/resources/lecture-11/)

### 3.3 Chapman–Enskog 展开怎样给出黏性和热传导？

完整推导见 [[cfd-chapman_enskog|Chapman–Enskog 展开：从 Boltzmann 方程到 Navier–Stokes 方程]]。它接着上面的动量通量，先把总能量通量拆成对流、应力做功和热流，再求出黏性应力与热流各自依赖的梯度。

已知 $f$，积分就能算出动量通量。但求解器通常只知道密度 $\rho$、平均速度 $\mathbf u$ 和温度 $T$，还需要用这些量预测应力和热流。设 $\mathrm{Kn}=\lambda/L$，其中 $\lambda$ 是平均自由程，$L$ 是宏观场显著变化的长度。气体接近局部平衡且 $\mathrm{Kn}\ll1$ 时，Chapman–Enskog 方法把分布函数形式地展开为

$$
f=M[\rho,\mathbf u,T]+\mathrm{Kn}\,f^{(1)}+O(\mathrm{Kn}^2).
$$

| 保留到哪一阶 | 代入上面的通量积分会看到什么？ | 宏观方程 |
| --- | --- | --- |
| 零阶 | 局部 Maxwell 分布 $M$ 在随流参考系中各向同性。分子热运动贡献压强，剪切应力和热流为零。 | 可压缩 Euler 方程 |
| 一阶 | 偏离局部平衡的部分给出与速度梯度有关的黏性应力，以及沿温度降低方向传递的 Fourier 热流。 | 可压缩 Navier–Stokes–Fourier 方程 |

这里有两个不同的尺度判断。**能否只考虑二体碰撞**，要比较相互作用距离和平均自由程。**能否采用上述流体近似**，还要比较平均自由程和宏观梯度尺度。因此，气体足够稀薄、适合用 Boltzmann 方程描述时，局部的 $\mathrm{Kn}$ 仍可能很大。[永公街的小魚，Chapman–Enskog 理论](https://zhuanlan.zhihu.com/p/704089039) · [MIT 第 11 讲](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/resources/lecture-11/)

## 资料来源

- 管赵，[《Boltzmann 方程（BE）的经典推导》](https://zhuanlan.zhihu.com/p/2387339710)，知乎，2024-10-22 编辑。第 1 节沿用相空间输运、原碰撞与逆碰撞的计数思路。
- 管赵，[《玻尔兹曼方程（BE）的现代推导：BBGKY hierarchy》](https://zhuanlan.zhihu.com/p/3450752034)，知乎，2024-10-27。第 2 节沿用从 Liouville 方程取边缘分布、再作二体碰撞近似的推导顺序。第 2.9–2.10 节按下列 MIT 讲义补算末段。
- 永公街的小魚，[《Chapman–Enskog理论》](https://zhuanlan.zhihu.com/p/704089039)，知乎，2024-06-18。第 3 节用局部平衡和一阶修正解释宏观输运。

### 补充讲义

- Mehran Kardar，MIT 8.333 *Statistical Mechanics I*，2013。第 8 讲用两种归一化推导了层级方程，第 11 讲把速度矩与宏观输运联系起来。[第 8 讲](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/resources/lecture-8/) · [第 11 讲](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/resources/lecture-11/)
- David Tong，*Lectures on Kinetic Theory*，2012。第 2 章 §2.1–2.2 对照阅读层级方程与碰前分子混沌假设。[剑桥大学讲义](https://www.damtp.cam.ac.uk/user/tong/kintheory/two.pdf)
- Govind Menon，*A Quick Introduction to Kinetic Theory*。第 3 章从两个硬球的例子推到多个硬球，给出了接触面上含双分子密度的通量。[布朗大学讲义](https://www.dam.brown.edu/people/menon/publications/notes/uc-notes.pdf)

## 知识关联

- [[cfd-liouville_equation|Liouville 方程]] 给出全体分子在相空间中的概率守恒，对部分分子的状态积分得到 BBGKY 层级。
- [[Navier–Stokes 方程]] 追踪分布的低阶速度矩。当局部平衡近似适用时，动量通量中的非平衡部分可以用速度梯度计算。

## 研究进展：从硬球碰撞到宏观流体方程

**1975 年，Lanford** 在 Boltzmann–Grad 稀薄极限下证明了硬球系统在短时间内向 Boltzmann 方程收敛。困难在于，宏观流动发生显著变化前，分子可能已经碰撞许多次。要推到流体尺度，还得控制这些碰撞积累的关联。[Lanford，*Time Evolution of Large Classical Systems*](https://link.springer.com/book/10.1007/3-540-07171-7)

**碰撞不断产生关联，为什么经过很多次碰撞后，单分子分布仍能用 Boltzmann 方程描述？** 邓煜（Yu Deng）、Zaher Hani 和 Xiao Ma 证明，在适当的随机初始条件和 Boltzmann–Grad 稀薄极限下，硬球系统的单粒子分布收敛到 Boltzmann 方程的解。只要该方程在给定的有限时间区间内有正则解，收敛就能覆盖整个区间，突破了 Lanford 定理的短时间限制。[2024 年论文《Long time derivation of the Boltzmann equation from hard sphere dynamics》](https://arxiv.org/abs/2408.07818)

三人随后把这一结果推广到二维和三维周期区域，结合已有的流体力学极限定理，从弹性硬球的牛顿运动出发，在不同尺度下分别严格导出**可压缩 Euler 方程**和**不可压缩 Navier–Stokes–Fourier 方程**。后者考察接近全局平衡的小扰动，所用的尺度假设与第 3 节 Chapman–Enskog 展开中的可压缩模型不同。[2025 年论文《Hilbert’s sixth problem: derivation of fluid equations via Boltzmann’s kinetic theory》](https://arxiv.org/abs/2503.01800)

其中不可压缩极限直接采用 Gallagher 和 Tristani 的光滑解结果。沿时间线可查阅 [[cfd-chapman_enskog#8. 从 Newton 定律到流体方程的研究历程|两段极限的发展历程]]，或直接对照 [[cfd-chapman_enskog#8.5 2025 年究竟接上了哪两段？|2025 年论文中定理 1–3 的依赖关系]]。
