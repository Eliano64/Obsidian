---
title: LoRA
tags:
  - LLM
categories:
  - Artificial Intelligence
date: 2026-12-17 13:20:00
katex: true
---

# 微调的显存问题

对预训练基座模型做下游适配，最直接的做法是**全量微调**，但很快会带来显存的问题。以 7B 模型为例，FP16 权重本身占约 $14\text{ GB}$。对于训练，开启全量更新后，计入梯度与 AdamW 优化器状态，[[Model-Memory-Estimation#模型状态显存|模型状态显存]]高达 $16\Phi \approx 112\text{ GB}$（$\Phi$ 为模型总参数量）；对于部署，若线上同时服务十个下游业务，全量微调得为每个任务保存一份完整权重副本，磁盘存储与显存并发驻留成本都难以承受。

如何减少可训练参数？最直观的尝试是**缩小改动层数**：冻结主干，仅微调末端若干层。这立刻削减了梯度与优化器显存，多任务也只需保存末端权重。

但在深层模型中，特征与路由信息从浅层到深层逐级重构。浅层表示被完全锁死后，复杂任务的效果明显落后于全量微调。这说明有效微调不能只动末端，往往需要在多个深浅层同时施加改动。

既然无法靠减少层数省参数，下一步思路是**改写每层的更新形式**，将微调后的权重拆为共享基座与任务增量之和：

$$
\mathbf{W} = \mathbf{W}_0 + \Delta\mathbf{W}
$$

冻结公共的 $\mathbf{W}_0$、仅为每个任务学习各层的权重增量 $\Delta\mathbf{W}$ 是一个自然的方向。但**直接**训练完整的 $\Delta\mathbf{W} \in \mathbb{R}^{d_{\text{in}} \times d_{\text{out}}}$ 并不能省下任何开销：它与原权重尺寸完全相同，训练期仍需维护全套梯度与优化器状态，多任务部署时也仍要保存与原模型等大的增量副本。

所以不能让 $\Delta\mathbf{W}$ 里的每个元素都独立更新，而必须改用远少于原矩阵的参数来间接表示 $\Delta\mathbf{W}$。

基于这样的思想，人们便设计出了 **LoRA**。

# LoRA 的原理

**低秩自适应（Low-Rank Adaptation, LoRA）** 是一种面向大模型的[[Large-Language-Models#微调|参数高效微调]]方法，目标是在仅更新极少量参数的前提下逼近全量微调效果，且不增加推理延迟。

## 权重增量的低秩表示

线性代数中压缩矩阵最直接的手段是**低秩分解**，即将大矩阵表示为两个小矩阵的乘积。

把这一手段应用到微调的权重增量 $\Delta\mathbf{W}$ 上，便构成了 **LoRA（Low-Rank Adaptation）** 的核心表示：

$$
\Delta\mathbf{W} = \mathbf{A}\mathbf{B}
$$

其中 $\mathbf{A} \in \mathbb{R}^{d_{\text{in}} \times r}$ 与 $\mathbf{B} \in \mathbb{R}^{r \times d_{\text{out}}}$ 为可训练矩阵，秩 $r$ 远小于输入与输出维度，即 $r \ll \min(d_{\text{in}}, d_{\text{out}})$。

> [!example] 矩阵的秩
> $\mathbf{A}$ 与 $\mathbf{B}$ 自身通常是满秩的（秩均为 $r$），由[[Rank#乘积的秩|乘积的秩]]有 $\operatorname{rank}(\mathbf{A}\mathbf{B}) \le r$。

单个 $d_{\text{in}} \times d_{\text{out}}$ 线性层全量更新需训练 $d_{\text{in}} d_{\text{out}}$ 个参数，低秩分解后只需训练 $r(d_{\text{in}} + d_{\text{out}})$ 个参数。若与模型中 $m$ 个线性层并联 LoRA 旁路，总可训练参数量为：

$$
N_{\text{LoRA}} = \sum_{j=1}^{m} r_j (d_{\text{in},j} + d_{\text{out},j})
$$

其中 $r_j$、$d_{\text{in},j}$ 与 $d_{\text{out},j}$ 分别为第 $j$ 个并联线性层的秩与输入输出维度。

## 低本征秩假设

将权重增量的秩与可训练参数量砍掉两个数量级后，微调效果凭什么仍能逼近全量更新？

**低本征秩假设（Low Intrinsic Rank）** 认为，预训练基座已经习得通用语言表征，面向特定下游任务适配时，权重增量 $\Delta\mathbf{W}$ 的有效变化集中在一个维度极低的子空间内，仅在低秩空间内更新就足以逼近全量微调的效果。这里的低秩指的不是 $\Delta\mathbf{W}$ 的秩一定较低，而是有效更新集中在少数大奇异值对应的主方向上，丢弃其余微小奇异值后仍能近似原更新。

对增量做奇异值分解：

$$
\Delta\mathbf{W} = \sum_{i=1}^{k} \sigma_i \boldsymbol{u}_i \boldsymbol{v}_i^{\top}
$$

其中 $k = \min(d_{\text{in}}, d_{\text{out}})$，$\sigma_1 \ge \sigma_2 \ge \dots \ge \sigma_k \ge 0$ 为奇异值，$\boldsymbol{u}_i$ 与 $\boldsymbol{v}_i$ 为左右奇异向量。

这与[[Unsupervised-Learning#主成分分析|主成分分析（PCA）]]降维相同：高维数据在数学上往往满秩，但只要绝大部分方差集中在少数主方向上，保留前 $r$ 个主成分就能还原主要信息。

> [!Question] 如果全量微调的 $\Delta\mathbf{W}_{\text{full}}$ 奇异值衰减很慢，LoRA 就一定无效吗？
> 不一定。实际上，微调并不存在唯一最优解，许多不同的权重增量都能把任务损失降到相近水平。
> LoRA 并不去拟合 $\Delta\mathbf{W}_{\text{full}}$，而是从训练起点就只在低秩矩阵集合中寻找使任务损失最小的解。只要众多好解中存在低秩解，LoRA 就能直接找到它，无须与全量微调停在同一个矩阵上。

但是，如果下游任务需要注入大量全新领域知识（如学习一门新语言或大规模事实记忆），所需的独立变化方向远超小秩 $r$，低秩瓶颈仍会使其弱于全量微调。

# LoRA 的实现

## 旁路结构

将低秩增量写成前向计算，并引入缩放系数 $\gamma_r$ 后，单个线性层在训练期的前向传播为：

$$
\boldsymbol{h} = \boldsymbol{x}\mathbf{W}_0 + \gamma_r\boldsymbol{x}\mathbf{A}\mathbf{B}
$$

其中 $\boldsymbol{x} \in \mathbb{R}^{1 \times d_{\text{in}}}$ 与 $\boldsymbol{h} \in \mathbb{R}^{1 \times d_{\text{out}}}$ 分别为输入与输出行向量，$\mathbf{W}_0 \in \mathbb{R}^{d_{\text{in}} \times d_{\text{out}}}$ 为冻结的预训练权重，$\mathbf{A} \in \mathbb{R}^{d_{\text{in}} \times r}$ 与 $\mathbf{B} \in \mathbb{R}^{r \times d_{\text{out}}}$ 为可训练旁路矩阵，与被选中的具体投影矩阵（如某层的所有 `nn.Linear`）并联。

在固定参数预算下，**优先增加被并联的矩阵，再按任务难度提高秩 $r$** 通常收益更高，所以一般选择与全部线性层并联。

![515](../assets/lora-architecture.svg)

记第 $l$ 层的输入与输出分别为 $\boldsymbol{x}^{(l)}$ 与 $\boldsymbol{h}^{(l)}$，相邻两层满足 $\boldsymbol{x}^{(l+1)} = \boldsymbol{h}^{(l)}$。主干权重 $\mathbf{W}_0^{(l)}$ 冻结后，反向传播跳过 $\frac{\partial \mathcal{L}}{\partial \mathbf{W}_0^{(l)}}$，只需为本层可训练旁路计算参数梯度：

$$
\frac{\partial \mathcal{L}}{\partial \mathbf{A}^{(l)}} = \gamma_r(\boldsymbol{x}^{(l)})^{\top}\frac{\partial \mathcal{L}}{\partial \boldsymbol{h}^{(l)}}(\mathbf{B}^{(l)})^{\top}, \qquad
\frac{\partial \mathcal{L}}{\partial \mathbf{B}^{(l)}} = \gamma_r(\mathbf{A}^{(l)})^{\top}(\boldsymbol{x}^{(l)})^{\top}\frac{\partial \mathcal{L}}{\partial \boldsymbol{h}^{(l)}}
$$

这两项梯度都依赖 $\frac{\partial \mathcal{L}}{\partial \boldsymbol{h}^{(l)}}$。为了拿到 $\frac{\partial \mathcal{L}}{\partial \boldsymbol{h}^{(l)}}$，第 $l+1$ 层必须计算损失 $\mathcal{L}$ 对本层输入 $\boldsymbol{x}^{(l+1)}$ 的梯度：

$$
\frac{\partial \mathcal{L}}{\partial \boldsymbol{h}^{(l)}} = \frac{\partial \mathcal{L}}{\partial \boldsymbol{x}^{(l+1)}} = \frac{\partial \mathcal{L}}{\partial \boldsymbol{h}^{(l+1)}} \left(\mathbf{W}_0^{(l+1)} + \gamma_r\mathbf{A}^{(l+1)}\mathbf{B}^{(l+1)}\right)^{\top}
$$

特殊地，最后一层（第 $L$ 层）的 $\frac{\partial \mathcal{L}}{\partial \boldsymbol{h}^{(L)}}$ 由损失函数 $\mathcal{L}$ 对模型输出求导得到。

## 初始化

训练开始时需满足 $\Delta \mathbf{W} = \mathbf{A}\mathbf{B} = \mathbf{0}$，保证初始输出与预训练基座一致，避免随机噪声破坏已有表示。

但不能将 $\mathbf{A}$ 与 $\mathbf{B}$ 同时初始化为零。由上一节的旁路梯度公式可知，若初始时 $\mathbf{A} = \mathbf{0}$ 且 $\mathbf{B} = \mathbf{0}$，$\frac{\partial \mathcal{L}}{\partial \mathbf{A}}$ 与 $\frac{\partial \mathcal{L}}{\partial \mathbf{B}}$ 会同时为零，参数彻底停滞。

LoRA 因此采用非对称初始化：$\mathbf{A}$ 使用零均值高斯随机初始化，$\mathbf{B}$ 初始化为全零。由此初始仍有 $\mathbf{A}\mathbf{B} = \mathbf{0}$。第 1 步反向传播时，$\mathbf{B}$ 因 $\mathbf{A} \ne \mathbf{0}$ 率先更新为非零矩阵。到第 2 步，$\mathbf{B}$ 不再为零，$\mathbf{A}$ 也能收到非零梯度，两个矩阵从此正常更新。

## 缩放系数 $\gamma_r$

训练中常常需要调整秩 $r$（例如从 $8$ 增至 $64$）。如果只改变 $r$ 而保持其他超参数不变，单步更新幅度会如何随 $r$ 变化？

初始第 0 步时 $\mathbf{B}_0 = \mathbf{0}$，而 $\mathbf{A}_0$ 的随机初始化方差仅依赖输入维度 $d_{\text{in}}$、与 $r$ 无关。以学习率 $\eta$ 执行第 1 步梯度下降，因 $\mathbf{B}_0 = \mathbf{0}$ 导致 $\frac{\partial \mathcal{L}}{\partial \mathbf{A}} = \mathbf{0}$，故 $\mathbf{A}_1 = \mathbf{A}_0$，而 $\mathbf{B}$ 更新为：

$$
\mathbf{B}_1 = \mathbf{B}_0 - \eta \frac{\partial \mathcal{L}}{\partial \mathbf{B}} = -\eta \gamma_r \mathbf{A}_0^{\top}\boldsymbol{x}^{\top}\frac{\partial \mathcal{L}}{\partial \boldsymbol{h}}
$$

将 $\mathbf{A}_1 = \mathbf{A}_0$ 与 $\mathbf{B}_1$ 代入第 2 步前向旁路，得到的单步输出变化为：

$$
\Delta\boldsymbol{h}_1 = \gamma_r \boldsymbol{x}\mathbf{A}_1\mathbf{B}_1 = -\eta \gamma_r^2 (\boldsymbol{x}\mathbf{A}_0\mathbf{A}_0^{\top}\boldsymbol{x}^{\top})\frac{\partial \mathcal{L}}{\partial \boldsymbol{h}} = -\eta \gamma_r^2 \left(\sum_{k=1}^{r} (\boldsymbol{x}\boldsymbol{a}_k)^2\right) \frac{\partial \mathcal{L}}{\partial \boldsymbol{h}}
$$

其中 $\boldsymbol{a}_k$ 为 $\mathbf{A}_0$ 的第 $k$ 列，$\boldsymbol{x}\mathbf{A}_0$ 是长度为 $r$ 的行向量，故 $\boldsymbol{x}\mathbf{A}_0\mathbf{A}_0^{\top}\boldsymbol{x}^{\top} = \|\boldsymbol{x}\mathbf{A}_0\|_2^2 = \sum_{k=1}^{r} (\boldsymbol{x}\boldsymbol{a}_k)^2$。由于 $\mathbf{A}_0$ 各列方差与 $r$ 无关，这 $r$ 个非负平方项之和的期望按 $O(r)$ 线性增长，单步有效更新幅度满足 $\|\Delta\boldsymbol{h}_1\| \propto \eta \cdot \gamma_r^2 \cdot r$。

若不加缩放（$\gamma_r = 1$），更新幅度正比于 $\eta r$，把 $r$ 从 $8$ 增至 $64$ 会使有效步幅放大 $8$ 倍，相当于学习率暗中变成了 $8\eta$。要实现改变 $r$ 时直接沿用原学习率且不牵连非 LoRA 参数，数学条件正是让 $\gamma_r^2 r$ 与 $r$ 无关，从而把 $r$ 从有效步幅中彻底约掉。

> [!note] 理论值 $\frac{\alpha}{\sqrt{r}}$ 与经验值 $\frac{\alpha}{r}$
> 按 $\gamma_r^2 r = \text{const}$ 求解，严格约掉 $r$ 的缩放因子应为 $\gamma_r = \frac{\alpha}{\sqrt{r}}$
> 
> 但实际上 LoRA 根据经验，采用了 $\gamma_r = \frac{\alpha}{r}$。这在中小秩的情景下表现良好。
>
> 但当 $r$ 很大（如 $128$ 或 $256$）时，将 $\frac{\alpha}{r}$ 代回得 $\eta \frac{\alpha^2}{r}$，有效步幅会按 $1/r$ 衰减导致收敛变慢。此时必须将缩放因子修正回 $\frac{\alpha}{\sqrt{r}}$，使高秩配置保持尺度稳定。

## 训练显存

LoRA 训练时的总显存由三部分构成：

1. **冻结基座权重 $\mathbf{W}_0$**：BF16 存储占 $2\Phi$ 字节（$\Phi$ 为基座总参数量），不产生梯度与优化器状态。
2. **LoRA 旁路状态**：按混合精度 AdamW 估算，占约 $16 N_{\text{LoRA}}=16\sum_{j=1}^{m} r_j (d_{\text{in},j} + d_{\text{out},j})$ 字节（含 FP32 主权重、梯度与一二阶矩）。与全部线性层并联虽会使 $N_{\text{LoRA}}$ 比仅与 $\mathbf{W}_Q, \mathbf{W}_V$ 并联增加数倍，但相对庞大的静态基座与激活显存仍占小头。
3. **前向中间激活**：随批大小、序列长度与网络层数增长，长上下文训练时常需开启梯度检查点来压低峰值。


## 超参数

以下为 7B 至 8B 规模模型做有监督微调（SFT）时的常见起步配置：

| 配置项           | 常见起步值                                 | 取值依据                                                                                  |
| ------------- | ------------------------------------- | ------------------------------------------------------------------------------------- |
| 并联位置          | 全部线性层（Attention 与 FFN）                | 同预算下优先覆盖路由与特征变换全部环节                                                                   |
| 秩 $r$         | $8$、$16$ 或 $32$                       | 格式对齐与简单任务取 $8$ 至 $16$，复杂推理或代码任务增至 $32$ 至 $64$                                         |
| 缩放系数 $\alpha$ | $r$ 或 $2r$                            | 维持 $\frac{\alpha}{r} \in [1, 2]$，若 $r \ge 64$ 可改用 rsLoRA 缩放 $\frac{\alpha}{\sqrt{r}}$ |
| 学习率           | $1\times 10^{-4}$ 至 $2\times 10^{-4}$ | 仅更新低秩旁路，常比全量微调（$1\times 10^{-5}$ 至 $2\times 10^{-5}$）高一个数量级                           |
| LoRA Dropout  | $0.05$ 左右                             | 小数据集下施加在旁路输入端，用于抑制过拟合                                                                 |


# LoRA 的部署

## 静态合并部署

推理部署时，由于旁路不含非线性激活函数，由矩阵乘法分配律可直接将旁路合并回主干：

$$
\mathbf{W}_{\text{merged}} = \mathbf{W}_0 + \gamma_r\mathbf{A}\mathbf{B}
$$

合并后前向退化为单次线性变换 $\boldsymbol{h} = \boldsymbol{x}\mathbf{W}_{\text{merged}}$，计算图与原模型完全一致。静态合并部署不增加任何算子或计算量，实现了**推理零额外延迟**。

## 动态旁路部署

若线上需要同时服务多个不同任务的微调模型，静态合并仍需在显存中保存多份完整权重。

**动态旁路部署**让显存只常驻一份冻结的 $\mathbf{W}_0$，按请求动态挂载对应的轻量级 $(\mathbf{A}, \mathbf{B})$ 计算旁路并与主干结果相加。

动态旁路部署虽然大幅节省了多任务显存占用，但因为未合并权重，推理期仍需额外执行旁路矩阵乘与路由调度，并不具备零额外延迟。

所以单任务高吞吐场景选静态合并，多租户低显存场景选动态切换。

# QLoRA

## 量化

**量化（Quantization）** 是将高精度浮点数（如 16-bit 的 BF16）按缩放常数映射到低比特离散刻度（如 4-bit 仅 $2^4 = 16$ 个档位）的有损压缩过程，能成倍缩小权重存储体积。计算时再按刻度乘回缩放常数恢复近似浮点数，称为**反量化（Dequantization）**。

LoRA 砍掉了基座权重的梯度与优化器状态，但冻结的 $\mathbf{W}_0$ 本身仍以 BF16 常驻显存，占去 $2\Phi$ 字节。单张 24 GB 显卡连 30B 模型约 $60\text{ GB}$ 的静态权重都装不下。

既然 $\mathbf{W}_0$ 在训练期只读不更新，它其实没必要一直以高精度存储在显存里。

**QLoRA（Quantized LoRA）** 正是借此将**存储精度**与**计算精度**解耦。存储时，$\mathbf{W}_0$ 以 4-bit 压缩格式常驻显存，30B 模型的静态权重随之压至约 $15\text{ GB}$。前向计算 $\boldsymbol{x}\mathbf{W}_0$ 或反向回传输入梯度 $\frac{\partial \mathcal{L}}{\partial \boldsymbol{h}}\mathbf{W}_0^{\top}$ 时，再逐层临时反量化为 BF16 参与矩阵乘法，算完立刻释放。整个过程中 LoRA 旁路 $(\mathbf{A}, \mathbf{B})$ 始终保持 BF16 计算与高精度更新，在压低显存的同时保住了训练精度。

## 双重量化

量化前需将权重除以最大绝对值（即**缩放常数**），统一缩放到 $[-1, 1]$ 区间。若整张矩阵共用一个缩放常数，只要混入极少数离群值，就会把其余正常权重压扁在 $0$ 附近的极窄范围内。

QLoRA 因此采用**分块量化**。每 $64$ 个权重划为一块，各自记录一个 FP32 缩放常数，让离群值最多只影响同块的另外 $63$ 个权重。但是分块太细时，这些 FP32 常数本身就会带来不小的显存占用，平摊开销为 $32 / 64 = 0.5\text{ bit/参数}$。

为了进一步压低显存占用，**双重量化（Double Quantization）** 在分块量化的基础上，对这些缩放常数再做一次量化。每 $256$ 个 FP32 缩放常数组成二阶块，量化为 FP8，并为这些被量化的缩放常数再配一个二阶 FP32 缩放常数。平摊开销随之降至 $\frac{8}{64} + \frac{32}{64 \times 256} \approx 0.127\text{ bit/参数}$。


## NF4 分位数量化

将 $\mathbf{W}_0$ 压缩为 4-bit 后，若直接采用常规均匀整数量化（INT4），模型效果会明显退化。预训练权重近似服从零均值正态分布，绝大多数参数密集落在 $0$ 附近，只有极少数离群值位于两端。均匀量化将区间等距切分为 $16$ 档，离群值会把量程拉宽。大量编码刻度浪费在稀疏尾部，$0$ 附近最密集的权重反而被挤进少数档位。

![760](../assets/qlora-nf4-vs-int4.svg)

利用权重近似正态分布的特点，QLoRA 提出 **NF4（4-bit NormalFloat）**。它按标准正态分布的等概率分位数确定 $16$ 个量化刻度，使每个刻度落入的权重期望数量相等。$0$ 附近刻度密集、两端稀疏，从编码角度最大化了 4-bit 码字的[[Logistic-Regression#信息熵|信息熵]]。

为精确表示数值 $0$，NF4 采用不对称切分，正半轴取 $8$ 档、负半轴取 $7$ 档，外加精确零点。

> [!warning] 量化后合并的两类误差取舍
> QLoRA 训练时，旁路拟合的是 4-bit 反量化基座 $\tilde{\mathbf{W}}_0$ 的误差，而非原始 BF16 基座 $\mathbf{W}_0$。部署合并时面临两类不同误差：若合并回反量化基座后再重新量化为 4-bit，会引入**再次量化误差**；若直接合并回原始未量化的 BF16 基座，则会引入 $\mathbf{W}_0$ 与 $\tilde{\mathbf{W}}_0$ 之间的**基座偏移**。工程上通常单独保存 BF16 的 $(\mathbf{A}, \mathbf{B})$，显存允许时优先合并回原始 BF16 基座并在验证集复核指标，多数任务下基座偏移远小于二次量化损失。

## 分页优化器

即便静态权重顺利装入显存，超长序列样本仍可能在前向或反向瞬间拉高激活显存，触发 OOM。

**分页优化器（Paged Optimizers）** 借鉴操作系统的[[Virtual-Memory-And-Demand-Paging#请求分页|请求分页]]机制，依托统一内存自动在显存告急时将优化器状态换出至主机内存，待显存峰值回落后再按需换回。

之所以换出优化器状态而非权重或激活，是因为权重与激活在前反向计算期间全程高频读写，而优化器状态（如 AdamW 的一、二阶矩）只在每步末尾更新参数时才用到，在激活峰值区间完全处于空闲状态。

但 GPU 显存与主机内存之间经 PCIe 搬运存在传输延迟，因此分页优化器只适合兜底偶发的长序列尖峰。若几乎每步都在频繁换入换出，就会出现类似操作系统的**颠簸（Thrashing）**，导致训练吞吐骤降。

