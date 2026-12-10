---
sidebar_position: 2
---

# 2. 课程资料与开发环境

## 我需要下载哪些资料？ {#21-资料列表}

| 要做的练习 | 准备内容 |
| --- | --- |
| 在电脑上做回归和分类 | Python 环境；回归示例用 NumPy、pandas、Matplotlib 和 scikit-learn。第 3、4 章分别读取 `HousePrice.csv` 和 `iris.data`，章内也给出了准备样本文件的方法。 |
| 训练服饰分类器 | 安装相互兼容的 PyTorch 和 torchvision。示例第一次运行会下载 Fashion-MNIST 数据集，之后可复用本地缓存。 |
| 在 Linux 上采集摄像头画面 | 准备能访问摄像头的 Linux 环境和 OpenCV。如果使用虚拟机，将 USB 摄像头连接到虚拟机，再确认视频设备节点。 |
| 在开发板上转换、运行模型 | 获取对应板型的镜像、模型转换工具、运行时和示例。V853 的资料入口见下节。 |

## 获取开发板配套资料 {#22-下载开发板配套资料}

在百问网的资料下载页面选择手中开发板的型号。核对板卡名称和版本后，下载本次实验需要的原理图、工具或虚拟机。V853-AICT 的资料页给出了配套网盘及提取码。[百问网官网](https://www.100ask.net/) · [V853-AICT 配套资料](../V853/03-SourceCodeToolDoc.md)

## 什么时候需要 BSP？ {#23-bsp}

BSP（Board Support Package，板级支持包）包含面向具体硬件的引导程序、内核及驱动等。配套 SDK 通常还提供根文件系统构建配置和交叉编译工具。使用现成镜像运行应用时，可以先用镜像和示例；需要修改驱动、重新配置内核或制作系统镜像时，再按对应板卡手册获取源码。[V853 编译构建系统](../V853/part2/02-1_CompileAndBuildSystem.md)

## 配套视频 {#24-在线视频}

可以按当前章节的主题查找韦东山的配套视频。[百问网](https://www.100ask.net/) · [哔哩哔哩课程合集](https://space.bilibili.com/275908810/channel/seriesdetail?sid=1714177)

## 查看资料更新 {#25-资料更新}

文档和源码按各自仓库发布。已克隆仓库时，可以用 `git fetch` 获取远端更新，再用 `git status -sb` 查看当前分支的跟踪状态。课程视频和配套资料的更新也会在百问网及公众号发布。

![百问网课程与资料更新公众号](https://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231109170320973.png)
