---
title: "从 78% 到 88.7%，再看深层退化：为什么 Residual 和 Normalization 是深度学习的骨架"
description: "在 CIFAR-10 上手写 AlexNet 卡在 78% 且严重过拟合。通过单因素消融实验与 32 层 CNN 的 2×2 对照，记录问题现象、各策略为什么生效，并附一份无过度封装的 PyTorch ResNet-32 实现。"
publishDate: 2026-12-06
tags: ["Deep Learning", "PyTorch", "ResNet", "CNN"]
---

## 问题现场：手写 AlexNet 在 CIFAR-10 上卡在 78%

在学习深度学习时，我在本地（Apple Silicon MPS）用 PyTorch 手写了一个 5 层卷积 + 3 层全连接的 AlexNet 风格网络跑 CIFAR-10（45,000 训练 / 5,000 验证 / 10,000 测试，40 epochs，`Adam(lr=1e-3)`），结果非常难看：

```text
epoch:  1, train_loss: 1.7865, val_loss: 1.5075, val_acc: 0.4422
epoch: 10, train_loss: 0.6263, val_loss: 0.7250, val_acc: 0.7534
epoch: 17, train_loss: 0.4464, val_loss: 0.7007, val_acc: 0.7696
epoch: 30, train_loss: 0.2844, val_loss: 0.7844, val_acc: 0.7780
epoch: 40, train_loss: 0.2183, val_loss: 0.8731, val_acc: 0.7732
```

现象很典型：
- `train_loss` 一路降到 `0.2183`，说明模型完全有能力记住训练集；
- `val_loss` 在第 17 轮（`0.7007`）见底后一路反弹到 `0.8731`；
- `val_acc` 卡在 `77% ~ 78%` 来回震荡。

### 先排除硬件后端嫌疑：MPS vs CPU

一开始怀疑过是不是苹果 MPS 后端有数值问题。固定相同随机种子与初始权重（关闭 Dropout 排除随机掩码干扰），对比 CPU 和 MPS 的前向输出、梯度和 20 步训练：

- 无 BN：Step 1 前向最大误差 `5.59e-08`，梯度最大误差 `3.22e-07`，MPS 比 CPU 快 **4.9x**；
- 有 BN：Step 1 前向最大误差 `2.98e-06`，梯度最大误差 `2.05e-04`，MPS 比 CPU 快 **4.8x**。

数值精度完全在 `float32` 正常范围内，问题不在硬件，而在**训练策略与网络架构本身**。

---

## 实验一：单因素控制变量消融（每次只加 1 项改进）

为了弄清到底是哪个环节起作用，而不是一口气堆一堆技巧糊弄过去，固定 `seed=42`、`batch_size=128`、`30 epochs`，在原始 AlexNet 上**每次只加入 1 项改动**：

1. **+ Normalize**：按训练集 RGB 通道均值/标准差做标准化（验证集/测试集复用训练集统计量，避免数据泄漏）。
2. **+ Data Aug**：仅对训练集做 `RandomCrop(32, padding=4)` + `RandomHorizontalFlip()`。
3. **+ BatchNorm**：在 5 层卷积后分别加 `BatchNorm2d`（卷积关掉 `bias=False`）。
4. **+ AdamW & CosineLR**：将恒定 `Adam(lr=1e-3)` 换成 `AdamW(lr=1e-3, weight_decay=5e-4)` + `CosineAnnealingLR`。
5. **All 4 Combined**：把以上 4 项全部叠加，看组合上限。

| 排名 | 实验组 | Best Val Acc | Test Acc | 相对 Baseline | 末轮 Train / Val Loss | 过拟合 Gap（Val - Train） |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: |
| 🏆 | **5. All 4 Combined** | **89.06%** (ep 28) | **88.65%** | **+10.74%** | 0.162 / **0.367** | +0.205 |
| 1 | **3. + BatchNorm** | **84.70%** (ep 28) | **84.44%** | **+6.53%** | 0.060 / 0.874 | +0.813 |
| 2 | **2. + Data Aug** | 80.50% (ep 27) | 79.84% | +1.93% | 0.555 / **0.579** | **+0.024** |
| 3 | **1. + Normalize** | 80.04% (ep 20) | 79.11% | +1.20% | 0.123 / 0.939 | +0.816 |
| 4 | **4. + AdamW & CosineLR** | 79.38% (ep 30) | 78.64% | +0.73% | 0.014 / 1.395 | +1.381 |
| — | **0. Baseline** | 78.18% (ep 26) | 77.91% | — | 0.136 / 1.065 | +0.929 |

![AlexNet 控制变量消融实验](./ablation_results.png)

### 为什么会出现这个排序？

- **为什么 `BatchNorm` 单项冠军（+6.53%）？**
  它把“减均值、除标准差”搬进了网络的每一层中间，防止前几层参数微调后，后面层的激活分布剧烈漂移（数值爆炸或大面积被 ReLU 截成 0）。梯度的地形变平滑，5 层卷积的表达能力才真正释放出来。但单加 BN 依然严重过拟合（`gap = +0.813`）。
- **为什么 `Data Aug` 看似只涨了 +1.93%，其实是真正的过拟合克星？**
  原始 AlexNet 有约 **700 万参数**（其中 `Linear(4096, 1024)` 一层就占了 420 万），用 700 万参数去拟合 4.5 万张 32×32 小图，不增强的话网络闭着眼就能背下来。加上随机裁剪与翻转后，过拟合 gap 直接降到 **+0.024**；它单项分数不高只是因为没有 BN 时，增强后的样本更难学，30 轮还没完全收敛。
- **为什么单独加 `AdamW & CosineLR` 反而让 `val_loss` 飙到 1.395？**
  这是一个很反直觉但非常真实的教训：**在没有数据增强的前提下，更好的优化器与学习率衰减只会帮模型把训练集背得更彻底**（`train_loss` 直接干到了 `0.014`）。
- **为什么 4 项叠加能做到 `1 + 1 > 2`（77.91% → 88.65%）？**
  Normalize + BatchNorm 负责“学得快、学得深”，Data Aug 负责“不许死记硬背”，AdamW + CosineLR 负责“后期收小步长稳稳落入谷底”。四项各司其职，不换架构就把测试准确率拉高了 **10.74%**。

---

## 实验二：追问本质——为什么不直接“纯堆卷积层”？

AlexNet 全副武装也卡在 ~89% 附近，本质上撞到了两个架构天花板：
1. **70%+ 参数浪费在巨型全连接层**（`Flatten(4096) -> 1024 -> 512 -> 10`），破坏空间平移不变性且极易过拟合；
2. **网络太浅（5 层卷积）**，但如果“只叠加卷积层”硬堆到二三十层，会触发深度学习史上著名的**深层退化问题（Degradation Problem）**。

为了亲眼验证这一点，构建一个 **32 层**的 CIFAR-10 CNN（通道 `16 -> 32 -> 64`，用全局平均池化 `AdaptiveAvgPool2d(1)` 取代大 FC 层，总参数仅 **46 万**，不到 AlexNet 的 1/15），在完全相同的标准化、数据增强与 `AdamW + CosineLR`（30 epochs）下，跑齐 **BatchNorm × Residual** 的 **2×2 完整对照矩阵**：

| | 无残差 (Plain-32) | 有残差 (ResNet-32, `x + F(x)`) | 残差单独增益 |
| :--- | :---: | :---: | :---: |
| **无 BatchNorm** | **67.38%** (`train_loss=0.847`) | **78.56%** (`train_loss=0.468`) | **+11.18%** |
| **有 BatchNorm** | **81.78%** (`train_loss=0.400`) | **86.73%** (`train_loss=0.233`) | **+4.95%** |
| **BN 单独增益** | **+14.40%** | **+8.17%** | 总计 **+19.35%** |

![32 层 CNN 深层退化与残差连接对照](./resnet_degradation.png)

### 这张 2×2 表说明了什么？

1. **纯堆 32 层卷积会比 5 层还差（67.38% vs 77.91%）**
   末轮 `train_loss` 还卡在 `0.847`，第 1 轮传回到最前面第 1 层卷积的梯度范数只有 `0.75`（加 BN 后是 `2.39`）。这不是过拟合，是**深层梯度衰减导致根本训不动**。
2. **只加残差、不加 BN（78.56%，+11.18%）**
   多加一行 `out = out + self.shortcut(x)`，第 1 层梯度直接翻倍到 `1.54`，把 32 层网络救活了。但它仍比“残差 + BN”低了 8.17%——因为每个残差块都在做加法 `x + F(x)`，没有 BN 稳压时，信号方差会随深度越滚越大，导致起步慢、收敛差。
3. **只加 BN、不加残差（81.78%，+14.40%）**
   BN 稳住了数值与梯度，但 32 层纯串行非线性映射依然存在优化退化（`train_loss = 0.400`）。
4. **两者合体才是完全体（86.73%，总 +19.35%）**
   - **Residual = 修高速路**：保证深层梯度与特征无损直通，解决退化；
   - **Normalization = 稳压器**：把逐层可能发散或塌缩的数值拉回稳定尺度。
   - 仅 **46 万参数**（不到 AlexNet 1/15 大小），30 轮就能跑到 86.73%；把通道加宽到标准 ResNet-18 并延长训练轮数即可轻松突破 93%。

---

## 延伸：在 Transformer 中也能看到完全相同的骨架

把视角切到 2017 年原版 ***Attention Is All You Need***，会发现它解决的也是同一对底层约束：

- **`Add & Norm`**：$\text{LayerNorm}(x + \text{Sublayer}(x))$。用 **LayerNorm**（对单个 token 内部的特征维做归一化，不依赖 `batch_size`）+ 残差连接，对应 CNN 里的 `BN + Residual`。
- **$\frac{1}{\sqrt{d_k}}$ 缩放**：防止高维点积 $QK^T$ 方差放大 $d_k$ 倍后把 `softmax` 推入梯度归零的饱和区。
- **Embedding 乘以 $\sqrt{d_{\text{model}}}$**：防止初始化词向量太小，被 $[-1, 1]$ 的位置编码淹没。
- **学习率 Warmup**：稳住原版 Post-Norm 在训练初期的大梯度方差。

到了现代大语言模型（LLaMA / Qwen / DeepSeek 等），结构进一步收敛成 **`x + Sublayer(RMSNorm(x))`（Pre-Norm）+ $1/\sqrt{d_k}$ + QK-Norm + 梯度裁剪**——形式在演进，核心始终是 **修路（Residual）+ 稳压（Normalization / Scaling）**。

---

## 简洁优雅的 PyTorch 示例：无过度封装的 ResNet-32

下面就是上面实验中拿到 **86.73%** 的 `ResNet-32` 定义。刻意去掉了常见的 `_make_stage` 等工厂封装，直接用平铺的 `nn.Sequential` 从头到尾展开，每一层的输入输出尺度一目了然：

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
        out = out + self.shortcut(x)  # 核心：残差连接 F(x) + x
        return F.relu(out, inplace=True)


class ResNet32CIFAR(nn.Module):
    """32 层 CIFAR-10 ResNet：1 层 Stem + 15 个残差块 (30 层) + 1 层分类头"""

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

三个值得记住的小设计：
- **`bias=False` + `BatchNorm2d`**：卷积后紧跟 BN 时，常数偏置会被减均值直接抵消，关掉更干净。
- **`1×1` 卷积 Shortcut**：只在跨 Stage 降采样或升通道时对齐形状，其余块都是零参数的 `nn.Identity()`。
- **`AdaptiveAvgPool2d(1)`（全局平均池化）**：把 `(B, 64, 8, 8)` 直接压成 `(B, 64)` 送进线性分类头，彻底甩掉 AlexNet 几百万参数的全连接层包袱。
