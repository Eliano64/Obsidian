---
title: Residual Networks
tags:
  - CNN
categories:
  - Artificial Intelligence
date: 2026-10-27 16:37:40
katex: true
---
# 退化现象

直接把普通卷积网络从十几层堆深到五六十层时，不仅测试误差会变差，连**训练集误差**本身也会反过来高于较浅的模型。

既然在已知训练集上都拟合不好，说明问题并非过拟合，而是深度堆叠后梯度下降难以把参数优化到理想位置，这一现象称为**退化（Degradation）** 。

**残差网络（Residual Network, ResNet）** 不再让每层直接拟合完整的目标输出，而是把输入原样传到块尾，只学习**目标输出与输入之间的差值**。一旦前面的层已经提取出理想特征，后续层只需将分支权重学成 **0**（即零差值），就能直接沿用前层结果，从而保证加深网络至少不会让表现变差。


# 整体结构

**残差网络（Residual Network, ResNet）** 由入口下采样层、$4$ 个串联的残差块阶段（Stage 1 至 Stage 4）以及末端分类头组成：输入图像先穿过浅层宽核卷积与池化快速缩小高宽，再连续经过 $4$ 个结构整齐的阶段逐步提取高层特征。同一阶段内所有块保持特征图形状不变；每次跨入下一阶段时，由该阶段第 $1$ 个块将高和宽减半、通道数翻倍，使各阶段每层的计算代价大致维持均衡。

第四阶段输出的高通道特征图不再展平接多层全连接，而是由全局平均池化直接压成一维向量，最后经单层线性分类层输出类别得分。

[html-card height=950](../assets/resnet-architecture.html)

# 残差连接

记当前残差块的输入张量为 $\boldsymbol{x}$。残差网络不再要求中间堆叠的卷积层直接拟合完整目标映射 $\mathcal{H}(\boldsymbol{x})$，而是引出一条旁路**捷径连接（Shortcut Connection）**把输入 $\boldsymbol{x}$ 原样送到块尾，让中间分支只需拟合目标与输入之间的差值（即**残差**）$\mathcal{F}(\boldsymbol{x}) = \mathcal{H}(\boldsymbol{x}) - \boldsymbol{x}$（分支内卷积常规搭配 [[Normalization#BatchNorm|BatchNorm]] 稳定激活尺度）。经典残差块在两路逐元素相加得到 $\boldsymbol{z}$ 后接 $\operatorname{ReLU}$ 输出 $\boldsymbol{y}$：

$$
\boldsymbol{z} = \boldsymbol{x} + \mathcal{F}(\boldsymbol{x}), \qquad \boldsymbol{y} = \operatorname{ReLU}(\boldsymbol{z})
$$

若深层某一个块最优行为本来就接近恒等映射，优化器无需协调多层非线性凑出 $\boldsymbol{x}$，只需把分支 $\mathcal{F}(\boldsymbol{x})$ 的权重压向 $0$ 即可实现，大幅降低了优化难度。

> [!note] 块尾激活对恒等映射的限制
> 当残差分支输出 $\mathcal{F}(\boldsymbol{x}) = \mathbf{0}$ 时，$\boldsymbol{z} = \boldsymbol{x}$；但经典块把 $\operatorname{ReLU}$ 放在加法之后，会把 $\boldsymbol{x}$ 里的负值截断归零，因此严格恒等传输仅在输入非负时成立。

## 梯度通路

设损失为 $L$，记 $\mathbf{I}$ 为单位矩阵、$\frac{\partial \mathcal{F}}{\partial \boldsymbol{x}}$ 为分支输出对块输入的雅可比矩阵。反向传播经过相加节点 $\boldsymbol{z} = \boldsymbol{x} + \mathcal{F}(\boldsymbol{x})$ 时，按链式法则对 $\boldsymbol{x}$ 求导得：

$$
\frac{\partial L}{\partial \boldsymbol{x}} = \frac{\partial L}{\partial \boldsymbol{z}}\left(\mathbf{I} + \frac{\partial \mathcal{F}}{\partial \boldsymbol{x}}\right)
$$

括号中的单位矩阵 $\mathbf{I}$ 为上游梯度开辟了一条完全不经过分支 $\mathcal{F}$ 内部多层权重连乘的直接通路：即使某些层的分支导数较小，总梯度也能够沿直通路径稳健回传。

## 预激活结构

为了消除经典块末端的 $\operatorname{ReLU}$ 对主干通路的截断，后续**预激活结构（Pre-activation ResNet）**把批归一化与 $\operatorname{ReLU}$ 全部移进残差分支内部（顺序改为 `BN → ReLU → Conv`），让主干彻底变成纯粹加法累加。记第 $l$ 块输入为 $\boldsymbol{x}_l$、分支变换为 $\mathcal{F}_l$，从任意浅层 $l$ 一路递推展开到深层 $L$ 可得：

$$
\boldsymbol{x}_L = \boldsymbol{x}_l + \sum_{i=l}^{L-1}\mathcal{F}_i(\boldsymbol{x}_i), \qquad
\frac{\partial L}{\partial \boldsymbol{x}_l} = \frac{\partial L}{\partial \boldsymbol{x}_L}\left(\mathbf{I} + \frac{\partial}{\partial \boldsymbol{x}_l}\sum_{i=l}^{L-1}\mathcal{F}_i(\boldsymbol{x}_i)\right)
$$

无论深层 $L$ 与浅层 $l$ 相隔多少层，反向梯度中都始终保留一项未被非线性截断、也未连乘衰减的恒等项 $\mathbf{I}$。这种“主干纯累加、归一化前置至分支入口”的设计，后来直接演变为现代 Transformer 中的 [[../drafts/Encoder-Workflow#Norm|Pre-Norm]] 排布。

# 维度对齐

残差相加要求捷径输出 $S(\boldsymbol{x})$ 与卷积分支 $\mathcal{F}(\boldsymbol{x})$ 在通道数、高与宽三者上完全相同，因此同一块网络在不同阶段切换时采用两种捷径：

- **同阶段内部（恒等捷径）**：输入与输出形状同为 $C\times H\times W$，捷径直接原样传回 $S(\boldsymbol{x}) = \boldsymbol{x}$，零额外参数。
- **跨阶段首块（投影捷径）**：进入 Stage 2 至 Stage 4 的第 $1$ 个块时，主分支把高宽减半并把通道翻倍（如从 $64\times 56\times 56$ 变为 $128\times 28\times 28$）。捷径分支同步配置一层步幅为 $2$ 的 [[CNN#1×1 卷积|1×1 卷积]]（配批归一化），在不读取相邻像素的前提下按步幅隔格降采样高宽、同时线性投影出目标通道数后再执行相加。

# 瓶颈块

当模型深度增加到 $50$ 层以上且通道数扩至 $512$ 乃至 $2048$ 时，如果继续用两层全通道 $3\times 3$ 卷积串联（称为**基础块 BasicBlock**），单块参数与乘加计算量会随通道数平方膨胀。为此 ResNet-50 及更深型号改用三层串联的**瓶颈块（Bottleneck）**，借 $1\times 1$ 卷积先压窄通道再执行空间滤波：

1. **首层 $1\times 1$ 压维**：把高维输入通道（如 $256$ 维）压缩到原来的 $1/4$（即 $64$ 维）。
2. **中层 $3\times 3$ 空间卷积**：只在被压缩的 $64$ 个低维通道上执行最耗算力的 $3\times 3$ 空间滤波。
3. **末层 $1\times 1$ 升维**：把通道数重新恢复到输出维度（如 $256$ 维）以便与捷径相加。

以输入输出同为 $256$ 通道、不含偏置计数为例：基础块需要 $2\times (256\times 256\times 9) = 1{,}179{,}648$ 个卷积权重；而瓶颈块仅需 $256\times 64 + 64\times 64\times 9 + 64\times 256 = 69{,}632$ 个权重，缩减至不到前者的 $1/16$。下表对照两种主流块结构的适用场景：

| 块类型 | 代表网络 | 分支卷积串联序列 | 设计要点 |
| --- | --- | --- | --- |
| 基础块（BasicBlock） | ResNet-18、ResNet-34 | $3\times 3 \to 3\times 3$ | 低通道浅层结构简单直接 |
| 瓶颈块（Bottleneck） | ResNet-50、101、152 | $1\times 1$ 压维（至 $1/4$）$\to 3\times 3 \to 1\times 1$ 升维 | 在低维通道执行 $3\times 3$ 滤波，大幅削减百层高通道计算代价 |

# 末端池化

穿过第四阶段后，特征图尺寸通常已缩小至 $7\times 7$（针对 $224\times 224$ 输入），通道数达 $C$（基础块为 $512$，瓶颈块为 $2048$）。记末层特征图为 $\mathbf{X}\in\mathbb{R}^{C\times H\times W}$（第 $c$ 通道坐标 $(i,j)$ 处元素为 $x_{c,i,j}$），模型在末端通过 [[CNN#全局平均池化|全局平均池化]] 逐通道计算空间平面均值，得到长度仅为 $C$ 的一维向量 $\boldsymbol{g}\in\mathbb{R}^{C}$：

$$
g_c = \frac{1}{HW}\sum_{i=1}^{H}\sum_{j=1}^{W} x_{c,i,j}
$$

随后只接一层 $C\times K$ 线性投影（$K$ 为类别数）输出 logits，省去了传统网络末端庞大的展平全连接权重。

> [!note] 优化与泛化
> 残差连接解决的是深层网络训练时的**退化难题**（使优化器能把上百层网络有效训到收敛），但降低训练误差并不自动等价于更好的测试泛化；在样本有限的小数据集上盲目堆深同样会发生过拟合，仍需配合权重衰减与数据增强。
