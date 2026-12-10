---
sidebar_position: 11
---

import 'katex/dist/katex.min.css';

# 11. 检测框解码与显示

推理结束时，应用拿到的是一组数值。以 YOLOv5 检测一张图为例，先从张量中读出候选框，再筛选与去重，最后把框映射到显示坐标。每一步都可以用固定输入检查。

## 11.1 推理结果分析 {#31-推理结果分析}

### 11.1.1 解码预测结果 {#311-解码预测结果}

分类模型通常为每个类别输出一个分数，取最大值的位置即可查到类别。检测模型还要给出目标的位置。同为 YOLOv5，不同导出方式可能会保留原始检测头，或把解码、NMS 放进模型；先查看实际导出文件的输出规格。

下面我们以基于锚框的yolo算法为例，我们来看其模型的输入和输出内容。

![image=](https://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240117163536142.png)

本例采用 **640 × 640 输入、80 类、已解码且未做 NMS** 的 YOLOv5 输出。输入形状 `[1, 3, 640, 640]` 按 NCHW 排列，分别表示 1 张图、3 个通道、高 640、宽 640。

输出形状 `[1, 25200, 85]` 可以按下表拆读：

| 维度 | 本例中表示什么 |
| --- | --- |
| 1 | 一个批次只有一张图。 |
| 25200 | 三个尺度的网格分别为 80 × 80、40 × 40、20 × 20，每个网格位置有 3 个锚框。 |
| 85 | 每行有 4 个坐标 `(cx, cy, w, h)`、1 个目标置信度、80 个类别分数。 |

对每一行，取最高类别分数并乘以目标置信度，得到该类别的检测分数。过滤低分候选，再由中心点和宽高求出左右上下边界。例如 `(100, 80, 40, 20)` 对应左上角 `(80, 70)` 和右下角 `(120, 90)`。

### 11.1.2 用交并比和 NMS 去除重复框 {#312-非极大值抑制}

**非极大值抑制**（NMS）是一种在目标检测中常用的后处理技术。它的主要目的是去除冗余的检测框，保留最优的检测结果。

在目标检测中，通常会使用滑动窗口或类似的方法来生成候选框，然后对这些候选框进行分类和定位精度的评估。但是，由于这种方法会产生大量的候选框，其中很多可能是重叠的，因此需要进行后处理来去除冗余和低质量的候选框，以得到最终的目标检测结果。

![image=](https://photos.100ask.net/eLinuxAI-TrainingDocs/graphic4-1705370295354-3.jpg)

对同一类别的候选框按检测分数降序排列。保留第一个框，删除与它的交并比（IoU）超过阈值的低分框，再从余下的框中重复。IoU 是交集面积除以并集面积，值在 0 到 1 之间。[Torchvision 的 NMS 定义](https://docs.pytorch.org/vision/stable/generated/torchvision.ops.nms.html)

**两个阈值的作用不同。** 提高检测分数阈值会过滤掉更多低分框；降低 NMS 的 IoU 阈值会更积极地去除重叠框，两个靠得很近的同类目标也可能因此只剩一个框。

$$
\operatorname{IoU}(A,B)=\frac{|A\cap B|}{|A\cup B|}
$$

其中交集与并集的区域可如下图所示：

![image=](https://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240116141331061.png)

真实框和预测框的交集区域是蓝色部分，并集区域是紫色部分，IOU的值可以通过将蓝色区域除以紫色区域得到。IOU就可以衡量真实框和预测框之间的相似性。它的值域为 [0, 1]，其中0表示没有重叠，1表示全部重叠。

下面我们使用C++来实现一个简单IOU的计算，我们计算两个Box的交并比，假设A框的左下角的坐标为(10,10)，右上角坐标为(100,100)。B框的左下角的坐标为(30,30)，右上角坐标为(150,150)。那么就可以计算出对应交集框的坐标值。A框和B框在坐标轴下的表示，如下图所示：

![image=](https://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240116164453695.png)
下面展示C++程序源码：

```c++
#include <iostream>
#include <algorithm>
using namespace std;

// 定义一个矩形框的结构体，包含左上角和右下角的坐标，以及置信度
struct Bbox {
    int x1;
    int y1;
    int x2;
    int y2;
    float score;
};

// 计算两个矩形框的IOU
float iou(const Bbox& a, const Bbox& b) {
    // 计算两个矩形框的交集的左上角和右下角的坐标
    int inter_x1 = max(a.x1, b.x1);
    int inter_y1 = max(a.y1, b.y1);
    int inter_x2 = min(a.x2, b.x2);
    int inter_y2 = min(a.y2, b.y2);
    // 判断是否有交集，如果没有，返回0
    if (inter_x1 >= inter_x2 || inter_y1 >= inter_y2) {
        return 0;
    }
    // 计算交集的面积
    int inter_area = (inter_x2 - inter_x1) * (inter_y2 - inter_y1);
    // 计算两个矩形框的面积
    int area_a = (a.x2 - a.x1) * (a.y2 - a.y1);
    int area_b = (b.x2 - b.x1) * (b.y2 - b.y1);
    // 计算并集的面积
    int union_area = area_a + area_b - inter_area;
    // 计算IOU
    return inter_area * 1.0 / union_area;
}

//主函数
int main() {
    // 创建两个矩形框
    Bbox a = {10, 10, 100, 100, 0.9f};
    Bbox b = {30, 30, 150, 150, 0.8f};
    // 计算IOU
    float iou_value = iou(a, b);
    // 输出结果
    cout << "IOU = " << iou_value << endl;
    return 0;
}
```

两个框的交集面积为 `70 × 70 = 4900`，并集面积为 `8100 + 14400 − 4900 = 17600`，程序应打印约 `0.2784`。若它们属于同一类别，IoU 阈值设为 0.25 时会抑制低分框，设为 0.50 时会保留两个框。



下面沿用开源示例的框格式 `[x1, y1, x2, y2, score, class_id]`。先按类别分组，在每一组内按分数降序排列，再比较 IoU。[Modern-Cpp-NMS 示例工程](https://github.com/developer0hye/Modern-Cpp-NMS)

下面展示nms核心代码：

```c++
#include "nms.hpp"
#include <algorithm>

float iou(const std::vector<float>& boxA, const std::vector<float>& boxB)
{
    // The format of box is [top_left_x, top_left_y, bottom_right_x, bottom_right_y]
    const float eps = 1e-6;
    float iou = 0.f;
    float areaA = (boxA[2] - boxA[0]) * (boxA[3] - boxA[1]);
    float areaB = (boxB[2] - boxB[0]) * (boxB[3] - boxB[1]);
    float x1 = std::max(boxA[0], boxB[0]);
    float y1 = std::max(boxA[1], boxB[1]);
    float x2 = std::min(boxA[2], boxB[2]);
    float y2 = std::min(boxA[3], boxB[3]);
    float w = std::max(0.f, x2 - x1);
    float h = std::max(0.f, y2 - y1);
    float inter = w * h;
    iou = inter / (areaA + areaB - inter + eps);
    return iou;
}

void nms(std::vector<std::vector<float>>& boxes, const float iou_threshold)
{
    // The format of boxes is [[top_left_x, top_left_y, bottom_right_x, bottom_right_y, score, class_id], ...]
    std::sort(boxes.begin(), boxes.end(), [](const auto& a, const auto& b) {
        if (a[5] != b[5]) return a[5] < b[5];
        return a[4] > b[4];
    });
    for (int i = 0; i < boxes.size(); ++i)
    {
        if (boxes[i][4] == 0.f)
        {
            continue;
        }
        for (int j = i + 1; j < boxes.size(); ++j)
        {
            if (boxes[i][5] != boxes[j][5])
            {
                break;
            }
            if (iou(boxes[i], boxes[j]) > iou_threshold)
            {
                boxes[j][4] = 0.f;
            }
        }
    }
    boxes.erase(std::remove_if(boxes.begin(), boxes.end(), [](const auto& box) {
        return box[4] == 0.f;
    }), boxes.end());
}
```

> 运行全部代码需要额外安装fmt库，输入：sudo apt install libfmt-dev

在Modern-Cpp-NMS目录下新建build目录存放编译文件，使用cmake编译程序，如下所示：

```shell
ubuntu@ubuntu2004:~/Modern-Cpp-NMS$ mkdir build
ubuntu@ubuntu2004:~/Modern-Cpp-NMS$ cd build/
ubuntu@ubuntu2004:~/Modern-Cpp-NMS/build$ cmake ..
-- The CXX compiler identification is GNU 9.4.0
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Configuring done
-- Generating done
-- Build files have been written to: /home/ubuntu/work/Modern-Cpp-NMS/build
ubuntu@ubuntu2004:~/Modern-Cpp-NMS/build$ make
[ 33%] Building CXX object CMakeFiles/example.dir/example.cpp.o
[ 66%] Building CXX object CMakeFiles/example.dir/nms.cpp.o
[100%] Linking CXX executable example
[100%] Built target example
```

运行完成后我们可以在`build`目录下看到`example`可执行程序，执行可执行程序会在当前目录下生成`boxes_nms.txt`文本文件。

```shell
ubuntu@ubuntu2004:~/Modern-Cpp-NMS/build$ ls
boxes.txt  CMakeCache.txt  CMakeFiles  cmake_install.cmake  example  Makefile
ubuntu@ubuntu2004:~/Modern-Cpp-NMS/build$ ./example 
ubuntu@ubuntu2004:~/Modern-Cpp-NMS/build$ ls
boxes_nms.txt  CMakeCache.txt  cmake_install.cmake  Makefile
boxes.txt      CMakeFiles      example
```

我们可以对比`boxes.txt`和`boxes_nms.txt`两个文件可以发现我们通过nms已经减少了预测框。将`boxes_nms.txt`文件拷贝到`Modern-Cpp-NMS`目录下，我们使用绘图程序查看`plot.py`经过nms前后的图像。

```shell
ubuntu@ubuntu2004:~/work/Modern-Cpp-NMS/build$ cp boxes_nms.txt ../
ubuntu@ubuntu2004:~/work/Modern-Cpp-NMS/build$ cd ../
ubuntu@ubuntu2004:~/work/Modern-Cpp-NMS$ ls
boxes_nms.txt  CMakeLists.txt  img_with_boxes.jpg      nms.cpp  README.md
boxes.txt      example.cpp     img_with_boxes_nms.jpg  nms.hpp
build          img.jpg         LICENSE                 plot.py
ubuntu@ubuntu2004:~/work/Modern-Cpp-NMS$ python plot.py 
```

执行完成后会自动弹出两个窗口显示经过nms前后的图像，如下图所示：

![image-20240116194429752](https://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240116194429752.png)

经过NMS之后的图像，可以看到目标周围只有一个或少数几个边界框，而不是大量的重叠框。左图是NMS之前的图像，右图是NMS之后的图像，可以看到NMS有效地减少了冗余的边界框，提高了检测的效果。

## 11.2 把检测框叠加到画面上（DRM/KMS） {#32-drm显示}

若模型输入经过等比例缩放和补边，输出框也在这个坐标系里。先减去左、上补边，再除以缩放比例，就能得到原图坐标。例如 1280 × 720 图像等比例缩放至 640 × 360，再在上下各补 140 像素。模型输入中的点 `(320, 320)` 对应原图中的 `(640, 360)`。最后将坐标裁剪到图像范围；若显示窗口另有缩放，再映射到窗口坐标。

在 Linux 的 DRM/KMS 显示路径中，帧缓冲（framebuffer）描述存有像素的缓冲对象，CRTC 负责扫描输出，connector 对应显示输出端。最容易验证的做法是先把框画到原图副本，再显示合成后的画面。支持叠加平面的硬件也可以单独显示标注层。

1. 打开 `/dev/dri/cardX`，查询已连接的输出端、可用显示模式和匹配的 CRTC。
2. 准备显示缓冲区。以 dumb buffer 为例，创建缓冲对象并映射到用户空间，按返回的行跨度写像素；用 `drmModeAddFB2` 把该缓冲对象注册为 framebuffer。
3. 设置显示模式并提交第一帧。使用双缓冲时，先写空闲缓冲区，再提交 page flip；收到完成事件后才能复用先前正在显示的缓冲区。
4. 退出时恢复显示状态，移除 framebuffer、解除内存映射并释放缓冲对象。[Linux 内核 DRM/KMS 文档](https://docs.kernel.org/gpu/drm-kms.html)

**最后核对一帧。** 把同一张原图、送入模型的缩放图和最终带框的原图并排查看。类别正确但框整体偏移时，优先检查缩放比例和补边；同一物体有多个高度重叠的同类框时，再检查 NMS 的分组与阈值。
