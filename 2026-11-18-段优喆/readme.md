日期：2026-11-18

汇报人：BM-AI-Lab 段优喆


Title：Joint Adaptation of Uni-Modal Foundation Models for Multi-Modal Alzheimer's Disease Diagnosis
- 发表情况：ICLR 2026
- 收录情况：ICLR 2026 Conference Paper
- 作者：Wentao Gu, Yuquan Li, Xinyang Jiang, Zilong Wang, Dongsheng Li, Zehui Li, Zijian Dong, Cairong Zhao（同济大学、微软亚洲研究院、新加坡国立大学）

### 摘要
Alzheimer's Disease (AD) is a progressive neurodegenerative disorder and a leading cause of dementia worldwide. Accurate diagnosis requires integrating diverse patient data modalities. With the rapid advancement of foundation models in neurobiology and medicine, integrating foundation models from various modalities has emerged as a promising yet underexplored direction for multi-modal AD diagnosis. A central challenge is enabling effective interaction among these models without disrupting the robust, modality-specific representations learned from large-scale pretraining. To address this, we propose a novel multi-modal framework for AD diagnosis that enables joint interaction among uni-modal foundation models through modality-anchored interaction. In this framework, one modality and its corresponding foundation model are designated as an anchor, while the remaining modalities serve as auxiliary sources of complementary information. To preserve the pre-trained representation space of the anchor model, we propose modality-aware Q-formers that selectively map auxiliary modality features into the anchor model's feature space, enabling the anchor model to jointly process its own features together with the seamlessly integrated auxiliary features. We evaluate our method on AD diagnosis and progression prediction across four modalities: sMRI, fMRI, clinical records, and genetic data. Our framework consistently outperforms prior methods in two modality settings, and further demonstrates strong generalization to external datasets and other neurodegenerative diseases such as Parkinson's disease.


### 链接
- 论文（PDF）：https://proceedings.iclr.cc/paper_files/paper/2026/file/186094ef879dcbd5ef6879782916c309-Paper-Conference.pdf
- OpenReview页面：https://openreview.net/forum?id=gPTjQxC74G
- 代码：暂未公开官方仓库
- 数据集：ADNI / OASIS-3 / PPMI（包含 sMRI, fMRI, Clinical Records, Genetic Data 四种模态）

## 讨论记录

1. 模态锚定交互：轮流将单模态作为锚点，配合 LoRA 与轻量级 Q-Former，在保留预训练特征空间的同时实现深度跨模态交互。
2. 双层 Query 与缺失掩码机制：通过单模态与跨模态 Query 提取并融合特征；针对模态缺失场景，仅需将对应 Query 置零并加 Mask 即可无缝兼容。
3. 结构化数据转文本（Tabular-to-Text）：将临床量表、人口学及基因信息序列化为文本输入大模型（LLaMA-2），高效提取高层语义。
4. 对帕金森研究的启发：文中的 PPMI 验证及易感基因处理可直接复用于帕金森病多模态建模，后续可结合因果推断或强化学习深化进展预测。