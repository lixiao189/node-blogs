---
title: "PyTorch 训练 CIFAR-10 卡在 78% 怎么解决：BatchNorm、数据增强与残差连接实测"
description: "手写 CNN 跑 CIFAR-10 验证集卡在 78% 且严重过拟合。本文记录排查过程，通过单因素消融实验与 32 层 CNN 对照，说明数据增强、BatchNorm 和残差连接为什么有效，并附一份无过度封装的 PyTorch ResNet-32 代码。"
publishDate: 2026-12-06
tags: ["Deep Learning", "PyTorch", "ResNet", "CNN"]
---

## 遇到的问题

用 PyTorch 手写了一个 5 层卷积 + 3 层全连接的 AlexNet 风格网络跑 CIFAR-10（45,000 训练 / 5,000 验证 / 10,000 测试，40 epochs，`Adam(lr=1e-3)`，运行在 Apple Silicon MPS 上），训练日志如下：

```text
epoch:  1, train_loss: 1.7865, val_loss: 1.5075, val_acc: 0.4422
epoch: 10, train_loss: 0.6263, val_loss: 0.7250, val_acc: 0.7534
epoch: 17, train_loss: 0.4464, val_loss: 0.7007, val_acc: 0.7696
epoch: 30, train_loss: 0.2844, val_loss: 0.7844, val_acc: 0.7780
epoch: 40, train_loss: 0.2183, val_loss: 0.8731, val_acc: 0.7732
```

问题很明显：
- `train_loss` 降到了 `0.2183`，模型把训练集记住了；
- `val_loss` 在第 17 轮（`0.7007`）就见底，后面一路反弹到 `0.8731`；
- `val_acc` 卡在 `77% ~ 78%` 上不去。

### 先排除硬件后端问题（MPS vs CPU）

一开始怀疑是不是 Mac 的 MPS 后端算子精度有问题。固定相同的随机种子、初始权重和数据顺序（关闭 Dropout 排除随机掩码干扰），对比 CPU 和 MPS 的数值误差：

- 无 BN：第 1 步前向最大误差 `5.59e-08`，梯度最大误差 `3.22e-07`，MPS 比 CPU 快 **4.9 倍**；
- 有 BN：第 1 步前向最大误差 `2.98e-06`，梯度最大误差 `2.05e-04`，MPS 比 CPU 快 **4.8 倍**。

误差在 `float32` 正常范围内，硬件没问题。卡在 78% 是训练配置和模型结构本身的问题。

---

## 实验一：控制变量排查，每次只加 1 项改进

为了看清到底哪个改动最有效，固定 `seed=42`、`batch_size=128`、`30 epochs`，在原始 AlexNet 上每次只加 1 项改动：

1. **+ Normalize**：按训练集 RGB 通道的均值和标准差做标准化（验证集和测试集必须复用训练集的统计量，避免数据泄漏）。
2. **+ Data Aug**：只对训练集做 `RandomCrop(32, padding=4)` + `RandomHorizontalFlip()`。
3. **+ BatchNorm**：在 5 层卷积后分别加 `BatchNorm2d`（卷积设 `bias=False`）。
4. **+ AdamW & CosineLR**：把恒定学习率的 `Adam(lr=1e-3)` 换成 `AdamW(lr=1e-3, weight_decay=5e-4)` + `CosineAnnealingLR`。
5. **All 4 Combined**：4 项全部打开。

| 实验组 | Best Val Acc | Test Acc | 相对 Baseline | 末轮 Train / Val Loss | Val - Train Loss |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **0. Baseline** | 78.18% (ep 26) | 77.91% | — | 0.136 / 1.065 | +0.929 |
| **1. + Normalize** | 80.04% (ep 20) | 79.11% | +1.20% | 0.123 / 0.939 | +0.816 |
| **2. + Data Aug** | 80.50% (ep 27) | 79.84% | +1.93% | 0.555 / **0.579** | **+0.024** |
| **3. + BatchNorm** | **84.70%** (ep 28) | **84.44%** | **+6.53%** | 0.060 / 0.874 | +0.813 |
| **4. + AdamW & CosineLR** | 79.38% (ep 30) | 78.64% | +0.73% | 0.014 / 1.395 | +1.381 |
| **5. All 4 Combined** | **89.06%** (ep 28) | **88.65%** | **+10.74%** | 0.162 / **0.367** | +0.205 |

![AlexNet 控制变量消融实验](./ablation_results.png)

### 为什么这几项有效

- **BatchNorm（单项 +6.53%）**：把“减均值、除标准差”放进每一层卷积后面。没有 BN 时，前面几层权重一动，后面层的输出分布就会偏移（数值变大或大面积变负被 ReLU 截成 0），梯度很难稳定传回去。加上 BN 后，每层输入尺度稳定，收敛快得多，但只加 BN 还是会过拟合（`val_loss = 0.874`）。
- **Data Aug（单项 +1.93%，过拟合几乎归零）**：原始 AlexNet 参数约 **700 万**（光 `Linear(4096, 1024)` 一层就占 420 万），训练集只有 4.5 万张 32×32 小图，不做增强很快就能背下来。加上随机裁剪和水平翻转后，`Val - Train Loss` 降到 `+0.024`；单项只涨了 1.93%，是因为没加 BN 时增强后的样本更难训，30 轮还没收完。
- **AdamW & CosineLR（单项 +0.73%，`val_loss` 反而升到 1.395）**：没有数据增强时，更好的优化器和余弦学习率衰减只会帮模型把训练集背得更彻底（`train_loss` 直接降到 `0.014`），反而加剧过拟合。
- **4 项合并（77.91% → 88.65%，+10.74%）**：Normalize 和 BatchNorm 让网络学得稳，Data Aug 限制死记硬背，CosineLR 在后期收小步长，不换架构就把测试集准确率拉高了超过 10 个百分点。

---

## 实验二：为什么不能靠“纯堆卷积层”继续提分？

AlexNet 全套配置跑完还是停在 88.7% 左右，主要受限于架构本身：
1. 超过 70% 的参数堆在最后的全连接层（`4096 -> 1024 -> 512 -> 10`），容易过拟合且破坏空间平移不变性；
2. 只有 5 层卷积，特征提取深度不够。但如果直接把纯卷积层堆到几十层，训练会退化，甚至不如浅层网络。

下面用一个 **32 层** 的 CIFAR-10 CNN 做验证（通道 `16 -> 32 -> 64`，用全局平均池化 `AdaptiveAvgPool2d(1)` 替代大 FC 层，总参数仅 **46 万**，不到 AlexNet 的 1/15）。在相同的标准化、数据增强、`AdamW + CosineLR`（30 epochs）下，对比 **BatchNorm × 残差连接** 的 4 种组合：

| | 无残差 (Plain-32) | 有残差 (ResNet-32, `x + F(x)`) | 残差带来的提升 |
| :--- | :---: | :---: | :---: |
| **无 BatchNorm** | **67.38%** (`train_loss=0.847`) | **78.56%** (`train_loss=0.468`) | **+11.18%** |
| **有 BatchNorm** | **81.78%** (`train_loss=0.400`) | **86.73%** (`train_loss=0.233`) | **+4.95%** |
| **BN 带来的提升** | **+14.40%** | **+8.17%** | 总提升 **+19.35%** |

![32 层 CNN 深层退化与残差连接对照](./resnet_degradation.png)

### 实验结论

1. **纯堆 32 层卷积，准确率反而掉到 67.38%**
   比 5 层 AlexNet（77.91%）还低 10.5%。末轮 `train_loss` 停在 `0.847`，第 1 轮传回第一层卷积的梯度范数只有 `0.75`（加 BN 后是 `2.39`），属于典型的梯度衰减和深层优化退化，不是过拟合。
2. **不加 BN、只加残差（78.56%，+11.18%）**
   加上 `x + F(x)` 后，第 1 层梯度翻倍到 `1.54`，网络能训动了。但每个残差块都在做加法，没有 BN 控制数值尺度时，越往深层方差越大，收敛偏慢，比同时加 BN 的版本低了 8.17%。
3. **只加 BN、不加残差（81.78%，+14.40%）**
   BN 稳住了逐层数值和梯度，但 32 层纯串行结构依然存在优化退化（`train_loss = 0.400`）。
4. **BN + 残差同时使用（86.73%，总 +19.35%）**
   - **残差连接** 负责打通梯度和特征的直通路径，解决深层退化；
   - **BatchNorm** 负责把每层输出的均值和方差拉回稳定范围，防止数值越滚越大。
   - 参数量不到 AlexNet 的 1/15，30 轮就能到 86.73%。如果加宽通道到标准 ResNet-18 并增加训练轮数，CIFAR-10 可以稳定在 93% 以上。

---

## 延伸：Transformer 里对应的机制

同样的思路在 2017 年原版 *Attention Is All You Need* 里也能一一对应上：

- **`Add & Norm`**：$\text{LayerNorm}(x + \text{Sublayer}(x))$。用 **LayerNorm**（对单个 token 内部的特征维做归一化，不依赖 `batch_size`）配残差连接，对应 CNN 里的 `BatchNorm + Residual`。
- **$\frac{1}{\sqrt{d_k}}$ 缩放**：高维点积 $QK^T$ 方差会放大 $d_k$ 倍，直接进 `softmax` 会饱和导致梯度趋近 0，除以 $\sqrt{d_k}$ 把方差拉回 1。
- **Embedding 乘以 $\sqrt{d_{\text{model}}}$**：避免刚初始化的词向量太小，被 $[-1, 1]$ 的位置编码淹没。
- **学习率 Warmup**：稳住原版 Post-Norm 在训练初期较大的梯度方差。

现代大语言模型把结构微调成了 `x + Sublayer(RMSNorm(x))`（Pre-Norm）+ $1/\sqrt{d_k}$ + QK-Norm + 梯度裁剪，本质上还是同一件事：**保证深层梯度传得回去（残差），同时按住每层数值不发散也不塌缩（归一化与缩放）**。

---

## 残差块的数据流与无过度封装的 PyTorch 实现

残差块里 `self.shortcut(x)` 的语义很简单：它是一条**绕过两层卷积的捷径**，把输入 `x` 直接送到出口，和主路算出的修正量 `F(x)` 相加后再过 `ReLU`：

![残差块数据流图](./residual_block.svg)

- **绝大多数块（尺寸和通道不变）**：`self.shortcut = nn.Identity()`，什么都不做，原样返回 `x`，等价于 `out + x`。
- **跨 Stage 降采样或升通道时（`stride=2` 或 `in_c != out_c`）**：`x` 和 `out` 形状对不上，不能直接相加，这时 `self.shortcut` 用一个 `1×1` 卷积 + BN 把 `x` 对齐到和 `out` 相同的形状。
- **反向传播视角**：对 `y = F(x) + x` 求导得到 $\frac{\partial F(x)}{\partial x} + 1$，这个 `+ 1` 让梯度可以无损传回浅层。

下面就是上面实验中跑出 **86.73%** 的 `ResNet-32` 完整代码。去掉了常见的 `_make_stage` 工厂函数，直接用平铺的 `nn.Sequential` 展开，每一层的输入输出维度都能直接看到：

```python
import torch
import torch.nn.functional as F
from torch import nn


class ResidualBlock(nn.Module):
    """标准残差块：两层 3x3 卷积 + BatchNorm + 残差捷径 (+ x)"""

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
        out = out + self.shortcut(x)  # 残差连接：绕过上面两层卷积，与主路相加
        return F.relu(out, inplace=True)


class ResNet32CIFAR(nn.Module):
    """32 层 CIFAR-10 ResNet：1 层起始卷积 + 15 个残差块 (30 层) + 1 层分类头"""

    def __init__(self, num_classes: int = 10):
        super().__init__()
        self.net = nn.Sequential(
            # Stem: 32x32, 3 -> 16 通道（1 层）
            nn.Conv2d(3, 16, kernel_size=3, stride=1, padding=1, bias=False),
            nn.BatchNorm2d(16),
            nn.ReLU(inplace=True),

            # Stage 1: 32x32, 16 通道（5 个残差块 = 10 层）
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

几个关键细节：
- **`bias=False` + `BatchNorm2d`**：卷积后接 BN 时，常数偏置会被减均值抵消，关掉可省参数。
- **`1×1` 卷积 Shortcut**：只在跨 Stage 降采样或升通道时用来对齐形状，其余块都是零参数的 `nn.Identity()`。
- **`AdaptiveAvgPool2d(1)`**：把 `(B, 64, 8, 8)` 直接压成 `(B, 64)` 送进线性分类层，省掉 AlexNet 几百万参数的全连接层。
