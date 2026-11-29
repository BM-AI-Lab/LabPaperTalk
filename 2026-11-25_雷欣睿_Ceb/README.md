日期：2026-11-25

汇报人：雷欣睿


## Cell Instance Segmentation: The Devil Is in the Boundaries
- 发布时间：2025-10-14
- 收录情况：IEEE TMI 2026
- 作者单位：University of Notre Dame, USA
           Leibniz Institute for Analytical Sciences (ISAS), Germany
           University of Louisiana at Lafayette, USA


### 摘要
State-of-the-art (SOTA) methods for cell in-stance segmentation are based on deep learning (DL)semantic segmentation approaches, focusing on distin-guishing foreground pixels from background pixels. In or-der to identify cell instances from foreground pixels (e.g.,pixel clustering), most methods decompose instance in-formation into pixel-wise objectives, such as distances to foreground-background boundaries (distance maps), heat gradients with the center point as heat source (heat dif-fusion maps), and distances from the center point to foreground-background boundaries with fxed angles (star-shaped polygons). However, pixel-wise objectives may lose signifcant geometric properties of the cell instances, such as shape, curvature, and convexity, which require a collec-tion of pixels to represent. To address this challenge, we present a novel pixel clustering method, called Ceb (for Cell boundaries), to leverage cell boundary features and labels to divide foreground pixels into cell instances. Starting with probability maps generated from semantic segmen-tation, Ceb frst extracts potential foreground-foreground boundaries (i.e., boundary candidates) with a revised Watershed algorithm. For each boundary candidate, a boundary feature representation (called boundary signa-ture) is constructed by sampling pixels from the current foreground-foreground boundary as well as the neighbor-ing background-foreground boundaries. Next, a lightweight boundary classifer is used to predict its binary boundary label based on the corresponding boundary signature. Fi-nally, cell instances are obtained by dividing or merging neighboring regions based on the predicted boundary la-bels. Extensive experiments on six datasets demonstrate that Ceb outperforms existing pixel clustering methods on semantic segmentation probability maps. Moreover,Ceb achieves highly competitive performance compared to state-of-the-art cell instance segmentation methods. The code is available at: https://github.com/pxliang/Ceb.


### 链接
- 论文：https://ieeexplore.ieee.org/abstract/document/11202494
- 代码：https://github.com/pxliang/Ceb
- 数据集：https://celltrackingchallenge.net/datasets/
         https://data.broadinstitute.org/bbbc/BBBC039/
         https://datasets.deepcell.org/


## 讨论记录

