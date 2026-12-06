---
title: "如何用 BatchNorm 和 ResNet 解决 PyTorch 训练 CIFAR-10 过拟合、准确率卡在 78% 的问题"
description: "手写 AlexNet 跑 CIFAR-10 时严重过拟合且准确率卡在 78%。本文从旧模型的计算图出发分析过拟合与训练效果差的原因，提出数据增强、BatchNorm 和 ResNet 改进方案并用控制变量实验验证，最后附无过度封装的 PyTorch 代码。"
publishDate: 2026-12-06
tags: ["Deep Learning", "PyTorch", "ResNet", "CNN"]
---

## 遇到的问题

用 PyTorch 手写了一个 AlexNet 风格的 CNN 跑 CIFAR-10（45,000 训练 / 5,000 验证 / 10,000 测试，40 epochs，`Adam(lr=1e-3)`，运行在 Apple Silicon MPS 上），训练日志如下：

```text
epoch:  1, train_loss: 1.7865, val_loss: 1.5075, val_acc: 0.4422
epoch: 10, train_loss: 0.6263, val_loss: 0.7250, val_acc: 0.7534
epoch: 17, train_loss: 0.4464, val_loss: 0.7007, val_acc: 0.7696
epoch: 30, train_loss: 0.2844, val_loss: 0.7844, val_acc: 0.7780
epoch: 40, train_loss: 0.2183, val_loss: 0.8731, val_acc: 0.7732
```

日志暴露了两个叠加在一起的问题：
1. **严重过拟合**：`train_loss` 一路降到 `0.2183`，但 `val_loss` 在第 17 轮（`0.7007`）就见底，后面一路反弹到 `0.8731`，模型只是把训练集背下来了。
2. **训练效果差、准确率上限低**：即便看验证集最好的那一轮，`val_acc` 也只停在 `77% ~ 78%` 附近来回震荡。

### 先排除 Mac MPS 后端的嫌疑

一开始怀疑过是不是苹果 MPS 后端算子精度有问题。固定相同的随机种子、初始权重和数据顺序（关闭 Dropout 排除随机掩码干扰），对比 CPU 和 MPS 的数值误差：

- 无 BN：第 1 步前向最大误差 `5.59e-08`，梯度最大误差 `3.22e-07`，MPS 比 CPU 快 **4.9 倍**；
- 有 BN：第 1 步前向最大误差 `2.98e-06`，梯度最大误差 `2.05e-04`，MPS 比 CPU 快 **4.8 倍**。

误差在 `float32` 正常范围内，硬件后端没有问题，根因在模型结构和训练方案。

---

## 旧方案的模型计算图与问题分析

先看旧版 AlexNet 的计算图：

![旧方案 AlexNet 计算图](./old_alexnet.svg)

顺着这张计算图，就能很清楚地定位为什么它既**严重过拟合**又**训练效果差**：

### 1. 为什么会严重过拟合？
- **完全没有数据增强**：直接用 `TensorDataset` 把 4.5 万张原图反复喂给模型，没有任何平移或翻转变化。
- **全连接层参数过于臃肿**：整个网络约 **700 万参数**，其中 70% 以上堆在最后的线性层（仅 `Linear(4096, 1024)` 一层就有 **420 万参数**）。参数量是训练样本数的 150 倍，而且 `Flatten` 后接全连接会破坏空间平移不变性，网络很容易靠死记硬背像素位置拿高训练分。
- **没有权重衰减**：`Adam(lr=1e-3)` 默认 `weight_decay=0`，不对过大的权重做惩罚。

### 2. 为什么训练效果差、准确率上不去？
- **卷积层缺少 BatchNorm**：5 层卷积全是 `Conv + ReLU` 串行。前几层权重一更新，传到后面几层的数值分布就会漂移（数值过大或大面积变负被 ReLU 截成 0），梯度不稳定，卷积层的特征提取能力根本没训充分。
- **输入未按通道标准化**：图片只做了 `/ 255.0` 落在 `[0, 1]`，各 RGB 通道的均值和方差不一致。
- **学习率全程恒定**：40 轮一直用 `lr=1e-3`，后期步子太大，在极值附近来回震荡。
- **浅层瓶颈与深层退化**：5 层卷积的特征抽象深度有限，但如果直接把纯卷积堆到二三十层，又会遇到梯度衰减和深层优化退化，反而越堆越差。

---

## 改进措施

针对上面拆出来的两类问题，分别对症下药：

### 针对“严重过拟合”
1. **数据增强（Data Augmentation）**：只在训练集上加 `RandomCrop(32, padding=4)` + `RandomHorizontalFlip()`，迫使模型学习目标本身的形状与纹理，而不是死记像素坐标（验证集和测试集不做随机增强）。
2. **权重衰减（`AdamW`）**：改用 `AdamW(..., weight_decay=5e-4)`，限制权重无限增大。
3. **砍掉巨型全连接层**：在新的 ResNet 架构里用全局平均池化 `AdaptiveAvgPool2d(1)` 替代 `4096 -> 1024 -> 512`，大幅压缩分类头参数，降低过拟合风险。

### 针对“训练效果差 / 深层训不动”
1. **输入按通道标准化（Normalize）**：用训练集算出的 RGB 均值/标准差做标准化（验证集和测试集复用训练集的统计量，避免数据泄漏）。
2. **余弦学习率衰减（`CosineAnnealingLR`）**：前期步子大快速收敛，后期学习率平滑降到接近 0，消除震荡。
3. **BatchNorm（`BatchNorm2d`）**：每层卷积后做批归一化，把激活值拉回稳定分布，解决深层数值漂移。
4. **ResNet（`self.shortcut` 跳跃连接）**：绕过卷积层直接把输入 `x` 加到输出上，解决深层纯卷积的梯度衰减与优化退化问题。

---

## 实验验证

### 实验一：在旧 AlexNet 上做单因素消融（每次只加 1 项）

固定 `seed=42`、`batch_size=128`、`30 epochs`，先不动 AlexNet 架构，每次只加 1 项改动，看各自对**过拟合**和**准确率**的实际影响：

| 实验组 | Best Val Acc | Test Acc | 相对 Baseline | 末轮 Train / Val Loss | Val - Train Loss |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **0. Baseline** | 78.18% (ep 26) | 77.91% | — | 0.136 / 1.065 | +0.929 |
| **1. + Normalize** | 80.04% (ep 20) | 79.11% | +1.20% | 0.123 / 0.939 | +0.816 |
| **2. + Data Aug** | 80.50% (ep 27) | 79.84% | +1.93% | 0.555 / **0.579** | **+0.024** |
| **3. + BatchNorm** | **84.70%** (ep 28) | **84.44%** | **+6.53%** | 0.060 / 0.874 | +0.813 |
| **4. + AdamW & CosineLR** | 79.38% (ep 30) | 78.64% | +0.73% | 0.014 / 1.395 | +1.381 |
| **5. All 4 Combined** | **89.06%** (ep 28) | **88.65%** | **+10.74%** | 0.162 / **0.367** | +0.205 |

![AlexNet 控制变量消融实验](./ablation_results.png)

几条关键观察直接印证了前面的分析：
- **解决过拟合最直接的是 Data Aug**：单加 Data Aug 就把 `Val - Train Loss` 从 `+0.929` 压到 **`+0.024`**，几乎消除了过拟合；它单项只涨了 `+1.93%`，是因为没有 BN 时增强后的图片更难学，30 轮还没收敛完。
- **解决训练效果差最立竿见影的是 BatchNorm（+6.53%）**：加上 BN 后卷积层一下子能训开了，但只加 BN 依然过拟合（`val_loss = 0.874`）。
- **只加 `AdamW & CosineLR` 会反向证明过拟合**：没有数据增强时，更好的优化器只会把训练集背得更死（`train_loss = 0.014`），导致 `val_loss` 反而飙到 `1.395`。
- **4 项合并（77.91% → 88.65%）**：同时治好了过拟合和欠收敛，`val_loss` 降到 `0.367`，准确率直接涨了 **10.74%**。

---

### 实验二：32 层 CNN 的 BatchNorm × ResNet 2×2 对照

为了验证“去掉巨型 FC 层 + 堆深卷积”时 **BatchNorm** 和 **ResNet** 各自的作用，构建了一个 **32 层** 的 CIFAR-10 CNN（通道 `16 -> 32 -> 64`，用 `AdaptiveAvgPool2d(1)` 取代大 FC 层，总参数仅 **46 万**，不到 AlexNet 的 1/15）。在相同的标准化、数据增强与 `AdamW + CosineLR`（30 epochs）下，对比 4 种组合：

| | 无 ResNet (Plain-32) | 有 ResNet (ResNet-32, `x + F(x)`) | ResNet 带来的提升 |
| :--- | :---: | :---: | :---: |
| **无 BatchNorm** | **67.38%** (`train_loss=0.847`) | **78.56%** (`train_loss=0.468`) | **+11.18%** |
| **有 BatchNorm** | **81.78%** (`train_loss=0.400`) | **86.73%** (`train_loss=0.233`) | **+4.95%** |
| **BN 带来的提升** | **+14.40%** | **+8.17%** | 总提升 **+19.35%** |

![32 层 CNN 深层退化与 ResNet 对照](./resnet_degradation.png)

结果很清晰：
1. **纯堆 32 层卷积，准确率掉到 67.38%**（比 5 层 AlexNet 还低 10.5%）。`train_loss` 停在 `0.847`，第 1 轮传回第一层卷积的梯度范数只有 `0.75`（加 BN 后是 `2.39`），这是深层梯度衰减和优化退化导致的训练失败。
2. **不加 BN、只加 ResNet（78.56%，+11.18%）**：`x + F(x)` 让第 1 层梯度翻倍到 `1.54`，把网络救活了；但由于每个块都在做加法、缺少 BN 稳压，深层方差越滚越大，收敛偏慢。
3. **只加 BN、不加 ResNet（81.78%，+14.40%）**：BN 稳住了数值尺度，但 32 层串行结构仍有退化（`train_loss = 0.400`）。
4. **BatchNorm + ResNet 同时使用（86.73%，总 +19.35%）**：ResNet 打通深层梯度路径，BatchNorm 控制逐层数值尺度，两者互补。仅 46 万参数 30 轮就能到 86.73%；把通道加宽到标准 ResNet-18 并延长训练轮数即可稳定超过 93%。

---

## 新方案：ResNet 计算图与无过度封装的 PyTorch 代码

ResNet 块的核心是 `self.shortcut(x)`——一条**绕过两层卷积的捷径**，把输入 `x` 直接送到出口，和主路算出的修正量 `F(x)` 相加后再统一过 `ReLU`：

![ResNet 残差块计算图](./residual_block.svg)

- **形状不变时**：`self.shortcut = nn.Identity()`，原样透传 `x`，等价于 `out + x`。
- **降采样或升通道时（`stride=2` 或 `in_c != out_c`）**：`x` 和 `out` 形状对不上，用 `1×1` 卷积 + BN 把 `x` 对齐到和 `out` 相同的形状再相加。
- **反向传播视角**：对 `y = F(x) + x` 求导得 $\frac{\partial F(x)}{\partial x} + 1$，这个 `+ 1` 让梯度能无损传回浅层。

下面就是实验二中跑出 **86.73%** 的 `ResNet-32` 完整代码。去掉了常见的 `_make_stage` 工厂函数，直接用平铺的 `nn.Sequential` 展开，每一层的输入输出维度都能直接看到：

```python
import torch
import torch.nn.functional as F
from torch import nn


class ResidualBlock(nn.Module):
    """标准 ResNet 块：两层 3x3 卷积 + BatchNorm + shortcut 捷径 (+ x)"""

    def __init__(self, in_c: int, out_c: int, stride: int = 1):
        super().__init__()
        # 紧跟 BatchNorm2d 时，Conv2d 可以关掉 bias（会被 BN 减均值抵消）
        self.conv1 = nn.Conv2d(in_c, out_c, kernel_size=3, stride=stride, padding=1, bias=False)
        self.bn1 = nn.BatchNorm2d(out_c)

        self.conv2 = nn.Conv2d(out_c, out_c, kernel_size=3, stride=1, padding=1, bias=False)
        self.bn2 = nn.BatchNorm2d(out_c)

        # 空间尺寸减半 (stride=2) 或通道数变化 (in_c != out_c) 时，
        # 用 1x1 卷积把 shortcut(x) 对齐到与主分支相同的形状，才能相加
        if stride != 1 or in_c != out_c:
            self.shortcut = nn.Sequential(
                nn.Conv2d(in_c, out_c, kernel_size=1, stride=stride, bias=False),
                nn.BatchNorm2d(out_c),
            )
        else:
            self.shortcut = nn.Identity()

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        out = F.relu(self.bn1(self.conv1(x)), inplace=True)
        out = self.bn2(self.conv2(out))
        out = out + self.shortcut(x)  # ResNet 核心：绕过上面两层卷积，与主路相加
        return F.relu(out, inplace=True)


class ResNet32CIFAR(nn.Module):
    """32 层 CIFAR-10 ResNet：1 层起始卷积 + 15 个 ResNet 块 (30 层) + 1 层分类头"""

    def __init__(self, num_classes: int = 10):
        super().__init__()
        self.net = nn.Sequential(
            # Stem: 32x32, 3 -> 16 通道（1 层）
            nn.Conv2d(3, 16, kernel_size=3, stride=1, padding=1, bias=False),
            nn.BatchNorm2d(16),
            nn.ReLU(inplace=True),

            # Stage 1: 32x32, 16 通道（5 个块 = 10 层）
            ResidualBlock(16, 16, stride=1),
            ResidualBlock(16, 16, stride=1),
            ResidualBlock(16, 16, stride=1),
            ResidualBlock(16, 16, stride=1),
            ResidualBlock(16, 16, stride=1),

            # Stage 2: 32x32 -> 16x16, 16 -> 32 通道（第 1 块下采样，共 10 层）
            ResidualBlock(16, 32, stride=2),
            ResidualBlock(32, 32, stride=1),
            ResidualBlock(32, 32, stride=1),
            ResidualBlock(32, 32, stride=1),
            ResidualBlock(32, 32, stride=1),

            # Stage 3: 16x16 -> 8x8, 32 -> 64 通道（第 1 块下采样，共 10 层）
            ResidualBlock(32, 64, stride=2),
            ResidualBlock(64, 64, stride=1),
            ResidualBlock(64, 64, stride=1),
            ResidualBlock(64, 64, stride=1),
            ResidualBlock(64, 64, stride=1),

            # 全局平均池化 (GAP) + 分类头（1 层），取代巨型全连接层
            nn.AdaptiveAvgPool2d(1),
            nn.Flatten(),
            nn.Linear(64, num_classes),
        )

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        return self.net(x)
```

---

## 延伸：Transformer 里对应的机制

把同样的视角放到 2017 年原版 *Attention Is All You Need*，会发现它解决的也是同一对问题（梯度直通 + 控制数值尺度）：

- **`Add & Norm`**：$\text{LayerNorm}(x + \text{Sublayer}(x))$。用 **LayerNorm**（对单个 token 内部的特征维做归一化，不依赖 `batch_size`）配跳跃连接，对应 CNN 里的 `BatchNorm + ResNet`。
- **$\frac{1}{\sqrt{d_k}}$ 缩放**：高维点积 $QK^T$ 方差会放大 $d_k$ 倍，直接进 `softmax` 会饱和导致梯度趋近 0，除以 $\sqrt{d_k}$ 把方差拉回 1。
- **Embedding 乘以 $\sqrt{d_{\text{model}}}$**：避免刚初始化的词向量太小，被 $[-1, 1]$ 的位置编码淹没。
- **学习率 Warmup**：稳住原版 Post-Norm 在训练初期较大的梯度方差。

现代大语言模型把结构微调成了 `x + Sublayer(RMSNorm(x))`（Pre-Norm）+ $1/\sqrt{d_k}$ + QK-Norm + 梯度裁剪，底层逻辑和 CNN 一脉相承。
