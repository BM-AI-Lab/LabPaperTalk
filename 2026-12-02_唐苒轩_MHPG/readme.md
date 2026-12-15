# MHPG 论文阅读汇报

**日期**　2026-12-15  
**汇报人**　BM-AI-Lab 唐苒轩

**Title**　A multi-modal hybrid phenotype-aware graph framework for neuropsychiatric disorder diagnosis  
**中文题目**　用于神经精神疾病诊断的多模态混合表型感知图框架

- **发布时间**　2026-03-06（在线发表），2026 年 7 月（期刊卷期）
- **收录情况**　Expert Systems With Applications，Vol. 318，Article 131952（DOI: `10.1016/j.eswa.2026.131952`）
- **作者**　Shen Wu（吴申）、Chun Liu（刘春）、Weilun Wu（吴伟伦）、Zhengwang Xia（夏正旺）、Zhuqing Jiao（焦竹青）
- **作者单位**　常州大学计算机与人工智能学院、常州大学安全科学与工程学院、常州工学院计算机信息工程学院

### 摘要

Graph neural networks (GNNs) face limitations in fusing neuroimaging and phenotypic data. This stems from coarse modeling and imbalanced feature selection, which inadequately preserve local discriminative details while removing redundancy. To overcome these limitations, we propose a Multi-modal Hybrid Phenotype-aware Graph (MHPG) framework. We designs a multi-level spatio-temporal graph convolution (ST-GCN) architecture to extract functional connectivity features, and then introduces a Global-Local Feature Pruning (GLFP) strategy to filter critical nodes and generate individual node features. MHPG synergistically integrates neuroimaging data and phenotypic data to construct a hybrid phenotype-aware graph wherein nodes denote individual subjects and computes edge weights from imaging-phenotypic similarity. This structure discriminates inter-subject homogeneous and heterogeneous features, which facilitates the classification of neuropsychiatric disorders. Experimental results demonstrated 81.26% accuracy for autism spectrum disorder (ASD) and 78.68% for major depressive disorder (MDD), with identification of discriminative brain regions. This framework provides an effective auxiliary diagnostic tool and biomarker identification mechanism for neuropsychiatric disorders.

### 链接

- **论文**　[ScienceDirect 正式版](https://www.sciencedirect.com/science/article/pii/S0957417426008638) · [DOI: 10.1016/j.eswa.2026.131952](https://doi.org/10.1016/j.eswa.2026.131952)
- **代码**　作者暂未在论文中公开仓库地址（注：论文声明 *Data will be made available on request*）
- **数据集**　[ABIDE](https://fcon_1000.projects.nitrc.org/indi/abide/) · [REST-meta-MDD](https://rfmri.org/REST-meta-MDD)

## 讨论记录

以下为拟讨论要点。

1. **多尺度时空特征与双重剪枝（ST-GCN + GLFP）的协同作用**：在相同实验划分（10 折交叉验证）与训练预算下，对比仅使用单半球/全脑时空卷积以及仅使用全局聚类池化（GFP）或局部显著性剪枝（LFP）的消融变体，检验跨粒度连接矩阵 $A_{\text{cross}}$ 在保留脑网络全局拓扑完整性的同时剔除冗余脑区的实际增益，并评估该方法在更细粒度脑区图谱（如 Schaefer 200/400）上的泛化与计算开销。
2. **混合表型图（同质性与异质性建模）在帕金森病（PD）多模态研究中的迁移**：论文目前仅依赖性别（同性/异性子图）构建异质性边权重且假设所有受试者模态完整；可探索将症状量表评分（如 UPDRS）、病程分期等连续/多维临床表型引入异质性子图构建，并结合缺失模态自适应图构建机制，评估在帕金森病 MRI 与 PET 多模态齐全及部分模态缺失场景下的诊断与生物标志物识别表现。