日期：2026-10-23
汇报人：BM-AI-Lab 周彤

Title：Slim UNETRV2: 3D Image Segmentation for Resource-Limited Medical Portable Devices
- 收录情况：IEEE TRANSACTIONS ON MEDICAL IMAGING  2026
- 作者：Yan Pang , Jiaming Liang , Junming Yan, Ying Hu , Hao Chen , Senior Member, IEEE,and Qiong Wang

### 摘要
Medical portable devices are increasingly requiring high accuracy, speed, and low inference jitter to meet the urgent demands of healthcare. Modern hybrid attention-based segmentation frameworks enhance seg- mentation accuracy but add complexity that can slow operational speed, complicating practical deployment in resource-limited settings. We propose Slim UNETRV2, a simplified framework that utilizes only basic convo- lutional operations in both the encoder and decoder, thereby reducing execution time and inference jitter. The Slim UNETRV2 block, placed in skip connections at each hierarchical stage, aggregates extracted representations and improves global processing. Experiments demon- strate that Slim UNETRV2 outperforms state-of-the-art models in terms of accuracy, speed, and inference jitter for resource-constrained medical devices. Notably, Slim UNETRV2 achieves 93.89% dice accuracy and 2.90 mm HD95 on BraTS 2021, being 16.7 times faster with only 0.225 ms of inference jitter compared to SegMamba. Code: https://github.com/deepang-ai/Slim-UNETRV2https:// github.com/deepang-ai/Slim-UNETRV2.


### 链接
- 论文：https://ieeexplore.ieee.org/document/11138028
- 代码：https://github.com/deepang-ai/Slim-UNETRV2
- 数据集：BraTS 2021

## 讨论记录
1.轻量化要敢于做减法：论文没有堆注意力或复杂算子，编码器/解码器只用基础卷积，从根源上压低执行时间和推理抖动。
2.改进要放在关键位置，而非推翻主干：Slim UNETRV2 模块只插在每个阶段的跳跃连接处，做特征聚合与全局增强，不改 UNet 主体结构。这种“即插即用、低成本增强”的思路，对在现有骨干上做改进很有参考价值。