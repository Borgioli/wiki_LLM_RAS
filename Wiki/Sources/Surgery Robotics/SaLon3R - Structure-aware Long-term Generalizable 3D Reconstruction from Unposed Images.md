---
type: source
aliases:
  - "SaLon3R: Structure-aware Long-term Generalizable 3D Reconstruction from Unposed Images"
  - SaLon3R
  - Guo 2026 (SaLon3R)
  - Structure-aware long-sequence pose-free generalizable 3D reconstruction
domains: [Surgery Robotics]
source_path: "[[Notes_SaLon3R - Structure-aware Long-term Generalizable 3D Reconstruction from Unposed Images]]"
authors: Jiaxin Guo, Tongfan Guan, Wenzhen Dong, Wenzhao Zheng, Wenting Wang, Yue Wang, Yeung Yam, Yun-Hui Liu (corresponding author)
venue: IJCV 2026 (according to the author's homepage; arXiv:2510.15072v1 preprint)
date: 2025-10-16
tags: [3d-reconstruction, gaussian-splatting, generalizable-3dgs, pose-free, online-reconstruction, cut3r, long-sequence, crcd-camera-motion]
updated: 2026-11-30
---
## TL;DR

The **general-scene version** of [[Endo3R - Unified Online Reconstruction from Dynamic Monocular Endoscopic Video|Endo3R]], by [[Jiaxin Guo]] (Yun-Hui Liu's group at [[Chinese University of Hong Kong|CUHK]], in collaboration with [[UC Berkeley]] / Zhejiang University): trainable Gaussian / saliency heads are added on top of a **frozen CUT3R**, outputting 3DGS online, frame by frame. Per-pixel Gaussians are fused per voxel into anchors by saliency weighting (Eq. 4), Point Transformer V3 corrects cross-frame inconsistencies in 3D, and anchors are then adaptively grown / pruned according to saliency. Training uses only rendering losses and requires no ground-truth pose or depth. On ScanNet with 50 views, Abs Rel is 0.068 at about 10 FPS (NoPoSplat: 1.716, 0.91 FPS).

## Key Contributions / Claims

- **Changes the counting unit from "pixels × frames" to "3D voxels"**: the number of Gaussians grows more slowly as views are added, and FPS does not drop with the number of views; what it addresses is the **output-side redundancy and cross-view inconsistency** of feed-forward 3DGS.
- **Ablation**: plain quantization hurts image quality, saliency recovers only part of the loss, and PTv3 refinement contributes the most; the growth mechanism worsens depth, which is compensated by a depth smoothness loss.
- ⚠️ **Poses come entirely from the frozen CUT3R, the map is not fed back into the backbone, and there is no pose evaluation anywhere in the paper**; the authors acknowledge in Appendix A.4 that long sequences drift, and suggest keyframes / frame skipping + BA. So by itself it **cannot fix** Endo3R's collapse at around 280–410 frames on CRCD.
- ⚠️ The "nearly 90% redundancy removal" in Fig. 1 does not match Table 2 (4981K inside the figure, 9830K in the caption, 3042K for this method in the main table), so the "50%–90%" in the abstract should be read as a range; Table 4 and Table 6 report inconsistent numbers for the same setting; Eq. 4 averages the voxel centers $v_i$ rather than the points $x_i$ (possibly a typo; the code has not been released, "Code Soon" as of 2026-11-30).
- ⚠️ The large lead in depth metrics comes largely from the CUT3R geometric prior (the note author's speculation; CUT3R's training set includes ScanNet / ScanNet++, so ScanNet++ is not zero-shot for the backbone). Handles static scenes only.
- **Relation to this project**: in general scenes, the same author abandoned Endo3R's growable memory + PnP in favor of CUT3R's fixed state + pose head, which points in the same direction as this project's observation that "SurgCUT3R does not collapse, Endo3R does", but it is not causal evidence. Realistic usage: take poses from kinematics and use it only as an online scene representation (the note author's speculation).

## Related

- Entities: [[Chinese University of Hong Kong]] · [[UC Berkeley]] · [[Jiaxin Guo]] · [[CRCD Dataset]]
- Concepts: [[4D Gaussian Splatting|3D Gaussian Splatting]] · [[Geometric Foundation Model (GFM)]] · [[Point Cloud]] · [[SLAM]] · [[Differentiable Rendering]] · CUT3R / FreeSplat / NoPoSplat / Scaffold-GS / PTv3 (no page)

## Related sources

- [[Endo3R - Unified Online Reconstruction from Dynamic Monocular Endoscopic Video]] — the surgical version by the same author; this paper replaces its Spann3R-style memory + PnP poses with CUT3R state + pose head
- [[SurgCUT3R - Surgical Scene-Aware Continuous Understanding of Temporal 3D Representation|SurgCUT3R]] — a surgical version also built on CUT3R (Hamlyn), which fine-tunes the backbone itself; currently the best learned pose baseline on CRCD
- [[MonST3R - A Simple Approach for Estimating Geometry in the Presence of Motion|MonST3R]] — a per-video optimization version for dynamic scenes in the DUSt3R lineage
- [[Free-SurGS - SfM-Free 3D Gaussian Splatting for Surgical Scene Reconstruction]] · [[UC-NeRF - Uncertainty-aware Conditional Neural Radiance Fields from Endoscopic Sparse Views]] — earlier work by the same author, both cited in this paper
- [[EndoWave - Rational-Wavelet 4D Gaussian Splatting for Endoscopic Reconstruction]] — same batch, 4DGS for surgical scenes (known poses), covering the dynamics modeling side that this paper lacks

> For details, see the original: `source_path`. Local PDF [[SaLon3R - Structure-aware Long-term Generalizable 3D Reconstruction from Unposed Images.pdf]]. This card only synthesizes and cross-references; it does not reproduce the full text.
