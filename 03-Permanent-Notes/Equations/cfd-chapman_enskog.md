---
type: permanent
subtype: equation
source: web
status: 🟢成熟
created: "2026-12-15"
aliases: [Chapman–Enskog 展开, Chapman-Enskog 理论, 查普曼–恩斯科格展开, 从 Boltzmann 方程到 Navier–Stokes 方程]
tags: [Chapman-Enskog, Boltzmann, Navier-Stokes, 气体动理学, 输运系数]
domain: [流体力学, 统计物理, 传热学, CFD]
related-equations: ["[[cfd-boltzmann_equation|Boltzmann 方程]]", Euler 方程, Navier–Stokes–Fourier 方程]
---

# Chapman–Enskog 展开：从 Boltzmann 方程到 Navier–Stokes 方程

在平行剪切流里，上层气体比下层流得快。即使平均速度没有法向分量，分子也会穿过两层之间的面，把上层较大的切向动量带到下层。CFD 求解器把这种输运写成 $\tau_{xy}=\mu\,\partial_y u_x$。**分子运动为什么会给出一个正比于速度梯度的应力？这个比例系数又由什么决定？**

[[cfd-boltzmann_equation#3. 从 Boltzmann 方程到流体方程|Boltzmann 方程推导第 3 节]]已经把应力写成分布函数的速度矩。现在要做的是消去分布函数，只留下流体求解器使用的密度、速度、温度和它们的梯度。对三维、单组分、单原子、弹性碰撞的稀薄气体，**局部平衡给出可压缩 Euler 方程，偏离局部平衡的一阶修正给出牛顿黏性应力和 Fourier 热流。** 把这两项代回守恒方程，就得到可压缩 Navier–Stokes–Fourier 方程。

推导沿用永公街的小魚的[《Chapman–Enskog理论》](https://zhuanlan.zhihu.com/p/704089039)。为看清究竟要封闭哪些量，第 2 节先写出原文末尾的精确平衡方程。第 4、5 节补算原文从一阶积分方程跳到输运定律的步骤，第 6 节给出适合有限体积法的守恒形式。

## 1. Boltzmann 方程里的小参数从哪里来？

### 1.1 分子速度、流体速度和热运动速度

设 $f(\mathbf x,\mathbf v,t)\,d^3\mathbf x\,d^3\mathbf v$ 是相空间小格内的期望分子数。$m$ 是单个分子的质量，$\mathbf F$ 是作用于一个分子的外力，假定它与分子速度无关。令 $\mathbf a=\mathbf F/m$，$\nabla=\nabla_{\mathbf x}$。Boltzmann 方程为

$$
\mathcal D f
\equiv\left(\partial_t+\mathbf v\cdot\nabla+
\mathbf a\cdot\nabla_{\mathbf v}\right)f=Q(f,f).
$$

原文的 $\hat C f$ 就是这里的碰撞积分 $Q(f,f)$，原文的 $\mathbf v_0$ 记作 $\mathbf u$。以下无特别说明的速度积分都在 $\mathbb R^3$ 上，简写 $d\mathbf v=d^3\mathbf v$。定义

$$
\begin{aligned}
n&=\int f\,d\mathbf v,\qquad \rho=mn,\qquad
\mathbf u=\frac1n\int\mathbf v f\,d\mathbf v,\\
\mathbf c&=\mathbf v-\mathbf u,\qquad
\int\mathbf c f\,d\mathbf v=0,\qquad
\frac32 nk_BT=\frac m2\int c^2 f\,d\mathbf v .
\end{aligned}
$$

其中 $c^2=\mathbf c\cdot\mathbf c$。令 $R=k_B/m$ 为比气体常数，$\theta=RT$ 为具有速度平方量纲的温度变量。单原子气体只有平动自由度，所以单位质量内能 $e=\tfrac32\theta=c_vT$，$c_v=\tfrac32R$。下文用 $\ell$ 表示平均自由程，用 $\kappa$ 表示原文的导热系数 $\lambda$。

> [!note] 为什么温度和热流要用 $\mathbf c$？
> 原文部分公式把速度直接写成 $\mathbf v$。如果 $\mathbf v$ 是实验室系速度，$\frac m2\int v^2 f\,d\mathbf v=\frac12\rho|\mathbf u|^2+\frac32nk_BT$，其中含有整团气体的动能。只有减去平均速度，才能单独算出内能和热流。把整团气体匀速平移，温度不应改变。

### 1.2 二体碰撞和流体近似需要两次尺度判断

| 判断 | 量级条件 | 允许做的近似 |
| --- | --- | --- |
| 一次碰撞能否孤立处理？ | 作用范围 $r_c$ 满足 $nr_c^3\ll1$，碰撞持续时间 $\tau_c\ll\tau_f$ | 一次相遇期间第三个分子参与的机会很小。$\tau_f$ 是平均自由时间。 |
| 碰撞能否及时恢复局部平衡？ | $\tau_f\ll\tau_{\rm ext}$，$\mathrm{Kn}=\ell/L\ll1$ | 在宏观场显著变化前，分子已经历很多次碰撞。$L$ 是宏观梯度尺度，$\tau_{\rm ext}$ 是宏观变化时间。 |

取参考热运动速率 $v_{\rm ref}$，则 $\ell\sim v_{\rm ref}\tau_f$。空间输运的典型频率为 $v_{\rm ref}/L$，碰撞频率约为 $1/\tau_f$。两者的比值为

$$
\frac{v_{\rm ref}/L}{1/\tau_f}\sim\frac{\ell}{L}=\mathrm{Kn}.
$$

用 $L/v_{\rm ref}$ 作参考时间，无量纲方程的碰撞项前出现 $1/\mathrm{Kn}$。按原文引入计阶参数 $\epsilon$，写成

$$
\epsilon\,\mathcal D f=Q(f,f).
$$

小 $\epsilon$ 表示**碰撞频率高**。要使左侧在宏观尺度上保持小量，右边的碰撞增益与损失就必须在最低阶相互抵消，即 $Q(f^{(0)},f^{(0)})=0$。原文前段说碰撞项远小于输运项，后文则强调碰撞主导。这里按后文的 $1/\epsilon$ 方程区分频率与净变化率。高碰撞频率与小净碰撞项可以同时成立。

下文保留 $m,k_B,T$ 等有量纲符号便于核算。可把 $\epsilon$ 看成暂时乘在漂移算子前的记号，先按幂次推导，最后恢复有量纲方程时去掉这个记号。若全程用无量纲变量，则 $\epsilon=\mathrm{Kn}$，一阶耗散通量前的 $\epsilon$ 必须保留。两种记法在第 5 节对照。

## 2. 直接取速度矩，方程还缺什么？

### 2.1 碰撞项为什么消失，外力项为什么留下？

取分子携带的量 $\psi(\mathbf v)$，乘以上面的 Boltzmann 方程并对速度积分。对 $\psi=m,m\mathbf v,\tfrac12mv^2$，弹性碰撞分别守恒质量、动量和能量，所以 $\int\psi Q\,d\mathbf v=0$。若 $f$ 在速度无穷远充分衰减，对外力项分部积分，

$$
\int\psi\,\mathbf a\cdot\nabla_{\mathbf v}f\,d\mathbf v
=-\int f\,\mathbf a\cdot\nabla_{\mathbf v}\psi\,d\mathbf v .
$$

把它移到右边，逐分量得到

$$
\partial_t\int\psi f\,d\mathbf v
+\partial_j\int\psi v_jf\,d\mathbf v
=\int f\,a_j\partial_{v_j}\psi\,d\mathbf v .
$$

这里 $\partial_j=\partial/\partial x_j$，重复指标求和。三种 $\psi$ 对应的右端依次为 $0$、$\rho\mathbf a$ 和 $\rho\mathbf a\cdot\mathbf u$。

### 2.2 把总通量拆成对流、应力做功和热流

定义压力张量 $\boldsymbol\Pi$ 和热流密度 $\mathbf q$。前者对应原文的 $\boldsymbol\sigma$。

$$
\Pi_{ij}=m\int c_i c_j f\,d\mathbf v,\qquad
q_j=\frac m2\int c^2 c_j f\,d\mathbf v,\qquad
p=\frac13\Pi_{ii}=nk_BT=\rho\theta .
$$

将 $v_i=u_i+c_i$ 代入动量通量。一次中心矩为零，所以

$$
m\int v_i v_j f\,d\mathbf v
=\rho u_i u_j+\Pi_{ij}.
$$

记单位质量总能 $E=e+\tfrac12|\mathbf u|^2$。能量通量的展开多出一项，来自 $2u_i c_i$ 与 $c_j$ 相乘，

$$
\begin{aligned}
\frac m2\int v^2 v_j f\,d\mathbf v
&=\frac m2\int (|\mathbf u|^2+2u_i c_i+c^2)(u_j+c_j)f\,d\mathbf v\\
&=\tfrac12\rho|\mathbf u|^2u_j+\rho e u_j
  +u_i\Pi_{ij}+q_j\\
&=\rho E u_j+u_i\Pi_{ij}+q_j .
\end{aligned}
$$

即使热流 $\mathbf q=0$，运动的气体仍会输运总能。现在三条精确平衡方程为

$$
\begin{aligned}
\partial_t\rho+\partial_j(\rho u_j)&=0,\\
\partial_t(\rho u_i)+\partial_j(\rho u_i u_j+\Pi_{ij})&=\rho a_i,\\
\partial_t(\rho E)+\partial_j(\rho E u_j+u_i\Pi_{ij}+q_j)
&=\rho u_i a_i .
\end{aligned}
$$

### 2.3 从总能方程减去动能方程

用连续性方程可将 $\partial_t(\rho b)+\partial_j(\rho b u_j)$ 化成 $\rho D_t b$，其中 $D_t=\partial_t+\mathbf u\cdot\nabla$ 沿**流体平均速度**求导。把动量方程乘以 $u_i$，并用乘积法则，

$$
\begin{aligned}
\rho D_t\left(\tfrac12|\mathbf u|^2\right)
&=\rho u_i a_i-u_i\partial_j\Pi_{ij}\\
&=\rho u_i a_i-\partial_j(u_i\Pi_{ij})+\Pi_{ij}\partial_j u_i .
\end{aligned}
$$

从总能方程中减去这一式，外力功和 $u_i\Pi_{ij}$ 的散度抵消，剩下
$\rho D_t e=-\Pi_{ij}\partial_j u_i-\partial_j q_j$。设 $(\nabla\mathbf u)_{ij}=\partial_j u_i$，$\mathbf A:\mathbf B=\sum_{ij}A_{ij}B_{ij}$。用 $e=c_v T$ 就得到与知乎原文对应、统一了单位的三条平衡式，

$$
\begin{aligned}
D_t n&=-n\nabla\cdot\mathbf u,\\
D_t\mathbf u&=\mathbf a-\frac1{\rho}\nabla\cdot\boldsymbol\Pi,\\
D_t T&=-\frac{2}{3nk_B}
\left(\boldsymbol\Pi:\nabla\mathbf u+\nabla\cdot\mathbf q\right).
\end{aligned}
$$

这里 $\boldsymbol\Pi$ 已含质量 $m$，单位是 Pa。它的散度要除以 $\rho=mn$ 才有加速度量纲。若写成原文的 $1/n$，就必须同时把压力张量除以 $m$。[MIT 第 10 讲，式 III.90–92](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/ae32d4e53c9fa0bee4171378caa4ea84_MIT8_333F13_Lec10.pdf#page=4)

**封闭问题就在这里。** $n,\mathbf u,T$ 只确定了 $\boldsymbol\Pi$ 的迹，尚未给出其余五个独立分量，也没有给出热流的三个分量。接下来求它们对宏观场梯度的响应。

## 3. 零阶分布怎样给出 Euler 方程？

### 3.1 逐阶展开双线性碰撞项

按原文把碰撞算子写成对称双线性形式 $J$。若原来的双线性记号 $Q(h,k)$ 不对称，就取 $J(h,k)=[Q(h,k)+Q(k,h)]/2$，仍有 $J(f,f)=Q(f,f)$。令

$$
f=f^{(0)}+\epsilon f^{(1)}+\epsilon^2f^{(2)}+\cdots .
$$

逐项相乘得

$$
\begin{aligned}
J(f,f)
&=J(f^{(0)},f^{(0)})+2\epsilon J(f^{(0)},f^{(1)})\\
&\quad+\epsilon^2\left[2J(f^{(0)},f^{(2)})+J(f^{(1)},f^{(1)})\right]
+O(\epsilon^3).
\end{aligned}
$$

先像原文一样保留完整的 $\mathcal D$，暂不拆分时间导数。把 $\epsilon\mathcal D f$ 和上式按幂次排列，得到形式递推关系

$$
\begin{aligned}
J(f^{(0)},f^{(0)})&=0,\\
2J(f^{(0)},f^{(r)})&=\mathcal D f^{(r-1)}
-\sum_{j=1}^{r-1}J(f^{(j)},f^{(r-j)}),\qquad r\ge1 .
\end{aligned}
$$

真正做 Chapman–Enskog 展开时，各阶分布都依赖同一组流体场，场的时间变化也要按阶处理。第 3.4 节给出调整后的前两阶方程。

### 3.2 为什么碰撞平衡解是局部 Maxwell 分布？

在固定的 $(\mathbf x,t)$ 上，考虑正的、具有有限质量和能量的弹性碰撞平衡分布。由 Boltzmann 的 H 定理等号条件，在通常的非退化碰撞核下，允许的碰撞满足详细平衡

$$
f^{(0)}(\mathbf v)f^{(0)}(\mathbf v_*)
=f^{(0)}(\mathbf v')f^{(0)}(\mathbf v_*').
$$

取对数后，$\ln f^{(0)}$ 是碰撞不变量。单原子气体的碰撞不变量由 $1,\mathbf v,v^2$ 张成，因此

$$
\ln f^{(0)}=a_0+\mathbf b_0\cdot\mathbf v+d_0 v^2,\qquad d_0<0 .
$$

令 $\theta'=-1/(2d_0)$、$\mathbf u'=\theta'\mathbf b_0$，把速度项配方为 $-|\mathbf v-\mathbf u'|^2/(2\theta')$ 加一个常数。由三维高斯积分确定前因子，

$$
f^{(0)}=\frac{n'}{(2\pi\theta')^{3/2}}
\exp\!\left[-\frac{|\mathbf v-\mathbf u'|^2}{2\theta'}\right].
$$

这些撇号是原文中尚待确定的局部参数，与上一式的碰后速度记号含义不同。碰撞只作用在同一位置的速度分布上，所以每个位置都可以有自己的 $n',\mathbf u',T'$。局部碰撞平衡并不要求气体处处等温、等速。[Golse，碰撞平衡与第 5.2 节](https://www.cmls.polytechnique.fr/perso/golse/Surveys/FGHdBookEvEq.pdf)

### 3.3 正常解和五个匹配条件

原文把随时间和空间的变化通过宏观场及其空间导数表达的解称为**正常解**。其形式为

$$
f(\mathbf x,\mathbf v,t)=
\mathcal F[\mathbf v\mid n,\mathbf u,T,\nabla n,\nabla\mathbf u,\nabla T,\ldots].
$$

具体做法是让零阶分布承担完整分布的全部质量、动量和能量。令 $n'=n$、$\mathbf u'=\mathbf u$、$\theta'=\theta$，记

$$
M=f^{(0)}=\frac{n}{(2\pi\theta)^{3/2}}
\exp\!\left(-\frac{c^2}{2\theta}\right).
$$

从 $f$ 的矩减去 $M$ 的矩，得到原文对修正项总和的约束。再按 $\epsilon$ 的幂次逐项匹配，

$$
\begin{aligned}
\int\begin{pmatrix}1\\ \mathbf v\\ v^2\end{pmatrix}
\sum_{r\ge1}\epsilon^r f^{(r)}\,d\mathbf v&=0,\\
\int f^{(r)}\,d\mathbf v=0,\qquad
\int\mathbf c f^{(r)}\,d\mathbf v&=0,\qquad
\int c^2 f^{(r)}\,d\mathbf v=0\quad(r\ge1).
\end{aligned}
$$

由 $\mathbf c=\mathbf v-\mathbf u$ 可直接验证两种速度写法等价。三个式子共给出 $1+3+1=5$ 个标量条件，固定了线性化碰撞算子的五个零空间分量。它们只约束二阶矩的迹，**仍允许 $f^{(1)}$ 改变剪切应力和热流**。这种逐阶构造不能保证整个级数收敛，也不能覆盖任意初始层或边界层。

### 3.4 用零阶通量确定零阶时间导数

高斯分布 $M$ 在每个速度方向上的方差为 $\theta$，不同方向的协方差为零，奇次中心矩为零。于是

$$
\Pi^{(0)}_{ij}=m\int c_i c_jM\,d\mathbf v
=mn\theta\delta_{ij}=p\delta_{ij},\qquad
q_i^{(0)}=\frac m2\int c^2 c_i M\,d\mathbf v=0 .
$$

把 $\partial_t$ 对流体场的作用写成
$\partial_t^{(0)}+\epsilon\partial_t^{(1)}+\cdots$。
用 $D_t^{(0)}=\partial_t^{(0)}+\mathbf u\cdot\nabla$ 表示零阶流体导数。把上面的通量代入第 2.3 节，就得到可压缩 Euler 方程。为方便对 $M$ 求导，把密度和温度方程写成对数形式。

$$
\begin{aligned}
D_t^{(0)}\ln n&=-\nabla\cdot\mathbf u,\\
D_t^{(0)}\mathbf u&=\mathbf a-\frac{\nabla p}{\rho}
=\mathbf a-\theta\nabla\ln n-\theta\nabla\ln T,\\
D_t^{(0)}\ln T&=-\frac23\nabla\cdot\mathbf u .
\end{aligned}
$$

令 $\mathcal D_0=\partial_t^{(0)}+\mathbf v\cdot\nabla+\mathbf a\cdot\nabla_{\mathbf v}$。现在
$\epsilon\mathcal D f=\epsilon\mathcal D_0M+\epsilon^2(\mathcal D_0 f^{(1)}+\partial_t^{(1)}M)+\cdots$。
与第 3.1 节右端匹配得

$$
\begin{aligned}
2J(M,f^{(1)})&=\mathcal D_0M,\\
2J(M,f^{(2)})&=\mathcal D_0f^{(1)}
+\partial_t^{(1)}M-J(f^{(1)},f^{(1)}).
\end{aligned}
$$

因此要算 $f^{(1)}$，只需把 Euler 方程给出的时间导数代入 $\mathcal D_0M$。第 2.3 节的精确平衡式也说明了为什么这样做可行。$\boldsymbol\Pi$ 和 $\mathbf q$ 的一阶改变量只会进入 $\partial_t^{(1)}$，此项在上面第二行才出现。[Golse，式 5.9–5.13](https://www.cmls.polytechnique.fr/perso/golse/Surveys/FGHdBookEvEq.pdf#page=59)

## 4. 一阶修正为什么只剩温度梯度和速度梯度？

### 4.1 先对 Maxwell 分布取对数

这是从原文的递推式得到向量 $\mathbf A$ 和张量 $\mathbb B$ 之前省略的计算。利用 $\mathcal D_0 M=M\mathcal D_0\ln M$，有

$$
\begin{aligned}
\ln M&=\ln n-\frac32\ln(2\pi\theta)-\frac{c^2}{2\theta},\\
\mathcal D_0\ln M
&=\mathcal D_0\ln n
+\left(\frac{c^2}{2\theta}-\frac32\right)\mathcal D_0\ln T
-\frac{c_i}{\theta}\mathcal D_0c_i .
\end{aligned}
$$

对仅依赖 $\mathbf x,t$ 的流体场，$\mathcal D_0=D_t^{(0)}+\mathbf c\cdot\nabla$。但 $c_i=v_i-u_i$ 还显含分子速度，所以

$$
\mathcal D_0 c_i=a_i-D_t^{(0)}u_i-c_j\partial_j u_i .
$$

将三条 Euler 关系代入。用 $\Theta=\partial_i u_i$ 简记速度散度，

$$
\begin{aligned}
\mathcal D_0\ln M
={}&-\Theta+\mathbf c\cdot\nabla\ln n\\
&+\left(\frac{c^2}{2\theta}-\frac32\right)
\left(-\frac23\Theta+\mathbf c\cdot\nabla\ln T\right)\\
&-\mathbf c\cdot\nabla\ln n-\mathbf c\cdot\nabla\ln T
+\frac{c_i c_j}{\theta}\partial_j u_i .
\end{aligned}
$$

可直接核对三处消项。

1. 速度空间导数产生的 $\mathbf a$ 与流体加速度中的 $\mathbf a$ 相消，两个 $\mathbf c\cdot\nabla\ln n$ 也相消。
2. 温度梯度的系数由 $c^2/(2\theta)-3/2$ 再减去 1，得到 $c^2/(2\theta)-5/2$。
3. 散度项合并为 $-\Theta-\tfrac23[c^2/(2\theta)-3/2]\Theta=-c^2\Theta/(3\theta)$。

所以

$$
\frac{\mathcal D_0M}{M}
=\underbrace{\left(\frac{c^2}{2\theta}-\frac52\right)\mathbf c}_{\mathbf X}
\cdot\nabla\ln T
+\underbrace{\frac{\mathbf c\otimes\mathbf c-\tfrac13 c^2\mathbf I}{\theta}}_{\mathbf Y}
:\nabla\mathbf u .
$$

$\mathbf Y$ 对称且无迹，和反对称张量、纯球形张量的双点积都为零。因此只须保留速度梯度的对称无迹部分

$$
\mathbf S=\tfrac12(\nabla\mathbf u+(\nabla\mathbf u)^{\mathsf T})
-\tfrac13\Theta\mathbf I,\qquad
\mathbf Y:\nabla\mathbf u=\mathbf Y:\mathbf S .
$$

原文把双点积写成 $A_{ij}B_{ji}$。这里参与收缩的压力张量和 $\mathbf Y$ 都对称，采用第 2.3 节的 $A_{ij}B_{ij}$ 得到相同结果。

这一步解释了牛顿应力中的 $2/3$ 从哪里来。三维张量扣除迹的三分之一，最后将 $2\mathbf S$ 展开就得到 $2/3$。[MIT 第 11 讲，式 III.107–111](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/7b163cc0ea1359b70b018a1415399d64_MIT8_333F13_Lec11.pdf#page=3)

### 4.2 线性化碰撞算子，确定一阶分布

写 $f^{(1)}=M\phi$，取非负号约定
$\mathcal L h=-2M^{-1}J(M,Mh)$。用详细平衡 $M'M_*'=MM_*$ 展开，可见未知量只出现一次，

$$
\mathcal Lh(\mathbf v)=
\int_{\mathbb R^3}\int_{S^2}
M_*(h+h_*-h'-h_*')\,g\,\frac{d\sigma}{d\Omega}\,
d\Omega\,d\mathbf v_* .
$$

于是第 3.4 节的一阶方程成为

$$
\mathcal L\phi=-\mathbf X\cdot\nabla\ln T-\mathbf Y:\mathbf S .
$$

**检验可解条件。** $\mathcal L$ 在权重 $M$ 下自伴，零空间由 $1,c_i,c^2$ 张成，所以右端必须在这个权重下与这五项正交。$\mathbf Y$ 的条件由各向同性、无迹性和奇偶性保证。对 $\mathbf X$，唯一需要算的是动量矩。

以 $i=j=x$ 为例。三个速度分量在 $M/n$ 下是独立的零均值高斯变量，方差为 $\theta$，四阶矩为 $3\theta^2$。因此

$$
\int c_x^2c^2 M\,d\mathbf v
=\int(c_x^4+c_x^2c_y^2+c_x^2c_z^2)M\,d\mathbf v
=n(3+1+1)\theta^2 .
$$

非对角元由奇偶性为零，合起来就是 $\int c_i c_j c^2M\,d\mathbf v=5n\theta^2\delta_{ij}$。代入 $\mathbf X$ 得

$$
\int c_i X_j M\,d\mathbf v
=\frac{5n\theta^2}{2\theta}\delta_{ij}
-\frac52 n\theta\delta_{ij}=0 .
$$

这也独立检验了 $5/2$。在五个匹配条件确定的子空间内，分别解向量和张量积分方程

$$
\mathcal L\widehat{\mathbf X}=\mathbf X,\qquad
\mathcal L\widehat{\mathbf Y}=\mathbf Y .
$$

由线性叠加，

$$
\boxed{f^{(1)}=-M\left(
\widehat{\mathbf X}\cdot\nabla\ln T+
\widehat{\mathbf Y}:\mathbf S\right).}
$$

对应原文的归一化，$\widehat{\mathbf X}=\sqrt{2\theta}\,\mathbf A/n$，$\widehat{\mathbf Y}=2\mathbb B/n$，其中 $\mathbb B$ 取对称无迹部分。于是也可以写成

$$
f^{(1)}=M\left[-\frac{\sqrt{2k_BT/m}}{n}\mathbf A\cdot\nabla\ln T
-\frac2n\mathbb B:\nabla\mathbf u\right].
$$

这里的 $\mathbf X,\mathbf Y$ 是已知驱动项，带帽量才是碰撞算子的解。对给定的分子散射模型，可用 Sonine 多项式展开其径向函数来近似求解。下面只利用对称性确定通量形式，仍把输运系数保留成碰撞积分的形式。[Golse，式 5.12–5.15](https://www.cmls.polytechnique.fr/perso/golse/Surveys/FGHdBookEvEq.pdf#page=60)

## 5. 把一阶分布代回去，算出两条本构关系

为缩短公式，记 $\langle h\rangle_M=\int hM\,d\mathbf v$，这个积分没有除以 $n$。对各向同性的分子散射规律，绕任意轴旋转坐标不会改变碰撞算子。$\widehat{\mathbf X}$ 具有向量形式 $a(c^2)\mathbf c$，对 $\mathbf c$ 为奇函数。$\widehat{\mathbf Y}$ 具有 $b(c^2)(\mathbf c\otimes\mathbf c-c^2\mathbf I/3)$ 的形式，对 $\mathbf c$ 为偶函数。因此两个梯度对热流和应力的贡献可以分开算。

### 5.1 奇次矩给出 Fourier 导热定律

热流中的 $c^2 c_i$ 是奇函数，它和偶函数 $\widehat Y_{jk}$ 相乘后积分为零。只剩温度梯度，

$$
\begin{aligned}
q_i^{(1)}
&=\frac m2\int c^2c_i f^{(1)}\,d\mathbf v\\
&=-\frac{m}{2T}\langle c^2 c_i\widehat X_j\rangle_M\,\partial_j T .
\end{aligned}
$$

利用 $\tfrac12 c^2 c_i=\theta X_i+\tfrac52\theta c_i$。由匹配条件，$\langle c_i\widehat X_j\rangle_M=0$。于是

$$
q_i^{(1)}
=-\frac{m\theta}{T}\langle X_i\widehat X_j\rangle_M\,\partial_j T .
$$

各向同性使二阶张量 $\langle X_i\widehat X_j\rangle_M$ 只能是单位张量的倍数。两边取迹，系数就是三个对角元之和除以 3，

$$
\langle X_i\widehat X_j\rangle_M
=\tfrac13\delta_{ij}\langle\mathbf X\cdot\widehat{\mathbf X}\rangle_M .
$$

因此

$$
\boxed{\mathbf q^{(1)}=-\kappa_1\nabla T,\qquad
\kappa_1=\frac{m\theta}{3T}
\langle\mathbf X\cdot\widehat{\mathbf X}\rangle_M .}
$$

### 5.2 二阶矩给出牛顿黏性应力

$c_i c_j$ 为偶函数，和 $\widehat X_k$ 相乘后积分为零。只剩速度梯度，

$$
\begin{aligned}
\Pi_{ij}^{(1)}
&=m\int c_i c_j f^{(1)}\,d\mathbf v\\
&=-m\langle c_i c_j\widehat Y_{kl}\rangle_M S_{kl}\\
&=-m\theta\langle Y_{ij}\widehat Y_{kl}\rangle_M S_{kl}.
\end{aligned}
$$

最后一步用 $c_i c_j=\theta Y_{ij}+\tfrac13c^2\delta_{ij}$ 和能量匹配条件 $\langle c^2\widehat Y_{kl}\rangle_M=0$。现在需要一个把对称无迹张量映到自身的各向同性四阶张量。先写出这个空间上的恒等映射，

$$
\mathcal P_{ijkl}
=\frac12(\delta_{ik}\delta_{jl}+\delta_{il}\delta_{jk})
-\frac13\delta_{ij}\delta_{kl},\qquad
\mathcal P_{ijkl}S_{kl}=S_{ij}.
$$

可直接算出 $\mathcal P_{ijij}=(9+3)/2-3/3=5$，因为对称矩阵有六个独立分量，扣掉迹还剩五个。故令 $\langle Y_{ij}\widehat Y_{kl}\rangle_M=C\mathcal P_{ijkl}$，收缩 $k=i,l=j$，得到

$$
C=\tfrac15\langle\mathbf Y:\widehat{\mathbf Y}\rangle_M,\qquad
\Pi_{ij}^{(1)}=-\frac{m\theta}{5}
\langle\mathbf Y:\widehat{\mathbf Y}\rangle_M S_{ij}.
$$

按压力张量约定 $\boldsymbol\Pi=p\mathbf I-\boldsymbol\tau$，一阶黏性应力为

$$
\boxed{\boldsymbol\tau^{(1)}=-\boldsymbol\Pi^{(1)}=2\mu_1\mathbf S,\qquad
\mu_1=\frac{m\theta}{10}\langle\mathbf Y:\widehat{\mathbf Y}\rangle_M .}
$$

分母 10 来自五个无迹对称分量和本构式中的系数 2。在这里 $\operatorname{tr}\boldsymbol\tau=0$，对应单原子稀薄气体模型的体黏度为零。具有内自由度的多原子气体需要额外考虑内部能量弛豫。[Golse，第 61–62 页](https://www.cmls.polytechnique.fr/perso/golse/Surveys/FGHdBookEvEq.pdf#page=61)

### 5.3 为什么两个输运系数都取正值？

按第 4.2 节的正号约定，交换碰撞双方，再利用正逆碰撞对称性，对任意实标量函数 $h$ 有

$$
\langle h\mathcal L h\rangle_M
=\frac14\int MM_*
(h+h_*-h'-h_*')^2\,g\,\frac{d\sigma}{d\Omega}\,
d\Omega\,d\mathbf v_*\,d\mathbf v\ge0 .
$$

把 $h$ 依次换成 $\widehat X_i$ 和 $\widehat Y_{ij}$，再对各分量求和，就得到上面两个内积。对通常的非退化碰撞核，驱动项非零且已排除碰撞不变量，故 $\kappa_1,\mu_1>0$。这个符号保证热量沿温度降低的方向传递，黏性作用把宏观动能转化成内能。

无量纲展开给出
$\boldsymbol\Pi=p\mathbf I-2\epsilon\mu_1\mathbf S+O(\epsilon^2)$，
$\mathbf q=-\epsilon\kappa_1\nabla T+O(\epsilon^2)$。
恢复物理单位后，用 $\mu$ 和 $\kappa$ 表示完整的一阶动力黏度和导热系数。若直接采用第 1.2 节的有量纲计阶法，此时将辅助参数置为 1。求解器使用有量纲物性时，不再额外乘一次 $\mathrm{Kn}$。

$$
\boxed{
\begin{aligned}
\boldsymbol\Pi&=p\mathbf I-\boldsymbol\tau,\\
\boldsymbol\tau&=\mu\left[
\nabla\mathbf u+(\nabla\mathbf u)^{\mathsf T}
-\frac23(\nabla\cdot\mathbf u)\mathbf I\right],\\
\mathbf q&=-\kappa\nabla T .
\end{aligned}}
$$

## 6. 代回守恒方程，得到可压缩 Navier–Stokes–Fourier 方程

### 6.1 速度和温度形式

将 $\nabla\cdot\boldsymbol\Pi=\nabla p-\nabla\cdot\boldsymbol\tau$ 代入动量平衡。温度方程中
$\boldsymbol\Pi:\nabla\mathbf u=p\nabla\cdot\mathbf u-\boldsymbol\tau:\nabla\mathbf u$，
$\nabla\cdot\mathbf q=-\nabla\cdot(\kappa\nabla T)$。
逐项移到右边，

$$
\begin{aligned}
D_t\rho&=-\rho\nabla\cdot\mathbf u,\\
\rho D_t\mathbf u&=-\nabla p+\nabla\cdot\boldsymbol\tau+\rho\mathbf a,\\
\rho c_v D_tT
&=-p\nabla\cdot\mathbf u
+\boldsymbol\tau:\nabla\mathbf u+\nabla\cdot(\kappa\nabla T).
\end{aligned}
$$

温度方程右端依次表示压缩或膨胀做功、黏性耗散和热传导。因为 $\boldsymbol\tau=2\mu\mathbf S$，耗散项为 $2\mu\mathbf S:\mathbf S\ge0$。若 $\mu$ 是常数，动量扩散项可进一步化为
$\mu\nabla^2\mathbf u+\tfrac13\mu\nabla(\nabla\cdot\mathbf u)$。只有再满足 $\nabla\cdot\mathbf u=0$ 时才简化成常见的 $\mu\nabla^2\mathbf u$。

### 6.2 有限体积法使用的守恒形式

沿用第 2.2 节的总能 $E=c_vT+|\mathbf u|^2/2$，将压力功并入左侧能量通量，把黏性功和导热移到右边，

$$
\boxed{
\begin{aligned}
\partial_t\rho+\nabla\cdot(\rho\mathbf u)&=0,\\
\partial_t(\rho\mathbf u)
+\nabla\cdot(\rho\mathbf u\otimes\mathbf u+p\mathbf I)
&=\nabla\cdot\boldsymbol\tau+\rho\mathbf a,\\
\partial_t(\rho E)+\nabla\cdot[(\rho E+p)\mathbf u]
&=\nabla\cdot(\boldsymbol\tau\cdot\mathbf u+\kappa\nabla T)
+\rho\mathbf a\cdot\mathbf u .
\end{aligned}}
$$

再给定 $p=\rho RT$ 和输运系数，就封闭了密度、三分量速度和温度这五个未知量。若 $\mu,\kappa$ 随温度变化，计算通量时要把它们保留在散度内。取零阶近似、略去黏性应力和热流，方程退回 Euler 形式。

### 6.3 补算一个平板剪切流，核对正负号

两平板间距为 $H$，下板静止，上板沿 $x$ 方向以 $U>0$ 匀速运动。考虑稳态、充分发展、无压强梯度、无外力的平行流 $\mathbf u=(u(y),0,0)$，取常数 $\mu,\kappa$，两壁温度同为 $T_w$，壁面无滑移。

动量方程给出 $\mu u''=0$，所以 $u=Uy/H$。于是

$$
\tau_{xy}=\mu U/H>0,\qquad
\Pi_{xy}=-\mu U/H<0 .
$$

$\Pi_{xy}$ 是沿 $+y$ 方向输运的 $x$ 动量。负号表示快的一侧把动量传向慢的一侧。温度方程在这里变成

$$
0=\mu(U/H)^2+\kappa T'',\qquad
T(y)=T_w+\frac{\mu U^2}{2\kappa}\frac yH\left(1-\frac yH\right).
$$

两壁等温，气体中心仍会因黏性耗散升温。由 Fourier 定律，
$q_y(0)=-\mu U^2/(2H)$，
$q_y(H)=+\mu U^2/(2H)$。
两壁向外排出的热流之和为 $q_y(H)-q_y(0)=\mu U^2/H$，恰好等于上板对气体输入的单位面积功率 $\tau_{xy}U$。这是对动量通量、黏性功和热流符号的一次独立检查。

## 7. 推导的适用范围

- **小 Kn 数、局部接近平衡。** 即使按设备尺寸估计的 $\mathrm{Kn}$ 很小，激波内部、壁面附近的 Knudsen 层或快速初始弛豫阶段仍可能超出正常解展开的适用范围。原文所举的 $e^{-1/\epsilon}$ 型贡献在任何有限阶幂级数里都看不到。
- **一阶是保留的精度。** 在相同的可压缩尺度下，直接令 $\epsilon\to0$ 得到 Euler 方程。保留一阶耗散才得到上面的 N–S 方程。继续到二阶、三阶分别对应 Burnett、超 Burnett 方程，阶数更高并不保证近似更可靠。
- **与邓煜等人的工作如何衔接？** 这里从 Boltzmann 方程出发，作形式渐近展开。[[cfd-boltzmann_equation#研究进展：从硬球碰撞到宏观流体方程|硬球系统的流体力学极限]]考察微观粒子统计量的严格收敛，其中不可压缩 N–S–Fourier 极限采用了不同的扰动幅度和时间尺度。

## 8. 从 Newton 定律到流体方程的研究历程

**这条推导链上有三个不同的问题。** 碰撞使分子之间产生关联，单分子分布还能在多长时间内服从 Boltzmann 方程？已知 Boltzmann 方程，能否算出宏观通量的形式？当微观尺度逐渐缩小时，解是否真的收敛到相应的流体解？第 1–6 节回答了第二个问题。第一个和第三个问题需要分别控制两次近似的误差。

### 8.1 从物理模型到数学问题

| 年份 | 研究者 | 推进了哪一步 |
| --- | --- | --- |
| 1872 | Ludwig Boltzmann | 用单分子分布的输运和碰撞描述气体演化，提出 H 定理。[动理学史料](https://www.math.umd.edu/~lvrmr/History/index.shtml) |
| 1900 | David Hilbert | 在第六问题中提出从原子运动过渡到连续介质运动定律的数学任务。气体动理学提供了一条具体路径。[邓煜等，导言](https://arxiv.org/pdf/2503.01800#page=1) |
| 1912 | David Hilbert | 用小参数展开 Boltzmann 方程的解，把非线性问题逐阶化成线性积分方程。[动理学史料](https://www.math.umd.edu/~lvrmr/History/index.shtml) |
| 1916–1917 | Sydney Chapman、David Enskog | 独立发展气体输运理论。用今天的 Chapman–Enskog 写法，局部平衡给出 Euler 方程，一阶修正给出黏性和导热。[Cercignani、Illner、Pulvirenti，§1.2](https://link.springer.com/book/10.1007/978-1-4419-8524-8) |

**两段极限可以分开研究。** 前半段从弹性硬球的 Newton 运动推导 Boltzmann 方程。后半段以 Boltzmann 方程为起点，研究流体极限。后半段内部又有两种不同的证明目标，下面以不可压缩 N–S 极限为主线。

### 8.2 前半段：硬球系统能跟随 Boltzmann 解多久？

[Lanford（1975）](https://link.springer.com/book/10.1007/3-540-07171-7)在 Boltzmann–Grad 稀薄极限下严格导出了短时间内的 Boltzmann 方程。以三维固定体积为例，让粒子数 $N$ 增大、球直径 $d$ 减小，同时保持 $Nd^2$ 固定。粒子总体积趋于零，碰撞效应却仍然存在。困难在于碰撞历史越长，追踪并控制粒子间的关联就越难。

[邓煜、Zaher Hani、Xiao Ma（2024）](https://arxiv.org/abs/2408.07818)把这一推导延伸到相应 Boltzmann 正则解存在的任意给定有限时间区间。更具体的碰前关联问题见 [[cfd-boltzmann_equation#研究进展：从硬球碰撞到宏观流体方程|硬球动力学的长期极限]]。

### 8.3 后半段的强解路线：能否跟随一个已知的光滑流场？

给定一段时间内的光滑流体解，按相应尺度选取气体初态。目标是证明缩放后的 Boltzmann 解在同一段时间内存在，其宏观扰动逼近给定流场。这里要区分**初值大小、空间区域和有效时间**，三者可以分别改进。

| 年份与论文 | 关键进展 | 条件与边界 |
| --- | --- | --- |
| 1989 · [De Masi、Esposito、Lebowitz](https://sites.math.rutgers.edu/~lebowitz/PUBLIST/jllpub-308.pdf) | 在周期区域用渐近展开并控制余项，严格得到不可压缩 N–S 极限。 | 预先给定光滑流体解和与其匹配的动理学初值，在给定的有限时间区间内证明逼近。 |
| 1991 · [Bardos、Ukai](https://doi.org/10.1142/S0218202591000137) | 利用线性化 Boltzmann 算子的谱分析，在三维全空间得到全时间的收敛结果。 | 依赖小初值条件。 |
| 2020 · [Gallagher、Tristani](https://arxiv.org/abs/1903.02214) | 在二维和三维，证明只要 N–S 解在给定时间段内光滑，充分小的缩放参数就能让 Boltzmann 解覆盖同一时段。若流体解全局光滑，在相应条件下也可构造全局动理学解。 | 无须额外要求宏观初始速度足够小。周期区域采用与不可压缩极限相容的初值。原始分布仍是全局 Maxwell 分布附近的缩放扰动。 |

例如，若只知道某个三维流场在 $[0,T]$ 光滑，这类结果能说明动理学近似在该区间内有效。它不保证流场在 $T$ 以后仍然光滑。1989 年和 1991 年的工作分别侧重展开余项与谱分析，2020 年的论文在引言中对照了这两条思路。[Gallagher、Tristani，导言第 1–2 页](https://arxiv.org/pdf/1903.02214#page=1)

### 8.4 后半段的弱解路线：没有光滑流场作参照怎么办？

另一种做法是先控制一族 Boltzmann 解的质量、能量和熵，再从中提取收敛的子列，证明极限满足流体方程。关键困难是**弱收敛通常不能直接传递到乘积**。例如，知道速度弱收敛到 $\mathbf u$，仍需证明对流通量中的速度乘积也收敛到 $\mathbf u\otimes\mathbf u$。

| 年份与论文 | 解决了什么问题 |
| --- | --- |
| 1989 · [DiPerna、Lions](https://annals.math.princeton.edu/1989/130-2/p03) | 为一类 Boltzmann 方程建立全局重整化解的存在性与弱稳定性。后续研究由此获得可以在全时间范围内分析的动理学解。 |
| 1991、1993 · Bardos、Golse、Levermore（BGL） | [第一篇](https://www.cmls.polytechnique.fr/perso/golse/Articles/BardosFGLevermore1991.pdf)系统区分不同尺度下的流体方程。[第二篇](https://perso.pages.math.cnrs.fr/users/francois.golse/Articles/BardosFGLevermore1993.pdf)用相对熵研究重整化解，给出带附加条件的收敛结果，其中 N–S 结果涉及离散时间版本。 |
| 2001 · [Lions、Masmoudi](https://doi.org/10.1007/s002050100143) | 将相关论证推进到连续时间的非定常问题，仍有额外的紧性与守恒条件需要验证。 |
| 2004 · [Golse、Saint-Raymond](https://www.cmls.polytechnique.fr/perso/golse/Articles/FGSaintRaymond2004.pdf) | 在三维全空间、有界碰撞核条件下证明，适当缩放的重整化解的扰动极限点由不可压缩 N–S 方程的 Leray 弱解描述。 |
| 2009 · [Golse、Saint-Raymond](https://arxiv.org/abs/0808.0039) | 将结果从先前处理的 Maxwell 分子推广到满足 Grad 角截断条件的硬势，允许碰撞核随相对速率增长。 |
| 2010 · [Levermore、Masmoudi](https://math.nyu.edu/~masmoudi/Lever-Mas.pdf) | 在二维及以上周期区域，针对包括一类软势在内的更广泛碰撞核，得到耦合温度演化的不可压缩 N–S–Fourier 全局弱解极限。 |

这里的“每个极限点都是弱解”允许不同子列得到不同的极限。它本身不推出三维弱解的唯一性或全局光滑性。两条路线的成果不能简单按年份排成一条前后依赖的证明链。

### 8.5 2025 年究竟接上了哪两段？

**为什么需要前半段的长期结果？** 在不可压缩扩散尺度下，固定一段宏观时间，随着平均自由程缩短，对应的粒子碰撞次数会越来越多。只保证最初一小段时间内的粒子近似，无法覆盖流体极限需要的观察区间。还要让两段定理使用相容的空间区域、初始数据和尺度参数。[邓煜等，导言第 2–3 页](https://arxiv.org/pdf/2503.01800#page=2)

邓煜、Hani、Ma 在 2025 年的 [*Hilbert’s sixth problem: derivation of fluid equations via Boltzmann’s kinetic theory*](https://arxiv.org/abs/2503.01800) 中把长期推导推广到二维、三维周期区域。下面按论文里的定理编号看实际用到的结果。

| 论文位置 | 采用的结果 | 得到的结论 |
| --- | --- | --- |
| [定理 1](https://arxiv.org/pdf/2503.01800#page=3) | 三位作者将 2024 年的硬球动力学结果推广到周期区域，控制粒子分布和 Boltzmann 解的误差。 | 两个流体极限共用的微观起点。 |
| [命题 1.6 → 定理 2](https://arxiv.org/pdf/2503.01800#page=7) | 接入 Gallagher–Tristani 的光滑解极限，采用接近全局平衡、与不可压缩极限相容的初态。 | 从硬球系统得到**不可压缩 Navier–Stokes–Fourier 方程**。 |
| [命题 1.8 → 定理 3](https://arxiv.org/pdf/2503.01800#page=10) | 接入 Caflisch（1980）的可压缩 Euler 极限及 Guo–Jang–Jiang、Jiang–Luo–Tang 的后续推广。 | 从硬球系统得到**可压缩 Euler 方程**。 |

回看第 6 节，Chapman–Enskog 在可压缩尺度下保留一阶耗散，得到黏性和导热为 $O(\mathrm{Kn})$ 的方程。定理 2 则同时缩小马赫数和 Knudsen 数、延长观察时间，使黏性在不可压缩极限中仍然可见。**前者解释通量的物理来源，后者证明特定尺度下的粒子统计量确实收敛到流体解。**

### 8.6 理论关系示意图

```mermaid
flowchart TD
    A["Newton 分子运动方程"] --> B["Liouville 方程"]
    B --> C["BBGKY 层级方程"]
    C -->|"稀薄气体极限、分子混沌假设"| D["Boltzmann 方程"]
    D -->|"Chapman-Enskog 零阶展开"| E["Euler 方程"]
    D -->|"Chapman-Enskog 一阶展开"| F["Navier-Stokes-Fourier 方程"]
    D -->|"Chapman-Enskog 二阶展开"| G["Burnett 方程"]
    F --> H["DNS"]
    F -->|"空间滤波与封闭"| I["LES"]
    F -->|"雷诺平均与封闭"| J["RANS"]
```

## 资料来源

- 永公街的小魚，[《Chapman–Enskog理论》](https://zhuanlan.zhihu.com/p/704089039)，知乎，2024-06-18。主线包括尺度分离、正常解、逐阶匹配、一阶分布以及宏观本构关系。
- Mehran Kardar，MIT 8.333 *Statistical Mechanics I*，2013。[第 10 讲](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/resources/lecture-10/)用于核对压力张量、热流和内能方程。[第 11 讲](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/resources/lecture-11/)式 III.93–111 用于核对局部平衡及一阶驱动项。该讲后续使用弛豫时间近似，本文保留完整的线性化碰撞算子。
- François Golse，[The Boltzmann Equation and Its Hydrodynamic Limits](https://www.cmls.polytechnique.fr/perso/golse/Surveys/FGHdBookEvEq.pdf#page=59)，2005，第 5.2 节。用于核对时间导数的消去、线性化碰撞方程、输运系数与可压缩极限。
