---
type: source
aliases:
  - "Ada-Tracker: Soft Tissue Tracking via Inter-Frame and Adaptive-Template Matching"
  - Ada-Tracker
  - Guo 2024 (Ada-Tracker)
  - Adaptive-template soft tissue tracking
domains: [Surgery Robotics]
source_path: "[[Notes_Ada-Tracker - Soft Tissue Tracking via Inter-Frame and Adaptive-Template Matching]]"
authors: Jiaxin Guo, Jiangliu Wang, Zhaoshuo Li, Tongyu Jia, Qi Dou, Yun-Hui Liu
venue: ICRA 2024 (arXiv:2403.06479v2; neither the arXiv page nor the PDF body states the conference)
date: 2024-03 (v1, to be verified; v2 is 2024-05-24)
tags: [soft-tissue-tracking, optical-flow, raft, self-supervised, surgt, endoscopy, crcd-camera-motion]
updated: 2026-11-29
---
## TL;DR

Endoscopic soft tissue bounding-box tracking: general-purpose VOT trackers rely on appearance and generalize poorly on tissue that has sparse texture and deforms continuously. Guo et al. ([[Chinese University of Hong Kong|CUHK]], including Zhaoshuo Li of [[Johns Hopkins University|JHU]]) switch to **patch-level optical flow** and chain two naive ways of using it into a coarse-to-fine pipeline: **inter-frame matching** (RAFT + confidence map + forward-backward consistency occlusion map) gives a coarse ROI; then the first-frame template undergoes **scale-invariant warping** according to the accumulated flow and is fused with previous-frame features according to confidence / occlusion, becoming an **adaptive template**, and an anchor-based GRU that outputs only the displacements of two corner points refines the box. The whole method is [[Self-Supervised Learning|self-supervised]]. All six summary metrics on the SurgT test set (Rob2D 0.894, EAO 0.591, etc.) are the best in the table.

## Key contributions / claims

- **Inter-frame matching drifts, template matching mismatches** ("odometry vs. relocalization"): in the validation-set ablation, EAO is 0.088 with inter-frame only, 0.164 with template only, 0.279 with template + adaptation, and 0.318 with everything enabled; the inter-frame coarse ROI contributes greatly to refinement accuracy (Acc2D 0.639 → 0.845).
- **Scale-invariant warping** strips the global scaling and translation out of the accumulated flow and keeps only the shape deformation, so that the template stays in a fixed-scale reference — on this basis the authors can determine the box size from monocular input alone (in contrast, Jmees requires stereo disparity + an instrument segmentation network).
- **Four self-supervised loss terms**: cycle consistency (GIoU + L1 + template reconstruction) + augmented pseudo-labels + occlusion-aware photometric + smoothness.
- ⚠️ The advantage over the challenge winner Jmees is mostly 0.01–0.03 (Err2D 5.2 vs 5.3, with an even larger standard deviation), with no significance test; the text claims that "all metrics" are better case by case, but several entries in Table II/III are not the best. Correlation filters such as CSRT remain very strong.
- ⚠️ Inference speed, occlusion threshold β, fusion coefficient α, and the number of GRU iterations are all unreported; $\mathrm{var}(\cdot)$ in the $G_t$ equation is undefined; $G_t$ itself is an accumulation of inter-frame flow, and whether it is corrected by the second stage is not stated.
- ⚠️ The output is an axis-aligned box, which cannot represent rotation or non-rigid shape; the 3D metrics are computed from SurgT's stereo calibration.

## Related links

- Entities: [[Chinese University of Hong Kong]] · [[Johns Hopkins University]] · [[Hamlyn Centre]] (the Hamlyn dataset, one of the SurgT data sources) · [[dVRK (da Vinci Research Kit)]] · [[Jiaxin Guo]]
- Concepts: [[Self-Supervised Learning]] · [[SLAM]] (isomorphic to the "chain + anchor" approach to drift resistance) · optical flow (RAFT) · forward-backward consistency occlusion detection (UnFlow) · visual object tracking (VOT) · SurgT benchmark

## Related sources

- [[Free-SurGS - SfM-Free 3D Gaussian Splatting for Surgical Scene Reconstruction]] — same first author, carries RAFT optical flow + consistency filtering over to 3DGS pose estimation
- [[UC-NeRF - Uncertainty-aware Conditional Neural Radiance Fields from Endoscopic Sparse Views]] — a paper from the same Guo / Dou / Liu group, turning to 3D reconstruction
- [[Endo3R - Unified Online Reconstruction from Dynamic Monocular Endoscopic Video|Endo3R]]— a follow-up in which the same author moves from 2D tracking to online 3D reconstruction; the note suggests asking whether its collapse on long sequences is related to the lack of anchor-based correction
- [[EndoWave - Rational-Wavelet 4D Gaussian Splatting for Endoscopic Reconstruction|EndoWave]] · [[Scale-aware Monocular Reconstruction via Robot Kinematics and Visual Data in Neural Radiance Fields|Scale-aware NeRF (KV-EndoNeRF)]] · [[SurgSigma - A Spectrum of Large-Scale Multimodal Data and Foundation Models for Surgical Intelligence|SurgΣ]]— papers by Jiaxin Guo from the same batch

> For details see the original: `source_path`. Local PDF [[Ada-Tracker - Soft Tissue Tracking via Inter-Frame and Adaptive-Template Matching.pdf]]. This card only synthesizes and cross-references; it does not copy the full text.
