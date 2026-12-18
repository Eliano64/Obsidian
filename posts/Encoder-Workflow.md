---
title: Encoder Workflow
tags:
  - Transformer
categories:
  - Artificial Intelligence
date: 2026-11-10 11:20:00
katex: true
---

# 输入表示

设序列长度为 $N$，模型表示维数为 $d_{\text{model}}$。每个信息元（Token）经 [[Word-Embeddings|词嵌入查表]] 并结合 [[Position-Encoding|位置编码]] 后，按行堆叠成输入序列矩阵 $\mathbf{X}^{(0)} \in \mathbb{R}^{N\times d_{\text{model}}}$：行对应信息元位置，列对应特征维数，各位置在各子层间共用权重。

![编码器一侧的架构|630](../assets/encoder-architecture.svg)

# 一层编码器

单层编码器依次包含**多头自注意力**与**逐位置前馈网络（FFN）**两个子层，各子层外配残差连接与层归一化。下文先按原始 Post-Norm 顺序写出张量形态，再在 `Norm` 一节对比现代深层排布。

## 自注意力子层

多头自注意力在全序列范围内汇总上下文，其输出投影保持形状仍为 $N\times d_{\text{model}}$：

$$
\mathbf{A}=\operatorname{MultiHeadAttention}(\mathbf{X}^{(0)}), \qquad
\mathbf{U}=\operatorname{LayerNorm}(\mathbf{X}^{(0)}+\mathbf{A})
$$

这里 $\mathbf{A}$ 为自注意力输出矩阵，$\mathbf{U}$ 为经 [[Residual-Networks|残差相加]] 与 [[Norm#LayerNorm|LayerNorm]] 归一化后的中间表示。

> [!question] 为什么用 LayerNorm 而不是 BatchNorm
> BatchNorm 需按样本对齐同一位置并跨批次统计均值方差，但文本长度不一且同位置不对应同一语义；LayerNorm 对单个信息元自身的 $d_{\text{model}}$ 个特征独立归一化，与批次内其他样本及序列长度无关。

## 前馈网络子层

前馈网络对 $\mathbf{U}$ 的每一行独立做相同的非线性变换（不混合不同位置），得到 $\mathbf{F} = \operatorname{FFN}(\mathbf{U})$ 后再经残差与归一化输出本层结果 $\mathbf{X}^{(1)} \in \mathbb{R}^{N\times d_{\text{model}}}$：

$$
\mathbf{X}^{(1)} = \operatorname{LayerNorm}(\mathbf{U} + \mathbf{F})
$$

记单个位置的行向量为 $\boldsymbol{x}\in\mathbb{R}^{1\times d_{\text{model}}}$，中间扩展维数为 $d_{\text{ff}}$，可学习权重为 $\mathbf{W}_1\in\mathbb{R}^{d_{\text{model}}\times d_{\text{ff}}}$、$\mathbf{W}_2\in\mathbb{R}^{d_{\text{ff}}\times d_{\text{model}}}$，偏置为 $\boldsymbol{b}_1,\boldsymbol{b}_2$，经典 FFN 写为：

$$
\operatorname{FFN}(\boldsymbol{x})=\operatorname{ReLU}(\boldsymbol{x}\mathbf{W}_1+\boldsymbol{b}_1)\mathbf{W}_2+\boldsymbol{b}_2
$$


> [!question] FFN 有什么用？为什么不能只有注意力？
> 自注意力中的 Softmax 只决定跨位置混合比例，值向量本身仅做线性加权与线性投影，缺少特征维非线性激活，面临与 [[From-Perceptron-To-MLP#^e9155c|只堆叠线性变换]] 相同的表达局限。
>
> 两者因此分工互补：注意力沿序列维检索**当前上下文**以汇总线索，FFN 则沿特征维在单位置内提炼特征，并充当权重固化的**静态键值记忆**。略去偏置，记 $\mathbf{W}_1$ 第 $j$ 列为键向量 $\boldsymbol{k}_j$、$\mathbf{W}_2$ 第 $j$ 行为值向量 $\boldsymbol{v}_j$（$j=1,\dots,d_{\text{ff}}$），单位置输出可写为 $\sum_{j=1}^{d_{\text{ff}}} \operatorname{ReLU}(\boldsymbol{x}\boldsymbol{k}_j)\,\boldsymbol{v}_j$。此时 $\boldsymbol{x}$ 汇集上下文线索后仅激活少数匹配的 $\boldsymbol{k}_j$，将对应的 $\boldsymbol{v}_j$ 写回残差流。


[html-card height=620](../assets/transformer-ffn.html)

通常设置为 $d_{ff} = 4d_{model}$，此时 FFN 参数量 $8d_{\text{model}}^2$ 。

> [!Note] SwiGLU
> 
> 现代大模型常将 FFN 的两矩阵实现替换为 **三矩阵门控 SwiGLU** 。
> 
> 两矩阵 FFN 把“生成什么特征”与“特征保留多少”捆绑在同一组权重矩阵中，难以随当前输入动态调节各维特征的贡献。
> 
> **SwiGLU** 生成候选特征和门控。通过逐元素乘法（Hadamard 积）动态调节候选特征矩阵，最后再经降维投影输出：
> 
> $$
> \operatorname{SwiGLU}(\boldsymbol{x}) = \left(\operatorname{SiLU}(\boldsymbol{x}\mathbf{W}_{\text{gate}}) \odot (\boldsymbol{x}\mathbf{W}_{\text{up}})\right)\mathbf{W}_{\text{down}}
> $$
> 
> 其中 $\boldsymbol{x} \in \mathbb{R}^{1 \times d_{\text{model}}}$ 为当前信息元位置的输入行向量，$d_{\text{model}}$ 与 $d_{\text{ff}}$ 分别为模型隐藏维数与前馈中间维数，$\odot$ 表示逐元素乘法。
> 
> 三个线性投影在维度变换与功能上分工明确：
> 
> - **`up`（生成内容，$\mathbf{W}_{\text{up}} \in \mathbb{R}^{d_{\text{model}} \times d_{\text{ff}}}$）**：将当前信息元的 $d_{\text{model}}$ 维表示升维到 $d_{\text{ff}}$ 维以形成候选特征，这一路不经过激活函数，保留原始线性表示。
> - **`gate`（动态调节，$\mathbf{W}_{\text{gate}} \in \mathbb{R}^{d_{\text{model}} \times d_{\text{ff}}}$）**：另一路独立生成 $d_{\text{ff}}$ 个标量并经过 $\operatorname{SiLU}$，每个输出只乘 `up` 对应位置的特征。由于 $\operatorname{SiLU}$ 零点平滑、正半轴无上界且负半轴保留小幅负值与梯度，它可按输入对各维特征分别放大、抑制或小幅反转。
> - **`down`（投回模型空间，$\mathbf{W}_{\text{down}} \in \mathbb{R}^{d_{\text{ff}} \times d_{\text{model}}}$）**：将调节后的 $d_{\text{ff}}$ 维向量压回 $d_{\text{model}}$ 维，使输出能直接与所在块的 [[Residual-Networks#残差连接|残差分支]] 相加。
> 
> ![680](../assets/swiglu-ffn.svg)
> 
> 
> 
> 此时为与参数量 $8d_{\text{model}}^2$ 的经典两矩阵 FFN 保持同等开销，SwiGLU 的中间维 $d_{\text{ff}} \approx \frac{8}{3}d_{\text{model}}$ ，且就近对齐为 128 的整数倍。
> 
> SwiGLU 前向需同时缓存两路中间激活，训练期显存占用高于同参数量的经典 FFN。

## Norm

归一化在残差块内的位置有两种排布。设编码器总层数为 $L$，第 $l$ 层（$l = 0, \dots, L-1$）输入为 $\mathbf{X}^{(l)}$、子层变换为 $F_l$，层归一化记为 $\operatorname{LN}$：

$$
\begin{align}
&\text{Post-Norm:}\quad \mathbf{X}^{(l+1)} = \operatorname{LN}\left(\mathbf{X}^{(l)} + F_l\left(\mathbf{X}^{(l)}\right)\right), \\
 &\text{Pre-Norm:}\quad \mathbf{X}^{(l+1)} = \mathbf{X}^{(l)} + F_l\left(\operatorname{LN}\left(\mathbf{X}^{(l)}\right)\right)
\end{align}
$$

**Post-Norm** 先将层输入 $\mathbf{X}^{(l)}$ 与子层输出 $F_l(\mathbf{X}^{(l)})$ 相加，再在相加结果上执行 `LayerNorm`

**Pre-Norm** 先对 $\mathbf{X}^{(l)}$ 执行 `LayerNorm` 再送入子层 $F_l$，子层输出直接加回未经归一化的 $\mathbf{X}^{(l)}$。

现代深层模型普遍采用 **Pre-Norm** 。将 Pre-Norm 从第 $0$ 层递推展开至第 $L$ 层可得 $\mathbf{X}^{(L)} = \mathbf{X}^{(0)} + \sum_{l=0}^{L-1} F_l(\operatorname{LN}(\mathbf{X}^{(l)}))$。损失 $\mathcal{L}$ 对输入 $\mathbf{X}^{(0)}$ 求导时，恒等项 $\mathbf{X}^{(0)}$ 的导数恒为单位矩阵 $\mathbf{I}$ ，顶层梯度无需经过任何归一化层缩放即可直接传回底层，深层网络在训练初期也能稳定更新。而在 Post-Norm 中，每次相加结果都要经过外侧 `LayerNorm` 重新除以标准差，反向传播时梯度每穿过一层外侧 `LayerNorm` 也要乘以同一缩放系数，连乘多层后浅层梯度远小于深层，训练初期若无[[Learning-Rate-Schedule#线性预热|学习率预热]]极易发散。

[html-card height=880](../assets/encoder-layer-prenorm-slides.html)

由于 Pre-Norm 的残差加法路径上不再做归一化，各子层输出逐层累加会使 $\mathbf{X}^{(L)}$ 的数值方差随层数 $L$ 持续增大。因此堆叠完 $L$ 层后，必须在编码器最终输出处额外增加一层 `LayerNorm`。深层模型常同时配合 [[Weight-Initialization-And-Variance#残差结构初始化|残差结构初始化]] 控制输出幅值增长。

# 编码器输出

堆叠 $L$ 层结构相同但参数独立的编码器后，所有位置完全并行计算，输出仍保持 $N\times d_{\text{model}}$（Post-Norm 取 $\mathbf{H}=\mathbf{X}^{(L)}$；Pre-Norm 取最终归一化结果 $\mathbf{H}=\operatorname{LN}(\mathbf{X}^{(L)})$）。编码器不使用因果掩码，每个有效位置均读取全序列上下文。其第 $i$ 行 $\boldsymbol{h}_i \in \mathbb{R}^{1\times d_{\text{model}}}$ 作为第 $i$ 个源位置的上下文表示保留下来。

![编码器的多层堆叠与输出 H|630](../assets/encoder-stack.svg)

整条源句不再被压成单一向量，而是由 $\mathbf{H}$ 一次算出交叉注意力的键矩阵与值矩阵（$\mathbf{W}_K,\mathbf{W}_V$ 为可学习投影矩阵）：

$$
\mathbf{K}=\mathbf{H}\mathbf{W}_K,\qquad
\mathbf{V}=\mathbf{H}\mathbf{W}_V
$$

编码器全程只计算一次 $\mathbf{H}$，供解码器每步按当前查询按需读取。
