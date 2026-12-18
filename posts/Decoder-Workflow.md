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

**解码器（Decoder）** 从起始符 `<BOS>` 出发自回归预测信息元（Token），每生成一词便追加到前缀末尾预测下一词，直到输出结束符 `<EOS>` 或触及长度上限。

原始 Encoder-Decoder 解码器层依次包含**掩码自注意力**、读取编码器输出 $\mathbf{H} \in \mathbb{R}^{S\times d_{\text{model}}}$（$S$ 为源序列长度，$d_{\text{model}}$ 为模型表示维数）的**交叉注意力**与 **[[Encoder-Workflow#前馈网络子层|FFN]]**。

现代 Decoder-Only 大语言模型则省略编码器与交叉注意力，将提示词与生成回复统一视作因果序列。

# 前向计算流程

无论处于训练还是推理阶段，给定一段长度为 $L$ 的输入信息元序列 $\mathbf{X}_D \in \mathbb{R}^{L\times d_{\text{model}}}$，解码器单次前向传播都会依次经过以下核心模块，最终输出形状为 $(L, |\mathcal{V}|)$ 的词表得分矩阵。

## 掩码自注意力

自回归预测要求生成第 $i$ 个位置的下一词时不能窥探未来信息元。当单次前向并行输入整段长度为 $L$ 的序列时，必须施加 [[Attention-In-Transformer#因果掩码|因果掩码]]。

设 $i$ 为查询行位置、$j$ 为键列位置，因果掩码在计算注意力权重前将右上三角（$j > i$）的匹配分数置为 $-\infty$，使 $\operatorname{softmax}$ 将未来位置的权重映射为 $0$。这样，经过多层注意力加权求和后，第 $i$ 行的隐藏状态就只聚合了位置 $1$ 到 $i$ 的上下文信息。

## 交叉注意力

经掩码自注意力得到当前序列表示 $\mathbf{Z}_D \in \mathbb{R}^{L\times d_{\text{model}}}$ 后，Encoder-Decoder 架构的交叉注意力以 $\mathbf{Z}_D$ 为输入生成查询矩阵 $\mathbf{Q}$，以编码器输出 $\mathbf{H} \in \mathbb{R}^{S\times d_{\text{model}}}$ 为输入生成键矩阵 $\mathbf{K}$ 与值矩阵 $\mathbf{V}$（$\mathbf{W}_Q,\mathbf{W}_K,\mathbf{W}_V$ 为可学习投影矩阵）：

$$
\mathbf{Q}=\mathbf{Z}_D\mathbf{W}_Q,\qquad
\mathbf{K}=\mathbf{H}\mathbf{W}_K,\qquad
\mathbf{V}=\mathbf{H}\mathbf{W}_V
$$

由于 $\mathbf{H}$ 的行数为 $S$，交叉注意力权重矩阵的形状为 $L\times S$，用于将源序列的语义信息融合进当前解码序列。

## [[Encoder-Workflow#前馈网络子层|前馈网络子层]]

## 输出头

堆叠多层解码器后，末层输出的仍是形状为 $(L, d_{\text{model}})$ 的隐藏状态矩阵 $\mathbf{H}^{\text{dec}}$。顶部的**输出头（LM Head）**通过线性投影将其映射到词表维度 $|\mathcal{V}|$：

$$
\mathbf{L} = \mathbf{H}^{\text{dec}}\mathbf{W}_{\text{vocab}} \in \mathbb{R}^{L\times |\mathcal{V}|}
$$

其中 $\mathbf{W}_{\text{vocab}}\in\mathbb{R}^{d_{\text{model}}\times |\mathcal{V}|}$ 为词表映射矩阵，输出 $\mathbf{L}$ 的第 $i$ 行 $\boldsymbol{l}_i \in \mathbb{R}^{1\times |\mathcal{V}|}$ 即为基于前缀 $1 \dots i$ 预测**第 $i+1$ 个信息元**的未归一化得分（Logits）。

原始 Transformer 与许多大模型采用**权重共享（Weight Tying）**，直接将 $\mathbf{W}_{\text{vocab}}$ 设为输入[[Word-Embeddings#词的表示|词嵌入矩阵]] $\mathbf{E}\in\mathbb{R}^{|\mathcal{V}|\times d_{\text{model}}}$ 的转置 $\mathbf{E}^{\top}$。此时得分即为当前隐藏向量与各词嵌入向量的内积，既统一了输入输出语义空间，也省去单独维护一张大词表矩阵的参数开销。

# 训练

训练阶段完整目标序列已知，解码器前向输出的 $(T, |\mathcal{V}|)$ 矩阵中，**全部 $T$ 行都会被用来计算交叉熵损失**。Transformer 借此在单次前向中并行完成全句训练，消除了序列内部的循环依赖。

![630](../assets/decoder-training-vs-inference.svg)

>[!Question] 为何使用交叉熵而非向量距离？
>
既然输入端已把每个信息元映射为连续的词嵌入向量，为何训练时不让解码器直接回归目标词向量（例如最小化欧氏距离或余弦距离），而要投影到词表维数 $|\mathcal{V}|$ 计算交叉熵？
>
> 直接拟合向量距离主要会面临两个根本问题：
>
>1. **条件多峰分布与均值坍缩**：给定相同前缀，合理的下一词往往不止一个（例如“今天天气真\_\_\_”后接“好”或“热”均通顺）。向量回归本质上要求模型只输出**单个预测向量** $\hat{\boldsymbol{e}}$；以均方误差 $\mathbb{E}[\|\hat{\boldsymbol{e}} - \boldsymbol{e}\|_2^2]$ 为例，其理论最优解是条件期望 $\mathbb{E}[\boldsymbol{e} \mid x_{<t}]$，即多个合理候选词向量的加权平均。这个“折中向量”往往落在嵌入空间中不对应任何真实词的空区，推理时若按最近邻还原为离散词，反而可能匹配到毫不相干的词。相比之下，Softmax 配合交叉熵直接建模整个词表上的离散概率分布 $P(x_t \mid x_{<t})$，允许同时给多个合理词分配高概率，推理时再依分布采样，避免了强行求平均。
>2. **缺少负样本排斥导致表征坍缩**：与目标值固定的普通回归不同，语言模型训练时词嵌入矩阵 $\mathbf{E}$ 同样参与梯度更新，这意味着回归的目标 $\boldsymbol{e}$ 本身是“可移动的”。若损失函数只负责拉近 $\hat{\boldsymbol{e}}$ 与 $\boldsymbol{e}$ 的距离，优化器最省力的捷径（平凡解）是将所有词向量与解码器输出同步压缩到同一点（例如全为零向量），无需学习任何语义就能把损失降为零。交叉熵通过在 Softmax 分母 $\sum_{j=1}^{|\mathcal{V}|} \exp(l_j)$（其中 $l_j$ 为词表第 $j$ 个词的打分）中纳入全部词表项，在抬高目标词得分的同时必然压低其余错误词的得分，天然提供了推开负样本的排斥力，从而防止表征坍缩。
>
> 最小化词表上的交叉熵等价于对离散条件分布做最大似然估计，代价是每步输出头投影与 Softmax 归一化均需承担 $O(|\mathcal{V}|)$ 的计算与显存开销。

## Teacher Forcing

如果训练时也像推理一样，把模型上一步**自己预测的词**喂给下一步，会立刻遇到两个问题：一是前期权重还没训好，一旦某一步猜错，错误会一路滚雪球带偏整句话；二是必须等上一步算完才能算下一步，无法并行。

**Teacher Forcing（教师强制）** 的解法很直接：训练时不管模型上一步猜了什么，下一步一律强制喂入**真实的标准答案**。具体做法是将完整序列错开一位切分为输入与标签（以 `<BOS> 我 爱 AI <EOS>` 为例）：

| 位置 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| **解码器输入**（去尾） | `<BOS>` | `我` | `爱` | `AI` |
| **目标标签**（去头） | `我` | `爱` | `AI` | `<EOS>` |

由于每一步的输入都是已知的真实信息元，不再依赖上一步的预测结果，配合 [[Attention-In-Transformer#因果掩码|因果掩码]]，所有位置就能在单次前向中同步算出损失并反向传播。

这一机制也带来固有副作用：**曝光偏差（Exposure Bias）**。训练时模型永远在“标准答案”铺好的完美前缀上接着写，但推理时只能面对自己生成的、可能已经带有小瑕疵的前缀，两者存在分布差异。

## `<PAD>` 掩码

批处理批次大小 $B$ 的不等长序列时，张量要求同一批内各样本长度对齐，因此需在较短序列末尾补入特殊占位符 `<PAD>`。由于 `<PAD>` 不承载实际语义，需要**填充掩码（Padding Mask）** 标记序列中的 `<PAD>` 位置，在注意力计算时将其屏蔽，防止有效信息元混入补位信息。

在注意力计算中，缩放点积打分矩阵 $\mathbf{S} = \mathbf{QK^{\top}}/\sqrt{d_k}$（$d_k$ 为单头键向量维数）的每一行对应一个查询（Query），每一列对应一个键（Key）。

填充掩码在算出 $\mathbf{S}$ 之后、按行执行 Softmax 之前生效：将所有 `<PAD>` **键** 对应的**列**置为 $-\infty$。经过 Softmax 后，$\exp(-\infty) = 0$，从而保证任何有效信息元都不会把注意力权重分给 `<PAD>` 位置。至于 `<PAD>` 本身作为查询所在的行，其输出在最终计算交叉熵损失时会被直接忽略，因此不会影响梯度更新。

# 推理

训练阶段已知完整目标序列，单次前向即可并行算出全部 $T$ 个位置的损失。自回归推理未知后续信息元，只能从初始前缀出发逐词串行生成。

[html-card height=680](../assets/attention-decoder-steps.html)

设第 $t$ 步已有前缀长度为 $t$。若每步都将完整前缀矩阵 $\mathbf{X}_D \in \mathbb{R}^{t \times d_{\text{model}}}$ 重新送入解码器，各层都要重算前 $t-1$ 个历史位置的投影与注意力，输出头也会产出完整的 $(t, |\mathcal{V}|)$ 得分矩阵。

例如前缀为 `<BOS> 我 爱`（$t = 3$）时，输出矩阵第 $1$ 行与第 $2$ 行只是在重复预测早已确定的 `我` 和 `爱`。真正用于采样下一信息元的只有末行 $\boldsymbol{l}_t \in \mathbb{R}^{1 \times |\mathcal{V}|}$，若每步重算全序列，生成长度为 $T$ 的总计算量将按 $O(T^2)$ 累积。

这样的重复计算可以通过 [[#KV Cache]] 技术省去。

# 采样

拿到当前步的未归一化得分向量 $\boldsymbol{l}_t \in \mathbb{R}^{1\times |\mathcal{V}|}$ 后，需先经带温度参数 $\tau > 0$ 的 Softmax 归一化为词表概率分布（训练时固定 $\tau = 1$）：

$$
p_i = \frac{\exp(l_i/\tau)}{\sum_{j=1}^{|\mathcal{V}|}\exp(l_j/\tau)}
$$

其中 $l_i$ 为词表第 $i$ 个信息元的原始得分。推理时调高 $\tau$ 会拉平分布以增加随机探索，调低 $\tau$ 则使高分项更集中。

> [!caution]  $\tau = 0$ 是指 $\tau \to 0^{+}$
> 代码或文献表述中常常出现 $\tau = 0$ ，其实是指 $\tau\to 0^+$ 这个极限。
> 当 $\tau \to 0^{+}$时，最大得分项 $i^\ast = \arg\max_j l_j$ 在指数中占据绝对优势，分布收敛为在 $i^\ast$ 上取 $1$ 其余为 $0$ 的 one-hot 分布，等价于[[#贪心采样]]。

[html-card height=620](../assets/decoder-distribution-slides.html)

调整完概率锐度后，再通过采样策略从分布中选出最终输出信息元：

![630](../assets/decoder-sampling-diagram.svg)

### 贪心采样

每步直接选取概率最大信息元。结果完全确定但无法回溯，早步错选可能导致后续陷入次优或重复循环。翻译等确定性任务常改用保留多分支的 [[Encoder-Decoder-And-Seq2Seq#自回归生成|束搜索]]。

### Top-K 采样

给定候选词数上限 $K$，从词表按概率从高到低截断保留前 $K$ 个词构成候选集 $\mathcal{C}$，再按重归一化后的抽样概率 $q_i = p_i / \sum_{j\in\mathcal{C}} p_j$（$i\in\mathcal{C}$）随机抽样。该策略的缺点是当分布极尖锐时，仍会强行纳入低概率词。

### Top-P 采样

给定累计概率阈值 $P \in (0, 1]$，按概率从高到低累加，取累计概率刚达到 $P$ 的最小集合作为候选集 $\mathcal{C}$。随后依重归一化概率 $q_i$ 随机抽样，候选个数会随上下文不确定度动态增减。

# KV Cache

在模型权重冻结且施加[[Attention-In-Transformer#因果掩码|因果掩码]]的前提下，位置 $j \le t-1$ 的注意力只允许读取 $1 \dots j$ 的前缀状态，不依赖后续新追加的信息元。因此，信息元前缀在各层算出的键向量与值向量一经生成便保持不变。

**KV Cache（键值缓存）** 在推理时保存已处理位置的键矩阵与值矩阵。第 $t$ 步只需输入最新单个信息元 $\boldsymbol{x}_t \in \mathbb{R}^{1 \times d_{\text{model}}}$，在每层仅算出当前位置的单行 $\boldsymbol{q}_t, \boldsymbol{k}_t, \boldsymbol{v}_t$，将 $\boldsymbol{k}_t, \boldsymbol{v}_t$ 追加至缓存末尾后，用 $\boldsymbol{q}_t$ 与完整缓存做点积注意力即可得到末行得分 $\boldsymbol{l}_t$。

![760](../assets/decoder-kv-cache.svg)

## 回答生成

开启 KV Cache 后，单次回答的生成拆分为两个阶段。

### 预填充（Prefill）

一次性并行输入长度为 $L$ 的初始提示词。这一步需要完成前向计算，将各层算出的全部 $\mathbf{K}$、$\mathbf{V}$ 写入缓存，最后取末行得分 $\boldsymbol{l}_L$ 生成第 1 个新信息元。

模型权重从显存读入一次，就能同时复用于全部 $L$ 个信息元的矩阵乘法，计算单元利用率高，属于 **计算密集阶段（Compute-bound）**

### 逐词解码（Decode）

预填充后每步只输入最新生成的 **1 个信息元**。每一层只需为它算出当前的 $\boldsymbol{q}, \boldsymbol{k}, \boldsymbol{v}$，将 $\boldsymbol{k}, \boldsymbol{v}$ 追加进缓存后，再用 $\boldsymbol{q}$ 与完整历史缓存做注意力计算。由于缓存中不存在未来位置，这一步不再需要因果掩码。

每次只处理 1 个信息元，计算退化为单行向量乘矩阵，计算量很小。但每生成 1 个词，仍须把庞大的全网权重与历史 KV Cache 从显存完整读取一遍，因此生成速度主要受限于显存读写带宽，属于 **访存密集阶段（Memory-bound）**

## 显存开销

KV Cache 的代价是显存占用会随着**并发请求数**和**上下文长度**线性增长。

对于并发批大小为 $B$、当前序列长度为 $t$ 的请求，KV Cache 的总显存占用（字节）为 $M_{\text{total}} = B \cdot t \cdot \underbrace{2 \cdot N_{\text{layer}} \cdot h_{kv} \cdot d_k \cdot b}_{\text{单个信息元的缓存开销 } M_{\text{token}}}$

- **$2$**：每个信息元需同时缓存键（$\mathbf{K}$）与值（$\mathbf{V}$）两份状态。
- **$N_{\text{layer}}$**：解码器层数。
- **$h_{kv}$、$d_k$**：每层的键值头数与单头维度（假设键与值同维）。
- **$b$**：单个数值占用的字节数（如 `bf16` 精度下 $b = 2$）。

以$N_{\text{layer}} = 32$、$h_{kv} = 8$、$d_k = 128$、`bf16` 精度为例，单条请求长度达到 **8192** 时，仅 KV Cache 就占去 **$1\text{ GiB}$**，若同时处理 **32 路并发**，缓存总量便高达 **$32\text{ GiB}$**。

现代大模型在**模型结构**与**推理引擎**上对 KV Cache 进行优化：

- **模型侧（缩小单个信息元的存储体积）**：在设计注意力机制时减少需要缓存的键值规模，或在存储时降低数值精度，直接压低公式中的 $h_{kv}$、$d_k$ 与 $b$。
- **系统侧（提高显存利用率与复用率）**：在推理框架中改用动态分块管理显存以消除预分配碎片，并在多轮对话或共享系统提示词的场景下跨请求复用已有前缀缓存，避免重复计算与存储。

