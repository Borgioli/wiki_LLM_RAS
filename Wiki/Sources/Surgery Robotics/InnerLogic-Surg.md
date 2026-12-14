---
type: source
domains: [Surgery Robotics]
source_path: "[[Notes_InnerLogic-Surg - An Open Surgical Foundation Model via Continual Pretraining]]"
url: https://arxiv.org/abs/2611.07883
authors: Kun Yuan, Hao Ding, Yiqing Shen, Gasper Podobnik, Benjamin Killeen, Tito Porras, Axel Krieger, Mathias Unberath
venue: Inner Logic Technical Report v0.1; arXiv 2611.07883v1 (14 pages)
date: 2026-11-05
tags: [surgical-foundation-model, self-supervised, dinov3, continual-pretraining, vit, inner-logic]
updated: 2026-11-20
aliases: [InnerLogic-Surg, InnerLogic Surgical Encoder]
---
> In-depth notes: [[Notes_InnerLogic-Surg - An Open Surgical Foundation Model via Continual Pretraining]] · PDF: [[InnerLogic-Surg - An Open Surgical Foundation Model via Continual Pretraining.pdf]]

## TL;DR

A technical report from Inner Logic, Inc. (the authors include [[Axel Krieger]] and Mathias Unberath, but the only listed affiliation is this company). The approach is to initialize with DINOv3 weights and continue [[Self-Supervised Learning|self-supervised pretraining]] on about 3.6 million surgical image frames, yielding three open-source [[Surgical Foundation Models|surgical vision encoders]] at ViT-S/B/L scale (21 million to 300 million parameters):
- **Training objective**: DINO plus iBOT, with Gram-anchoring added in the second stage;
- **Data source**: 11,965 surgical videos from the web, about 2,900 hours.

Evaluation uses a frozen backbone with a linear head, on 20 tasks in total, covering phase recognition, instrument and anatomy recognition, segmentation, CVS, triplets, and depth. ViT-L beats the 9 baseline configurations on all 20.

## Key Contributions / Claims

- Surgery-domain continual pretraining on top of DINOv3 is stronger than either training a specialized model from scratch or using a general-purpose natural-image model directly, and it transfers across procedure types.
- ⚠️ (note author) Many of ViT-L's leads are only marginal: it is ahead by just 0.3 on EnSg, just 0.4 on MbPh, and depth is 0.317 vs. 0.318. ViT-B beats all baselines on only 11/20 tasks; the video task has only 32 clips (1 clip is about 3.1 points), and video is the only task on which ViT-L regresses relative to its DINOv3 starting point.
- ⚠️ (note author) The AnyUp feature upsampling module that the paper emphasizes is not used in any of the numbers in Table 1.
- ⚠️ (note author) Training and data are both described very sparsely:
  - data filtering, deduplication, licensing, hyperparameters, and compute are all left unstated;
  - "decontamination" gets only one sentence;
  - there is no test of whether natural-image capability was forgotten, and no control for "continued training on natural images with the same compute".
- ⚠️ (note author) The two procedure taxonomies do not match: Fig. 1b has 10 categories (including an "other" of about 75,000 frames), yet the caption says "more than fifteen"; the appendix table has 16 categories, with another 5,180 videos (43.3 %) left unclassified.
- ⚠️ (note author) The ablations (Appendix Fig. 1–2) use a different, lighter linear probe, and the authors themselves say that the absolute values from this protocol cannot be compared with the main table. 3 of the 14 ablation tasks (CATRELDet, DSAD, Cataract101) are not among the 20 in the main table. Relative to the DINOv3 starting point, 10 of the 14 tasks improve by more than 1.5 percentage points.
- The first author of references [3][4] (SurgVLP / PeskaVLP) has the same name as the first author of this paper and is very likely the same person; PeskaVLP is one of the baselines in Table 1 (note author).

## Related Topics

- Entities: [[Axel Krieger]] · [[Cholec80]]
- Concepts: [[Surgical Foundation Models]] · [[Self-Supervised Learning]] · [[Vision Transformer (ViT)]] · [[Continual Learning]] · [[Benchmark Contamination]] · [[Representation Collapse]] · [[Surgical Phase Recognition]]

## Related sources

- The GSViT (General Surgery Vision Transformer) PDF in the same folder: another route to surgical pretraining using video prediction; no source card yet.
- [[SurgWorld - Surgical Representations Beyond Observation via Latent Prediction|SurgWorld (BUPT)]] — another route from the same month: a video-level JEPA trained from scratch (348 h), using DINOv3 only as a GVS teacher; this paper is image-level continual pretraining of DINOv3 (2,900 h)
