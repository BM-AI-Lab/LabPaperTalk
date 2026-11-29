日期：2026-10-21

汇报人：石秀涛


## SHAPE: Structure-aware Hierarchical Unsupervised Domain Adaptation with Plausibility Evaluation for Medical Image Segmentation
- 发布时间：2026-06
- 收录情况：cvpr2027
- 作者单位：School of Software, Northwestern Polytechnical University,
            School of Computer Science and Technology, Harbin Institute of Technology,
            School of Software Engineering, USTC,
            Australian Institute of Health Innovation, Macquarie University,
            Faculty of Applied Science, Macao Polytechnic University,
            School of Computer Software, Tianjin University

### 摘要
Unsupervised Domain Adaptation (UDA) is essential for deploying medical segmentation models across diverse clinical environments. Existing methods are fundamentally limited, suffering from semantically unaware feature alignment that results in poor distributional fidelity and from pseudo-label validation that disregards global anatomical constraints, thus failing to prevent the formation of globally implausible structures. To address these issues, we propose SHAPE (Structure-aware Hierarchical Unsupervised Domain Adaptation with Plausibility Evaluation), a frame work that reframes adaptation towards global anatomical plausibility. Built on a DINOv3 foundation, its Hierarchical Feature Modulation (HFM) module first generates features with both high fidelity and class-awareness. This shifts the core challenge to robustly validating pseudo-labels. To augment conventional pixel-level validation, we introduce Hypergraph Plausibility Estimation (HPE), which leverages hypergraphs to assess the global anatomical plausibility that standard graphs cannot capture. This is complemented by Structural Anomaly Pruning (SAP) to purge remaining artifacts via cross-view stability. SHAPE signif
icantly outperforms prior methods on cardiac and abdominal cross-modality benchmarks, achieving state-of-the-art average Dice scores of 90.08% (MRI→CT) and 78.51% (CT→MRI) on cardiac data, and 87.48% (MRI→CT) and 86.89% (CT→MRI) on abdominal data. 


### 链接
- 论文：https://arxiv.org/abs/2603.21904
- 代码：https://github.com/BioMedIA-repo/SHAPE


## 讨论记录
无监督域适应。