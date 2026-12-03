---
title: Model Memory Estimation
tags:
  - DeepLearning
categories:
  - Artificial Intelligence
date: 2026-10-30T09:50:00
katex: true
---

# 参数量计算

记 $\text{fan\_in}^{(l)}$ 与 $\text{fan\_out}^{(l)}$ 分别为第 $l$ 层单输出单元接收的输入个数与该层输出单元个数，网络总参数量 $\Phi$ 为：

$$
\Phi = \sum_{l} \left( \text{fan\_in}^{(l)} \times \text{fan\_out}^{(l)} + \text{fan\_out}^{(l)} \right)
$$

以 `784 -> 256 -> 10` 两层全连接网络为例，第一层含权重 $784 \times 256 = 200{,}704$ 与偏置 $256$，第二层含权重 $256 \times 10 = 2{,}560$ 与偏置 $10$，共 $203{,}530$ 个参数。

卷积层在全部空间位置共享卷积核，设核高 $K_h$、核宽 $K_w$、输入通道数 $C_{\text{in}}$、输出通道数 $C_{\text{out}}$，则该层参数量为 $K_h K_w C_{\text{in}} C_{\text{out}} + C_{\text{out}}$，与输入图像宽高无关。对于层数为 $L$、隐藏维数为 $D$ 的标准 Transformer，单层多头注意力约含 $4D^2$ 个参数，前馈网络约含 $8D^2$ 个参数，主干总参数量可速算为约 $12LD^2$（词表嵌入层另加 $D\lvert\mathcal{V}\rvert$，其中 $\lvert\mathcal{V}\rvert$ 为词表大小）。

# 训练显存组成

参数量 $\Phi$ 不等于训练显存。训练总显存 $M_{\text{train}}$ 由与输入规模无关的**静态显存** $M_{\text{static}}$ 和随批大小 $B$、序列长度 $N$ 变化的**动态激活** $M_{\text{act}}$ 两部分组成：

$$
M_{\text{train}} \approx M_{\text{static}} + M_{\text{act}}
$$

推理阶段无需保存反向状态，动态显存主要转为 [[Attention-In-Transformer#KV Cache|KV Cache]]。

# 静态显存

静态显存存放模型参数、参数梯度与优化器状态。以最常用的 AdamW 优化器为例，纯 `fp32` 训练与开启**自动混合精度（AMP，采用 `bf16` 或 `fp16`）**训练的静态开销均为每参数 $16$ 字节：

$$
M_{\text{static}} \approx 16\Phi\ \text{Bytes}
$$

下表对照两种精度下每项状态的字节开销（表中数值乘以总参数量 $\Phi$ 即得对应字节数）：

| 存储项 | 纯 `fp32` | AMP `bf16`/`fp16` | 说明 |
| --- | --- | --- | --- |
| 模型参数 | 4 字节 | 2 字节 | 权重与偏置本体，AMP 以 16 位参与前向与反向 |
| 参数梯度 | 4 字节 | 2 字节 | 存放反向传播计算得到的参数梯度 |
| 优化器状态（AdamW） | 8 字节 | 8 字节 | 保存 `fp32` 一阶矩与二阶矩两份动量估计 |
| 主权重副本 | 0 字节 | 4 字节 | AMP 专属，在 `fp32` 精度下执行更新后再回写 16 位副本 |
| 静态总计 | 16 字节 | 16 字节 | 每参数固定字节数，与 batch 和序列长度无关 |

两种 16 位格式在数值范围上存在区别。`bf16`（8 位指数、7 位尾数）保留了与 `fp32` 相同的指数位宽，动态范围一致，可直接稳定训练；`fp16`（5 位指数、10 位尾数）动态范围较窄且微弱梯度易下溢为零，须配合 `GradScaler` 在反向前放大损失、更新前再缩回梯度。

# 动态激活

训练阶段[[Backpropagation-Chain-Rule#自动微分|反向传播]]计算各层梯度需复用前向输入张量，因此中间激活必须驻留显存直至反向求导退回该层。

设标准 Transformer 的层数为 $L$、隐藏维数为 $D$、注意力头数为 $H$、批大小为 $B$、序列长度为 $N$、词表大小为 $|\mathcal{V}|$。在 AMP 16 位激活下（纯 `fp32` 时各线性与注意力激活项翻倍），默认启用 [[Attention-In-Transformer#FlashAttention|FlashAttention]] 不保存 $N\times N$ 注意力矩阵，单层激活合计约 $34BND$ 字节，加上输出层 `fp32` logits 与反向初始梯度的瞬时缓冲得：

$$
M_{\text{act}} \approx 34 L B N D + 4 B N |\mathcal{V}|\ \text{Bytes}
$$

两类常见配置对动态激活的影响如下：

- **未启用 FlashAttention 的朴素注意力**：须显式保存全部层的 $N\times N$ 注意力矩阵与掩码，上式额外增加 $5 L B H N^2$ 字节，长序列下平方膨胀会迅速占满显存。
- **开启[[Backpropagation-Chain-Rule#自动微分|梯度检查点]]**：只保留每层输入边界并在反向时逐层重算层内激活，可将主干激活从 $34LBND$ 压降至约 $2LBND$ 字节，代价是额外增加约三分之一的计算时间。

# 估算流程

1. **计算静态显存**：按 $M_{\text{static}} = 16\Phi$ 字节算出模型参数、梯度与 AdamW 优化器状态的固定底座。
2. **计算动态激活**：代入 $L, B, N, D, |\mathcal{V}|$ 与当前选用的注意力算子、检查点策略算出 $M_{\text{act}}$。
3. **预留缓存余量并换算单位**：框架缓存分配器按整块管理显存，实际保留峰值（`reserved`）通常比张量净占用（`allocated`）高出约 $10\%\sim 15\%$。将 $M_{\text{static}} + M_{\text{act}}$ 乘以约 $1.1$ 后除以 $2^{30}$ 换算为 $\text{GiB}$，即可对照显卡物理显存判断是否越界。

例如训练参数量 $\Phi = 1.5\times 10^9$ 的模型（$L = 28, D = 1536, |\mathcal{V}| = 150{,}000$），取 $B = 4, N = 2048$ 并开启 `bf16` 与 FlashAttention。静态显存为 $16 \times 1.5\times 10^9 = 24.0\ \text{GB}$（约 $22.4\ \text{GiB}$），动态激活为 $34 \times 28 \times 4 \times 2048 \times 1536 + 4 \times 4 \times 2048 \times 150{,}000 \approx 16.9\ \text{GB}$（约 $15.7\ \text{GiB}$），计入 $10\%$ 分配器余量总需求约 $41.9\ \text{GiB}$。若改用梯度检查点将层内激活压至 $2LBND$（约 $0.66\ \text{GiB}$），激活总计降至约 $5.24\ \text{GiB}$，计入余量后约 $30.3\ \text{GiB}$ 即可放入 $32\ \text{GiB}$ 单卡。

> [!warning] 单位换算与越界换页降速
> 模型参数规模标签（如 `1.5B`）按十进制 $10^9$ 计数，而显卡物理容量按二进制 $1\ \text{GiB} = 2^{30}\ \text{Bytes} \approx 1.074\times 10^9\ \text{Bytes}$ 标定。一旦峰值超过可用物理显存，Linux 默认直接抛出 OOM 中断，而启用共享内存回退的驱动（如 Windows WDDM）会将溢出页换出至主机内存经低带宽 PCIe 总线反复读写，引发类似[[Virtual-Memory-And-Demand-Paging|虚拟内存缺页抖动]]的跨总线开销，造成数倍至十余倍的断崖式降速。
