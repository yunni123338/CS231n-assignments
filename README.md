# CS231n 计算机视觉作业

三次作业共 14 个学习 notebook，从最近邻分类和反向传播，到图像描述、自监督学习和扩散模型。下表按学习顺序链接到各题，便于在实验和底层实现之间切换。

| 作业 | 主题与 notebook |
| --- | --- |
| 1 · 图像分类 | [k 近邻](cs231n/assignments/assignment1/knn.ipynb) · [Softmax 分类器](cs231n/assignments/assignment1/softmax.ipynb) · [双层网络](cs231n/assignments/assignment1/two_layer_net.ipynb) · [全连接网络](cs231n/assignments/assignment1/FullyConnectedNets.ipynb) · [图像特征](cs231n/assignments/assignment1/features.ipynb) |
| 2 · 深度网络与图像描述 | [批归一化](cs231n/assignments/assignment2/BatchNormalization.ipynb) · [Dropout](cs231n/assignments/assignment2/Dropout.ipynb) · [卷积网络](cs231n/assignments/assignment2/ConvolutionalNetworks.ipynb) · [PyTorch](cs231n/assignments/assignment2/PyTorch.ipynb) · [RNN 图像描述](cs231n/assignments/assignment2/RNN_Captioning_pytorch.ipynb) |
| 3 · 表征学习与生成模型 | [Transformer 图像描述](cs231n/assignments/assignment3/Transformer_Captioning.ipynb) · [自监督学习](cs231n/assignments/assignment3/Self_Supervised_Learning.ipynb) · [CLIP 与 DINO](cs231n/assignments/assignment3/CLIP_DINO.ipynb) · [去噪扩散模型 DDPM](cs231n/assignments/assignment3/DDPM.ipynb) |

## 对照实验与实现

- **读反向传播**：从作业 1 的双层网络开始，对照层的前向、反向实现与数值梯度检查工具。[layers.py](cs231n/assignments/assignment1/cs231n/layers.py) · [gradient_check.py](cs231n/assignments/assignment1/cs231n/gradient_check.py)
- **读图像描述**：先看作业 2 的循环网络层和训练器，再打开作业 3 的 Transformer 图像描述，对比两种模型生成词序列的方式。[RNN 层](cs231n/assignments/assignment2/cs231n/rnn_layers_pytorch.py) · [训练器](cs231n/assignments/assignment2/cs231n/captioning_solver_pytorch.py)
- **找训练代码**：作业 1 的分类器、参数更新规则和训练循环分开存放。[分类器目录](cs231n/assignments/assignment1/cs231n/classifiers) · [优化器](cs231n/assignments/assignment1/cs231n/optim.py) · [训练循环](cs231n/assignments/assignment1/cs231n/solver.py)

## 本地打开 notebook

在装有 Jupyter 的 Python 环境中，从仓库根目录执行：

```bash
cd cs231n/assignments/assignment1
jupyter notebook knn.ipynb
```

运行其他题目时切换到对应作业目录。作业 1 和作业 2 各有自己的 `cs231n/` Python 包；在作业之间切换时，重新启动对应 notebook 的内核，避免加载上一次作业的同名模块。按 notebook 开头的设置单元核对依赖和数据路径。

CIFAR-10 位于相应作业的 `cs231n/datasets/` 下；作业 2 的图像描述数据目录为 `cs231n/datasets/coco_captioning/`。缺少数据时可查看对应目录中的下载脚本。[作业 1 数据目录](cs231n/assignments/assignment1/cs231n/datasets) · [作业 2 数据目录](cs231n/assignments/assignment2/cs231n/datasets)
