---
title: Regularization
tags:
  - MachineLearning
categories:
  - Artificial Intelligence
date: 2026-10-12T21:58:08
katex: true
---

**正则化（Regularization）** 在保留模型主结构的前提下，从损失函数、参数更新、网络结构、训练流程或数据侧追加约束来压缩有效容量，用略高的训练误差换取更低的验证误差，从而抑制 [[Model-Evaluation#拟合诊断|过拟合]]。约束强度须由独立验证集挑选，过强会把模型推向欠拟合；现代训练流水线常将多种机制叠加使用：

| 方法 | 作用位置 | 核心机制 | 工程要点 |
| --- | --- | --- | --- |
| L1 / L2 正则化 | 损失函数 | 追加权重绝对值或平方和惩罚，限制幅度 | 线性模型可用 L1 稀疏选特征；深网首选光滑的 L2 |
| 权重衰减（AdamW） | 参数更新 | 每步按 $(1-\eta\lambda)$ 直接缩放权重 | 配合自适应优化器时应与梯度分开计算，直接使用 AdamW |
| Dropout | 网络结构 | 训练前向按概率 $p$ 置零并用 $1/(1-p)$ 缩放存活输出 | 按验证曲线调 $p$；海量语料 LLM 预训练常取 $0$ |
| 早停 | 训练流程 | 连续 `patience` 轮验证无改善即停并回退最佳权重 | 严禁用测试集代替验证集作停止判据 |
| 数据增强与标签平滑 | 数据与标签 | 保标签随机变换拓宽输入分布，软化硬标签 | 确保变换不破坏语义，可与上述正则协同叠加 |

# 范数惩罚

记原始经验损失为 $\mathcal{L}_{\text{原始}}$，全部标量权重为 $w_j$（$j$ 为下标），正则系数 $\lambda > 0$。直接在损失后追加惩罚即得 **L2 正则（Ridge）** 与 **L1 正则（Lasso）**：

$$
\mathcal{L}_{\text{L2}} = \mathcal{L}_{\text{原始}} + \frac{\lambda}{2}\sum_{j} w_j^{2}, \qquad
\mathcal{L}_{\text{L1}} = \mathcal{L}_{\text{原始}} + \lambda\sum_{j} \left|w_j\right|
$$

两者在参数空间呈现不同约束几何形态：

- **L2 正则化**：等值面为光滑超球面，导数 $\lambda w_j$ 均匀压小所有权重但通常不归零；光滑可导，契合深度神经网络的协同表达需求。
- **L1 正则化**：等值面为带尖角多面体，易先在坐标轴碰壁使大量权重恰等于 $0$，从而自动完成稀疏特征选择（只保证总体损失极小，不保证因果相关性）。

[html-card height=820](../assets/model-evaluation-l1-l2.html)

# 权重衰减

工程更习惯直接在参数更新步中衰减权重，但这在标准 [[Gradient-Descent|SGD]] 与自适应优化器中的等价性完全不同。

## SGD 下的等价性

记单个权重在第 $t$ 步的取值为 $w_t$、学习率为 $\eta$、衰减系数为 $\lambda$（常取 $10^{-4}$ 至 $10^{-2}$）。**权重衰减（Weight Decay）** 先按 $(1-\eta\lambda)$ 收缩 $w_t$ 再扣减原始梯度步长；将 $\mathcal{L}_{\text{L2}}$ 求导代入标准 SGD 更新式可得完全一致的结果（系数 $\frac{1}{2}$ 恰好抵消求导系数 $2$）：

$$
w_{t+1} = w_t - \eta\left(\frac{\partial \mathcal{L}_{\text{原始}}}{\partial w_t} + \lambda w_t\right) = (1 - \eta\lambda)w_t - \eta\frac{\partial \mathcal{L}_{\text{原始}}}{\partial w_t}
$$

## AdamW 解耦

换用 Adam 时 L2 惩罚与权重衰减**不再等价**：把 $\lambda w_t$ 写入损失会令其混入总梯度 $g_t = \frac{\partial \mathcal{L}_{\text{原始}}}{\partial w_t} + \lambda w_t$ 并进入一阶矩 $m_t$ 与二阶矩 $v_t$；经偏差修正 $\hat{m}_t, \hat{v}_t$ 并除以 $\sqrt{\hat{v}_t}$ 后，历史梯度小者惩罚被放大、梯度大者衰减被削弱，$\lambda$ 失去统一语义。

**AdamW** 将权重衰减与自适应梯度通道分开，使偏差修正矩 $\hat{m}_t, \hat{v}_t$ 只由原始梯度算出，再直接对 $w_t$ 施以衰减（$\epsilon$ 为防除零常数）：

$$
w_{t+1} = (1 - \eta\lambda)w_t - \frac{\eta}{\sqrt{\hat{v}_t} + \epsilon}\hat{m}_t
$$

分开计算后恢复了统一的惩罚尺度，是 Transformer 与大语言模型的标准写法。

[html-card height=820](../assets/adam-vs-adamw-update.html)

# 训练期约束

## Dropout

设某层维度为 $d$、激活向量为 $\boldsymbol{h} \in \mathbb{R}^d$、丢弃率为 $p \in [0, 1)$。**Dropout（随机失活）** 在训练期每次前向传播时，为每个样本独立采样二值掩码向量 $\boldsymbol{r} \in \{0, 1\}^d$（$i$ 为坐标下标，各分量 $r_i \sim \operatorname{Bernoulli}(1 - p)$，即以概率 $p$ 置 $0$、以概率 $1 - p$ 取 $1$）。每次迭代仅更新随机稀疏子网，既打破神经元对固定邻居的共适应依赖，又使推理期完整网络近似等效于指数级子网络的隐式集成。

工程上统一采用**反向 Dropout（Inverted Dropout）**，在训练期前向直接将存活激活放大 $\frac{1}{1 - p}$ 倍，记输出向量为 $\tilde{\boldsymbol{h}}$，$\odot$ 表示逐元素乘：

$$
\tilde{\boldsymbol{h}} = \frac{1}{1 - p}\,\boldsymbol{r} \odot \boldsymbol{h}, \qquad
\frac{\partial \mathcal{L}_{\text{原始}}}{\partial \boldsymbol{h}} = \frac{1}{1 - p}\,\boldsymbol{r} \odot \frac{\partial \mathcal{L}_{\text{原始}}}{\partial \tilde{\boldsymbol{h}}}
$$

由于训练期已满足条件期望 $\mathbb{E}[\tilde{\boldsymbol{h}} \mid \boldsymbol{h}] = \boldsymbol{h}$，切换到评估与推理态时直接令 $\tilde{\boldsymbol{h}} = \boldsymbol{h}$ 恒等放行即可，无须再折算权重。反向传播直接复用前向缓存的同一掩码 $\boldsymbol{r}$，被置零的坐标当步梯度严格为 $0$。

反向缩放虽维持了一阶期望守恒，但对第 $i$ 个坐标 $h_i$ 及其输出 $\tilde{h}_i$ 引入了条件方差 $\operatorname{Var}(\tilde{h}_i \mid h_i) = \frac{p}{1 - p}h_i^2$，使训练期二阶矩 $\mathbb{E}[\tilde{h}_i^2 \mid h_i] = \frac{1}{1 - p}h_i^2$ 高于评估期的 $h_i^2$。若将其置于 [[Normalization#推理期统计量|BatchNorm]] 之前，BatchNorm 在训练期累积的滑动方差会系统性偏大，评估期关闭 Dropout 后便会产生激活尺度失配，故现代卷积主干内部通常不再混用两者。

丢弃率 $p$ 的取值取决于参数冗余度与语料重复遍历轮数。传统全连接隐藏层常取 $0.5$，多轮遍历的中小规模 Transformer 常在残差相加前与注意力权重上取 $0.1$。现代大语言模型预训练通常在海量语料上仅单轮（约 $1$ 个 epoch）遍历，样本规模极大以致几乎不会死记重复样本，主要矛盾是欠拟合而非过拟合。因此预训练阶段普遍设 $p = 0$ 以保留全部有效容量，正则化主要交由 AdamW 权重衰减与去重、配比等数据工程承担，仅在下游小样本多轮微调时按需重开 $0.05$ 至 $0.1$。

## 早停

**早停（Early Stopping）** 靠监控独立验证集限制参数偏离初值的搜索半径，发现连续 `patience` 轮（常取 `5` 到 `20`）验证指标无改善即中止训练。由于确认过拟合滞后于最优拐点数轮，停机后务必加载验证表现最佳的历史 checkpoint。

[html-card height=460](../assets/early-stopping-window.html)

# 数据侧正则化

- **数据增强（Data Augmentation）**：对训练样本施以水平翻转、随机裁剪或亮度抖动扩宽分布，迫使模型学习跨变换的不变表示；前提是**必须保持原标签语义成立**（切掉核心目标会直接注入标签噪声，见下图对比）。
- **标签平滑与样本混合**：**标签平滑（Label Smoothing）** 将硬 one-hot 的 $1$ 与 $0$ 微调向均匀分布软化，抑制 logits 冲向正无穷；**Mixup / CutMix** 按比例线性混合两幅图像及其标签使类间边界过渡更平滑。

![左侧平移、镜像与亮度变化保留杯子标签；右侧裁剪把杯子移出画面，标签不再成立|390](../assets/evaluation-label-transforms.svg)
