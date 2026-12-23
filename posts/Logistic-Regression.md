---
title: Logistic Regression
tags:
  - MachineLearning
categories:
  - Artificial Intelligence
date: 2026-10-09 23:11:36
katex: true
---

# 概率映射

**逻辑回归（Logistic Regression）** 针对二分类任务，在 [[Linear-Regression|线性回归]] 打分 $z = \boldsymbol{w}^{\top}\boldsymbol{x} + b$（其中特征向量 $\boldsymbol{x}\in\mathbb{R}^d$、权重 $\boldsymbol{w}\in\mathbb{R}^d$、偏置 $b\in\mathbb{R}$）末端接 **Sigmoid 函数**，将无界实数压缩进开区间 $(0,1)$ 作为正类后验概率 $\hat{y} = P(y=1 \mid \boldsymbol{x})$：

$$
\sigma(z) = \frac{1}{1+e^{-z}}, \qquad
\hat{y} = \sigma\left(\boldsymbol{w}^{\top}\boldsymbol{x} + b\right) = \frac{1}{1+e^{-(\boldsymbol{w}^{\top}\boldsymbol{x}+b)}}
$$

![](../assets/logistic-sigmoid.svg)

Sigmoid 严格单调递增且满足 $\sigma(-z) = 1 - \sigma(z)$；取默认阈值 $0.5$ 时，$\hat{y} \ge 0.5$ 等价于线性超平面判定 $z \ge 0$。

> [!note] 为何不直接用阶跃函数，且如何非线性扩展
> 阶跃函数在 $z=0$ 不连续、其余处导数为 $0$ 无法梯度训练；Sigmoid 作为其光滑近似，导数满足 $\sigma'(z) = \sigma(z)(1-\sigma(z))$（中心最高 $0.25$、两端趋零）。线性超平面本身只能分隔线性关系，复杂边界需配合 [[Data-Preprocessing#特征变换|特征构造]] 或改用 [[Decision-Tree|决策树]]。

#  信息论

信息论对离散概率分布不确定度有着定量的刻画。

## 信息熵

先考察单个事件发生时携带的信息量，它需满足两条基本性质：

1. **单调性**：必然事件（概率为 $1$）不消除任何未知，信息量为 $0$。概率越小的罕见事件一旦发生，消除的不确定性越大，信息量越高。
2. **独立可加性**：若两个独立事件同时发生，联合概率满足 $P(A, B) = P(A)P(B)$，两者提供的总信息量应等于各自信息量之和。

同时满足连续单调递减与“概率相乘转为信息相加”的函数形式唯一确定为负对数。单个事件的**自信息（Self-Information）** 由此定义为 $I(x) = -\log P(x)$。

自信息只描述单次观测结果。在采样前度量整个离散分布 $P = (p_1, \dots, p_K)$ 的平均不确定度，需对自信息求数学期望，即得**信息熵（Information Entropy）**：

$$
H(P) = \mathbb{E}_{x \sim P}[-\log P(x)] = -\sum_{k=1}^{K} p_k \log p_k
$$

其中 $K$ 为可能取值的总数，$p_k$ 为第 $k$ 个取值的概率且满足 $\sum_{k=1}^{K} p_k = 1$。由极限 $\lim_{p \to 0^+} p \log p = 0$，约定 $0 \log 0 = 0$，即零概率事件不贡献不确定度。

信息熵恒满足 $0 \le H(P) \le \log K$。当某单一结果概率为 $1$ 时结局完全确定，$H(P)$ 取最小值 $0$。对所有 $p_k > 0$ 的项，由对数函数的严格凹性与琴生不等式有 $\sum_{p_k > 0} p_k \log(1/p_k) \le \log\left(\sum_{p_k > 0} p_k \cdot \frac{1}{p_k}\right) \le \log K$。当且仅当全部 $K$ 个取值呈等概率均匀分布（$p_k = 1/K$）时结果最难预测，$H(P)$ 达到上界 $\log K$。

## 交叉熵

建模预测时真实分布 $P = (p_1, \dots, p_K)$ 往往未知，模型输出的是近似预测分布 $Q = (q_1, \dots, q_K)$。改用模型分布 $Q$ 计算观测事件的自信息 $-\log Q(x)$，仍在真实分布 $P$ 下求数学期望，即得 **交叉熵（Cross-Entropy）**：

$$
H(P, Q) = \mathbb{E}_{x \sim P}[-\log Q(x)] = -\sum_{k=1}^{K} p_k \log q_k
$$

其中 $q_k$ 为模型对第 $k$ 个取值的预测概率且满足 $\sum_{k=1}^{K} q_k = 1$。

## KL 散度

**KL 散度（Kullback-Leibler Divergence）** 定量衡量离散概率分布 $P$ 与近似分布 $Q$ 的差异。

按真实分布 $P$ 采样时，近似分布 $Q$ 的单样本平均负对数似然为交叉熵 $H(P, Q) = -\sum_i p_i \log q_i$。当 $Q = P$ 时，该值不为 $0$，而等于 $P$ 自身的信息熵 $H(P) = -\sum_i p_i \log p_i$。减去这一下界即得KL 散度：

$$
D_{\text{KL}}(P \,\|\, Q) = H(P, Q) - H(P) = \sum_i p_i \log \frac{p_i}{q_i}
$$

该值恒非负，且当 $p_i > 0$ 而 $q_i \to 0$ 时惩罚趋于 $+\infty$。

当 $P$ 固定时，$H(P)$ 为常数，最小化 $D_{\text{KL}}(P \| Q)$ 与最小化交叉熵等价。

KL 散度不满足对称性，即 $D_{\text{KL}}(P \| Q) \neq D_{\text{KL}}(Q \| P)$。

在实际分布拟合任务中，通常固定目标分布 $P$，调整带参模型分布 $Q$ 去逼近 $P$。将 $D_{\text{KL}}(A \| B) = \mathbb{E}_{x \sim A}[\log A(x) - \log B(x)]$ 视作通用的分布差异函数，无论把谁放在第一位置，散度都恒非负且以 $Q = P$ 为唯一零点，因此可构造出两类合法的损失函数。将目标分布放在前的 $\min_Q D_{\text{KL}}(P \| Q)$ 称为**前向 KL（Forward KL）**。将模型分布放在前的 $\min_Q D_{\text{KL}}(Q \| P)$ 称为**反向 KL（Reverse KL）**。

工程上选用哪一种放置顺序，首先取决于**训练样本从哪里采样**，因为处于第一位置的分布决定了最外层期望 $\mathbb{E}$ 的采样来源。

监督学习与预训练只有从真实分布采出的离线样本 $x \sim P$，无法得知真实概率值 $P(x)$，只能计算模型概率 $\log Q(x)$。此时只能采用前向 KL，其中 $\mathbb{E}_{x \sim P}[\log P(x)]$ 与模型参数无关可直接略去，退化为对离线样本求平均 $-\log Q(x)$。

在 [[Large-Language-Models#偏好对齐（RLHF）|RLHF]] 等在线强化学习或变分推断中，输出空间过大而无法遍历 $P$，每步只能由待训练的模型自身在线采样 $x \sim Q$，再调用参考模型评估 $\log P(x)$。此时用采样直接估算出的 $\mathbb{E}_{x \sim Q}[\log Q(x) - \log P(x)]$ 天然就是模型在前的反向 KL。

即便两个方向在数值上都可直接求和（如已知教师词表分布的[[Large-Language-Models#分布蒸馏（白盒）|白盒分布蒸馏]]），只要模型容量或分布族受限、无法在所有位置同时达到 $Q = P$，建模者也会按业务偏好主动选择方向。

以真实分布 $P$ 具有多个分离的高概率峰、而模型分布 $Q$ 受限只能呈单峰形态为例：

- **前向 KL** $\min_Q D_{\text{KL}}(P \| Q) = \sum_i p_i \log \frac{p_i}{q_i}$：期望以真实概率 $p_i$ 为权重。凡是真实可能发生的位置（$p_i > 0$），一旦 $q_i \to 0$ 就会令损失趋于 $+\infty$。而在真实几乎不发生的低概率区（$p_i \approx 0$），即便赋给较大的 $q_i$，乘上近零权重 $p_i$ 后也几乎不产生直接惩罚。因此单峰模型 $Q$ 被迫拉宽分布以罩住 $P$ 的所有高概率峰，哪怕把峰值落在两峰之间的低概率空谷区，表现为**均值覆盖（Mean-Seeking）**。
- **反向 KL** $\min_Q D_{\text{KL}}(Q \| P) = \sum_i q_i \log \frac{q_i}{p_i}$：期望改以模型自身概率 $q_i$ 为权重。凡是真实不发生的位置（$p_i = 0$），一旦赋予 $q_i > 0$ 就会令损失趋于 $+\infty$，迫使 $Q$ 严禁踏入低概率空谷区。反之，若模型主动放弃其中一个真实峰并令该处 $q_i = 0$，由于权重本身归零（由 $0 \log 0 = 0$），丢掉整座峰也不会触发无穷惩罚。因此单峰模型 $Q$ 会收窄分布并锁定单一高概率峰，表现为**众数聚焦（Mode-Seeking）**。

![760](../assets/kl-forward-vs-reverse.svg)

# 交叉熵损失

若把单样本平方误差 $L_{\text{MSE}} = \frac{1}{2}(\hat{y}-y)^2$（真实标签 $y\in\{0,1\}$）接在 Sigmoid 之后，不仅令损失非凸产生局部极小，还会触发严重**梯度消失**：

$$
\frac{\partial L_{\text{MSE}}}{\partial z} = (\hat{y}-y)\,\sigma'(z) = (\hat{y}-y)\,\hat{y}(1-\hat{y})
$$

当真实标签 $y=1$ 而模型极端错误预测 $\hat{y}\approx 0$ 时，误差项 $(\hat{y}-y) = -1$ 虽大，因子 $\hat{y}(1-\hat{y})\approx 0$ 却将总梯度抹零，造成“越自信犯错、更新越停滞”。

将二分类输出视作参数为 $\hat{y}$ 的伯努利分布，单样本命中真实标签 $y\in\{0,1\}$ 的概率为 $\hat{y}^{y}(1-\hat{y})^{1-y}$。设数据集含 $n$ 个独立样本（第 $i$ 个样本标签与预测为 $y_i, \hat{y}_i$），待求参数记作 $\boldsymbol{\theta}=(\boldsymbol{w},b)$，对联合似然 $\prod_{i=1}^n \hat{y}_i^{y_i}(1-\hat{y}_i)^{1-y_i}$ 取对数（避免连乘数值下溢）、添负号再对 $n$ 取平均，即得最小化**二元交叉熵（BCE）**：

$$
J(\boldsymbol{\theta}) = -\frac{1}{n}\sum_{i=1}^{n}\left[y_i\log\hat{y}_i + (1-y_i)\log(1-\hat{y}_i)\right]
$$

每个样本只激活真实类别对应一项：预测越接近标签损失越趋近 $0$，自信判错则损失趋向 $+\infty$；且代入 Sigmoid 后 $J(\boldsymbol{\theta})$ 是关于 $\boldsymbol{\theta}$ 的**凸函数**，消除了局部极小。

# 梯度推导

对单样本损失 $J_i = -[y\log\hat{y}+(1-y)\log(1-\hat{y})]$ 先对 $\hat{y}$ 求导，再乘 $\sigma'(z) = \hat{y}(1-\hat{y})$，分母与 Sigmoid 导数精确相消：

$$
\frac{\partial J_i}{\partial \hat{y}} = \frac{\hat{y}-y}{\hat{y}(1-\hat{y})}
\quad\Longrightarrow\quad
\frac{\partial J_i}{\partial z} = \frac{\partial J_i}{\partial \hat{y}}\cdot \sigma'(z) = \hat{y} - y
$$

自信犯错时的梯度保持在最大幅值而不消失。再对全部 $n$ 个样本平均（$x_{i,j}$ 为第 $i$ 样本第 $j$ 特征），逻辑回归与线性回归在梯度形态上完全统一（如下表；决策阈值 $\tau$ 与分类评估指标详析见 [[Model-Evaluation#分类评估指标|分类评估指标]]）：

| 梯度项 | 线性回归（MSE） | 逻辑回归（交叉熵） |
| --- | --- | --- |
| 权重分量 $w_j$ 梯度 | $\frac{2}{n}\sum_{i=1}^{n}(\hat{y}_i - y_i)x_{i,j}$ | $\frac{1}{n}\sum_{i=1}^{n}(\hat{y}_i - y_i)x_{i,j}$ |
| 偏置 $b$ 梯度 | $\frac{2}{n}\sum_{i=1}^{n}(\hat{y}_i - y_i)$ | $\frac{1}{n}\sum_{i=1}^{n}(\hat{y}_i - y_i)$ |
| 输出 $\hat{y}_i$ 形式 | 线性输出 $\boldsymbol{w}^{\top}\boldsymbol{x}_i + b$ | 概率输出 $\sigma(\boldsymbol{w}^{\top}\boldsymbol{x}_i + b)$ |

# 多分类扩展

扩充至 $K$ 类（$k=1,\dots,K$）时，先由各组参数 $(\boldsymbol{w}_k, b_k)$ 算出未归一化 logits $z_k = \boldsymbol{w}_k^{\top}\boldsymbol{x}+b_k$，再经 **Softmax** 归一化为概率分布（记真实类别为第 $c$ 类、one-hot 标签向量为 $\boldsymbol{y}$，仅 $y_c=1$ 其余 $y_j=0$）：

$$
\hat{y}_k = \frac{e^{z_k}}{\sum_{j=1}^{K}e^{z_j}}, \qquad
L = -\sum_{k=1}^{K}y_k\log\hat{y}_k = -\log\hat{y}_c
$$

分别求导得 $\frac{\partial\hat{y}_c}{\partial z_c} = \hat{y}_c(1-\hat{y}_c)$、$\frac{\partial\hat{y}_c}{\partial z_k} = -\hat{y}_c\hat{y}_k$（$k\ne c$），代入 $-\frac{1}{\hat{y}_c}\frac{\partial\hat{y}_c}{\partial z_k}$ 后合并为统一简洁形式：

$$
\frac{\partial L}{\partial z_k} = \hat{y}_k - y_k
$$

