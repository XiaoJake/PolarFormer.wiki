https://mp.weixin.qq.com/s?__biz=MjM5ODExNDA2MA==&mid=2449947715&idx=1&sn=342529048fa9a38b997e6fef1a8e77d0&chksm=b13c3a20864bb336eb09c0017c268cc6a43516eac02b5e2c7fa2b259ba6f6863a5ef574247fb&mpshare=1&scene=1&srcid=0722UbZdtTEmbKNUnubozFCl&sharer_sharetime=1658458972039&sharer_shareid=27659cfc69b2d1e23cce8713b78021ba&version=4.0.8.6027&platform=win#rd

自动驾驶中的3D目标检测旨在推理3D世界中感兴趣目标的“what”和“where”。现有的3D目标检测方法遵循以往2D目标检测的传统思路，通常采用垂直轴的标准笛卡尔坐标系。然而，这不符合自车透视几何性质，因为每个车载摄像机，都以径向（非垂直）轴成像几何楔形（wedge）内参，去感知世界。因此，本文提倡利用极坐标系，并提出一种极transformer（PolarFormer），以多摄像机2D图像作为输入，用于BEV空间更精确3D目标检测。
具体来说，设计一种不受输入结构形状限制、基于交叉注意的极检测头（Polar detection head），用于处理不规则的极网格（Polar grids）。为了解决沿极距离维度（Polar's distance dimension）的无约束目标尺度变化，进一步引入一种多尺度极表征（Polar representation）学习策略。通过几何约束下序列到序列（seq-to-seq）的方式，该模型从相应图像观测的光栅化最佳利用极表征。在nuScenes数据集上的全面实验表明，PolarFormer显著优于最先进的3D目标检测方案，并且在BEV语义分割任务上具有竞争力。

3D目标检测是在无约束的真实场景中实现自主驾驶的一种能力，旨在预测3D世界中感兴趣的单目标位置、尺寸和方向。尽管有良好的成本优势，但基于多摄像机的3D目标检测仍然有特别大的挑战性。为了获得3D表示，通常利用密集深度估计，但不仅计算成本高，而且容易出错。
为了绕过深度估计，最近的方法利用基于查询（query）的2D检测，学习一组稀疏和虚拟嵌入，用于多摄像机3D目标检测，但无法有效建模目标之间的几何结构。通常，在2D或3D空间中采用垂直轴的经典笛卡尔坐标系。这在很大程度上受到所用卷积模型的限制。
