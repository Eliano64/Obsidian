---
title: Attention In Transformer
tags:
  - Transformer
categories:
  - Artificial Intelligence
date: 2026-11-09 23:37:00
katex: true
---

# 三类注意力

Transformer 通过注意力更新序列表示：进入注意力前，每个信息元（Token）的向量主要承载自身语义与位置；经过注意力后，各位置向量在不改变序列长度与向量维度的前提下融入上下文信息。通用计算流程见 [[Attention#计算步骤|一次注意力计算]]。

![631](../assets/attention-before-after.svg)

Transformer 中的三类注意力共享相同的计算流程，在实现上均采用 [[Multi-Head-Attention|多头注意力]]，区别仅在于查询、键与值的来源：

| 类型 | 查询来自 | 键与值来自 | 作用 |
| --- | --- | --- | --- |
| 自注意力 | 输入序列 | 输入序列 | 生成输入序列的上下文表示 |
| 掩码自注意力 | 输出序列 | 输出序列 | 生成当前输出前缀的上下文表示 |
| 交叉注意力 | 解码器 | 编码器 | 根据当前生成状态读取输入序列 |

# 自注意力

编码器使用自注意力处理输入序列。每个位置既发起查询，也提供键和值。因此每个位置都能观察整个序列，并根据与其他位置的关系重新生成表示。

例如在句子「The animal didn't cross the street because it was too tired」中，代词 it 在更新自身表示时，与 animal 的匹配程度最高，与 street 等位置也有一定匹配。

设序列长度为 $N$，查询 $\mathbf{Q}\in\mathbb{R}^{N\times d_k}$、键 $\mathbf{K}\in\mathbb{R}^{N\times d_k}$、值 $\mathbf{V}\in\mathbb{R}^{N\times d_v}$（$d_k$、$d_v$ 为键与值的特征维数），[[Attention#缩放点积注意力|公式仍为以下形式]]：

$$
\operatorname{Attention}(\mathbf{Q},\mathbf{K},\mathbf{V})=\operatorname{softmax}\left(\frac{\mathbf{QK^{\top}}}{\sqrt{d_k}}\right)\mathbf{V}
$$

![631](../assets/attention-example-lines.svg)

# 掩码自注意力

解码器在训练时一次收到完整的目标序列。不加限制时，前面位置在更新表示时可以直接读取后面的正确答案，训练因此失去意义。

## 因果掩码

解决这个问题的办法是采用**因果掩码（Causal Mask）**。把每个位置可见的范围限制在自身及之前。匹配分数矩阵的右上三角被置为 $-\infty$，对角线与下三角保持不变。这样，第 $i$ 行只有第 $j\le i$ 列参与 Softmax。

掩码矩阵的边长等于序列长度。这样，即使一次读入完整序列，每个位置也只能根据自身及之前的前缀预测下一个信息元，与自回归推理语义一致。

训练阶段一次并行读入完整目标序列，以及 Decoder-Only 模型推理的预填充（Prefill）阶段并行处理整段提示词时，都必须施加因果掩码防止靠前位置读到靠后位置。

做法是在匹配分数上加入掩码矩阵 $\mathbf{M}$：允许关注的位置取 0，需要遮挡的位置取 $-\infty$。经过 Softmax，被遮挡位置的权重变为 0：

$$
\operatorname{Attention}(\mathbf{Q},\mathbf{K},\mathbf{V})
=
\operatorname{softmax}\left(\frac{\mathbf{QK^{\top}}}{\sqrt{d_k}}+\mathbf{M}\right)\mathbf{V}
$$

[html-card height=560](../assets/attention-causal-mask-slides.html)

# 交叉注意力

掩码自注意力之后，解码器已经形成当前输出序列的上下文表示，需要据此回到编码器输出中读取源序列信息。

设解码器的当前序列表示为 $\mathbf{Z}$，编码器的最终输出为 $\mathbf{H}$，$\mathbf{W}_Q,\mathbf{W}_K,\mathbf{W}_V$ 分别为查询、键与值的可学习投影矩阵，则交叉注意力由 $\mathbf{Z}$ 生成查询 $\mathbf{Q}$，由 $\mathbf{H}$ 生成键 $\mathbf{K}$ 与值 $\mathbf{V}$：

$$
\mathbf{Q}=\mathbf{Z}\mathbf{W}_Q,\qquad
\mathbf{K}=\mathbf{H}\mathbf{W}_K,\qquad
\mathbf{V}=\mathbf{H}\mathbf{W}_V
$$

由于 $\mathbf{H}$ 只在编码阶段计算一次，解码每一步均可复用这组源序列表示。