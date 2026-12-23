---
title: PyTorch
tags:
  - DeepLearning
categories:
  - Artificial Intelligence
date: 2026-12-03 15:05:00
katex: true
---

# 张量

## 运行时属性

`torch.Tensor` 是 PyTorch 的基本数据单元。除记录各轴长度的 `shape` 外，每个张量绑定三项运行时属性：

| 属性 | 常见取值 | 职责与约束 |
| --- | --- | --- |
| `dtype` | `torch.float32`、`torch.bfloat16`、`torch.long`、`torch.bool` | 权重与激活使用浮点类型，离散信息元（Token）下标与类别标签必须为 `torch.long`（`int64`），掩码使用 `torch.bool` |
| `device` | `cpu`、`cuda:0` | 区分主机内存与加速卡显存，不同设备上的张量不能直接运算 |
| `requires_grad` | `True`、`False` | 标记是否纳入自动微分追踪，模型参数默认为 `True`，输入数据默认为 `False` |

跨设备搬运或转换精度时，`x.to(device)` 是**非原地操作**，必须用返回值覆盖原变量。在模块内部构造辅助张量时，应通过 `device=x.device` 或 `*_like` 工厂函数继承上游张量的设备与类型，避免硬编码设备名：

```python
pos = torch.arange(L, device=x.device)          # 形状 (L,)，默认 int64
pad = torch.zeros_like(x)                       # 形状、dtype 与 device 完全对齐 x
```

## 视图机制

物理内存是一维线性数组，多维张量则是建立在其上的逻辑网格。

PyTorch 采用**头体分离**结构桥接二者：底层 `Storage` 负责持有一维连续内存，而 `Tensor` 对象本身只是一份轻量描述符，保存起始偏移 $o_0$、形状 `shape` 与各轴**步长（Stride）**。

第 $k$ 轴的步长 $s_k$ 是标量，表示沿该轴下标加 $1$ 时，在一维物理存储中需要前进的元素个数。各轴步长按序组成张量的**步长元组**（可通过 `x.stride()` 查看）。以按行优先存储的 $2 \times 3$ 矩阵为例，底层 `Storage` 为 `[0, 1, 2, 3, 4, 5]`：跨到下一行需跳过整行的 $3$ 个元素（$s_0 = 3$），同一行内向右移动一列前进 $1$ 个元素（$s_1 = 1$），因此其步长元组为 `(3, 1)`。

推广到任意 $K$ 维张量，逻辑坐标到一维物理下标的映射为：

$$
\operatorname{offset}(i_0, \dots, i_{K-1}) = o_0 + \sum_{k=0}^{K-1} i_k s_k
$$

其中 $o_0$ 为起始偏移，$(i_0, \dots, i_{K-1})$ 为逻辑坐标，$(s_0, \dots, s_{K-1})$ 为步长元组。


> [!example] 为什么有时不能一步 reshape 到位？
> 设 `(2, 6)` 矩阵 `x` 为：
>
> ```text
> x = [[ 0,  1,   2,  3,   4,  5],
>      [ 6,  7,   8,  9,  10, 11]]
> ```
> 
> 底层 `Storage` 为 `[0, 1, ..., 11]` 。
>
> 现希望将其变为形状 `(3, 2, 2)` 的张量 `y`：
>
> ```text
> y[0] = [[0, 1],    y[1] = [[2, 3],    y[2] = [[ 4,  5],
>         [6, 7]]            [8, 9]]            [10, 11]]
> ```
>
> 从起点 `y[0, 0, 0] = 0` 出发，将各轴下标分别加 `1`，读出 `y` 的各个轴的步长：
> - 第 0 轴加 `1` 到 `y[1, 0, 0] = 2`，物理下标前进 `2`，故 $s_0 = 2$。
> - 第 1 轴加 `1` 到 `y[0, 1, 0] = 6`，物理下标前进 `6`，故 $s_1 = 6$。
> - 第 2 轴加 `1` 到 `y[0, 0, 1] = 1`，物理下标前进 `1`，故 $s_2 = 1$。
>
> 因此 `y` 的步长元组必须是 `(2, 6, 1)`。但直接调用 `x.reshape(3, 2, 2)` 时，各轴步长固定按形状由右向左累乘，得到的步长元组为 `(4, 2, 1)`（即 `z[1, 0, 0] = 4`、`z[0, 1, 0] = 2`），`z` 实际是：
>
> ```text
> z[0] = [[0, 1],    z[1] = [[4, 5],    z[2] = [[ 8,  9],
>        [2, 3]]            [6, 7]]            [10, 11]]
> ```
>
> 要在不搬动数据的前提下得到步长元组 `(2, 6, 1)`，只能先 `x.reshape(2, 3, 2)` 使步长元组为 `(6, 2, 1)`，再用 `transpose(0, 1)` 对调前两轴的步长。
> 
> 当然，若目标各轴步长本身符合由右向左累乘（如 `(2, 3, 2)` 变为 `(6, 2, 1)`），一步 `reshape` 即可到位。


[html-card height=540](../assets/array-stride-view-slides.html)

由于逻辑布局完全由描述符决定，许多形状变换无需复制底层数据，只需改写描述符即可构造新的**视图（View）**：

- **切片与步进采样**：调整起始偏移 $o_0$ 与对应轴的步长 $s_k$。
- **转置与轴重排（`transpose` / `permute`）**：交换对应轴的长度与步长，例如将形状 `(2, 3)`、步长元组 `(3, 1)` 的矩阵转置为形状 `(3, 2)`、步长元组 `(1, 3)`。
- **增删单维与广播（`unsqueeze` / `squeeze` / `expand`）**：增删长度为 $1$ 的轴，或将长度为 $1$ 的轴步长设为 $s_k = 0$ 以复用同一物理单元（对齐规则见 [[Array-Programming#广播|广播]]）。

多个视图可以同时指向同一块 `Storage`。因此对某个视图执行原地修改时，改动会同步反映到原张量及其他共享该存储的视图上。

按行优先排列时，张量满足**连续（Contiguous）**条件：最末维步长为 $s_{K-1} = 1$，且相邻轴满足 $s_k = s_{k+1} d_{k+1}$，其中 $d_{k+1}$ 为第 $k+1$ 轴的长度。

视图零拷贝的代价是轴交换会破坏连续性。以形状为 `(2, 3, 4)` 的连续张量为例，其步长元组为 `(12, 4, 1)`。执行 `transpose(1, 2)` 后，形状变为 `(2, 4, 3)`，步长元组同步交换为 `(12, 1, 4)`，不再满足 $s_1 = s_2 d_2$。

此时若调用 `.view(2, 12)` 合并后两维，由于这两轴在物理内存中已交错排布，无法用单一线性步长表示，强制零拷贝的 `.view()` 会直接报错。

需要合并非连续轴时，可先调用 `.contiguous()` 按当前逻辑顺序重排出一份连续内存再 `.view()`，或直接调用 `.reshape()`。后者在连续时返回视图，非连续时自动触发拷贝：

```python
# x 形状为 (B, L, D)，按头数 H 拆分后调序，再合并回 (B, L, D)
h = x.view(B, L, H, d).transpose(1, 2)          # 视图操作，形状 (B, H, L, d)，非连续
# h.view(B, H * L, d)                           # 运行期报错：轴 H 与 L 在物理内存中不再相邻
out = h.transpose(1, 2).contiguous().view(B, L, D)  # 等价于 .reshape(B, L, D)
```

# 模块系统

## 状态树

PyTorch 将可训练网络层封装为 `nn.Module` 的子类，用于递归管理嵌套的参数与持久状态。在 `__init__` 首行调用 `super().__init__()` 会初始化 `_parameters`、`_buffers` 与 `_modules` 三个有序字典。

基类重写了 `__setattr__`，在属性赋值时按对象类型分流：赋值为 `nn.Parameter` 时写入 `_parameters`，赋值为子 `nn.Module` 时写入 `_modules`，通过 `register_buffer` 登记的张量写入 `_buffers`，递归构成一棵[[Composite|组合模式]]树。

如果把张量直接挂成普通属性，或把子模块放进普通 Python `list`，赋值不会触发分流拦截，这些成员会在参数遍历、设备迁移与存档时静默遗漏。

| 成员写法 | 纳入 `parameters()` | 随 `model.to(device)` 迁移 | 写入 `state_dict()` | 适用场景 |
| --- | --- | --- | --- | --- |
| `nn.Parameter(tensor)` | 是 | 是 | 是 | 需梯度更新的可学习权重与偏置 |
| `self.register_buffer(name, tensor)` | 否 | 是 | 是 | 无需更新的持久状态（如固定掩码、滑动统计量） |
| `self.attr = tensor`（普通属性） | 否 | 否 | 否 | 漏注册陷阱，迁卡时滞留原设备，存档时丢失 |
| `nn.ModuleList` / `nn.Sequential` | 是 | 是 | 是 | 批量管理子层，改用 Python `list` 会全部漏注册 |

![720](../assets/pytorch-module-tree.svg)

导出权重时，`state_dict()` 沿模块树递归收集全部 `_parameters` 与 `_buffers`，并用点号拼接层级键名（如 `blocks.0.proj.weight`）。批量组织子层时，`nn.Sequential` 按注册顺序自动串联前向计算，`nn.ModuleList` 仅完成注册并提供下标访问，前向路由由作者在 `forward` 中手写。

与 `Tensor.to(device)` 返回新对象不同，`model.to(device)` 会**原地**递归迁移整棵模块树上的全部 `Parameter` 与 `Buffer`。

## 层类与函数式接口

执行前向计算时，始终通过 `out = model(x)` 而非直接调用 `model.forward(x)`。基类 `nn.Module.__call__` 采用[[Template|模板方法]]设计，会在调用 `forward` 前后依次执行注册的前向钩子与框架追踪逻辑。跳过 `__call__` 会使这些钩子静默失效。

具体算子的计算本体位于无状态的 `torch.nn.functional`（惯例导入为 `F`）中，`torch.nn` 下的层类负责把权重、`Buffer` 或训练态标志包装起来再转调 `F.*`。

需要持有权重或随训练态切换行为的层（如 `nn.Linear`、`nn.Dropout`、`nn.LayerNorm`）应在 `__init__` 中实例化，使其随 `model.train()` 与 `model.eval()` 自动切换。无参数纯运算（如 `F.gelu`、`F.softmax`）可直接调用函数式接口。

> [!warning] 函数式 F.dropout 必须显式传入 self.training
> `F.dropout(x, p=0.1)` 的默认参数为 `training=True`。在 `forward` 中直接调用而不传 `training=self.training` 时，即使外部执行了 `model.eval()`，前向计算仍会继续随机丢弃激活值。

## 张量化计算

在 `forward` 中编写自定义运算时，应以[[Array-Programming|数组编程]]替代 Python `for` 循环。PyTorch 约定**前导维全部作为并行批维**，算子默认只消费最末一维或最末两维：`nn.Linear` 仅对最后一维做仿射映射，`@`（`torch.matmul`）对最后两维做[[Array-Programming#张量缩并|张量缩并]]，前导批维按广播规则自动并行对齐。

下面以简化因果自注意力为例，设 $B$ 为批大小，$L$ 为序列长度，$D$ 为特征维数，$H$ 为头数且 $d = D / H$。多头拆分先按内存顺序 `.view(B, L, H, d)` 再 `transpose(1, 2)` 将头维并入前导批维（原理见 [[Array-Programming#维度变换|维度变换]]）。注意力得分 `scores` 的形状为 `(B, H, L, L)`，最后两维分别对应查询位置与键位置。

屏蔽未来位置与填充位置时，需把两个低维掩码扩充到能与 `(B, H, L, L)` 对齐的形状：

- **下三角因果掩码**：`causal_mask[:L, :L]` 形状为 `(L, L)`，用 `[None, None, :, :]` 扩为 `(1, 1, L, L)`，沿批维与头维广播。
- **样本有效掩码**：`pad_mask` 形状为 `(B, L)`，用 `[:, None, None, :]` 扩为 `(B, 1, 1, L)`，最后一维对齐键位置，屏蔽所有指向填充键的分数。

两者按位与得到 `(B, 1, L, L)`，在 $\operatorname{softmax}$ 前通过 `masked_fill` 将无效位置置为 `-torch.inf`：

```python
import math
import torch
import torch.nn as nn
import torch.nn.functional as F

class CausalSelfAttention(nn.Module):
    def __init__(self, dim: int, num_heads: int, max_len: int):
        super().__init__()
        self.num_heads = num_heads
        self.head_dim = dim // num_heads
        self.q_proj = nn.Linear(dim, dim)
        self.k_proj = nn.Linear(dim, dim)
        self.v_proj = nn.Linear(dim, dim)
        self.out_proj = nn.Linear(dim, dim)
        idx = torch.arange(max_len)
        causal = idx[:, None] >= idx[None, :]           # (max_len, max_len)，下三角为 True
        self.register_buffer("causal_mask", causal)

    def forward(self, x: torch.Tensor, pad_mask: torch.Tensor) -> torch.Tensor:
        B, L, D = x.shape                               # x: (B, L, D), pad_mask: (B, L)
        q = self.q_proj(x).view(B, L, self.num_heads, self.head_dim).transpose(1, 2)  # (B, H, L, d)
        k = self.k_proj(x).view(B, L, self.num_heads, self.head_dim).transpose(1, 2)
        v = self.v_proj(x).view(B, L, self.num_heads, self.head_dim).transpose(1, 2)

        scores = (q @ k.transpose(-2, -1)) / math.sqrt(self.head_dim)  # (B, H, L, L)
        causal = self.causal_mask[:L, :L][None, None, :, :]            # (1, 1, L, L)
        valid_key = pad_mask[:, None, None, :]                         # (B, 1, 1, L)
        scores = scores.masked_fill(~(causal & valid_key), -torch.inf)
        attn = F.softmax(scores, dim=-1)                               # (B, H, L, L)
        out = (attn @ v).transpose(1, 2).contiguous().view(B, L, D)
        return self.out_proj(out)                                      # (B, L, D)
```

张量形状错位时，广播机制往往不会报错，而是静默算出错误结果。例如回归任务中模型输出 `(B, 1)` 与标签 `(B,)` 直接相减，会广播成 `(B, B)` 的两两差值矩阵。计算损失前应显式 `pred = pred.squeeze(-1)` 并用 `assert pred.shape == target.shape` 校验。

编写通用算子时，尽量用负数下标（如 `dim=-1`、`transpose(-2, -1)`）兼容不同前导批维。单元测试输入则选用各轴互异的尺寸（如 `B=2, L=5, D=12, H=3`），防止等长维度掩盖轴转置错误。

## 算子的 `dim` 参数语义

`dim` 参数并非总是表示消去该轴。按对张量形状的影响，算子可分为三类：

| 算子类别 | 代表算子 | `dim` 的作用 | 形状变化示例（输入 `(B, L, D)`，`dim=-1`） |
| --- | --- | --- | --- |
| 归约型（Reduction） | `sum`、`mean`、`max`、`argmax` | 沿 `dim` 聚合并消去该轴（`keepdim=True` 时保留为 `1`） | `(B, L)` |
| 保形映射型 | `F.softmax`、`cumsum`、`sort` | 固定其余坐标，沿 `dim` 轴内部联合计算但不消维 | `(B, L, D)` |
| 结构重组型 | `cat`、`stack`、`unbind` | 沿 `dim` 拼接已有轴、在 `dim` 处插入新轴或拆解该轴 | `unbind(dim=-1)` 得 `D` 个 `(B, L)` |

归约算子的下标约定见 [[Array-Programming#归约|归约]]。其中 `torch.argmax(x, dim=-1)` 返回最大值下标，输出类型为 `torch.long`。该操作不可导，只用于评估准确率或贪心解码，不能接入训练损失。

# 数据加载

## Dataset 与 DataLoader

PyTorch 将数据读取拆为职责分离的两层。`Dataset` 负责按索引惰性返回单条样本：`__init__` 中只保存文件路径或索引偏移，磁盘读取、解码与随机增强推迟到 `__getitem__(idx)` 按需执行，避免一次性将全量数据载入内存。

`DataLoader` 包装 `Dataset`，统一接管抽样、组批与并发预取。训练与评估阶段对批次组装的要求不同：

| 配置项 | 训练集推荐 | 验证与测试集推荐 | 原因 |
| --- | --- | --- | --- |
| `shuffle` | `True` | `False` | 训练每轮打乱样本消除顺序偏置，评估保持固定顺序便于复现 |
| `drop_last` | `True`（存在 `BatchNorm` 时） | `False` | 训练丢弃末尾残批，避免仅剩 $1$ 个样本时 [[Normalization#BatchNorm\|BatchNorm]] 计算方差报错，评估不可漏测样本 |

多进程预取参数 `num_workers > 0` 会派生子进程提前准备下一批张量，掩盖 CPU 解码与 I/O 耗时。

若要将批张量异步传至 GPU，还需开启 `pin_memory=True`。GPU 的 DMA 引擎要求源内存具有固定的物理地址，但普通虚拟内存页可能被操作系统换出。驱动因此必须先在主机端同步拷贝到临时锁页缓冲再启动传输，阻塞主线程。将批张量固定在锁页内存后，配合 `.to(device, non_blocking=True)` 即可跳过这次拷贝，实现数据传输与计算重叠。

## 变长样本的动态补齐

`DataLoader` 默认用 `torch.stack` 将单条样本沿第 `0` 维堆叠成批，要求同批样本形状完全一致。面对长度各异的文本或时间序列，直接堆叠会报错。若按全数据集最长长度统一补齐，短样本批次又会浪费大量无效填充计算。

标准做法是传入自定义 `collate_fn`，仅按**当前批次的最大长度** $L_{\max}$ 动态补齐，同时生成布尔掩码标明有效位置：

```python
def collate_fn(batch: list[tuple[torch.Tensor, int]]) -> tuple[torch.Tensor, torch.Tensor, torch.Tensor]:
    seqs, labels = zip(*batch)
    max_len = max(len(s) for s in seqs)
    B = len(seqs)
    input_ids = torch.zeros((B, max_len), dtype=torch.long)     # 补齐位保持 0
    pad_mask = torch.zeros((B, max_len), dtype=torch.bool)      # 有效位标 True
    for i, s in enumerate(seqs):
        input_ids[i, :len(s)] = s
        pad_mask[i, :len(s)] = True
    return input_ids, pad_mask, torch.tensor(labels, dtype=torch.long)
```

![720](../assets/pytorch-collate-padding.svg)

# 训练

## 动态计算图

静态图框架需先编译固定的计算图再送入数据，难以在运行期按张量取值走 Python 条件分支。PyTorch 采用动态图机制（Define-by-Run，原理见 [[Backpropagation-Chain-Rule#自动微分|自动微分]]），允许在 `forward` 中直接使用原生 Python 控制流，代价是每步都有建图与调度开销。

只要运算中任意输入张量带有 `requires_grad=True`，前向算子就在执行时实时建图并挂载反向函数 `grad_fn`。对标量损失调用 `loss.backward()` 后，引擎沿本次计算图逆序求导，将梯度**累加**到各叶子参数的 `.grad` 属性中，随后释放整张图。

`backward()` 默认累加而非覆盖梯度，是因为当同一参数被计算图的多个分支共享时，链式法则要求各分支传回的梯度相加。这一语义也顺带支撑了后文的梯度累积，代价是每次新迭代开始前必须显式清零旧梯度。

反向求导依赖前向阶段留存的中间张量。以 $y = x^2$ 为例，求导公式 $\frac{\mathrm{d}y}{\mathrm{d}x} = 2x$ 需要读取前向时的原值 $x$。若在计算 $y$ 之后、反向传播之前对 $x$ 执行原地修改（如 `x.add_(1)` 或 `relu_()`），前向缓存已被覆写，反向传播便无法算出正确导数。PyTorch 为每个张量维护版本计数器，一旦检测到反向所需张量被原地改动，即抛出运行期报错。

在无需追踪梯度或提取标量日志时，通过三个接口显式切断计算图：

- `x.detach()`：返回共享底层内存、但脱离当前计算图的新张量，用于截断目标网络或历史状态的梯度回传。
- `with torch.no_grad():`：在代码块内关闭计算图记录与中间激活缓存，用于验证推理或参数统计。
- `loss.item()`：将单元素标量张量转为普通 Python 浮点数并脱离计算图。若直接写 `total_loss += loss` 累加张量，每一步的整张计算图都会被 Python 变量持续持有而无法释放，数个批次后即触发显存溢出。

## 参数更新

`Optimizer`（如 `torch.optim.AdamW`）在构造时接收 `model.parameters()` 引用列表，并在内部维护一阶、二阶矩等状态（优化算法见 [[Gradient-Descent]]）。单步训练依次执行清空旧梯度、前向计算、计算损失、反向求导、梯度裁剪与参数更新。

计算分类损失时，若先手动执行 `softmax` 再取对数，大数值易引发指数上溢，极小概率又会导致对数下溢。`nn.CrossEntropyLoss` 将两者融合并利用减去最大值的 LogSumExp 技巧保证数值稳定，因此直接接收模型输出的未归一化 logits 与 `torch.long` 类别编号：

```python
criterion = nn.CrossEntropyLoss()
optimizer = torch.optim.AdamW(model.parameters(), lr=3e-4, weight_decay=0.01)

model.train()
for input_ids, pad_mask, labels in train_loader:
    input_ids, pad_mask, labels = input_ids.to(device), pad_mask.to(device), labels.to(device)

    optimizer.zero_grad(set_to_none=True)               # 置 None 比填 0 少一次显存写操作
    logits = model(input_ids, pad_mask)                 # (B, C)，C 为类别数
    loss = criterion(logits, labels)
    loss.backward()                                     # 梯度累加到各 param.grad
    torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
    optimizer.step()                                    # 原地更新参数
```

> [!warning] 切勿在 CrossEntropyLoss 前重复套用 Softmax
> `nn.CrossEntropyLoss` 内部已包含 $\operatorname{softmax}$。若模型末端先手动加了一层 `Softmax` 输出概率 $\boldsymbol{p} \in (0, 1)^C$，即使正确类别已趋近完美预测（$p_c \to 1$，其余 $p_{j \ne c} \to 0$），送入损失函数二次归一化后的概率 $\tilde{p}_c$ 仍会被封顶：
>
> $$
> \tilde{p}_c = \frac{e^{1}}{e^{1} + (C - 1)e^{0}} = \frac{e}{e + C - 1}
> $$
>
> 其中 $C$ 为类别数。以 $C = 10$ 为例，$\tilde{p}_c$ 最高不超过 $0.232$，损失无法降到 $-\ln 0.232 \approx 1.46$ 以下，反向传播还会多乘一层趋近于零的导数因子 $p_c(1 - p_c)$。训练期应直接向损失函数传入 logits，仅在推理需要读取概率时单独调用 `F.softmax`。

当单卡显存放不下目标大批次时，可利用 `backward()` 的累加特性做**梯度累积**：每组开始前调用一次 `optimizer.zero_grad()`，组内逐批调用 `loss.backward()`，组末再调用 `optimizer.step()`。

若一组包含 $K$ 个等大批次，每批平均损失除以 $K$ 再反传即可与单次大批次平均梯度等价。若组内批次大小不等，必须按各批样本数占整组总样本数的比例加权。即便损失权重正确，[[Normalization#BatchNorm|BatchNorm]] 仍按各小批分别统计均值与方差，结果未必等同于一次送入整个大批次。

以 $50\,000$ 个样本、批大小 $64$ 为例，`DataLoader` 可取满 $781$ 批，余 $16$ 个样本。保留尾批共有 $782$ 批，若每 $4$ 批更新一次，前 $780$ 批共更新 $195$ 次，轮末剩下的两批分别含 $64$ 个和 $16$ 个样本。

若直接把这两批的平均损失各除以 $2$，尾批中每个样本的梯度权重会变成上一批的 $4$ 倍。正确做法是分别乘以 $64 / 80$ 和 $16 / 80$ 再反向传播，合做第 $196$ 次更新。

[html-card height=360](../assets/dl-batch-epoch-card.html)

> [!warning] 自动混合精度（AMP）下先还原梯度再裁剪
> 在支持 `bfloat16` 的 GPU 上，可用 `with torch.amp.autocast("cuda", dtype=torch.bfloat16):` 包裹前向传播与损失计算。部分激活以半精度保存，但 [[Model-Memory-Estimation#模型状态显存|模型状态显存]] 未必减少。
>
> 使用动态范围较窄的 `float16` 时，通常配合 `GradScaler` 放大损失，以 `scaler.scale(loss).backward()` 代替普通反传。累积完成后，必须先调用 `scaler.unscale_(optimizer)` 再裁剪梯度，否则阈值作用在放大后的梯度上。最后调用 `scaler.step(optimizer)` 与 `scaler.update()`。

## 学习率调度

`LRScheduler` 在构造时接收 `optimizer` 引用，不参与梯度计算，而在每次调用 `scheduler.step()` 时按预设曲线改写 `optimizer.param_groups[i]["lr"]`。

组合线性预热与余弦衰减时，可用 `SequentialLR` 串联：

```python
from torch.optim.lr_scheduler import CosineAnnealingLR, LinearLR, SequentialLR

warmup = LinearLR(optimizer, start_factor=1e-3, end_factor=1.0, total_iters=warmup_steps)
decay = CosineAnnealingLR(optimizer, T_max=total_steps - warmup_steps, eta_min=1e-6)
scheduler = SequentialLR(optimizer, schedulers=[warmup, decay], milestones=[warmup_steps])
```

> [!warning] 调度步数按参数更新次数计算
> 若每次参数更新后调用一次 `scheduler.step()`，不能把 `epochs` 当成 `total_steps`，否则学习率会过早衰减。每轮末尾不足 $K$ 批也更新一次时，计划总步数为 `epochs * math.ceil(len(train_loader) / K)`。上例每轮调度 $196$ 次，而非 $782$ 次。

# 评估

验证与测试阶段需要同时切换两个相互独立的开关。`model.eval()` 沿模块树递归把所有节点的 `self.training` 置为 `False`，使 `Dropout` 停止随机丢弃、`BatchNorm` 改用训练期累积的全局统计量，但**不会关闭自动求导**。`torch.inference_mode()`（或 `torch.no_grad()`）则关闭计算图构建与中间激活缓存，但**不会切换模块训练态**。

评估函数同时开启这两个开关，按各批样本数加权累计损失以兼容末尾残批，并在结束前切回 `model.train()`：

```python
@torch.inference_mode()
def evaluate(model: nn.Module, loader: DataLoader, criterion: nn.Module, device: torch.device) -> tuple[float, float]:
    model.eval()
    total_loss, correct, total = 0.0, 0, 0
    for input_ids, pad_mask, labels in loader:
        input_ids, pad_mask, labels = input_ids.to(device), pad_mask.to(device), labels.to(device)
        logits = model(input_ids, pad_mask)
        batch_size = labels.size(0)
        total_loss += criterion(logits, labels).item() * batch_size
        correct += (logits.argmax(dim=-1) == labels).sum().item()
        total += batch_size
    model.train()                                       # 恢复训练态，防止后续训练静默失效
    return total_loss / total, correct / total
```

测试集只在全部训练与超参数选择结束后加载最佳权重调用一次，避免测试指标泄漏进调参决策。

> [!note] inference_mode() 与 no_grad() 的区别
> 纯评估或部署推理优先使用 `torch.inference_mode()`。它在关闭自动求导之外还跳过视图追踪与版本计数，CPU 调度开销更低。但内部生成的张量离开作用域后不能直接参与求导或原地修改。若无梯度阶段只是为了提取特征、后续仍需接入可训练层求导，应改用 `torch.no_grad()` 或先 `.clone()` 复制。

# 保存与加载

直接序列化整个模型对象 `torch.save(model, path)` 会通过 `pickle` 将权重与源码文件路径及类名强绑定，目录重构后即无法加载。标准做法是保存纯张量字典 `state_dict()`，它完整收录模块树中的 `_parameters` 与 `_buffers`。

按使用目的分为两类存档：

- **仅部署推理**：只保存 `model.state_dict()`。加载时先实例化同结构模型，通过 `map_location` 解耦保存与加载的物理设备，并开启 `weights_only=True` 防范反序列化安全风险。
- **断点续训（Checkpoint）**：同步保存 `optimizer.state_dict()`、`scheduler.state_dict()` 与当前 `epoch`。若只加载模型权重，恢复训练时 AdamW 的一阶与二阶动量归零，会引发步幅失配与损失震荡。

```python
# 保存断点续训检查点
torch.save({
    "epoch": epoch,
    "model": model.state_dict(),
    "optimizer": optimizer.state_dict(),
    "scheduler": scheduler.state_dict(),
}, "checkpoint.pt")

# 仅加载推理权重（解耦硬件设备）
state = torch.load("weights.pt", map_location=device, weights_only=True)
model.load_state_dict(state)
```
