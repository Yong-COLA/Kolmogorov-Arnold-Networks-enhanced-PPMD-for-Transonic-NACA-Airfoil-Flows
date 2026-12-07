# KAN-PPMD：跨声速 NACA 翼型流动的参数化降阶模型


| 位置 | 内容 |
|---|---|
| `data/` | 论文使用的 100 个流场、125 个工况的 SU2 计算结果、5 套网格、训练/测试划分，见 [data/README.md](data/README.md) |
| `cfd/` | 生成网格、运行 SU2、由计算结果生成数据文件的脚本，见 [cfd/README.md](cfd/README.md) |
| `src/` | PPMD、NN-PPMD、KAN-PPMD、POD+GPR 的代码 |



## 环境

Python 3.12

## 代码与论文

| 论文 | 代码 |
|---|---|
| 中心化 PCA、残差、图测地距离、扩散映射、KRR 提升 | `src/representation.py` |
| PPMD 的坐标映射：递归增广、加权张量积三次样条、方向光滑 | `src/ppmd.py`、`src/spline.py` |
| NN-PPMD | `src/nn_ppmd.py` |
| KAN-PPMD | `src/kan_ppmd.py` |
| POD+GPR | `src/pod_gpr.py` |


## 超参数


- `lift`：KRR 提升的核次数 d（`degree`）和正则化参数 λ_K（`alpha`），u、v 共用。
- PPMD 的 `mapping`：转移 KRR 的超参数候选集合（`transition_grid`；`coarse` 为核次数 {1, 2, 3} × 正则化参数 {10⁻⁶, 10⁻³, 1, 10³} × 常数项 {1, 10}，共 24 组，`fine` 把正则化参数扩展为 {10⁻⁶, 10⁻⁵, 10⁻⁴, 10⁻³, 10⁻², 10⁻¹, 1, 10, 100, 10³}，共 60 组）、递归增广的数量、样条拟合中生成坐标的权重。
- NN-PPMD 的 `linear_network`和 `residual_network`：隐藏层宽度、激活函数、学习率、权重衰减、目标缩放、训练轮数；`training` 表示 u、v 的两个网络分别训练或放在一起同时训练。
- KAN-PPMD 的 `network`：隐藏层宽度、样条网格区间数 G、学习率、权重衰减、目标缩放、训练轮数。
- POD+GPR 的核参数在训练时按训练集对数边际似然最大确定。


