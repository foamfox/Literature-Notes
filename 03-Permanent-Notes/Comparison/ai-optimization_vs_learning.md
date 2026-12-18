---
type: permanent
subtype: comparison
source: web/ai
status: 🟢成熟
created: "2026-12-14"
modified: "2026-12-15"
aliases: [优化与学习, 优化与机器学习的区别, Optimization vs Learning, 数学优化与统计学习, 优化与学习的嵌套关系]
tags: [optimization, machine-learning, statistical-learning, generalization, Bayesian-optimization, CFD]
domain: [数学优化, 统计学习, 气动设计]
compared-entities: [数学优化, 机器学习]
comparison-type: mixed
source-literature:
  - Mitchell (1997), Machine Learning
  - Boyd and Vandenberghe, Convex Optimization
  - Goodfellow, Bengio and Courville (2016), Deep Learning
  - scikit-learn, Nearest Neighbors and Cross-validation
  - García-García, García-Ródenas and Codina (2020), Surrogate-based optimization
  - Frazier (2018), A Tutorial on Bayesian Optimization
  - Elmachtoub and Grigas, Smart Predict then Optimize
---

# 优化与学习（Optimization vs. Learning）

**优化问的是，给定目标和约束，能找到多好的解？学习问的是，获得经验后，系统完成某项任务的表现改善了多少？** 两者都可以是整个项目的目标，也都可以是其中一步。判断时，先说清当前讨论哪一层、这一层要交付什么、用什么衡量成败。

以翼型设计为例，工程师要的是一个升力系数更高的可行翼型。为了少做几次昂贵的 CFD 计算，可以先学会预测翼型的升力系数。为了训练这个预测模型，又要优化模型参数。这就形成了**优化 → 学习 → 优化**的嵌套。

## 1. 同一套程序，为什么既在优化又在学习

### 1.1 SBO 中的三层任务

代理模型优化（Surrogate-Based Optimization，SBO）用计算成本较低的模型辅助搜索昂贵目标。以下取一种具体实现，固定来流和攻角，用多项式响应面近似 CFD 给出的升力系数 $C_L$，在满足几何、阻力和力矩约束的前提下提高升力。[García-García 等，§2 与算法 1](https://doi.org/10.1007/s11081-020-09526-7)

| 层级 | 这一层在问什么 | 改变什么 | 用什么判断结果 |
| --- | --- | --- | --- |
| 外层 · 设计优化 | 哪个可行翼型的升力更高？ | 翼型几何参数 $\mathbf d$ | 相同 CFD 预算下，复算确认的最佳可行 $C_L$ |
| 中层 · 代理模型学习 | 已有 CFD 样本能否帮助预测新翼型？ | 从几何到升力的预测函数 $\hat C_L$ | 在关注的设计区域内，未参与拟合的样本上预测误差多大 |
| 内层 · 参数优化 | 给定数据、模型形式和损失，哪组系数拟合得最好？ | 响应面系数 $\boldsymbol\theta$ | 训练目标达到的值、距最小值还有多远 |

记 $\mathcal D$ 为可行设计集合，第 $t$ 轮已有样本为 $D_t=\{(\mathbf d_i,C_{L,i})\}_{i=1}^{n_t}$。$\mathbf d$ 是**一个翼型的形状参数**，$\boldsymbol\theta$ 是**描述多种翼型的模型系数**。即使两个优化都用梯度法，它们对不同的变量求导。

**外层**希望求得

$$
\mathbf d^\star\in\arg\max_{\mathbf d\in\mathcal D} C_L^{\mathrm{CFD}}(\mathbf d).
$$

**中层**用样本建立一个便宜的预测函数。例如，只用一个无量纲几何参数 $u$ 时，可取二次响应面

$$
\hat C_L(u;\boldsymbol\theta)=\theta_0+\theta_1u+\theta_2u^2.
$$

**内层**固定这一轮的数据，求解

$$
\boldsymbol\theta_t\in\arg\min_{\boldsymbol\theta}
\underbrace{\frac{1}{n_t}\sum_{i=1}^{n_t}
\left[\hat C_L(\mathbf d_i;\boldsymbol\theta)-C_{L,i}\right]^2}_{J_t(\boldsymbol\theta)}.
$$

这里固定损失函数，调节系数使损失值变小。若改用绝对误差、给某些工况加权或更换响应面阶数，交给求解器的问题也随之改变。是否值得这样改，要看中层的预测表现和外层的设计收益。

### 1.2 层级关系与执行顺序

上面的箭头表示任务之间的包含关系。实际计算时，外层会反复调用中层，中层每次拟合又会调用内层。

```text
外层优化  在 CFD 预算内寻找高升力的可行翼型
├─ 初始采样，计算各翼型的升力与约束，得到 D₀
├─ 重复以下步骤，直到预算用完或达到停止条件
│  ├─ 学习  用当前样本建立代理模型
│  │  ├─ 优化  固定训练数据，求使损失最小的模型系数 θ
│  │  └─ 检查  在留出样本上评估预测误差
│  ├─ 优化  固定已拟合的模型，选择下一个要计算的翼型 d
│  └─ 求值  用 CFD 复核新翼型的性能与约束，把结果加入样本集
└─ 交付  比较经 CFD 确认的可行方案，返回其中表现最好的一个
```

**加点时的优化和训练时的优化是两个独立的子问题。** 训练时固定样本，搜索模型参数 $\boldsymbol\theta$。加点时固定模型，搜索候选几何 $\mathbf d$。例如，按代理预测值加点时，会优先计算预测升力较高的候选。采用[[cfd-Bayesian_optimization|贝叶斯优化]]时，还可以最大化期望改进（EI），让模型不确定但有潜力的区域也有机会被评估。[Frazier，算法 1 与 §4.1](https://arxiv.org/pdf/1807.02811)

一次新的 CFD 计算能同时提供两种反馈。把计算结果与**加点前**的预测比较，可以检查模型在这个点上错了多少。把结果与历史最佳可行值比较，可以判断设计有没有改善。加点由策略主动选择，这些点上的误差未必代表整个设计空间的平均误差。

### 1.3 把讨论范围换一下

- 如果项目只要求根据历史 CFD 数据交付一个升力预测器，**学习就是外层任务**。训练中的最小二乘求解仍然是内层优化。
- 如果项目要求交付一个经 CFD 确认的翼型，**设计优化就是外层任务**。代理模型只需有效帮助选点，未必需要在整个设计空间处处最准确。
- 如果直接用 CFD 搜索，可以省略代理学习。若用固定距离度量的 [K 近邻](https://scikit-learn.org/stable/modules/neighbors.html)预测，拟合时可以只保存样本或建立索引，也不一定要优化一组权重。

因此，三层结构来自本例选用的求解方案。**优化和学习的含义保持不变，改变的是它们在当前任务中的角色。** 是否随机、是否迭代都不能区分二者。即使拟合过程完全确定，换一批训练数据，估计出的响应面也可能随之改变。

## 2. 有经验、有改进，为什么还要区分两者

按照 [Mitchell（1997）](https://www.cs.cmu.edu/~tom/mlbook.html) 的宽泛定义，若程序通过经验 $E$，改善了它在任务 $T$ 上由指标 $P$ 衡量的表现，就可以在这个意义下谈学习。定义原文见 [《Deep Learning》§5.1](https://www.deeplearningbook.org/contents/ml.html)。同一份 CFD 历史可以用来检验不同命题。

| 任务 $T$ | 经验 $E$ | 性能 $P$ 与对照方法 |
| --- | --- | --- |
| 在本次搜索中返回一个好翼型 | 到目前为止评估过的候选 | 最佳可行 $C_L$ 相对初始设计提高多少 |
| 预测新翼型的升力 | 用于训练的几何与 CFD 结果 | 增加训练数据前后，在同一批独立翼型上比较 RMSE |
| 利用过去项目提高搜索效率 | 多个历史任务的搜索记录 | 在同一批新任务、相同求值预算下，比较使用和不使用历史记录的搜索器 |

第一行的表现也可以随经验改善。问题在于，**找到过更好的翼型，能否证明程序更会寻找翼型了？**

设程序始终独立随机抽取候选，得分 $S_i$ 均匀分布在 $[0,1]$。它只保留最高分 $B_n=\max_{i\le n} S_i$，从不调整下一次的抽样规则。因为 $\Pr(B_n\le s)=s^n$，所以

$$
\mathbb E[B_n]=\int_0^1(1-s^n)\,\mathrm ds=\frac{n}{n+1}.
$$

尝试次数从 1 增加到 9，再增加到 99，历史最好成绩的期望从 0.50 升到 0.90、0.99。下一次候选的期望分数始终为 0.50。程序保存好方案的能力让它受益于更多尝试，但提出新候选的规则没有改善。

如果声称历史数据提高了搜索效率，就需要同预算对照。若只想在当前任务内学好代理模型，则不必额外证明它能迁移到其他项目。

## 3. 为什么内层优化得更好，中层预测可能更差

设 $\ell$ 是单个样本的损失。对给定训练集 $D$，求解器可以直接计算经验风险 $\hat R_D$。预测任务真正关心的是新样本来自目标分布 $\mathcal Q$ 时的总体风险 $R$。

$$
\hat R_D(\theta)=\frac1n\sum_{i=1}^n\ell(f_\theta(x_i),y_i),
\qquad
R(\theta)=\mathbb E_{(X,Y)\sim\mathcal Q}[\ell(f_\theta(X),Y)].
$$

当训练目标就是 $\hat R_D$ 时，把它降到最小也只能保证在给定模型范围内拟合了这份数据。总体分布通常未知，需用独立样本估计 $R$。[《Deep Learning》§8.1](https://www.deeplearningbook.org/contents/optimization.html)

下面构造一个可以精确计算总体风险的问题。设 $X$ 与噪声 $\varepsilon$ 相互独立，各自以相同概率取 $-1$ 或 $1$。真实关系为

$$
Y=2X+\varepsilon,\qquad f_w(X)=wX.
$$

为便于手算，将截距固定为零。平方损失下，因 $\mathbb E[X\varepsilon]=0$、$X^2=\varepsilon^2=1$，有

$$
R(w)=\mathbb E[(Y-wX)^2]=(2-w)^2+1.
$$

所以总体风险在 $w=2$ 时最小，最小值为 1。即使知道真实斜率，也无法提前猜中独立噪声的正负。

### 3.1 固定数据，把优化问题解得更精确

假设恰好抽到两条样本 $(-1,-3)$ 和 $(1,3)$。这两次噪声的方向都让直线看起来更陡。训练误差为

$$
\hat R_D(w)=\frac{(-3+w)^2+(3-w)^2}{2}=(3-w)^2.
$$

按训练 MSE 做梯度下降，从 $w_0=0$ 开始，固定步长 $\eta=1/3$。每次用相同的两个点，迭代完全确定。

$$
w_{k+1}=w_k-\tfrac13\cdot2(w_k-3)=\tfrac13w_k+2.
$$

| 迭代位置 | 斜率 $w$ | 训练 MSE | 总体风险 |
| --- | ---: | ---: | ---: |
| 初始 | $0$ | $9$ | $5$ |
| 第 1 步 | $2$ | $1$ | $1$ |
| 第 2 步 | $8/3$ | $1/9$ | $13/9$ |
| 收敛极限 | $3$ | $0$ | $2$ |

第一步恰好经过总体最优点。继续迭代，训练误差降为零，预测新样本的平均平方误差却从 1 升到 2。直接求最小二乘解也会得到 $w=3$。**求解器精确完成了任务，有限样本碰巧给出了偏离总体的斜率。**

这里能知道哪一步最好，是因为事先规定了数据分布。真实任务可用验证集选择停止时刻，最后再用独立测试集评估。不能反复查看测试分数来选迭代次数。[早停法，§7.8](https://www.deeplearningbook.org/contents/regularization.html) · [验证集与测试集的分工](https://scikit-learn.org/stable/modules/cross_validation.html)

### 3.2 保持求解方法不变，增加独立经验

现在每次独立抽取 $n$ 条样本，每次都精确求出最小二乘解。由 $X_i^2=1$ 得

$$
\hat w_D=\frac{\sum_i X_iY_i}{\sum_i X_i^2}
=2+\frac1n\sum_i X_i\varepsilon_i.
$$

各项 $X_i\varepsilon_i$ 独立、均值为零、方差为 1，故 $\mathbb E_D[\hat w_D]=2$，$\operatorname{Var}_D(\hat w_D)=1/n$。对不同训练集再取平均，

$$
\mathbb E_D[R(\hat w_D)]
=1+\mathbb E_D[(\hat w_D-2)^2]
=1+\frac1n.
$$

![固定样本时训练误差和总体风险的最小点不同。增加独立样本时，平均总体风险逐渐接近噪声下限。](../../06-Assets/ai-optimization_vs_learning.png)

左图横轴是斜率，沿曲线移动代表在同一份数据上改变解。右图横轴是独立样本数，每个点都对应精确求解后再对训练集取平均。$n=2$ 时右图为 1.5，左图那一份特殊样本拟合后的总体风险为 2，二者的平均范围不同。

本例给出了可以直接验证的 E、T、P 关系。经验是 $n$ 条独立样本，任务是预测同分布的新 $Y$，性能取平均平方误差，越低越好。**把原来的两个点各复制 100 次不会改变斜率，也不会获得 200 条独立样本的效果。** $1+1/n$ 是本例在给定假设下的精确结果，其他问题不一定按这个速度改善，单次新增样本也可能使表现暂时变差。

## 4. 为什么中层预测更准，外层设计可能更差

假设只有三个可行翼型，工况相同，参考值来自同一评估方法。以下为自构造数据，没有使用实际 CFD 结果。用两个代理模型分别预测，再各自选择预测 $C_L$ 最高的翼型。

| 候选翼型 | 参考 $C_L$ | 模型 A | 模型 B |
| --- | ---: | ---: | ---: |
| 甲 | 1.00 | 1.00 | 0.95 |
| 乙 | 1.10 | 1.12 | 1.05 |
| 丙 | 1.12 | 1.11 | 1.07 |

- **模型 A** 的 RMSE 为 $\sqrt{(0^2+0.02^2+0.01^2)/3}\approx0.0129$。它选乙，实际可得 1.10，比最优的丙少 0.02。
- **模型 B** 的 RMSE 为 0.05。它对三个设计都低估 0.05，却保留了排序，选中丙，决策损失为零。

设 $\hat{\mathbf d}$ 是代理推荐的设计，$\mathbf d^\star$ 是候选集内参考评价最好的设计。可用下式衡量因选错方案而损失的升力系数：

$$
\Delta C_L=C_L(\mathbf d^\star,c)-C_L(\hat{\mathbf d},c).
$$

平均预测误差把三个点都算进去，最终选型只取决于谁排第一。如果还有 $C_L\ge1.10$ 的硬约束，模型 B 会把乙、丙也判成不满足，此时只保持排序又不够了。[Elmachtoub 与 Grigas](https://arxiv.org/pdf/1710.08005)将预测造成的决策损失直接纳入模型评价。

## 5. 换一个问题，怎样判断当前在讨论哪一层

| 检查项 | 优化 | 学习 |
| --- | --- | --- |
| 当前命题 | 给定目标和约束，哪个解更好？ | 给定经验，执行任务的表现如何变化？ |
| 要说明的条件 | 决策变量、可行域、目标函数、计算预算 | 经验来源、任务范围、性能指标、评价样本 |
| 典型证据 | 约束满足程度、目标改善量、最优性界 | 与基线相比，目标任务上的误差或收益变化 |
| 单独不足以证明的事 | 目标值降低不能证明预测能力变好 | 预测误差降低不能证明最终设计更好 |

**先确认交付物，再确认评价标准。** 在 SBO 中，交付翼型就看经复核的设计性能，交付代理模型就看目标区域的样本外表现，求解一轮拟合问题就看当前训练目标。三者可以共用一份数据，各自需要不同的证据。

## 6. 知识关联与资料来源

- [[stat-linear_regression|线性回归]]推导了如何用最小二乘法确定模型系数，对应第 1 节的内层优化。
- [[stat-loo|留一交叉验证]]说明怎样估计代理模型的样本外误差，以及何时需要整组留出。
- [[cfd-Bayesian_optimization|贝叶斯优化]]进一步讨论怎样根据模型的预测值和不确定性选择下一次计算的位置。

1. Tom M. Mitchell（1997），[Machine Learning](https://www.cs.cmu.edu/~tom/mlbook.html)，McGraw-Hill，§1.1。E、T、P 的定义对照下列教材 §5.1。
2. Stephen Boyd、Lieven Vandenberghe，[Convex Optimization 课程讲义](https://web.stanford.edu/~boyd/cvxbook/bv_cvxslides.pdf#page=4)，第 1 章。决策变量、目标、约束与最优解。
3. Ian Goodfellow、Yoshua Bengio、Aaron Courville（2016），*Deep Learning*，[§5.1–5.2 学习与泛化](https://www.deeplearningbook.org/contents/ml.html)、[§7.8 早停](https://www.deeplearningbook.org/contents/regularization.html)、[§8.1 学习与纯优化的区别](https://www.deeplearningbook.org/contents/optimization.html)。
4. scikit-learn 开发团队，[Nearest Neighbors](https://scikit-learn.org/stable/modules/neighbors.html) 与 [Cross-validation](https://scikit-learn.org/stable/modules/cross_validation.html)。近邻法的训练方式与分组评估。
5. José Carlos García-García、Ricardo García-Ródenas、Esteve Codina（2020），[A surrogate-based cooperative optimization framework for computationally expensive black-box problems](https://doi.org/10.1007/s11081-020-09526-7)，*Optimization and Engineering*，21，1053–1093。§2 给出代理模型优化的一般流程。
6. Peter I. Frazier（2018），[A Tutorial on Bayesian Optimization](https://arxiv.org/abs/1807.02811)。高斯过程、采集函数与期望改进。
7. Adam N. Elmachtoub、Paul Grigas，[Smart “Predict, then Optimize”](https://arxiv.org/abs/1710.08005)。预测误差与下游决策损失的区别。

SBO 翼型流程、随机搜索、两点回归和三个翼型的选型对比均为教学示例。第 3 节的图由公式生成，未执行实际 CFD 计算。
