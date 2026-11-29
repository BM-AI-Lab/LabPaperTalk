# ISFuse 论文阅读汇报

**日期**　2026-9-30
**汇报人**　BM-AI-Lab 唐苒轩

**Title**　Multi-Modal Image Fusion via Intervention-Stable Feature Learning  
**中文题目**　基于干预稳定特征学习的多模态图像融合

- **发布时间**　2026-03-24（arXiv 预印本），2026 年 6 月（CVPR 论文集）
- **收录情况**　IEEE/CVF Conference on Computer Vision and Pattern Recognition（CVPR 2026），pp. 33827–33837
- **作者**　Xue Wang、Zheng Guan、Wenhua Qian、Chengchao Wang、Runzhuo Ma
- **作者单位**　云南大学信息学院、南阳师范学院人工智能学院、香港理工大学电机及电子工程学系

### 摘要

Multimodal image fusion models can learn dataset-specific correlations that become unreliable when imaging conditions change. ISFuse uses three structured training interventions to probe what each modality contributes. Complementary masking hides different regions in the two inputs to test whether either can compensate for missing information in the other. Random masking hides the same regions in both inputs to test which features remain informative when observations are incomplete. Modality dropout removes one input to assess its unique contribution. The Causal Feature Integrator (CFI) uses adaptive gating to emphasize features that remain informative across these interventions. Across the reported baselines, ISFuse achieved the highest mAP (0.821) for object detection on M3FD and the highest mIoU (0.747) for semantic segmentation on MSRS. The authors also evaluated the infrared–visible model on Harvard medical images without fine-tuning. [论文原文](https://arxiv.org/pdf/2603.23272)

### 链接

- **论文**　[CVPR 2026 正式版](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Multi-Modal_Image_Fusion_via_Intervention-Stable_Feature_Learning_CVPR_2026_paper.html) · [arXiv 预印本](https://arxiv.org/abs/2603.23272)
- **代码**　[ISFuse 作者仓库](https://github.com/wang-x-1997/Multi-Modal-Image-Fusion-via-Intervention-Stable-Feature-Learning)
- **数据集**　[TNO](https://figshare.com/articles/dataset/TNO_Image_Fusion_Dataset/1008029) · [MSRS](https://github.com/Linfeng-Tang/MSRS) · [M3FD](https://github.com/JinyuanLiu-CV/TarDAL#m3fd-dataset) · [Harvard Whole Brain Atlas](https://www.med.harvard.edu/aanlib/)

## 讨论记录

以下为拟讨论要点。

1. 在相同训练预算下，对照普通随机遮挡与论文提出的三种干预，比较它们在模态缺失、局部遮挡和成像条件变化时的表现，检验哪些干预真正改善了融合稳定性。
2. 探索将 CFI 和模态丢弃引入帕金森病的 MRI 与 PET 多模态研究。可用单模态模型和简单特征拼接作为基线，分别评估模态齐全和 PET 缺失时的下游任务表现。
