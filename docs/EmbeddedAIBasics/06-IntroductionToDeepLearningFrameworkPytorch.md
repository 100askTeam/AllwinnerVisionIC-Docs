---
sidebar_position: 6
---

# 6. 用 PyTorch 训练图像分类器

在电脑上训练一个模型，输入一张 28 × 28 的灰度服饰图片，输出它最可能属于的类别。完成练习时，工作目录中应有权重文件 `model.pth`，终端会打印一张测试图片的预测类别和真实类别。

## PyTorch 在训练中做什么？ {#31-深度学习框架简介}

第 4 章手工更新了感知机的权重。这里用 `nn.Module` 定义网络，用损失函数衡量预测误差，用自动微分求梯度，再由优化器更新权重。每一层的输入、输出形状仍要由编写模型的人确定。

## 准备运行环境 {#32-深度学习框架-pytorch}

在电脑的 Python 环境中安装相互兼容的 `torch` 和 `torchvision`。这个练习可以全程用 CPU；有可用的 NVIDIA GPU 时可以用 CUDA，支持 Metal 的 Mac 可以用 PyTorch 的 MPS 后端。安装命令按系统和计算平台选择。[PyTorch 安装说明](https://pytorch.org/get-started/locally/) · [官方入门教程](https://docs.pytorch.org/tutorials/beginner/basics/quickstart_tutorial.html)

## 从图片到类别 {#33-求解服饰图像多分类问题}

### 输入和输出 {#331-多分类问题介绍}

Fashion-MNIST 含 10 类服饰。每张图片只有一个类别；模型给出 10 个原始分数（logits），分数最高的位置就是预测的类别编号。数据集提供了编号对应的名称，例如 `Sneaker` 和 `Bag`。

![Fashion-MNIST 中十类服饰的灰度样本](https://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012143536029.png)

### 训练顺序 {#332-程序流程框图}

读取图片和标签 → 按批次送入网络 → 计算交叉熵损失 → 反向传播 → 更新参数。一轮训练结束后，用测试集计算准确率。

![服饰分类器的数据加载、训练与测试流程](https://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231101154919969.png)

### 运行示例 {#333-程序源码解析}

将下面四段 Python 代码依次放入同一个 `train_fashion.py` 文件，运行 `python train_fashion.py`。首次运行需要联网下载数据集；之后会复用工作目录下的 `data` 文件夹。

**第一步：读取一批图片，核对形状。** `ToTensor()` 把这个数据集的 8 位灰度像素转换为 0～1 的浮点值。第一批图片的形状应为 `(64, 1, 28, 28)`，依次表示批量、通道、高度和宽度。标签形状为 `(64,)`，每张图对应一个类别编号。

```python
import torch
from torch import nn
from torch.utils.data import DataLoader
from torchvision.datasets import FashionMNIST
from torchvision.transforms import ToTensor

device = "cpu"
if torch.cuda.is_available():
    device = "cuda"
elif hasattr(torch.backends, "mps") and torch.backends.mps.is_available():
    device = "mps"

train_data = FashionMNIST("data", train=True, download=True, transform=ToTensor())
test_data = FashionMNIST("data", train=False, download=True, transform=ToTensor())
train_loader = DataLoader(train_data, batch_size=64, shuffle=True)
test_loader = DataLoader(test_data, batch_size=64)
images, labels = next(iter(train_loader))
print(device, tuple(images.shape), tuple(labels.shape))
```

**第二步：定义分类器。** `Flatten` 将每张图的 784 个像素排成一列特征。前两个全连接层各输出 512 个特征，并经过 ReLU；最后一层输出 10 个分数。`CrossEntropyLoss` 接受这些分数和整数类别标签。

```python
class FashionClassifier(nn.Module):
    def __init__(self):
        super().__init__()
        self.layers = nn.Sequential(
            nn.Flatten(),
            nn.Linear(28 * 28, 512),
            nn.ReLU(),
            nn.Linear(512, 512),
            nn.ReLU(),
            nn.Linear(512, 10),
        )

    def forward(self, images):
        return self.layers(images)


model = FashionClassifier().to(device)
loss_fn = nn.CrossEntropyLoss()
optimizer = torch.optim.SGD(model.parameters(), lr=0.01)
```

**第三步：训练五轮并评估。** 训练时，每一批都先清空梯度，再做前向计算、反向传播和参数更新。评估时使用 `eval()` 和 `no_grad()`，只统计测试集上分对的样本数。不同次运行的具体数值会有差异。

```python
for epoch in range(5):
    model.train()
    loss_sum = 0.0
    for images, labels in train_loader:
        images, labels = images.to(device), labels.to(device)
        optimizer.zero_grad()
        loss = loss_fn(model(images), labels)
        loss.backward()
        optimizer.step()
        loss_sum += loss.item() * len(labels)

    model.eval()
    correct = 0
    with torch.no_grad():
        for images, labels in test_loader:
            scores = model(images.to(device))
            correct += (scores.argmax(dim=1) == labels.to(device)).sum().item()

    print(f"Epoch {epoch + 1}: loss={loss_sum / len(train_data):.4f}, "
          f"test accuracy={correct / len(test_data):.1%}")
```

**第四步：保存权重，再预测一张图。** 重新创建相同结构的网络并加载权重。单张图片原本形状为 `[1, 28, 28]`，`unsqueeze(0)` 补上批次维度，网络应返回形状为 `[1, 10]` 的分数。

```python
torch.save(model.state_dict(), "model.pth")
restored = FashionClassifier().to(device)
restored.load_state_dict(torch.load("model.pth", map_location=device, weights_only=True))
restored.eval()

image, label = test_data[0]
with torch.no_grad():
    scores = restored(image.unsqueeze(0).to(device))
predicted = scores.argmax(dim=1).item()
print(tuple(scores.shape), "预测：", test_data.classes[predicted],
      "真实：", test_data.classes[label])
```

一张图预测正确，只说明这一个样本分对了。比较模型时请看整个测试集的准确率；准备部署时，则保留这张图片及其 10 个输出分数，作为转换前的对照。
