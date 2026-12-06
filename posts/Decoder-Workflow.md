---
title: Decoder Workflow
tags:
  - Transformer
categories:
  - Artificial Intelligence
date: 2026-11-10 11:45:00
katex: true
---

# 解码器的任务

**解码器（Decoder）** 从起始符 `<BOS>` 出发自回归预测词元（Token），每生成一词便追加到前缀末尾预测下一词，直到输出结束符 `<EOS>` 或触及长度上限。

原始 Encoder-Decoder 解码器层依次包含**掩码自注意力**、读取编码器输出 $\mathbf{H} \in \mathbb{R}^{S\times d_{\text{model}}}$（$S$ 为源序列长度，$d_{\text{model}}$ 为模型表示维数）的**交叉注意力**与 **[[Encoder-Workflow#前馈网络子层|FFN]]**。

现代 Decoder-Only 大语言模型则省略编码器与交叉注意力，将提示词与生成回复统一视作因果序列。

# 推理

设当前处于第 $t$ 个解码步（已生成前缀长 $t$）。未开启 KV Cache 时，每步须把全部前缀矩阵 $\mathbf{X}_D \in \mathbb{R}^{t\times d_{\text{model}}}$ 重新算一遍；开启 [[Attention-In-Transformer#KV Cache|KV Cache]] 复用历史键值对后，第 $t$ 步仅输入最新词元行向量 $\boldsymbol{x}_t \in \mathbb{R}^{1\times d_{\text{model}}}$。

[html-card height=680](../assets/attention-decoder-steps.html)

推理每步仅提取末层**最新一行**输出用于预测下一词，因为注意力已通过加权求和将整段前缀上下文写入该位置表示中。

## 掩码自注意力

生成第 $t$ 步时不能窥探未来词元。训练期一次读入整条目标序列，以及 Decoder-Only 推理的预填充（Prefill）阶段并行处理整段提示词时，必须施加 [[Attention-In-Transformer#掩码自注意力|因果掩码]]。

设 $i$ 为查询行位置、$j$ 为键列位置，因果掩码将右上三角（$j > i$）的匹配分数置为 $-\infty$，使 $\operatorname{softmax}$ 将未来位置的注意力权重映射为 $0$。仅在启用 KV Cache 的单步 Decode 阶段，当前输入只有序列末尾的单个新词元且仅读取历史缓存，不存在未来键位置，因此无需施加因果掩码。

## 交叉注意力

经掩码自注意力得到当前输出前缀表示 $\mathbf{Z}_D \in \mathbb{R}^{t\times d_{\text{model}}}$，其中训练期取目标序列全长 $T$，单步 Decode 开启 KV Cache 时仅取末行 $\boldsymbol{z}_t \in \mathbb{R}^{1\times d_{\text{model}}}$。交叉注意力以 $\mathbf{Z}_D$ 为输入生成查询矩阵 $\mathbf{Q}$，以编码器输出 $\mathbf{H}$ 为输入生成键矩阵 $\mathbf{K}$ 与值矩阵 $\mathbf{V}$（$\mathbf{W}_Q,\mathbf{W}_K,\mathbf{W}_V$ 为可学习投影矩阵）：

$$
\mathbf{Q}=\mathbf{Z}_D\mathbf{W}_Q,\qquad
\mathbf{K}=\mathbf{H}\mathbf{W}_K,\qquad
\mathbf{V}=\mathbf{H}\mathbf{W}_V
$$

由于 $\mathbf{H}$ 行数为 $S$，训练期交叉注意力权重矩阵为 $T\times S$，单步推理权重为 $1\times S$（行向量）。

# 输出头

堆叠多层解码器后，每个位置输出的仍是 $d_{\text{model}}$ 维隐藏向量。顶部的输出头通过线性层与 Softmax 将 $d_{\text{model}}$ 维映射为词表大小 $|\mathcal{V}|$ 维的概率分布，用来预测该位置的**下一个词元**。

## 输出分布

设词表映射矩阵为 $\mathbf{W}_{\text{vocab}}\in\mathbb{R}^{d_{\text{model}}\times |\mathcal{V}|}$。训练阶段将末层完整目标序列表示 $\mathbf{H}^{\text{dec}}\in\mathbb{R}^{T\times d_{\text{model}}}$ 一次右乘 $\mathbf{W}_{\text{vocab}}$，并行算出全部 $T$ 个位置的词表得分矩阵（形状 $T\times |\mathcal{V}|$）。自回归推理阶段历史位置的下一词均已确定，因此仅取末层**最后一行** $\boldsymbol{h}_t^{\text{dec}}\in\mathbb{R}^{1\times d_{\text{model}}}$ 右乘 $\mathbf{W}_{\text{vocab}}$，得到当前步的未归一化得分向量 $\boldsymbol{l}_t\in\mathbb{R}^{1\times |\mathcal{V}|}$。

记 $\boldsymbol{l}_t$ 第 $i$ 个词元的原始得分为 $l_i$，温度参数为 $\tau > 0$（训练时取 $\tau = 1$），经 Softmax 归一化后得到下一个词元为词表第 $i$ 项的概率 $p_i$（$j$ 为词表遍历下标）：

$$
\boldsymbol{l}_t = \boldsymbol{h}_t^{\text{dec}}\mathbf{W}_{\text{vocab}}, \qquad
p_i = \frac{\exp(l_i/\tau)}{\sum_{j=1}^{|\mathcal{V}|}\exp(l_j/\tau)}
$$

推理时调高 $\tau$ 会拉平分布以增加随机探索，调低 $\tau$ 则使高分项更集中。此外，原始 Transformer 与许多大模型采用**权重共享（Weight Tying）**，直接将 $\mathbf{W}_{\text{vocab}}$ 设为输入[[Word-Embeddings#词的表示|词嵌入矩阵]] $\mathbf{E}\in\mathbb{R}^{|\mathcal{V}|\times d_{\text{model}}}$ 的转置 $\mathbf{E}^{\top}$。此时 $l_i$ 即当前输出向量与第 $i$ 个词嵌入向量的内积，既统一了输入输出语义空间，也省去单独维护一张大词表矩阵的参数开销。

> [!example] 温度极限 $\tau \to 0^+$
> 当 $\tau\to 0^+$ 时，最大得分项 $i^\ast = \arg\max_j l_j$ 在指数中占据绝对优势，分布收敛为在 $i^\ast$ 上取 $1$ 其余为 $0$ 的 one-hot 分布，等价于[[#贪心采样]]。

[html-card height=620](../assets/decoder-distribution-slides.html)

## 输出采样

先按温度 $\tau$ 调整整体概率锐度，再选定采样规则确定候选范围与随机性：

![三种采样策略|630](../assets/decoder-sampling-diagram.svg)

### 贪心采样

每步直接选取概率最大词元。结果完全确定但无法回溯，早步错选可能导致后续陷入次优或重复循环。翻译等确定性任务常改用保留多分支的 [[Encoder-Decoder-And-Seq2Seq#自回归生成|束搜索]]。

### Top-K 采样

给定候选词数上限 $K$，从词表按概率从高到低截断保留前 $K$ 个词构成候选集 $\mathcal{C}$，再按重归一化后的抽样概率 $q_i = p_i / \sum_{j\in\mathcal{C}} p_j$（$i\in\mathcal{C}$）随机抽样。该策略的缺点是当分布极尖锐时，仍会强行纳入低概率词。

### Top-P 采样

给定累计概率阈值 $P \in (0, 1]$，按概率从高到低累加，取累计概率刚达到 $P$ 的最小集合作为候选集 $\mathcal{C}$。随后依重归一化概率 $q_i$ 随机抽样，候选个数会随上下文不确定度动态增减。

# 训练

训练阶段完整目标序列已知，因此无需像推理那样逐词等待。Transformer 通过错开一位输入一次并行算出全句 $T$ 个位置的预测与交叉熵损失，消除序列内部循环依赖，但自回归推理本身的先后顺序不变。

![训练与推理的差别|630](../assets/decoder-training-vs-inference.svg)

## Teacher Forcing

设完整序列为 $\text{<BOS>}, y_1, \dots, y_{T-1}, \text{<EOS>}$（$y_1,\dots,y_{T-1}$ 为目标正文词元）。构造训练张量时，取去尾序列 $\text{<BOS>}, y_1, \dots, y_{T-1}$ 作为解码器输入，取去头序列 $y_1, \dots, y_{T-1}, \text{<EOS>}$ 作为目标标签，使输入与标签在每个位置恰好错开一位（序列长度均为 $T$）。

配合 [[Attention-In-Transformer#掩码自注意力|因果掩码]]，第 $i$ 个位置只能读取自身及之前的真实前缀来预测第 $i+1$ 个词。所有时间步因此可在单次前向中并行训练，并避免早期预测错误向后累积。

## `<PAD>` 掩码

批处理批次大小 $B$ 的不等长序列时，张量要求同一批内各样本长度对齐，因此需在较短序列末尾补入特殊占位符 `<PAD>`。由于 `<PAD>` 不承载实际语义，需要**填充掩码（Padding Mask）**标记序列中的 `<PAD>` 位置，在注意力计算时将其屏蔽，防止有效词元混入补位信息。

设单头查询序列长为 $L_Q$、键值序列长为 $L_K$、单头键向量维数为 $d_k$，缩放点积打分矩阵为 $\mathbf{S} = \mathbf{QK^{\top}}/\sqrt{d_k} \in \mathbb{R}^{L_Q\times L_K}$（第 $i$ 行第 $j$ 列元素 $s_{i,j}$ 表示第 $i$ 个查询对第 $j$ 个键的未归一化匹配分数）。填充掩码在算出 $\mathbf{S}$ 之后、按行执行 Softmax 之前，将所有 `<PAD>` **键**所在列 $s_{:, j}$ 置为 $-\infty$，Softmax 时 $\exp(-\infty) = 0$ 即保证任何查询分配给 `<PAD>` 键的注意力权重 $a_{i,j} = 0$。