# PrST-SAM2

Official repository for the paper **PrST-SAM2: Adapting SAM2 for Small
Anatomical Structure Segmentation via Privileged Spatial-to-Temporal
Guidance**.

## Paper

**PrST-SAM2: Adapting SAM2 for Small Anatomical Structure Segmentation
via Privileged Spatial-to-Temporal Guidance. (*Pattern Recognition*,
2026)**

Zhengyan Xu¹, Hong Song¹*, Jinfu Li²*, Yichong Liu¹, Bowen Liu², Yucong
Lin², Deqiang Xiao²˒⁴, Tianyu Fu³, Jingfan Fan², Danni Ai², Xiang Li⁵*,
Jian Yang²*

¹ School of Computer Science and Technology, Beijing Institute of
Technology, Beijing 100081, China.\
² Beijing Key Laboratory for Surgical Navigation Robots with Augmented
Reality, School of Optics and Photonics, Beijing Institute of
Technology, Beijing 100081, China.\
³ School of Medical Science and Engineering, Beijing Institute of
Technology, Beijing 100081, China.\
⁴ Zhengzhou Research Institute, Beijing Institute of Technology,
Zhengzhou 450003, China.\
⁵ Senior Department of Orthopedics, The Fourth Medical Center of PLA
General Hospital, Beijing 100048, China.



**Journal:** *Pattern Recognition*\
**Article number:** 115426\
**DOI:**
[10.1016/j.patcog.2026.115426](https://doi.org/10.1016/j.patcog.2026.115426)

## Abstract

> Small anatomical structure segmentation is essential for surgical
> planning, yet it remains notoriously difficult due to weak boundary
> cues and substantial morphological variation across slices. The
> recently introduced Segment Anything Model 2 (SAM2) has advanced
> volumetric segmentation by exploiting historical information through
> memory-based cross-slice propagation. However, when applied to small
> structures, SAM2 encounters two critical limitations: (i) spatially,
> faint boundaries and rapid shape changes hinder the learning of
> stable, structure-discriminative representations from a single imaging
> modality; and (ii) temporally, the memory interaction mechanism
> propagates representation uncertainty to subsequent slices, resulting
> in progressive error accumulation over the volume. To address these
> issues, we propose PrST-SAM2, a privileged spatial-to-temporal
> guidance framework built upon SAM2. Our approach adapts SAM2 to
> small-structure segmentation by leveraging privileged information to
> improve spatial representation learning and extending the spatial
> guidance to temporal memory interaction. Specifically, the Privileged
> Spatial Contrastive Module (PSCM) constructs spatial priors from an
> auxiliary privileged modality and performs structure-level contrastive
> learning, thereby enhancing the consistency and discriminability of
> target representations. Leveraging these spatially refined
> representations, the Mixture of Memory Experts (MoME) integrates a
> general memory expert for capturing common cross-slice information
> with adaptive experts for structure-dependent memory interaction,
> effectively improving segmentation coherence across slices. Extensive
> experiments on datasets KNEE and BTCV-AMOS demonstrate that PrST-SAM2
> consistently outperforms existing state-of-the-art methods under
> target-modality inference with sparse prompts, confirming the
> effectiveness of privileged spatial-to-temporal guidance for
> small-structure segmentation.

## Framework Overview

![Overall Framework of PrST-SAM2](images/overview.png)

**Overall architecture of PrST-SAM2.** The framework consists of a
target segmentation network with SAM2 as its backbone, a training-only
privileged encoder, a Privileged Spatial Contrastive Module (PSCM), and
a Mixture of Memory Experts (MoME).

