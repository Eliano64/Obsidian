---
title: Transformer Architecture
tags:
  - Transformer
categories:
  - Artificial Intelligence
date: 2026-11-10 13:35:00
katex: true
---
# 整体架构


**Transformer** 是彻底舍弃循环递推、完全基于自注意力构建序列全局交互的模型架构，同时支持编码阶段的并行计算与解码阶段的自回归生成。

[html-card height=800](../assets/transformer-architecture.html)

现代主流大语言模型在五个核心部件上完成了系统升级：

| 部件       | 原始 Transformer（2017）  | 现代大语言模型主流配置                                                                                       |
| -------- | --------------------- | ------------------------------------------------------------------------------------------------- |
| 宏观架构     | Encoder-Decoder       | [[Large-Language-Models#为什么 Decoder-Only 胜出？\|Decoder-Only]]                                      |
| 归一化位置    | Post-Norm + LayerNorm | [[Encoder-Workflow#Norm\|Pre-Norm]] + [[Norm#RMSNorm]]                                            |
| 位置编码     | 输入端相加正弦编码             | [[Position-Encoding#旋转位置编码\|旋转位置编码（RoPE）]]                                                        |
| 前馈网络     | 两矩阵 + ReLU            | [[Encoder-Workflow#前馈网络子层\|三矩阵SwiGLU]]                                                   |
| 注意力缓存与内核 | 标准 MHA + 朴素显存读写       | [[Multi-Head-Attention#KV 缓存压缩\|GQA 与 MLA]]、[[Attention-In-Transformer#FlashAttention]] |

网络结构也改为 [[Large-Language-Models#Decoder-Only 架构|Decoder-Only]] :

[html-card height=712](../assets/gpt-architecture.html)


# 张量形状对照

下表汇总编码器输出、解码器状态、注意力权重与输出头的张量形状，其中 $B$ 为批次大小、$S$ 为源序列长、$T$ 为目标序列长、$t$ 为推理已生成前缀长、$|\mathcal{V}|$ 为词表大小。注意力权重按单头形状列出，多头实现中需在批次维之后增加头数维 $h$。批量单步推理启用 KV Cache 时，每步仅输入当前最新词元（Token），故查询长度为 $1$，掩码自注意力键长为已缓存总长 $t$：

| 张量对象 | 单样本训练 | 批量训练（$B$ 样本） | 批量单步推理（KV Cache） |
| --- | --- | --- | --- |
| 编码器序列表示 | $S\times d_{\text{model}}$ | $B\times S\times d_{\text{model}}$ | $B\times S\times d_{\text{model}}$ |
| 解码器输入 / 序列表示 | $T\times d_{\text{model}}$ | $B\times T\times d_{\text{model}}$ | $B\times 1\times d_{\text{model}}$ |
| 掩码自注意力权重 | $T\times T$ | $B\times T\times T$ | $B\times 1\times t$ |
| 交叉注意力权重 | $T\times S$ | $B\times T\times S$ | $B\times 1\times S$ |
| 词表线性层输出 | $T\times\lvert\mathcal{V}\rvert$ | $B\times T\times\lvert\mathcal{V}\rvert$ | $B\times 1\times\lvert\mathcal{V}\rvert$ |
