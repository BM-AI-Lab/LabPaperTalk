# DAGMA 论文阅读汇报

**日期**　2026-10-08  
**汇报人**　白智勇

**Title**　DAGMA: Learning DAGs via M-matrices and a Log-Determinant Acyclicity Characterization  
**中文题目**　DAGMA：基于 M-矩阵与对数行列式无环表征的有向无环图学习

- **发布时间**　2022-09-30（arXiv 预印本），2022 年 11 月（NeurIPS 论文集）
- **收录情况**　36th Conference on Neural Information Processing Systems（NeurIPS 2022），pp. 8226–8239
- **作者**　Kevin Bello、Bryon Aragam、Pradeep Ravikumar
- **作者单位**　Carnegie Mellon University、University of Chicago

### 摘要

从观测数据中学习有向无环图（DAG）通常需要处理组合性的无环约束。NOTEARS 等连续优化方法使用矩阵指数或矩阵多项式构造光滑无环函数，使图结构能够通过梯度方法学习，但这些函数在长环检测、梯度性质和计算开销方面仍存在局限。DAGMA提出一种基于 M-矩阵和对数行列式的新型无环表征：

\[
h_{\mathrm{ldet}}^{s}(W)
=
-\log\det\left(sI-W\circ W\right)+d\log s,
\]

其中，\(W\in\mathbb{R}^{d\times d}\) 为加权邻接矩阵，\(W\circ W\) 表示Hadamard逐元素平方，\(s>0\) 控制函数定义域。当 \(h_{\mathrm{ldet}}^{s}(W)=0\) 时，\(W\) 对应一个DAG。与基于矩阵指数和矩阵幂的无环函数相比，该表征对较长有向环具有更明显的响应，并具有更有利的梯度和计算效率。

DAGMA没有继续使用常见的增广拉格朗日方法，而是采用类似障碍法中心路径的优化过程。在中心路径的每个阶段，模型求解由数据拟合项、稀疏惩罚和log-det无环正则共同构成的无约束问题，并逐步减小无环正则系数，使解沿中心路径靠近DAG集合。论文在线性结构方程模型和非线性结构方程模型上进行了实验。结果表明，DAGMA能够在多个合成数据设置中取得较低的结构汉明距离，并在计算速度上优于部分连续DAG学习基线。

[论文原文](https://proceedings.neurips.cc/paper_files/paper/2022/file/340a33b09d8a5613aa5c785be612d628-Paper-Conference.pdf)

### 核心方法

1. **加权邻接矩阵建模**：使用矩阵 \(W\) 表示变量间的有向关系，元素 \(W_{ij}\) 表示变量 \(i\) 指向变量 \(j\) 的边权。
2. **数据拟合**：在线性SEM中，通过 \(XW\) 重建观测矩阵 \(X\)，并以重建残差构造最小二乘损失。
3. **稀疏学习**：使用 \(L_1\) 正则化压缩不必要的边，使最终图保持稀疏。
4. **log-det无环表征**：利用 \(-\log\det(sI-W\circ W)+d\log s\) 检测并抑制有向环。
5. **中心路径优化**：逐阶段减小无环正则系数，并通过梯度优化更新 \(W\)，最终对权重矩阵进行阈值化，得到估计DAG。

### 主要贡献

- 提出基于M-矩阵和log-det函数的精确、光滑无环表征。
- 分析log-det无环函数与已有矩阵指数、多项式无环函数之间的关系。
- 说明该函数在长环检测、梯度行为和实际运行时间方面的优势。
- 提出基于中心路径的DAGMA优化方法，避免使用增广拉格朗日外循环。
- 在线性与非线性SEM上验证方法的结构恢复能力和计算效率。

### 链接

- **论文**　[NeurIPS 2022 正式版](https://proceedings.neurips.cc/paper_files/paper/2022/hash/340a33b09d8a5613aa5c785be612d628-Abstract-Conference.html) · [PDF](https://proceedings.neurips.cc/paper_files/paper/2022/file/340a33b09d8a5613aa5c785be612d628-Paper-Conference.pdf) · [arXiv](https://arxiv.org/abs/2209.08037)
- **代码**　[DAGMA 官方仓库](https://github.com/kevinsbello/dagma)
- **会议**　[NeurIPS 2022 论文页面](https://proceedings.neurips.cc/paper_files/paper/2022/hash/340a33b09d8a5613aa5c785be612d628-Abstract-Conference.html)
- **相关方法**　[NOTEARS](https://arxiv.org/abs/1803.01422) · [GOLEM](https://arxiv.org/abs/2006.10201)

## 讨论记录

以下为拟讨论要点。

1. 比较DAGMA的log-det无环表征与NOTEARS矩阵指数表征，重点分析两者对长环的响应、梯度变化、计算复杂度和实际运行时间，而不只比较最终F1或SHD。
2. 讨论DAGMA在小样本医学数据中的局限。原始DAGMA对所有候选边使用统一稀疏惩罚，没有显式区分不同边的有限样本估计不确定性，弱真边可能在优化或阈值化阶段被删除。
3. 将DAGMA作为SURE-DAG的初始结构学习器。首先获得初始权重矩阵和支持集，再通过岭回归标准误构造边级不确定性权重，对稳定边减弱收缩，对不可靠边增强惩罚。
4. 对支持集外候选边进行验证式扩展。新增边只有在留出数据或交叉拟合数据上降低目标因子的预测残差，并且加入后不产生有向环时才被接受。
5. 在相同输入矩阵、随机种子、边阈值和计算预算下，对比DAGMA与SURE-DAG的有向F1、Precision、Recall、SHD、结构稳定性和运行时间，检验改进究竟来自不确定性加权、支持集保护还是验证式扩展。
6. 对真实帕金森病数据保持保守解释。模型输出应称为候选有向结构或条件依赖结构；知识图谱和医学文献只用于最终候选边的事后证据解释，不能替代干预数据或临床因果验证。
