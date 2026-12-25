---
type: permanent
subtype: concept
source: web/ai
status: 🟢成熟
created: "2026-12-22"
aliases: [多层感知机, MLP, Multilayer Perceptron]
tags: [机器学习, 神经网络, MLP, 激活函数, 反向传播]
domain: [机器学习, 深度学习]
related-concepts: [前馈神经网络, 全连接层, 逻辑回归, 通用逼近定理, 贝叶斯优化]
source-literature: [Dive into Deep Learning, Deep Learning, Deep Learning Tutorials, scikit-learn, 多层感知机（MLP）简介]
---

# 多层感知机（Multilayer Perceptron，MLP）

**多层感知机是一类全连接前馈神经网络。** 它用一个或多个隐藏层把输入变换为新特征，再用输出层根据这些特征预测类别或数值。全连接指每个单元都接收上一层所有单元的输出，前馈指计算沿输入、隐藏层、输出的方向进行，没有反馈环路。人工神经网络（ANN）是涵盖 MLP 在内的更大类别。[1, 2]

## 1. 隐藏层学到了什么

考虑异或（XOR）问题。只有当两个开关的状态不同时，灯才亮。把四种状态画在单位正方形上，亮灯的两个点占据一条对角线，灭灯的两个点占据另一条。两条对角线的中点相同，任何一条直线都无法把这两类点分开。[1, 2]

换一种表示就容易了。令 $\operatorname{ReLU}(u)=\max(0,u)$，手工给两个隐藏单元设置相反的权重，分别检测“第一个开关开、第二个关”和“第二个开关开、第一个关”。

$$
h_1=\operatorname{ReLU}(x_1-x_2),\qquad
h_2=\operatorname{ReLU}(x_2-x_1),\qquad
s=h_1+h_2.
$$

| 输入 $(x_1,x_2)$ | $h_1$ | $h_2$ | 得分 $s$ | $s>0.5$ 时判为亮 |
| --- | ---: | ---: | ---: | --- |
| $(0,0)$ | 0 | 0 | 0 | 灭 |
| $(0,1)$ | 0 | 1 | 1 | 亮 |
| $(1,0)$ | 1 | 0 | 1 | 亮 |
| $(1,1)$ | 0 | 0 | 0 | 灭 |

两个灭灯样本现在都落在隐藏空间的原点。一条直线 $h_1+h_2=0.5$ 就能分开两类。这里的得分恰好是 $|x_1-x_2|$。如果去掉 ReLU，两个差值相加恒为零。这个算例展示了一组可行权重，实际训练时通常由数据决定权重。

## 2. 从一批输入算到输出

沿用 Theano 示例的约定，每行是一个样本。设批量大小为 $B$，每个样本有 $d$ 个特征，隐藏层有 $m$ 个单元，输出维数为 $k$。用 $\phi$ 表示逐元素作用的非线性激活函数，单隐藏层 MLP 的前向计算为 [1, 3]

$$
\begin{aligned}
H &= \phi(XW_1+b_1),\\
Z &= HW_2+b_2.
\end{aligned}
$$

| 步骤 | 权重与偏置 | 结果 | Theano 示例 |
| --- | --- | --- | --- |
| 输入 | 无 | $X$ 为 $B\times d$ | 每张图片展平成一行 |
| 隐藏层 | $W_1$ 为 $d\times m$，$b_1$ 长度为 $m$ | $H$ 为 $B\times m$ | `HiddenLayer` 逐元素应用 $\tanh$ |
| 输出层 | $W_2$ 为 $m\times k$，$b_2$ 长度为 $k$ | $Z$ 为 $B\times k$ | `LogisticRegression` 对每行得分应用 softmax |

$W_1$ 的第 $j$ 列给出第 $j$ 个隐藏单元对全部输入特征的权重。偏置对每行重复相加，结构图中标为 $+1$ 的常数节点就是把偏置写成连接权重的一种画法。若改用列向量 $x$ 表示单个样本，同一组权重写作 $W_1^{\mathsf{T}}x+b_1$，此时偏置也写成列向量。

**怎样数层和参数？** 输入、隐藏、输出共三层，其中两层有可训练参数。称为“单隐藏层 MLP”可以避开计数差异。原教程的 MNIST 手写数字示例用 $28\times28$ 个像素、500 个隐藏单元和 10 个类别，参数总数为 [3]

$$
(d+1)m+(m+1)k
=785\times500+501\times10
=397\,510.
$$

批量大小 $B$ 不出现在式中，因为同一层的所有样本共用一套权重和偏置。

### 为什么要在两层之间加非线性

若 $\phi(u)=u$，代入第二层可得

$$
Z=(XW_1+b_1)W_2+b_2
  =X(W_1W_2)+(b_1W_2+b_2).
$$

右边仍是一次仿射变换。即使在最后加上 softmax，两类得分相等的边界仍由输入的线性方程给出。隐藏层的非线性让网络能够像异或算例那样改变样本的相对位置。[1]

| 激活函数 | 值域 | 导数及其对训练的影响 |
| --- | --- | --- |
| sigmoid 函数 $\sigma(u)=1/(1+e^{-u})$ | $(0,1)$ | $\sigma'(u)=\sigma(u)(1-\sigma(u))$，最大为 $1/4$，两端渐趋饱和 |
| $\tanh(u)$ | $(-1,1)$ | 导数为 $1-\tanh^2(u)$，原点处为 1，两端也趋近 0 |
| $\operatorname{ReLU}(u)$ | $[0,\infty)$ | 正半轴导数为 1，负半轴为 0，原点处不可导 |

$\tanh$ 关于原点对称，但一批输入如果全为正，输出均值也会为正。仅凭对称性无法判断它和 sigmoid 在具体任务上的优劣。两者进入饱和区时，经过该单元传回的梯度会衰减。[1, 2]

**表达能力的边界。** 通用逼近定理的一种形式说明，在紧集上，对任意连续实值函数和任意给定的正误差容限，都存在足够宽、带偏置的单隐藏层网络，用 sigmoid 隐藏单元和线性输出就能在整个集合上逼近目标函数。定理没有给出实际需要的宽度，也不保证训练能找到这组参数或模型能在新样本上取得低误差。[1, 2]

## 3. 输出和损失由预测任务决定

$Z$ 是输出层的原始数值。下表以其中一行 $z$ 为例。分类时，归一化前的得分也称为 logits。[2, 4]

| 预测目标 | 如何解释输出 | 常用损失 |
| --- | --- | --- |
| 回归，如预测压气机压比 | 直接取标量 $z$ 作为预测值 | 均方误差 |
| 二分类，如判断图片是不是数字 7 | 一个得分，正类概率为 $\sigma(z)$ | 二元交叉熵 |
| 互斥多分类，如识别 0 到 9 中的一个数字 | $k$ 个得分，$p_j=e^{z_j}/\sum_{\ell=1}^{k}e^{z_\ell}$，各类概率之和为 1 | 多类交叉熵 |
| 多标签，如一张图中可同时有多个物体 | 每个标签分别用 $\sigma(z_j)$，各标签概率之和无需等于 1 | 逐标签二元交叉熵 |

对压比回归，如果只输出一个数却沿用 softmax，结果恒为 $e^z/e^z=1$，所有工况都会得到相同预测。

### 训练时怎样调整隐藏层

以 MNIST 的互斥分类为例，$p_{i,y_i}$ 表示模型给第 $i$ 个样本真实类别分配的概率。原教程把平均负对数似然和权重正则项相加，得到优化目标 [3]

$$
J(\theta)=-\frac1B\sum_{i=1}^{B}\log p_{i,y_i}
+\lambda_1\sum_{w\in\mathcal W}|w|
+\lambda_2\sum_{w\in\mathcal W}w^2.
$$

这里 $\theta$ 包含两层的权重和偏置，$\mathcal W$ 包含两个权重矩阵的所有元素，正则项不惩罚偏置。教程默认 $\lambda_1=0$、$\lambda_2=10^{-4}$，因此只启用平方惩罚。

1. **前向传播**计算隐藏特征、各类概率和损失。即使两次都分对了，真实类别概率从 0.6 提高到 0.9，单样本交叉熵仍会从约 0.511 降到 0.105，分类错误率则保持为零。
2. **反向传播**用链式法则从损失逐层计算梯度。输出层依赖 $H$，而 $H$ 依赖 $W_1,b_1$，所以类别标签也能指导隐藏层学习特征。[2]
3. **小批量随机梯度下降（SGD）**用当前批次的梯度更新参数，$\theta\leftarrow\theta-\eta\nabla_\theta J$，其中 $\eta$ 为学习率。换一批样本后重复计算。[3]

附件中 `MLP` 引用了 `negative_log_likelihood` 和 `errors`，但所列的 `LogisticRegression` 片段省去了这两个方法。原教程分别用它们计算平均负对数似然和误分类比例。前者参与训练，后者用于评估。[3, 5]

## 4. 知识关联

- [[逻辑回归]] — 对二分类 MLP 固定隐藏层后，单输出 sigmoid 分类器就是以隐藏特征为输入的逻辑回归。
- [[cfd-Bayesian_optimization|贝叶斯优化]] — 可以把隐藏层宽度、学习率等作为搜索变量，把每次训练后的验证集误差作为待最小化的黑箱目标。网络内部的权重仍由训练算法更新。

## 5. 资料来源

1. Aston Zhang、Zachary C. Lipton、Mu Li、Alexander J. Smola，[《动手学深度学习》英文版 §4.1 Multilayer Perceptrons](https://d2l.ai/chapter_multilayer-perceptrons/mlp.html)。矩阵维度、非线性、异或问题与激活函数。本文异或算例另取了一组权重。
2. Ian Goodfellow、Yoshua Bengio、Aaron Courville，[Deep Learning，第 6 章 Deep Feedforward Networks](https://www.deeplearningbook.org/contents/mlp.html)，MIT Press，2016。§6.1–6.3 讨论异或、输出单元和隐藏单元，§6.4.1 与 §6.5 分别讨论通用逼近和反向传播。
3. LISA lab，[Multilayer Perceptron](https://deeplearningtutorials.readthedocs.io/en/latest/mlp.html) 与 [Classifying MNIST digits using Logistic Regression](https://deeplearningtutorials.readthedocs.io/en/latest/logreg.html)，Deep Learning Tutorials。核对 Theano 示例的网络结构、损失、评估方法和参数更新，未复跑训练。
4. scikit-learn 开发团队，[Neural network models (supervised)](https://scikit-learn.org/stable/modules/neural_networks_supervised.html)。分类、多标签与回归的输出约定。
5. 北漂奋斗者转载，[多层感知机（MLP）简介](https://blog.csdn.net/fg13821267836/article/details/93405572)，CSDN，2019-06-23 发布，2019-06-27 更新。用户提供的离线网页，含结构图和 Theano 代码注释。
