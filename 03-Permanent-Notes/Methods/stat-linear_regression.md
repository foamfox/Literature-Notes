---
type: permanent
subtype: method
source: web/ai
status: 🟢成熟
created: "2026-12-14"
modified: "2026-12-18"
aliases: [线性回归, Linear Regression, 普通最小二乘回归, OLS 回归]
tags: [statistics, machine-learning, linear-regression, least-squares]
domain: [统计学, 机器学习, 数值方法]
related-methods: [普通最小二乘法, 梯度下降法, 留一交叉验证, 岭回归]
related-equations: [正规方程]
related-concepts: [条件均值, 残差, 多重共线性, 泛化误差]
source-literature: [菜鸟教程, Chenllliang-2019, NIST-SEMATECH, FPP3, Cornell-CS6210, NumPy, scikit-learn]
---

# 线性回归（Linear Regression）

线性回归用特征的加权和估计给定输入时响应变量的平均值。只有一个特征 $x$ 时，模型给出一条直线 $\hat y=b+wx$。**怎样选出这条直线？** 普通最小二乘法（OLS）选取使所有观测点到直线的**竖直偏差平方和**最小的斜率 $w$ 和截距 $b$。

**怎样判断直线够不够用？** 看残差是否还有规律，再用未参与拟合的数据检验预测误差。下面的五个点能说明为什么两步都需要。

## 1. 从五个点算出一条直线

以下是自构造的无量纲数据。对第 $i$ 个样本，残差 $e_i=y_i-\hat y_i$。残差为正表示模型低估了观测值。

| $x_i$ | 观测值 $y_i$ | 拟合值 $\hat y_i$ | 残差 $e_i$ |
| ---: | ---: | ---: | ---: |
| 0 | 1 | 0 | 1 |
| 1 | 3 | 3.5 | −0.5 |
| 2 | 6 | 7 | −1 |
| 3 | 10 | 10.5 | −0.5 |
| 4 | 15 | 14 | 1 |

最小化残差平方和 $\mathrm{RSS}=\sum_i(y_i-b-wx_i)^2$ 时，对 $b$ 和 $w$ 分别求偏导并令其为零，得到 $\sum_i e_i=0$ 和 $\sum_i x_i e_i=0$。第一式说明带截距的拟合直线经过样本中心 $(\bar x,\bar y)$。将 $b=\bar y-w\bar x$ 代入第二式，得到[一元最小二乘解](https://www.itl.nist.gov/div898/handbook/pmd/section4/pmd431.htm)。

$$
w=\frac{\sum_i(x_i-\bar x)(y_i-\bar y)}{\sum_i(x_i-\bar x)^2}
=\frac{35}{10}=3.5,\qquad
b=\bar y-w\bar x=7-3.5\times2=0.
$$

如果所有 $x_i$ 都相同，分母为零。此时只能估计该位置的平均响应，无法从数据中分辨斜率和截距。

![五点拟合图和残差图，两端低估、中间高估](../../06-Assets/stat-linear_regression_residuals.png)

这条直线的 $\mathrm{RSS}=3.5$。若始终预测样本均值 $7$，平方误差和为 $126$，因此决定系数 $R^2=1-3.5/126\approx0.9722$。但看右图，模型在两端都低估了 1，在中间三个点全部高估。**残差总和为零，仍可能在某个区间持续预测偏高。** [NIST 对残差图的说明](https://www.itl.nist.gov/div898/handbook/pmd/section4/pmd441.htm)

这五个点恰好满足 $y=1+1.5x+0.5x^2$。将 $x^2$ 加为一个特征就能消除本例的训练残差。换成含噪声的实测数据，是否保留二次项还要看样本外表现。

## 2. 多元模型中，线性指什么

对 $n$ 个样本、$p$ 个特征，写成

$$
y_i=\beta_0+\sum_{j=1}^{p}\beta_j x_{ij}+\varepsilon_i,\qquad
\mathbb E[\varepsilon_i\mid \mathbf x_i]=0.
$$

- $\beta_0$ 是各特征为零时的条件均值。零点若远离观测范围，不宜直接赋予截距实际意义。
- 在没有交互项和高次项的加性模型中，其他特征固定时，$x_j$ 每增加一个单位，条件均值改变 $\beta_j$ 个响应单位。仅凭观测数据拟合出的系数不能确定因果效应。[Hyndman 与 Athanasopoulos，第 7 章](https://otexts.com/fpp3/regression.html)
- $\varepsilon_i$ 是观测值与真实条件均值之差，通常不可见。残差 $e_i$ 则是观测值与拟合值之差，可直接计算。

**线性指未知系数以一次形式相加。** 上例的 $\beta_0+\beta_1 x+\beta_2 x^2$ 对 $x$ 是曲线，对三个系数仍然线性。此时 $x$ 增加一个单位会同时改变 $x^2$，不能只看 $\beta_1$。例如上例从 $x=1$ 到 $2$ 增加了 3，从 $3$ 到 $4$ 则增加了 5。[NIST 对线性模型的定义](https://www.itl.nist.gov/div898/handbook/pmd/section1/pmd141.htm)

## 3. 怎么求解最小二乘问题

令设计矩阵 $X\in\mathbb R^{n\times(p+1)}$ 的首列全为 1，用于表示截距，其余各列为特征。把参数和观测值分别写成列向量 $\boldsymbol\beta$ 和 $\mathbf y$。直接求解和梯度下降都可以最小化同一个目标，即训练集均方误差的一半。

$$
J(\boldsymbol\beta)=\frac{1}{2n}\|X\boldsymbol\beta-\mathbf y\|_2^2.
$$

### 从残差平方和推导正规方程

按[二次型求导的思路](https://zhuanlan.zhihu.com/p/60719445)，先展开平方。两个交叉项 $\boldsymbol\beta^\top X^\top\mathbf y$ 和 $\mathbf y^\top X\boldsymbol\beta$ 互为转置，都是标量，可以合并。

$$
2nJ(\boldsymbol\beta)
=\boldsymbol\beta^\top X^\top X\boldsymbol\beta
-2\boldsymbol\beta^\top X^\top\mathbf y+\mathbf y^\top\mathbf y.
$$

**第一项求导时，左右两处 $\boldsymbol\beta$ 都要算。** 令 $A=X^\top X$。求导时 $X$ 固定，$A$ 是 $(p+1)\times(p+1)$ 的常矩阵。把二次型写成 $\sum_{i,j=0}^p\beta_i A_{ij}\beta_j$，对 $\beta_k$ 求偏导，左因子在 $i=k$ 时有贡献，右因子在 $j=k$ 时有贡献。

$$
\frac{\partial}{\partial\beta_k}
(\boldsymbol\beta^\top A\boldsymbol\beta)
=\sum_{j=0}^p A_{kj}\beta_j+\sum_{i=0}^p A_{ik}\beta_i
=\big[(A+A^\top)\boldsymbol\beta\big]_k.
$$

因为 $A$ 对称，两项相加得到的梯度为 $2X^\top X\boldsymbol\beta$。交叉项合并后的梯度为 $-2X^\top\mathbf y$，常数项的梯度为零。除以 $2n$，再令梯度为零，就得到**正规方程（Normal Equation）**。

$$
\nabla J(\boldsymbol\beta)=\frac{1}{n}X^\top(X\boldsymbol\beta-\mathbf y),
\qquad
\boxed{X^\top X\hat{\boldsymbol\beta}=X^\top\mathbf y}.
$$

令 $\mathbf e=\mathbf y-X\hat{\boldsymbol\beta}$，正规方程就写成 $X^\top\mathbf e=\mathbf 0$，即残差与 $X$ 的每一列正交。第 1 节中，$X$ 的两列分别是全 1 向量和 $\mathbf x$，所以这恰好是 $\sum_i e_i=0$ 和 $\sum_i x_i e_i=0$。

**为什么梯度为零就能保证平方和最小？** 把系数改动任意向量 $\mathbf d$，拟合值就改动 $X\mathbf d$。它与残差正交，展开平方时交叉项为零，因此

$$
\|\mathbf e-X\mathbf d\|_2^2
=\|\mathbf e\|_2^2+\|X\mathbf d\|_2^2
\geq \|\mathbf e\|_2^2.
$$

### 直接求解

把第 1 节的五个点代入正规方程，第一行对应截距，第二行对应斜率。

$$
\begin{bmatrix}5&10\\10&30\end{bmatrix}
\begin{bmatrix}b\\w\end{bmatrix}
=\begin{bmatrix}35\\105\end{bmatrix}.
$$

第二行减去第一行的两倍，得到 $10w=35$。代回第一行得 $b=0$，与第 1 节一致。此时残差平方和仍为 $3.5$，调整截距或斜率都无法再减小它。

**只有 $X$ 列满秩时，系数才唯一**，此时可写成 $\hat{\boldsymbol\beta}=(X^\top X)^{-1}X^\top\mathbf y$。若列线性相关，就存在非零的 $\mathbf d$ 使 $X\mathbf d=\mathbf 0$。从上面的平方和等式可见，$\hat{\boldsymbol\beta}$ 和 $\hat{\boldsymbol\beta}+\mathbf d$ 给出相同的训练拟合值，都是最小二乘解。[康奈尔大学 CS 6210 讲义](https://www.cs.cornell.edu/courses/cs6210/2025fa/lec/2025-09-24.pdf)

实际计算可直接调用 `np.linalg.lstsq(X, y, rcond=None)`，无需显式求逆。解不唯一时，该函数返回欧氏范数最小的解。[NumPy 文档](https://numpy.org/doc/stable/reference/generated/numpy.linalg.lstsq.html)

### 梯度下降

从初值出发，用同一轮的梯度同时更新所有系数，直至梯度足够小或达到迭代上限。

$$
\boldsymbol\beta^{(t+1)}
=\boldsymbol\beta^{(t)}-\alpha\nabla J(\boldsymbol\beta^{(t)}).
$$

学习率 $\alpha$ 过小会减慢收敛，过大可能使损失振荡甚至发散。检查每轮损失，并在小样本上与直接解对照。[Google 机器学习速成课程](https://developers.google.com/machine-learning/crash-course/linear-regression/gradient-descent)

> [!note] 教程中的梯度为什么多了一个 2？
> [菜鸟教程](https://www.runoob.com/ml/ml-linear-regression.html)的推导取 $J=\mathrm{RSS}/(2n)$，代码对均方误差 $\mathrm{MSE}=\mathrm{RSS}/n$ 求导。两者的最小点相同，后者的梯度是前者的两倍。要保持每一步更新一致，代码中对 MSE 用的学习率 $0.1$，换到 $J$ 上应取 $0.2$。

## 4. 用未参与拟合的数据检查预测

对一组含 $m$ 个样本的评估数据，记其观测均值为 $\bar y_{\mathrm{eval}}$。常用两个指标分别看误差大小和相对表现。

$$
\mathrm{RMSE}=\sqrt{\frac{1}{m}\sum_i(y_i-\hat y_i)^2},\qquad
R^2=1-\frac{\sum_i(y_i-\hat y_i)^2}{\sum_i(y_i-\bar y_{\mathrm{eval}})^2}.
$$

**均方根误差（RMSE）** 与 $y$ 同单位，越小越好。**决定系数（$R^2$）** 衡量平方误差相对评估集均值减少的比例。测试集上可以为负，表示比直接预测该集均值误差还大。若真实值全相同，公式分母为零。[scikit-learn 的评分定义](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html#sklearn.linear_model.LinearRegression.score)

### 复算教程，再独立留出 20 条

模拟数据满足 $y=4+3x+\varepsilon$，其中 $x$ 在 $[0,2)$ 上均匀抽取，噪声为独立标准正态变量。固定随机种子为 0。下面先复现教程的全样本拟合，再新建一个模型，仅使用前 80 条拟合。代码中的 `X` 只包含特征列，`LinearRegression` 默认自行拟合截距。

```python
import numpy as np
from sklearn.linear_model import LinearRegression

rng = np.random.RandomState(0)
X = 2 * rng.rand(100, 1)
y = 4 + 3 * X[:, 0] + rng.randn(100)

full = LinearRegression().fit(X, y)
print(full.intercept_, full.coef_[0], full.score(X, y))

X_train, X_test = X[:80], X[80:]
y_train, y_test = y[:80], y[80:]
model = LinearRegression().fit(X_train, y_train)
pred = model.predict(X_test)
rmse = np.sqrt(np.mean((y_test - pred)**2))
baseline = np.sqrt(np.mean((y_test - y_train.mean())**2))
print(model.score(X_test, y_test), rmse, baseline)
```

本地复算使用 NumPy 2.0.2 和 scikit-learn 1.6.1。

| 拟合及评估方式 | 拟合结果 | 结果解读 |
| --- | --- | --- |
| 教程的 100 条数据全部用于拟合和评分 | $\hat y=4.2222+2.9685x$ | 训练集 $R^2=0.7470$。另按教程从零初始化、学习率 0.1 迭代 1000 次，所得系数与直接解在显示精度内一致 |
| 前 80 条拟合，后 20 条测试 | $\hat y=4.2701+2.9669x$ | 测试集 $R^2=0.7292$，RMSE 为 0.9487 |
| 同一测试集，始终预测训练集均值 | 常数预测 | RMSE 为 1.9537 |

这里有两个均值。$R^2$ 公式用**测试集均值**作事后比较。实际预测新样本时还不知道测试标签，所以常数基线只能从**训练集**估计。本次直线模型在这 20 条上的误差更小，单次划分无法说明换一批样本后误差会波动多少。

## 5. 拟合后要检查什么

| 现象 | 可能原因 | 下一步 |
| --- | --- | --- |
| 残差随特征呈弧形 | 均值模型遗漏了弯曲关系 | 尝试二次项，用同一组验证划分比较误差 |
| 残差随拟合值增大而散开 | 误差方差可能不恒定 | 分区间报告误差，检查按等方差计算的区间是否合适 |
| 某个点显著改变斜率 | 极端工况或记录错误 | 查原始记录，对比保留和移除该点的结果 |
| 样本稍变，系数大幅变动 | 特征近似线性相关 | 检查冗余列，若以预测为主，可比较带系数惩罚的[[岭回归]] |

求出最小二乘解本身无需正态性假设。若要给出经典正态线性模型下的预测区间，还要考虑条件均值形式、误差独立性、等方差和正态性。残差图能提示问题，单张图无法证实全部假设。[NIST 残差分析](https://www.itl.nist.gov/div898/handbook/pmd/section4/pmd44.htm) · [方差检查](https://www.itl.nist.gov/div898/handbook/pmd/section4/pmd442.htm) · [多重共线性](https://scikit-learn.org/stable/modules/linear_model.html#ordinary-least-squares)

样本较少且观测相互独立时，可用 [[stat-loo|留一交叉验证]] 让每条数据都接受一次样本外预测，再汇总计算 RMSE。若目标是预测新设备，同一设备的重复测量应整组留出。预测未来时则按时间顺序验证。超出训练范围的外推需要另找数据检验。[scikit-learn 交叉验证指南](https://scikit-learn.org/stable/modules/cross_validation.html)

## 附录｜原教程的 Python 实现

以下三段代码取自[菜鸟教程《线性回归》](https://www.runoob.com/ml/ml-linear-regression.html)中“使用 Python 实现线性回归”的第 3、4 步。每段都可单独运行，固定随机种子后生成相同的 100 个样本。运行全部示例需要 NumPy、Matplotlib 和 scikit-learn。

### A. 用 scikit-learn 拟合、预测并绘图

原例的 `y` 形状为 `(100, 1)`，所以用 `model.coef_[0][0]` 和 `model.intercept_[0]` 取出斜率与截距。第 4 节把 `y` 写成一维数组，因此少一层索引。

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression

# 生成一些随机数据
np.random.seed(0)
x = 2 * np.random.rand(100, 1)
y = 4 + 3 * x + np.random.randn(100, 1)

# 创建线性回归模型
model = LinearRegression()

# 拟合模型
model.fit(x, y)

# 输出模型的参数
print(f"斜率 (w): {model.coef_[0][0]}")
print(f"截距 (b): {model.intercept_[0]}")

# 预测
y_pred = model.predict(x)

# 可视化拟合结果
plt.scatter(x, y)
plt.plot(x, y_pred, color='red')
plt.xlabel('x')
plt.ylabel('y')
plt.title('Linear Regression Fit')
plt.show()
```

### B. 用 score 计算训练集决定系数

```python
import numpy as np
from sklearn.linear_model import LinearRegression

# 生成一些随机数据
np.random.seed(0)
x = 2 * np.random.rand(100, 1)
y = 4 + 3 * x + np.random.randn(100, 1)

# 创建线性回归模型
model = LinearRegression()

# 拟合模型
model.fit(x, y)
# 计算模型得分
score = model.score(x, y)
print("模型得分:", score)
```

这里拟合和评分用的是同一批样本，得到训练集 $R^2\approx0.7470$。第 4 节另用 20 条留出样本检查预测误差。

### C. 用 NumPy 手写梯度下降并绘图

原例保留了 `LinearRegression` 的导入语句，实际更新参数时只用到 NumPy。每轮先用当前的 $w$ 和 $b$ 算出两个梯度，再更新参数。

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression

# 生成一些随机数据
np.random.seed(0)
x = 2 * np.random.rand(100, 1)
y = 4 + 3 * x + np.random.randn(100, 1)

# 初始化参数
w = 0
b = 0
learning_rate = 0.1
n_iterations = 1000

# 梯度下降
for i in range(n_iterations):
    y_pred = w * x + b
    dw = -(2/len(x)) * np.sum(x * (y - y_pred))
    db = -(2/len(x)) * np.sum(y - y_pred)
    w = w - learning_rate * dw
    b = b - learning_rate * db

# 输出最终参数
print(f"手动实现的斜率 (w): {w}")
print(f"手动实现的截距 (b): {b}")

# 可视化手动实现的拟合结果
y_pred_manual = w * x + b
plt.scatter(x, y)
plt.plot(x, y_pred_manual, color='green')
plt.xlabel('x')
plt.ylabel('y')
plt.title('Manual Gradient Descent Fit')
plt.show()
```

对照 A 和 C，两种方法都得到 $w\approx2.9685$、$b\approx4.2222$。两段程序使用相同的输入，红色和绿色拟合线的位置在图上几乎重合。

## 资料来源

- 菜鸟教程《[线性回归（Linear Regression）](https://www.runoob.com/ml/ml-linear-regression.html)》。依据所提供的离线网页复算模拟数据及梯度下降。五点算例、配图和留出测试为本文补充。
- Chenllliang，《[详解正规方程（Normal Equation）](https://zhuanlan.zhihu.com/p/60719445)》，知乎专栏，2019-03-29 发布，2019-04-06 编辑。第 3 节依据所提供的离线网页整理二次型求导过程，沿用本文的样本数 $n$、特征数 $p$ 和参数 $\boldsymbol\beta$。
- NIST/SEMATECH，*e-Handbook of Statistical Methods*，[线性最小二乘回归](https://www.itl.nist.gov/div898/handbook/pmd/section1/pmd141.htm)、[参数估计](https://www.itl.nist.gov/div898/handbook/pmd/section4/pmd431.htm)与[模型检验](https://www.itl.nist.gov/div898/handbook/pmd/section4/pmd44.htm)。
- Rob J. Hyndman、George Athanasopoulos，*Forecasting: Principles and Practice*，第 3 版，[第 7 章](https://otexts.com/fpp3/regression.html)。参见模型假设、残差分析、影响点及因果解释。
- Cornell University，CS 6210 *Matrix Computations*，[Least squares basics](https://www.cs.cornell.edu/courses/cs6210/2025fa/lec/2025-09-24.pdf)。正规方程与列满秩条件。
- [NumPy 最小二乘接口](https://numpy.org/doc/stable/reference/generated/numpy.linalg.lstsq.html)与 [scikit-learn 线性回归接口](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html)。求解器、截距和评分约定。
