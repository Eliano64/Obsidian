---
title: Position Encoding
tags:
  - Transformer
categories:
  - Artificial Intelligence
date: 2026-11-09 22:35:00
katex: true
---
# 为什么需要位置编码

循环网络靠时间步递推隐含次序，而 Transformer 对整个序列并行计算，[[Attention#位置信息|自注意力只比较内容相似度、不感知词元顺序]]，因此必须显式注入位置信息。

# 弃用方案

早期方案均在模型输入端改变词嵌入。

记序列长度为 $L_{\text{seq}}$，两个词元（Token）的位置下标分别为 $m$ 与 $n$，对应的词嵌入行向量为 $\boldsymbol{e}_m, \boldsymbol{e}_n$、输入端位置向量为 $\boldsymbol{p}_m, \boldsymbol{p}_n$，单头查询与键投影矩阵分别为 $\mathbf{W}_Q$ 与 $\mathbf{W}_K$。各早期输入端方案的局限对比如下：

| 早期方案           | 做法                                                                                       | 根本局限                                                                                                                             |
| -------------- | ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| 拼接位置向量         | 在输入端将位置向量拼接到词嵌入行向量 $\boldsymbol{e}_m$ 末尾                                                 | 扩宽后续所有投影矩阵，且经首层线性变换后仍与语义混入同一空间                                                                                                   |
| 整数或 $[0,1]$ 标量 | 直接传入位置整数 $m$ 或归一化值 $m / L_{\text{seq}}$                                                  | 整数随句长无限增长破坏嵌入尺度；除以 $L_{\text{seq}}$ 会锁死最大长度且不同句长下相邻步幅不恒定                                                                         |
| 正弦位置编码         | 用多频率正余弦构造 $[-1,1]$ 有界位置向量 $\boldsymbol{p}_m$ 并令输入为 $\boldsymbol{e}_m + \boldsymbol{p}_m$ | 投影后位置交互项变为 $\boldsymbol{p}_m\mathbf{W}_Q\mathbf{W}_K^{\top}\boldsymbol{p}_n^{\top}$，可学习矩阵跨维混合频率后不再严格只依赖相对距离 $n-m$，且首层信号随层数加深逐渐稀释 |

# 旋转位置编码

**旋转位置编码（Rotary Position Embedding, RoPE）** 不在输入端修改词嵌入，而是在每层注意力完成线性投影**之后**，直接在注意力头内对查询与键向量按位置施加二维子空间正交旋转，从代数结构上保证内积严格只取决于相对位移 $n-m$。

> [!important] RoPE 的作用边界
> - **不旋转值矩阵 $\mathbf{V}$**：位置信息旨在让查询与键在点积打分时体现相对距离。$\mathbf{V}$ 不参与匹配打分，仅按注意力权重加权求和，旋转 $\mathbf{V}$ 只会让输出特征随绝对位置发生无意义的偏转。
> - **交叉注意力不施加 RoPE**：自注意力中查询与键来自同一条序列，下标差 $n-m$ 直接表示两个词在句中的间隔词数。而在[[Attention-In-Transformer#交叉注意力|交叉注意力]]中，查询来自目标序列第 $m$ 位、键来自源序列第 $n$ 位。源句与目标句长度不同且常有语序调换（例如句末状语译至句首），跨序列的下标差 $n-m$ 不代表真实的词语距离。两条序列各自的词序已分别由编码器和解码器的自注意力注入，交叉注意力只需直接比较内容相似度。

## 旋转原理

设单头查询与键维数为偶数 $d_k$，将其两两配对分为 $d_k/2$ 个二维子平面（组索引 $j=0,1,\dots,\frac{d_k}{2}-1$）。记旋转底数为 $\theta_{\text{base}}$（经典取 $10{,}000$，长上下文现代大模型常提高至 $500{,}000$ 或 $1{,}000{,}000$），则第 $j$ 组角频率 $\omega_j$ 与任意旋转角 $\theta$ 对应的二维旋转矩阵 $\mathbf{R}(\theta)$ 定义如下：

$$
\omega_j = \theta_{\text{base}}^{-2j/d_k}, \qquad
\mathbf{R}(\theta) = \begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}
$$

对于位置 $m$ 的查询向量 $\boldsymbol{q}_m$，其第 $j$ 组二维分量 $(q_{2j}, q_{2j+1})$ 写作列向量左乘 $\mathbf{R}(m\omega_j)$ 得到旋转后分量 $(q'_{2j}, q'_{2j+1})^{\top}$（位置 $n$ 的键向量 $\boldsymbol{k}_n$ 第 $j$ 组 $(k_{2j}, k_{2j+1})$ 同理旋转 $\mathbf{R}(n\omega_j)$）。正交旋转只改变角度，保持向量长度不变：

$$
\begin{bmatrix} q'_{2j} \\ q'_{2j+1} \end{bmatrix} = \mathbf{R}(m\omega_j)\begin{bmatrix} q_{2j} \\ q_{2j+1} \end{bmatrix}
$$

利用旋转矩阵的正交性与角度可加性 $\mathbf{R}(\alpha)^{\top}\mathbf{R}(\beta) = \mathbf{R}(\beta-\alpha)$（$\alpha,\beta$ 为任意角度），位置 $m$ 旋转后查询与位置 $n$ 旋转后键的第 $j$ 组点积贡献化简为：

$$
\left(\mathbf{R}(m\omega_j)\begin{bmatrix} q_{2j} \\ q_{2j+1} \end{bmatrix}\right)^{\top}
\left(\mathbf{R}(n\omega_j)\begin{bmatrix} k_{2j} \\ k_{2j+1} \end{bmatrix}\right)
= \begin{bmatrix} q_{2j} \\ q_{2j+1} \end{bmatrix}^{\top}
\mathbf{R}\left((n-m)\omega_j\right)
\begin{bmatrix} k_{2j} \\ k_{2j+1} \end{bmatrix}
$$

最终内积只取决于相对位置差 $n-m$ 而彻底消除绝对位置 $m$，实现了用绝对位置旋转编码显式表达相对位置。

## 数组化实现

尽管旋转角 $\theta_{m,j} = m\omega_j$ 同时依赖词元位置下标 $m$ 与维度组下标 $j$，但实际实现不需要对位置和维度编写双层嵌套循环，也不需要构造含大量零元素的 $d_k\times d_k$ 分块对角矩阵，而是借助[[../drafts/Array-Programming#广播|向量外积]]与[[../drafts/Array-Programming#索引与切片|隔位切片]]转化为 $O(d_k)$ 的逐元素数组运算。

设待旋转的查询或键数组 `x` 形状为 `(..., L, d_k)`（$L$ 为序列长度，省略号保留任意前导批次维与头维），`theta_base` 为旋转底数，实现如下：

```python
# 1. 构造位置列向量 (L, 1) 与角频率行向量 (1, d_k // 2)
pos = arange(L).reshape(L, 1)
j = arange(d_k // 2).reshape(1, d_k // 2)
omega = theta_base ** (-2 * j / d_k)

# 2. 外积一次生成全序列角度矩阵 (L, d_k // 2)，消除 (m, j) 双层循环
angles = pos @ omega
cos_tab, sin_tab = cos(angles), sin(angles)

# 3. 奇偶切片并按二维旋转公式逐元素乘加（广播自动跨前导维复用正余弦表）
a, b = x[..., 0::2], x[..., 1::2]        # 形状均为 (..., L, d_k // 2)

# 4. 分配与 x 同形的输出数组，按奇偶切片写回 (..., L, d_k)
out = empty_like(x)
out[..., 0::2] = a * cos_tab - b * sin_tab     # 对应 q'_{2j}
out[..., 1::2] = a * sin_tab + b * cos_tab     # 对应 q'_{2j+1}
```

# 上下文窗口扩展

设模型在预训练阶段见过的最大序列长度为 $L_{\text{train}}$，训练过程中位置索引 $m$ 仅落在 $[0, L_{\text{train}}-1]$ 区间内。推理时输入长度 $L_{\text{infer}} > L_{\text{train}}$ 的文本（即**长度外推**），若直接沿用原频率公式往往会导致生成质量急剧退化，表现为注意力权重错乱、重复输出或乱码。

失效根源在于不同频率组的旋转周期差异。记第 $j$ 组二维子空间转满一圈（$2\pi$ 弧度）所需的词元跨度为波长 $\lambda_j$，有：

$$
\lambda_j = \frac{2\pi}{\omega_j} = 2\pi\theta_{\text{base}}^{2j/d_k}
$$

对 $j$ 较小的高频组（$\lambda_j \ll L_{\text{train}}$），训练窗口内已经旋转过许多完整周期，$[0, 2\pi)$ 上的各类角度关系均已被模型充分学到。而对 $j$ 较大的低频组（$\lambda_j \ge L_{\text{train}}$），训练期内相对旋转角 $(n-m)\omega_j$ 始终只覆盖 $[0, L_{\text{train}}\omega_j)$ 这一小段弧。一旦 $L_{\text{infer}} > L_{\text{train}}$，远距离词元对的相对旋转角便会跨出这段弧，进入模型训练期从未接触过的角度区间，从而算出异常的点积打分，使 Softmax 分布失去分辨力。

要将模型可用的上下文窗口从 $L_{\text{train}}$ 扩展至目标长度 $L_{\text{target}}$（$L_{\text{target}} > L_{\text{train}}$），核心思路是将长序列下的低频旋转角重新拉回训练期见过的角度区间，并通常配合少量长文本微调让权重适应调整后的频率分布。

主流扩展方法分为以下三类。

## 位置插值（Position Interpolation, PI）

保持各组角频率 $\omega_j$ 不变，按目标扩展比例把原始位置索引 $m \in [0, L_{\text{target}}-1]$ 线性缩小为缩放后位置 $m' = m \cdot \frac{L_{\text{train}}}{L_{\text{target}}}$。当 $m$ 增至 $L_{\text{target}}$ 时 $m'$ 不超过 $L_{\text{train}}$，从而将全部旋转角 $m'\omega_j$ 压回训练见过的弧段。缺点在于该策略把所有频率组的相邻位置角度差统一缩小为原来的 $L_{\text{train}}/L_{\text{target}}$，扩展倍数较大时，负责区分相邻词序的高频组旋转步幅变得过于密集，削弱局部词序分辨力。

## 增大旋转底数（如 NTK-Aware 缩放）

保持原始位置索引 $m$ 不变，将角频率公式中的底数调大为新底数 $\theta'_{\text{base}} > \theta_{\text{base}}$（例如从 $10{,}000$ 提高到 $500{,}000$）。由于指数 $-2j/d_k$ 随 $j$ 变化，$j=0$ 时 $\omega_0 = 1$ 完全不变，小 $j$ 高频组受影响极小，保留了相邻位置的分辨能力。而 $j$ 接近 $d_k/2$ 的低频组指数接近 $-1$，角频率 $\omega_j$ 显著缩小、波长拉长，使长距离下的低频旋转角不再越界。

## 按波长分段缩放（如 YaRN）

直接比较各组波长 $\lambda_j$ 与训练窗口 $L_{\text{train}}$ 来区分对待不同频段。对训练期已转过多圈的高频组（$\lambda_j \ll L_{\text{train}}$）保留原频率不做压缩，对从未转满一圈的低频组（$\lambda_j > L_{\text{train}}$）执行线性位置插值压回已知弧段，中间频段则在两者之间平滑过渡。此外，随着序列变长、参与 Softmax 归一化的键数增多，注意力分布容易趋于平坦，这类方法还会对点积打分乘以一个温度缩放系数来保持权重聚焦。
