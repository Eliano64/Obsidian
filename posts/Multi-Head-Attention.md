---
title: Multi Head Attention
tags:
  - Transformer
categories:
  - Artificial Intelligence
date: 2026-11-10 00:20:00
katex: true
---

# 为什么需要多个 Head

单头注意力只有一套查询、键、值（$\mathbf{Q},\mathbf{K},\mathbf{V}$）投影，序列中语法修饰、代词指代与事件状态等多重关系被迫挤在同一个表示空间打分。**多头注意力（Multi-Head Attention, MHA）** 并行部署 $h$ 套独立投影（$h$ 为注意力头数），在多个低维子空间中同步提取不同关系模式再融合。

各 Head 最终关注什么关系并非人工指定，而是在梯度训练中自发分工。例如在「猫昨天在窗台睡觉，因为它累了」中，不同 Head 可分别捕捉代词指代、时间修饰、动作主语与状态描述（下图弧线仅标出主权重连接，实际仍对全序列分配权重）：

![四个 Head 关注不同关系|637](../assets/multi-head-example.svg)

# 表示空间的拆分

为避免 $h$ 个头各自使用完整的模型表示维数 $d_{\text{model}}$ 造成 $h$ 倍参数与算力膨胀，Transformer 按头数切分特征维。设单头键维数 $d_k$ 与值维数 $d_v$ 满足 $d_k = d_v = d_{\text{model}} / h$，因此工程上通常要求 $h$ 整除 $d_{\text{model}}$（如 $d_{\text{model}}=512, h=8$ 得每头 $64$ 维）。

- **维数拆分、序列不拆分**：记输入序列长度为 $N$，每个 Head 依然面向整条长度为 $N$ 的序列，各自产出完整的 $N\times N$ 权重矩阵。
- **投影参数总规模守恒**：单个 Head 的投影矩阵形状为 $d_{\text{model}}\times d_k$，全部 $h$ 个 Head 拼接后的投影总参数恰好等效于一整块 $d_{\text{model}}\times d_{\text{model}}$ 映射。所谓子空间，正是这些各自学得的投影矩阵所张成的不同坐标系。

[html-card height=860](../assets/multi-head-slides.html)

# 每个 Head 的计算

设输入序列矩阵为 $\mathbf{X} \in \mathbb{R}^{N\times d_{\text{model}}}$，第 $i$ 个 Head（$i=1,\dots,h$）的可学习投影矩阵依次为 $\mathbf{W}_Q^{(i)},\mathbf{W}_K^{(i)}\in\mathbb{R}^{d_{\text{model}}\times d_k}$ 与 $\mathbf{W}_V^{(i)}\in\mathbb{R}^{d_{\text{model}}\times d_v}$。先投影得到该头的查询 $\mathbf{Q}_i$、键 $\mathbf{K}_i$ 与值 $\mathbf{V}_i$，再独立执行一次 [[Attention#缩放点积注意力|缩放点积注意力]] 得到形状为 $N\times d_v$ 的子空间输出 $\operatorname{head}_i$：

$$
\mathbf{Q}_i=\mathbf{X}\mathbf{W}_Q^{(i)},\qquad
\mathbf{K}_i=\mathbf{X}\mathbf{W}_K^{(i)},\qquad
\mathbf{V}_i=\mathbf{X}\mathbf{W}_V^{(i)},\qquad
\operatorname{head}_i=\operatorname{Attention}(\mathbf{Q}_i,\mathbf{K}_i,\mathbf{V}_i)
$$

随后将全部 $h$ 个头的输出 $\operatorname{head}_1,\dots,\operatorname{head}_h$ 沿特征维横向拼接成 $N\times hd_v$ 矩阵，并右乘可学习输出投影矩阵 $\mathbf{W}_O \in \mathbb{R}^{hd_v\times d_{\text{model}}}$，得到回到原形状 $N\times d_{\text{model}}$ 的输出 $\mathbf{O}$：

$$
\mathbf{O}=\operatorname{Concat}(\operatorname{head}_1,\dots,\operatorname{head}_h)\mathbf{W}_O
$$

`Concat` 只是把 $h$ 个头的输出首尾拼成一条长向量，各子空间的信息仍然隔离在各自的列区间内。右乘 $\mathbf{W}_O$ 时，输出向量的每一维都由拼接长向量与 $\mathbf{W}_O$ 对应整列做点积，从而完成跨头信息融合。同时输入与输出形状保持同为 $N\times d_{\text{model}}$，可以直接衔接 [[Residual-Networks#残差连接|残差连接]] 与 [[Norm#LayerNorm|LayerNorm]]。

> [!tip] 工程实现：用张量变换替代逐头循环与拼接
> 逐头串行计算再拼接会触发 $h$ 次小矩阵核函数启动并重复读取输入 $\mathbf{X}$，难以跑满 GPU 并行算力。实际代码利用[[Array-Programming#张量缩并|分块矩阵乘法]]，把 $h$ 组权重横向合并为三张大矩阵 $\mathbf{W}_Q,\mathbf{W}_K\in\mathbb{R}^{d_{\text{model}}\times hd_k}$ 与 $\mathbf{W}_V\in\mathbb{R}^{d_{\text{model}}\times hd_v}$ 一次完成乘法，再经重塑与转置把头维拆至批次维并行算完全头注意力，最后逆向转置合并末两维等价实现 `Concat`。代码如下：
>
> ```python
> # 1. 合并投影：一次大矩阵乘替代 h 次独立投影，输出形状 (B, N, h * d_k)
> Q = X @ W_Q
> K = X @ W_K
> V = X @ W_V
>
> # 2. 拆头并转置为 (B, h, N, d_k)：先按内存连续次序切分尾维，再交换第 1、2 维
> # 不可直接 reshape(B, h, N, d_k)，否则会把不同词元位置的特征混入同一头
> Q = Q.reshape(B, N, h, d_k).transpose(1, 2)
> K = K.reshape(B, N, h, d_k).transpose(1, 2)
> V = V.reshape(B, N, h, d_v).transpose(1, 2)
>
> # 3. 批量注意力：矩阵乘仅对末两维求内积，前导维 (B, h) 并行独立计算
> scores = (Q @ K.transpose(-2, -1)) / sqrt(d_k)   # 形状 (B, h, N, N)
> attn_out = softmax(scores, dim=-1) @ V            # 形状 (B, h, N, d_v)
>
> # 4. 逆向转置回 (B, N, h, d_v)，合并末两维（等价于 Concat）
> concat_out = attn_out.transpose(1, 2).reshape(B, N, h * d_v)
> O = concat_out @ W_O                              # 输出形状回到 (B, N, d_model)
> ```

# KV 缓存压缩

标准 MHA 中查询头数 $h_q$ 与键、值头数 $h_{kv}$ 相等。在大模型自回归 Decode 阶段，每生成 $1$ 个新词元（Token）都必须读出全部历史 [[Attention-In-Transformer#KV Cache|KV 缓存]]，使显存容量与访存带宽成为 [[../drafts/vLLM|推理服务]] 的核心瓶颈。现代架构通过共享或低秩压缩减少键值头数 $h_{kv}$：

- **MQA（Multi-Query Attention）**：全部 $h_q$ 个查询头共用 $1$ 套键与值（$h_{kv} = 1$），KV 显存降至 $1/h_q$，但表现精度略有下降。
- **GQA（Grouped-Query Attention）**：将查询头划为 $g$ 组共享 $g$ 套键值（$h_{kv}=g$，如 LLaMA-3、Qwen 采用），在精度接近 MHA 的同时将 KV 缓存压缩至 $g/h_q$。
- **MLA（Multi-Head Latent Attention，DeepSeek-V2/V3）**：将隐状态低秩压缩为单一潜在向量缓存。推理期借助矩阵结合律将上投影吸收进查询投影矩阵与输出投影矩阵，无需在显存中展开完整键值矩阵，显著压低长序列 KV 占用。

| 架构 | 查询头数 | KV 头数 / 缓存形式 | 单词元 KV 显存相对占比 |
| --- | --- | --- | --- |
| MHA | $h_q$ | $h_{kv} = h_q$ | $1$ |
| GQA | $h_q$ | $h_{kv} = g$（$1 < g < h_q$） | $g / h_q$ |
| MQA | $h_q$ | $h_{kv} = 1$ | $1 / h_q$ |
| MLA | $h_q$ | 低秩潜向量缓存 | 远小于常规 GQA |
