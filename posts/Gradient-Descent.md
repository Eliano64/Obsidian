---
title: Gradient Descent
tags:
  - MachineLearning
categories:
  - Artificial Intelligence
date: 2026-10-08 16:49:56
katex: true
---

# 迭代优化动机

**梯度下降（Gradient Descent）** 是面向无闭式解可微目标 $\min_{\boldsymbol{\theta}} L(\boldsymbol{\theta})$ 的通用一阶迭代优化方法（$\boldsymbol{\theta}$ 为参数向量，$L$ 为损失函数）。面对海量样本、高维特征或深度网络非凸地形，直接求逆解解析式（如 [[Linear-Regression#正规方程|正规方程]]）不再现实，工程转而按「前向算损失 → 反向求梯度 → 负梯度更新 → 重复」四步循环逐轮压低损失。

![[../assets/gradient-descent-training-loop.svg]]

# 基本更新规则

损失对各参数偏导组成的向量 $\nabla L$ 指向损失上升最快的方向。沿用 [[Linear-Regression|线性回归]] MSE 记号（样本数 $n$、特征数 $d$、设计矩阵 $\mathbf{X}\in\mathbb{R}^{n\times d}$、标签 $\boldsymbol{y}\in\mathbb{R}^n$、权重 $\boldsymbol{\theta}\in\mathbb{R}^d$、偏置标量 $b$、全 1 向量 $\boldsymbol{1}\in\mathbb{R}^n$、残差 $\boldsymbol{r}=\mathbf{X}\boldsymbol{\theta}+b\boldsymbol{1}-\boldsymbol{y}$），记第 $i$ 个样本输入为 $\boldsymbol{x}_i$、残差为 $r_i$，则以学习率 $\eta > 0$ 同步执行更新：

$$
\frac{\partial L}{\partial \boldsymbol{\theta}} = \frac{2}{n}\mathbf{X}^{\top}\boldsymbol{r}, \qquad
\frac{\partial L}{\partial b} = \frac{2}{n}\sum_{i=1}^{n} r_i, \qquad
\boldsymbol{\theta} \leftarrow \boldsymbol{\theta} - \eta \frac{\partial L}{\partial \boldsymbol{\theta}}, \qquad
b \leftarrow b - \eta \frac{\partial L}{\partial b}
$$

[html-card height=720 step=80](../assets/gradient-descent-surface.html)

```text
输入 X, y, 学习率 η, 梯度阈值 ε, 最大步数 T_max
初始化 θ, b
for t = 1 to T_max:
    r  = Xθ + b - y          // b 沿样本维广播
    gθ = (2/n) Xᵀ r          // ∂L/∂θ
    gb = (2/n) 1ᵀ r          // ∂L/∂b
    θ = θ - η gθ             // 使用同一组参数梯度同步更新
    b = b - η gb
    if ‖∇L(θ, b)‖_2 < ε:
        break
返回 θ, b
```

## 学习率

**学习率 $\eta$** 决定每步参数更新幅度的全局比例：过小则在平缓区推进缓慢，过大则在陡坡来回震荡甚至数值发散。实践中通常配合 [[Learning-Rate-Schedule|学习率调度]] 按训练进度动态调整步长。

![[../assets/gradient-descent-learning-rate.svg]]

设某线性层的输入宽度为 $d_{\text{in}}$、输入激活向量为 $\boldsymbol{h} \in \mathbb{R}^{d_{\text{in}}}$（各分量尺度为 $O(1)$）、单步权重更新矩阵为 $\Delta\mathbf{W}$，则该层预激活的单步偏移量为 $\Delta\boldsymbol{z} = \Delta\mathbf{W}\boldsymbol{h}$。在 AdamW 等逐坐标归一化优化器下，$\Delta\mathbf{W}$ 各元素的更新幅度均为 $O(\eta)$ 且符号方向与输入 $\boldsymbol{h}$ 相关对齐，沿 $d_{\text{in}}$ 个输入维度求和后，单步激活偏移会随宽度线性累积至 $O(\eta d_{\text{in}})$。为使每层激活的单步变化保持在 $O(1)$ 而不随网络拓宽失控爆炸，模型越宽、参数量越大，峰值学习率就必须相应压低（**最大更新参数化 $\mu\text{P}$** 据此将隐藏层矩阵学习率按 $1/d_{\text{in}}$ 随宽度反比缩放，使小代理模型调优出的学习率可直接零搜索迁移至超大模型）。

工程上峰值学习率 $\eta$ 的初始量级由优化器归一化方式、模型宽度规模与训练阶段共同决定：

| 优化器与训练阶段 | 模型规模参考 | 峰值学习率 $\eta$ 量级 | 定标依据 |
| --- | --- | --- | --- |
| SGD + Momentum 从头训练 | 常规卷积或全连接网络 | $10^{-2}$ 至 $10^{-1}$ | 步幅直接乘原始梯度，未经逐坐标二阶矩归一化 |
| AdamW 从头预训练（中小规模） | 百万至亿级参数（宽度 $256$ 至 $1024$） | $3\times 10^{-4}$ 至 $10^{-3}$ | 二阶矩已将各坐标有效步幅归一化至 $O(1)$ |
| AdamW 从头预训练（十亿至千亿级） | 1B 至 100B+ 参数（宽度 $2048$ 至 $8192+$） | $3\times 10^{-5}$ 至 $3\times 10^{-4}$ | 随隐藏层宽度增大反比压低 $\eta$，抑制激活剧变与损失尖峰 |
| 全参微调（SFT 等） | 预训练基座模型 | $5\times 10^{-6}$ 至 $5\times 10^{-5}$ | 起点已处低损区域，常取预训练峰值约 $1/10$ 防止冲毁已有特征 |

## 批量规模

批大小（Batch Size）决定单步梯度噪声水平与硬件并行效率，更改批大小时通常需联动调整学习率：

| 做法 | 单步样本量 | 梯度方差与算力特性 |
| --- | --- | --- |
| 全量梯度下降（BGD） | $n$ | 无抽样噪声、方向最稳；大数据集每步扫描耗时且显存受限 |
| 单样本随机梯度（SGD） | $1$ | 单步极轻但方差大，极小点附近剧烈抖动 |
| 小批量梯度下降（Mini-batch） | 批量 $B$（如 $32, 64$） | 方差可控且充分调用矩阵并行，是深度学习默认骨架 |

# 优化器演进

标准小批量 SGD 对所有参数共用同一标量学习率，遇到狭长山谷地形时容易在陡轴来回折返、在缓轴推进龟速。现代一阶优化器沿两条主线改良：引入**方向惯性**与引入**逐参数尺度缩放**（下文记当前步梯度为 $\boldsymbol{g}$，$\odot$ 表示逐元素乘，$\delta$ 为防除零小常数）。

PyTorch 将下列优化器封装在 `torch.optim` 中，均遵循统一的梯度清零、反传与步进循环（见 [[PyTorch#优化器与参数更新循环|优化器与参数更新循环]]）。各优化器共享以下基础参数，后文小节仅展开各自特有的超参数：

| 通用参数           | 对应符号                  | 作用与工程约束                                                                            |
| -------------- | --------------------- | ---------------------------------------------------------------------------------- |
| `params`       | $\boldsymbol{\theta}$ | 待优化参数的可迭代对象（如 `model.parameters()`），或按层分组的字典列表 `param_groups`                      |
| `lr`           | $\eta$                | 学习率，全局步长比例，各优化器默认量级不同，通常需配合学习率调度器动态调整                                              |
| `weight_decay` | $\lambda$             | 权重衰减系数，在 `SGD`、`Adagrad`、`RMSprop`、`Adam` 中混入梯度作 L2 惩罚，在 `AdamW` 与 `Muon` 中直接作解耦衰减 |
| `eps`          | $\delta$              | 加在归一化分母上的防除零极小常数，半精度训练时常适当调大以防数值下溢                                                 |

## Momentum

![[../assets/gradient-descent-optimizer-momentum.svg]]

**Momentum** 维护与参数同维的速度向量 $\boldsymbol{v}$（零初值，动量系数 $\beta\in[0,1)$ 常取 $0.9$），用历史梯度加权惯性推进更新：

$$
\boldsymbol{v} \leftarrow \beta \boldsymbol{v} + \boldsymbol{g}, \qquad
\boldsymbol{\theta} \leftarrow \boldsymbol{\theta} - \eta \boldsymbol{v}
$$

反复震荡维上的正负梯度相互抵消，持续一致维上不断累加提速，还能靠惯性滑过平坦区。带 `momentum=0.9` 的小批量 SGD 至今仍是视觉卷积网络（如 ResNet）经典标配。

PyTorch 不单独设置 Momentum 类，而是通过 `torch.optim.SGD` 的 `momentum` 参数启用，核心参数如下：

| 参数 | 默认值 | 含义与作用 |
| --- | --- | --- |
| `lr` | `1e-3` | 学习率 $\eta$，视觉卷积网络从头训练常设为 `0.1` |
| `momentum` | `0` | 动量系数 $\beta$，控制历史速度保留比例，常用 `0.9` |
| `dampening` | `0` | 动量阻尼系数 $\tau$，按 $\boldsymbol{v}\leftarrow\beta\boldsymbol{v}+(1-\tau)\boldsymbol{g}$ 压低当前梯度注入速度的权重，为 `0` 时与上式完全一致 |
| `weight_decay` | `0` | 耦合 L2 正则系数 $\lambda$，等价于在计算速度前向梯度加入 $\lambda\boldsymbol{\theta}$ |
| `nesterov` | `False` | 设为 `True` 时启用 Nesterov 动量，以前瞻梯度方向 $\boldsymbol{g}+\beta\boldsymbol{v}$ 更新参数，要求 `momentum > 0` 且 `dampening == 0` |

```python
optimizer = torch.optim.SGD(
    model.parameters(), lr=0.1, momentum=0.9, weight_decay=1e-4, nesterov=False
)
```

## AdaGrad

![[../assets/gradient-descent-optimizer-adagrad.svg]]

遇到稀疏特征（高低频词梯度方差悬殊）时，**AdaGrad** 用向量 $\boldsymbol{s}$ 累加各坐标历史梯度平方并按 $\sqrt{\boldsymbol{s}}+\delta$ 缩放步长，让低频参数获得更大相对步幅。代价是 $\boldsymbol{s}$ 单调只增不减，深网中后期步长常过早跌停：

$$
\boldsymbol{s} \leftarrow \boldsymbol{s} + \boldsymbol{g} \odot \boldsymbol{g}, \qquad
\boldsymbol{\theta} \leftarrow \boldsymbol{\theta} - \eta \frac{\boldsymbol{g}}{\sqrt{\boldsymbol{s}} + \delta}
$$

在 PyTorch 中对应 `torch.optim.Adagrad`，注意类名 `g` 小写，特有参数如下：

| 参数 | 默认值 | 含义与作用 |
| --- | --- | --- |
| `lr` | `1e-2` | 初始学习率 $\eta$ |
| `lr_decay` | `0` | 按步衰减系数，第 $t$ 步有效学习率缩为 $\eta / (1 + (t-1)\cdot\text{lr\_decay})$ |
| `initial_accumulator_value` | `0` | 历史梯度平方累加器 $\boldsymbol{s}$ 的初值，设正值可抑制训练最初几步步长过大 |
| `eps` | `1e-10` | 防除零常数 $\delta$ |

```python
optimizer = torch.optim.Adagrad(model.parameters(), lr=1e-2, eps=1e-10)
```

## RMSProp

**RMSProp** 改用指数滑动平均（衰减率 $\beta_2\in[0,1)$ 常取 $0.9$）让 $\boldsymbol{s}$ 只反映近期梯度尺度，消除单调衰减缺陷：

![[../assets/gradient-descent-optimizer-rmsprop.svg]]

$$
\boldsymbol{s} \leftarrow \beta_2 \boldsymbol{s} + (1 - \beta_2)\boldsymbol{g} \odot \boldsymbol{g}, \qquad
\boldsymbol{\theta} \leftarrow \boldsymbol{\theta} - \eta \frac{\boldsymbol{g}}{\sqrt{\boldsymbol{s}} + \delta}
$$

在 PyTorch 中对应 `torch.optim.RMSprop`，注意类名 `p` 小写，核心参数如下：

| 参数 | 默认值 | 含义与作用 |
| --- | --- | --- |
| `lr` | `1e-2` | 学习率 $\eta$ |
| `alpha` | `0.99` | 二阶矩指数滑动平均衰减率 $\beta_2$，越大表示越依赖较长历史窗口的梯度尺度 |
| `eps` | `1e-8` | 防除零常数 $\delta$ |
| `momentum` | `0` | 一阶动量系数，非零时在 RMS 缩放后的更新量外再叠加一层动量缓冲 |
| `centered` | `False` | 设为 `True` 时额外维护梯度滑动均值 $\bar{\boldsymbol{g}}$，分母改用中心化方差 $\sqrt{\boldsymbol{s}-\bar{\boldsymbol{g}}^2}+\delta$，代价是多占一份同维状态显存 |

```python
optimizer = torch.optim.RMSprop(
    model.parameters(), lr=1e-2, alpha=0.99, eps=1e-8, momentum=0.0
)
```

## Adam

![[../assets/gradient-descent-optimizer-adam.svg|649]]

**Adam** 同时融合一阶矩估计 $\boldsymbol{m}$（方向惯性，$\beta_1$ 常取 $0.9$）与二阶矩估计 $\boldsymbol{s}$（自适应缩放，$\beta_2$ 常取 $0.999$），第 $t$ 步因零初值早期偏小，需分别除以 $1-\beta_1^t$ 与 $1-\beta_2^t$ 做偏差修正：

$$
\boldsymbol{m} \leftarrow \beta_1 \boldsymbol{m} + (1 - \beta_1)\boldsymbol{g}, \qquad
\boldsymbol{s} \leftarrow \beta_2 \boldsymbol{s} + (1 - \beta_2)\boldsymbol{g} \odot \boldsymbol{g}
$$

$$
\hat{\boldsymbol{m}} = \frac{\boldsymbol{m}}{1 - \beta_1^t}, \qquad
\hat{\boldsymbol{s}} = \frac{\boldsymbol{s}}{1 - \beta_2^t}, \qquad
\boldsymbol{\theta} \leftarrow \boldsymbol{\theta} - \eta \frac{\hat{\boldsymbol{m}}}{\sqrt{\hat{\boldsymbol{s}}} + \delta}
$$

在 PyTorch 中对应 `torch.optim.Adam`，核心参数如下：

| 参数 | 默认值 | 含义与作用 |
| --- | --- | --- |
| `lr` | `1e-3` | 学习率 $\eta$ |
| `betas` | `(0.9, 0.999)` | 二元组 $(\beta_1, \beta_2)$，分别控制一阶矩方向惯性与二阶矩梯度平方尺度的滑动衰减率 |
| `eps` | `1e-8` | 防除零常数 $\delta$ |
| `weight_decay` | `0` | 耦合 L2 正则系数 $\lambda$，设正值时会把 $\lambda\boldsymbol{\theta}$ 直接加进梯度而非解耦衰减 |
| `amsgrad` | `False` | 设为 `True` 时用历史最大二阶矩 $\max(\hat{\boldsymbol{s}}_{\max}, \hat{\boldsymbol{s}}_t)$ 替代当前 $\hat{\boldsymbol{s}}_t$，强制有效步长单调不增，代价是多存一份同维状态 |

```python
optimizer = torch.optim.Adam(
    model.parameters(), lr=1e-3, betas=(0.9, 0.999), eps=1e-8
)
```

## AdamW

当加入权重衰减（系数 $\lambda$）时，若直接将 L2 项写进损失，惩罚会被分母 $\sqrt{\hat{\boldsymbol{s}}}$ 扭曲放缩；**AdamW** 将权重衰减与自适应梯度通道分开直接作用在 $\boldsymbol{\theta}$ 上（见 [[Regularization#AdamW 解耦|AdamW 与权重衰减解耦]]），成为 Transformer 与大模型默认标准：

$$
\boldsymbol{\theta} \leftarrow \boldsymbol{\theta} - \eta \left(\frac{\hat{\boldsymbol{m}}}{\sqrt{\hat{\boldsymbol{s}}} + \delta} + \lambda \boldsymbol{\theta}\right)
$$

在 PyTorch 中对应 `torch.optim.AdamW`。其 `lr`、`betas`、`eps` 与 `amsgrad` 的含义和默认值均与 `Adam` 相同，核心区别在于 `weight_decay` 默认为 `0.01` 且按解耦方式直接作用于参数 $\boldsymbol{\theta}$。训练深层网络时，常通过参数组列表 `param_groups` 对二维及以上权重施加衰减，对一维偏置与归一化层参数设 `weight_decay=0.0`：

```python
decay_params = [p for p in model.parameters() if p.requires_grad and p.ndim >= 2]
no_decay_params = [p for p in model.parameters() if p.requires_grad and p.ndim < 2]

optimizer = torch.optim.AdamW(
    [
        {"params": decay_params, "weight_decay": 0.01},
        {"params": no_decay_params, "weight_decay": 0.0},
    ],
    lr=3e-4,
    betas=(0.9, 0.999),
    eps=1e-8,
)
```

## Muon

**Muon** 不再把权重看作独立标量，而是面向二维线性层权重矩阵 $\mathbf{W}$ 直接在矩阵空间做更新：对矩阵动量 $\mathbf{M}$ 施加 Newton-Schulz 近似正交化算子 $\operatorname{orth}(\cdot)$，把各奇异方向步长拉齐避免少数极大奇异值垄断更新；一维偏置、嵌入与归一化参数仍配 AdamW：

$$
\mathbf{M} \leftarrow \beta \mathbf{M} + \nabla L(\mathbf{W}), \qquad
\mathbf{W} \leftarrow \mathbf{W} - \eta \, \operatorname{orth}(\mathbf{M})
$$

在 PyTorch 中对应 `torch.optim.Muon`，核心参数如下：

| 参数 | 默认值 | 含义与作用 |
| --- | --- | --- |
| `lr` | `1e-3` | 学习率 $\eta$，配合正交化更新时常设在 `0.01` 至 `0.02` 量级 |
| `weight_decay` | `0.1` | 解耦权重衰减系数 $\lambda$ |
| `momentum` | `0.95` | 矩阵动量系数 $\beta$ |
| `nesterov` | `True` | 默认启用 Nesterov 动量，将前瞻矩阵动量送入正交化算子 |
| `ns_steps` | `5` | Newton-Schulz 近似正交化的迭代步数，步数越多越接近精确正交，单步矩阵乘耗时线性增加 |
| `ns_coefficients` | `(3.4445, -4.775, 2.0315)` | 五次迭代多项式系数 $(a, b, c)$，用于将奇异值快速压向 $1$ 附近，通常保持默认 |
| `eps` | `1e-7` | 按矩阵 Frobenius 范数归一化时的防除零常数 |
| `adjust_lr_fn` | `None` | 按矩阵形状缩放学习率的策略，默认等价于 `"original"`，设为 `"match_rms_adamw"` 可使更新均方根尺度对齐 `AdamW` |

该接口仅接受 `p.ndim == 2` 的二维权重矩阵，且词嵌入与输出头虽为二维矩阵，实践中仍通常归入 `AdamW`。训练循环中需同时调用两个优化器的 `zero_grad` 与 `step`：

```python
# 隐藏层二维权重交给 Muon，嵌入层、输出头与一维参数交给 AdamW
muon_params, adamw_params = [], []
for name, p in model.named_parameters():
    if not p.requires_grad:
        continue
    if p.ndim == 2 and "embed" not in name and "head" not in name:
        muon_params.append(p)
    else:
        adamw_params.append(p)

opt_muon = torch.optim.Muon(muon_params, lr=0.02, momentum=0.95, ns_steps=5)
opt_adamw = torch.optim.AdamW(adamw_params, lr=3e-4, weight_decay=0.01)
```

## 优化器选型

优化器决定沿梯度前进方式，无法挽救错误损失或脏数据；主流场景选型如下：

| 业务与架构场景 | 首选优化器 | 核心依据 |
| --- | --- | --- |
| 视觉卷积网络（ResNet 等） | 小批量 SGD + Momentum（常取 $0.9$） | 泛化稳健，且无一/二阶矩显存状态开销 |
| Transformer、ViT 与大语言模型 | AdamW（二维线性权重可尝试 Muon） | 兼顾动量、自适应步长与一致的解耦权重衰减 |
| 快速验证与小规模原型 | Adam | 默认配置（如 $\eta=10^{-3}$）极易获得稳定基线 |
| 高维稀疏与在线流式任务 | AdaGrad | 自动保持低频稀缺特征的更新步长 |
