---
type: source
domains: [Surgery Robotics]
source_path: "[[Notes_SurgWorld - Learning Surgical Representations Beyond Observation via Latent Prediction]]"
url: https://arxiv.org/abs/2611.11140
authors: Jingkun Yue, Pengxiang Wang, Siqi Zhang, Zinan Jia, Yiyao Zhang, Huihuan Xu, Yichang Hao, Xiaohong Liu, Zongbo Han, Guangyu Wang
venue: arXiv 2611.11140v1 (12 pages; IEEE Transactions template, submitted to IEEE)
date: 2026-11-08
tags: [surgical-foundation-model, self-supervised, jepa, v-jepa-2, latent-prediction, dinov3, bupt]
updated: 2026-11-20
aliases: [SurgWorld (BUPT), SurgWorld (latent prediction), OSDM, Out-of-Sight Dynamics Modeling]
---
> In-depth notes: [[Notes_SurgWorld - Learning Surgical Representations Beyond Observation via Latent Prediction]] · PDF: [[SurgWorld - Learning Surgical Representations Beyond Observation via Latent Prediction.pdf]]

> ⚠️ **Name collision**: this paper (Beijing University of Posts and Telecommunications) is **not** [[Cosmos-H-Surgical]]. An early version of the latter was also called "SurgWorld", and the "SurgWorld" in [[Predictive Latent Models for Deformable Surgical Scene Dynamics (Source Card)]] refers to the latter. This card deliberately does not take the bare name `SurgWorld` as an alias.

## TL;DR

**Surgical video representation pretraining** from Guangyu Wang's group at BUPT, built on a [[V-JEPA 2]] backbone; although its name says "world", it is not an action-conditioned world model. There are two changes: **OSDM** treats the normalized spatiotemporal displacement between two cropped clips as a "pseudo-action" and adds it directly to the coordinates of the mask tokens (3D [[RoPE (Rotary Position Embedding)|RoPE]]), so that the predictor predicts latent representations outside the context grid; **GVS** uses a frozen DINOv3 to distill only the pairwise patch similarity matrix. A ViT-L is trained from scratch on just 348 h (1 fps) of video from 9 public datasets; with a frozen backbone + probe, it ranks first on all 17 benchmarks ([[Cholec80]] phase Acc 89.42, [[CholecT50]] $AP_{ivt}$ 44.32, CholecSeg8k Dice 80.36).

## Key contributions / claims

- **"Out of sight" means outside the crop box**, but still within the recorded endoscopic frame; the "action" is the translation and temporal offset of the observation window, not camera motion or instrument kinematics. By default, context and target overlap in time by at least 50% (Stage 1) / 75% (Stage 2) during training.
- **The ablation starts from a point stronger than the external baselines**: V-JEPA 2 retrained on the same corpus already surpasses all external baselines in Table II on Cholec80 (Acc 85.98); the method in this paper adds a further 3.44 on top of it. By Acc, however, the retrained baseline is below the strongest external baseline on the other 6 workflow datasets. On CholecSeg8k, OSDM brings +11.50 Dice, and adding GVS afterwards brings only +2.21 (only this one order of addition was tested).
- **On polyp segmentation it is only 0.1–1.7 points above its own teacher, DINOv3**; the only clear gap is on CholecSeg8k, which shares its source with Cholec80.
- ⚠️ (Note author) The "future prediction" experiment performs phase classification with the predicted representations, with no "the phase did not change anyway" control and no pixel-level or geometric evaluation of future prediction, so what it demonstrates is semantic preservation, not dynamics prediction. The main text mistakenly writes the +4.26 over DINOv3 **ViT-L** on Cholec80 as being over ViT-H; $\lambda_{\text{GVS}}$ was selected on downstream benchmarks and no variance over multiple runs is reported; neither code nor weights have been released.
- The only robotic surgery in the pretraining corpus is PSI-AVA (8 videos, about 6%), while two gastric bypass datasets make up about 62%.

## Related entities and concepts

- Entities: [[V-JEPA 2]] · [[Cholec80]] · [[CholecT50]] · [[PitVis]]
- Concepts: [[JEPA (Joint Embedding Predictive Architecture)|JEPA]] · [[Self-Supervised Learning]] · [[Surgical Foundation Models]] · [[Representation Learning]] · [[RoPE (Rotary Position Embedding)|RoPE]] · [[Teacher-Student Distillation]] · [[Representation Collapse]] · [[Surgical Phase Recognition]] · [[Surgical Action Triplet]] · [[World Model]]

## Related sources

- [[InnerLogic-Surg]]: another route from the same month, which continues pretraining DINOv3 (2,900 h) at the image level; SurgWorld is a video-level JEPA trained from scratch (348 h) and uses DINOv3 only as the GVS teacher.
- [[Cosmos-H-Surgical]] · [[SurgTransfer - Multi-Step Latent Action Modeling for Action Transfer|SurgTransfer]]: surgical world models that actually generate pixels. SurgWorld's "action" is specified by humans and is used only to learn representations; SurgTransfer's "action" is inferred backwards from video and is used for generation.

> For details, see the original: `source_path`. This card only provides synthesis and cross-references and does not reproduce the full text.
