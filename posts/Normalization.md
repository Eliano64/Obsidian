---
title: Normalization
tags:
  - DeepLearning
categories:
  - Artificial Intelligence
date: 2026-10-27T11:08:00
katex: true
---

# 权重初始化的局限

[[Weight-Initialization#前向方差传播|权重初始化]]可以通过设定权重方差维持各层前向激活与反向梯度的尺度稳定。但初始化只作用于训练起点，一旦开始梯度下降，各层权重不断更新，初始化时维持的方差平衡随即被打破。若每层将激活方差持续放大或缩小，经过多层连乘后，前向数值会指数级膨胀或坍缩，使激活函数落入饱和区，并在 [[Backpropagation-Chain-Rule|反向传播]] 时诱发梯度爆炸或梯度消失。

一个直观的方法是在每次更新后对权重做 L2 归一化 $\boldsymbol{w} \leftarrow \boldsymbol{w} / \|\boldsymbol{w}\|_2$，维持 $\sum_{i=1}^{D} w_i^2 = 1$。但对单层线性变换 $z = \sum_{i=1}^{D} w_i x_i + b$，等式 $\operatorname{Var}(z) = \sum_{i=1}^{D} w_i^2$ 依赖两个前提：

- 每个输入特征的方差均为 $1$。
- 各个输入特征独立。

在深层网络的中间层，这两个前提进入训练后均难以维持。即使本层权重保持不变或始终归一化，只要浅层参数发生更新，传入本层的特征均值与方差就会随之改变，特征间也会产生相关性。仅靠约束本层权重，无法维持中间层的输出尺度。

> [!Danger] 特征归一化操作的是中间特征，不是权重矩阵
> 权重 $\mathbf{W}$ 是跨输入共享的模型参数，冻结参数后 $\mathbf{W}$ 不再变化。中间特征 $\mathbf{Z}$ 是模型根据当前输入实时算出的激活值，每次前向传播都在变化。
>
> 深度学习中主流的 BatchNorm、LayerNorm 与 RMSNorm 均属于**特征归一化**，操作对象是中间特征 $\mathbf{Z}$，而非权重矩阵 $\mathbf{W}$。
>
> | 方法 | 操作对象 | 操作时机 |
> | --- | --- | --- |
> | 权重初始化（Xavier / He） | 权重 $\mathbf{W}$ | 训练开始前 |
> | 特征归一化（BatchNorm / LayerNorm / RMSNorm） | 中间特征 $\mathbf{Z}$ | 前向传播时 |


既然输出分布同时取决于本层权重与前层输入，更直接的做法是在前向传播中直接对每一层的**中间特征**做标准化。以全连接层为例，常见顺序是在线性变换之后、激活函数之前插入归一化层：

$$
\mathbf{Z} = \mathbf{XW} + \boldsymbol{b}, \qquad \hat{\mathbf{Z}} = \operatorname{Norm}(\mathbf{Z}), \qquad \mathbf{H} = f(\hat{\mathbf{Z}})
$$

其中 $\mathbf{X} \in \mathbb{R}^{B \times D_{\text{in}}}$ 为当前批次输入，$\mathbf{W} \in \mathbb{R}^{D_{\text{in}} \times D}$ 与 $\boldsymbol{b}$ 为本层权重与偏置，$\mathbf{Z}, \hat{\mathbf{Z}} \in \mathbb{R}^{B \times D}$ 分别为归一化前后的中间特征，$f$ 为激活函数。

# 可学习参数

将中间特征强制变换为零均值、单位方差，虽然约束了数值尺度，但也剥夺了网络自主调节激活分布的能力。例如某神经元需要利用 [[Activation-Function-Comparison#Sigmoid|Sigmoid]] 的饱和区实现近似二值开关，它原本可以通过放大权重将输入推离零点，而强制标准化会把输出重新映射回零点附近。

因此，归一化层在标准化之后追加一步可学习的仿射变换（Scale and Shift）：

$$
\hat{x} = \frac{x - \mu}{\sqrt{\sigma^2 + \epsilon}}, \qquad y = \gamma \hat{x} + \beta
$$

其中 $\mu$ 与 $\sigma^2$ 为按规定维度算出的均值与方差，$\epsilon$ 为防止除零的极小正数，$\gamma$ 与 $\beta$ 为可学习的缩放与平移参数，通常分别初始化为 $1$ 与 $0$。若某层确实需要恢复原分布，模型只需学到 $\gamma = \sigma$ 与 $\beta = \mu$ 即可。

> [!question] 引入 $\gamma$ 和 $\beta$ 是否抵消了标准化的作用？
> 并未抵消，因为**决定归一化层输出 $y$ 均值与标准差的来源彻底改变了**。
>
> 进入本层的特征 $x$ 均值与标准差受前面所有层权重的影响，训练中只要浅层权重更新，$x$ 的均值与标准差就会随之剧烈波动。进而本层输出 $y$ 也会因此而波动。
> 
> 加入标准化与 $\gamma, \beta$ 后，设本层学到 $\beta = 3$、$\gamma = 2$。无论输入的 $x$ 是均值 $5$、标准差 $10$，还是均值 $-100$、标准差 $0.01$，标准化都会先将其变换为零均值、单位方差的 $\hat{x}$，再经 $y = 2\hat{x} + 3$ 稳定输出均值 $3$、标准差 $2$。
>
> 标准化并非强迫特征永远保持零均值与单位方差，而是切断了前层权重波动对输出 $y$ 尺度的直接干扰，将 $y$ 的均值与标准差单独交给 $\beta$ 与 $\gamma$ 控制。

但仿射参数无法恢复标准化过程中已经丢失的原始差异。忽略 $\epsilon$，对任意正数 $a > 0$ 与实数 $b$，标准化满足：

$$
\operatorname{Norm}(a\boldsymbol{x} + b) = \operatorname{Norm}(\boldsymbol{x})
$$

以 $\boldsymbol{x}_1 = [1, 2, 3]$ 与 $\boldsymbol{x}_2 = [11, 12, 13]$ 为例，两者标准化后均变为 $[-1.225, 0, 1.225]$。经过跨样本共享的同一组 $\gamma$ 与 $\beta$ 变换后，它们依然完全相等。

究竟保留了哪类相对关系、丢弃了哪类信息，取决于均值与方差沿形状为 $B \times D$ 的特征矩阵 $\mathbf{Z}$ 的哪一维统计。

# BatchNorm

**BatchNorm（Batch Normalization）** 沿批次维（按列）统计。它将输入端的特征缩放直接推广到每个隐藏层，对同一特征在当前批次 $B$ 个样本上的取值计算均值 $\mu_B$ 与方差 $\sigma_B^2$：

$$
\mu_{B,j} = \frac{1}{B}\sum_{i=1}^{B} Z_{i,j}, \qquad \sigma_{B,j}^2 = \frac{1}{B}\sum_{i=1}^{B} (Z_{i,j} - \mu_{B,j})^2
$$

其中 $Z_{i,j}$ 表示第 $i$ 个样本的第 $j$ 个特征，$j = 1, \dots, D$。每个特征通道各自配有一对可学习参数 $\gamma_j$ 与 $\beta_j$。

按列标准化保留了同一特征在不同样本之间的相对大小，消除的是该特征在整个批次上的偏移与尺度。但它引入了**样本间耦合**。

>[!example] 样本间耦合
考虑如下特征矩阵 $\mathbf{Z}$，行对应样本，列对应特征。忽略 $\gamma$、$\beta$ 与 $\epsilon$，按列标准化得到 $\hat{\mathbf{Z}}$：
>
> $$
\mathbf{Z} = \begin{bmatrix}
1 & 2 & 3 \\
11 & 12 & 13 \\
21 & 22 & 23 \\
31 & 32 & 33
\end{bmatrix}
\longrightarrow
\hat{\mathbf{Z}} \approx \begin{bmatrix}
-1.34 & -1.34 & -1.34 \\
-0.45 & -0.45 & -0.45 \\
0.45 & 0.45 & 0.45 \\
1.34 & 1.34 & 1.34
\end{bmatrix}
> $$
>
> 若保持第 1 个样本 $[1, 2, 3]$ 不变，将其余 3 个样本替换为负数 $[-9, -8, -7]$、$[-19, -18, -17]$、$[-29, -28, -27]$，第 1 个样本的输出会从 $[-1.34, -1.34, -1.34]$ 翻转为 $[1.34, 1.34, 1.34]$。模型参数未变，样本输出却取决于同批次的其他样本。

按当前批次计算均值与方差的做法，在部署推理时会直接失效。线上推理常逐条处理单样本（$B = 1$），此时每列只有一个数，均值等于自身，方差为 $0$，分子 $x - \mu = 0$，标准化输出会全部归零。

为解决单样本推理问题，BatchNorm 在训练期在线累积历史统计量，供推理期直接调用。

训练初期参数尚未收敛，早期批次的统计量无法代表最终模型的特征分布。因此框架不采用简单算术平均，而是在每个批次前向计算时，以**指数移动平均（Exponential Moving Average, EMA）** 更新滑动均值与滑动方差：

$$
\mu_{\text{running}} \leftarrow (1 - \alpha)\mu_{\text{running}} + \alpha \mu_B, \qquad
\sigma_{\text{running}}^2 \leftarrow (1 - \alpha)\sigma_{\text{running}}^2 + \alpha s_B^2
$$

其中 $\alpha$ 为当前批次的更新权重（PyTorch 默认 $\alpha = 0.1$，历史批次权重按 $(1-\alpha)^k$ 指数衰减），$s_B^2 = \frac{B}{B-1}\sigma_B^2$ 为当前批次的无偏样本方差。

推理阶段不再计算当前输入统计量，而是直接代入滑动估计：

$$
y = \gamma \frac{x - \mu_{\text{running}}}{\sqrt{\sigma_{\text{running}}^2 + \epsilon}} + \beta
$$

一个 BatchNorm 层因此维护四组状态：通过梯度下降更新的 $\gamma, \beta$，以及通过移动平均更新的 $\mu_{\text{running}}, \sigma_{\text{running}}^2$。

在推理阶段，上述四组量全部固定，BatchNorm 层退化为普通的仿射变换 $y = ax + b$：

$$
y = \underbrace{\frac{\gamma}{\sqrt{\sigma_{\text{running}}^2 + \epsilon}}}_{a} x + \underbrace{\left(\beta - \frac{\gamma \mu_{\text{running}}}{\sqrt{\sigma_{\text{running}}^2 + \epsilon}}\right)}_{b}
$$

记前一层的线性变换为 $x = w_1 u + b_1$，串联 BatchNorm 后展开为 $y = (a w_1) u + (a b_1 + b)$。部署时只需用 $a w_1$ 与 $a b_1 + b$ 替换原层的权重与偏置，即可直接移除 BatchNorm 层。

这意味着凡是带 BatchNorm 的网络能算出的函数，未加 BatchNorm 的原网络换一组权重同样能表示。因此 BatchNorm 并没有扩大网络能表示的函数范围，它的作用发生在训练阶段，即帮助梯度下降更稳定地找到这组参数。

尽管移动平均解决了推理期单样本问题，BatchNorm 在**训练期**依然受制于批次本身。当显存受限导致训练批次只能取 $1$、$2$ 或 $4$ 时，少量样本算出的 $\mu_B$ 与 $\sigma_B^2$ 噪声极大，难以代表真实分布。

在自然语言处理等变长序列任务中，跨样本按位置对齐统计同样行不通。不同句子的同一位置并无固定的特征含义，将这些位置强行归为一列求均值和方差会引入大量噪声。

# LayerNorm

为彻底摆脱对批次大小和同批样本的依赖，**LayerNorm（Layer Normalization）** 改为沿特征维（按行）统计。它对单个样本自身的 $D$ 个特征计算均值与方差：

$$
\mu_i = \frac{1}{D}\sum_{j=1}^{D} Z_{i,j}, \qquad \sigma_i^2 = \frac{1}{D}\sum_{j=1}^{D} (Z_{i,j} - \mu_i)^2
$$

每个特征维度依然配有一组跨样本共享的可学习参数 $\gamma_j$ 与 $\beta_j$。由于统计量完全来自样本内部，LayerNorm 不受批次大小影响，训练与推理阶段的计算逻辑完全一致。

| 对比维度 | BatchNorm | LayerNorm |
| --- | --- | --- |
| 统计范围 | 同一特征的不同样本（按列） | 同一样本的不同特征（按行） |
| 保留的相对关系 | 样本之间 | 特征之间 |
| 消除的偏移与尺度 | 单特征在批次内的偏移与尺度 | 单样本内部的偏移与尺度 |
| 批次依赖性 | 强依赖，小批量下估计噪声大 | 无依赖，单样本即可训练 |
| 训练与推理一致性 | 不一致，推理改用滑动统计量 | 完全一致 |

> [!example] 同一个元素按列算还是按行算？
> 设输入特征矩阵的每行对应一个样本，每列对应一个特征。观察第 2 个样本的第 2 个特征，原值为 $7$：
>
> $$
> \mathbf{Z} = \begin{bmatrix}
> 1 & 5 & 2 \\
> 4 & \mathbf{7} & 3 \\
> 2 & 6 & 9 \\
> 8 & 9 & 4
> \end{bmatrix}
> $$
>
> 暂不考虑仿射变换与 $\epsilon$：
>
> - **BatchNorm** 在训练期取第 2 列 $[5, 7, 6, 9]$，标准化后为 $(7 - 6.75) / 1.479 \approx 0.169$。
> - **LayerNorm** 取第 2 行 $[4, 7, 3]$，标准化后为 $(7 - 4.667) / 1.700 \approx 1.373$。
>
> 若仅将第 4 个样本的第 2 个特征从 $9$ 改为 $90$，只有 BatchNorm 的结果会改变，因为该元素位于第 2 列，却不在第 2 行。

[html-card height=380](../assets/dl-norm-statistics.html)

按行标准化规避了批次依赖，代价是消除了样本自身的整体偏移与模长差异。从几何视角看，LayerNorm 对单个样本向量 $\boldsymbol{x} \in \mathbb{R}^{D}$ 依次执行两步变换：

1. **去均值（重新中心化）**：减去 $\mu \boldsymbol{1}$ 。
2. **除标准差（重新缩放）**：将中心化后的向量统一缩放到固定长度 $\sqrt{D}$。

因此，LayerNorm 保留的不是原始元素间的比例，而是中心化后的向量方向。若三个样本分别为 $\boldsymbol{x}_1 = [1, 2, 3]$、$\boldsymbol{x}_2 = [11, 12, 13]$、$\boldsymbol{x}_3 = [2, 4, 6]$，经过 LayerNorm 后输出完全相同。

在深层架构中，通常借助 [[Residual-Networks#残差连接|残差连接]] 为未经归一化的原始信号保留直通通道，避免网络彻底丧失幅值与偏移信息。

# RMSNorm

LayerNorm 每次前向都需要先计算均值再计算方差。若以控制数值尺度为主要目标，去均值这一步并非必需。

**RMSNorm（Root Mean Square Layer Normalization）** 保留按行统计，但省去了减去均值的操作，直接用样本特征的均方根（RMS）做缩放：

$$
\hat{\boldsymbol{x}} = \frac{\boldsymbol{x}}{\operatorname{RMS}(\boldsymbol{x})}, \qquad \operatorname{RMS}(\boldsymbol{x}) = \sqrt{\frac{1}{D}\sum_{j=1}^{D} x_j^2 + \epsilon}
$$

随后仅乘以可学习的缩放参数 $\boldsymbol{\gamma}$（通常不再保留平移项 $\boldsymbol{\beta}$）。


>[!important] 为何不直接用 L2 归一化
>
> 将 RMSNorm 的分母展开，可见它等价于把向量模长固定为 $\sqrt{D}$：
>
> $$
\operatorname{RMSNorm}(\boldsymbol{x}) = \sqrt{D}\frac{\boldsymbol{x}}{\|\boldsymbol{x}\|_2}
> $$
>
> 若改用普通 L2 归一化将模长固定为 $1$，单个特征的平方均值会退化为 $1/D$。代入下一层线性变换 $z = \sum_{i=1}^{D} w_i x_i$（权重按均值为 $0$、方差为 $1/D$ 独立初始化），输出方差为：
> 
> $$
\operatorname{Var}(z) = \sum_{i=1}^{D} x_i^2 \operatorname{Var}(w_i) = \frac{\|\boldsymbol{x}\|_2^2}{D}
> $$
> 
> 使用普通 L2 归一化时 $\|\boldsymbol{x}\|_2^2 = 1$，下一层输出方差直接缩小为 $1/D$。当 $D = 4096$ 时，输出标准差只有 RMSNorm 的 $1/64$。乘上 $\sqrt{D}$ 后，无论隐藏层维度多大，单维特征的平方均值与下一层输出方差均保持为 $1$。


>[!Question] 省去中心化后，数值尺度与反向梯度是否会失控？
>忽略 $\epsilon$，由方差恒等式$\operatorname{Var}(X) = \mathbb{E}[X^2] - \mathbb{E}^{2}[X]$ 可得：
> $$
\operatorname{RMS}(\boldsymbol{x}) = \sqrt{\sigma^2 + \mu^2}
> $$
>
>分母同时包含了方差与均值对尺度的贡献。归一化后的特征必然满足 $\hat{\sigma}^2 + \hat{\mu}^2 = 1$，从而同时约束了均值与方差的上界：$|\hat{\mu}| \le 1$ 且 $\hat{\sigma}^2 \le 1$。即便输入均值高达 $1000$，输出也不会出现数值爆炸。
>
> 反向传播同样具备尺度自适应调节能力。记 $r = \sqrt{\frac{1}{D}\boldsymbol{x}^{\top}\boldsymbol{x}}$，则 $\hat{\boldsymbol{x}} = \boldsymbol{x} / r$ 对输入 $\boldsymbol{x}$ 的雅可比矩阵为：
> $$
\mathbf{J} = \frac{1}{r}\left(\mathbf{I} - \frac{\boldsymbol{x}\boldsymbol{x}^{\top}}{\boldsymbol{x}^{\top}\boldsymbol{x}}\right)
> $$
> 
> 其中 $\mathbf{I} - \frac{\boldsymbol{x}\boldsymbol{x}^{\top}}{\boldsymbol{x}^{\top}\boldsymbol{x}}$ 将上游传回的梯度投影到与 $\boldsymbol{x}$ 正交的超平面，剔除沿输入方向的分量，再由因子 $1/r$ 统一缩放。当输入幅值过大时，$r$ 增大并缩小梯度；当输入幅值过小时，$r$ 减小并放大正交梯度分量。

不减去均值的真正代价是**大均值背景下的特征差异压缩**。取 $\boldsymbol{x} = [999, 1000, 1001]$，LayerNorm 输出为 $[-1.225, 0, 1.225]$，而 RMSNorm 输出为 $[0.999, 1, 1.001]$。由于归一化后方差满足：

$$
\operatorname{Var}(\hat{x}) = \frac{\sigma^2}{\sigma^2 + \mu^2}
$$

当 $\mu^2 \gg \sigma^2$ 时，特征间的细微差异会被压缩到几乎无法分辨。

> [!question] 既然存在差异压缩风险，RMSNorm 为何在实际模型中依然有效？
> 真正决定去均值影响大小的是它在总尺度中的占比 $\rho = \frac{\mu^2}{\sigma^2 + \mu^2}$。
>
> 例如均值 $10$、标准差 $1000$ 的样本，其 $\operatorname{RMS} \approx 1000.05$，是否减去均值对结果几乎没有影响；相反，均值仅 $0.1$、标准差 $0.001$ 的样本虽均值很小，却满足 $\mu^2 \gg \sigma^2$，特征差异会被严重压缩。
>
> 从几何上看，设样本向量 $\boldsymbol{x}$ 与全 1 向量 $\boldsymbol{1} = [1, 1, \dots, 1]^{\top}$ 的夹角为 $\theta$，由余弦定义可得：
>
> $$
> \cos\theta = \frac{\boldsymbol{x}^{\top}\boldsymbol{1}}{\|\boldsymbol{x}\|_2 \|\boldsymbol{1}\|_2} = \frac{D\mu}{\sqrt{D(\sigma^2 + \mu^2)}\cdot\sqrt{D}} = \frac{\mu}{\sqrt{\sigma^2 + \mu^2}}
> $$
>
> 因此 $\rho = \cos^2\theta$。只要高维隐藏向量近似垂直于 $\boldsymbol{1}$ 这一特定方向，去均值的影响就很小，这并不要求各特征彼此独立（例如 $\boldsymbol{x} = [a, -a, a, -a, \dots]$ 各维完全线性相关，但均值仍严格为 $0$）。
