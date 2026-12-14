---
type: source
aliases:
  - "MonST3R: A Simple Approach for Estimating Geometry in the Presence of Motion"
  - MonST3R
  - Zhang 2025 (MonST3R)
  - Dynamic scene geometry estimation
domains: [Surgery Robotics]
source_path: "[[Notes_MonST3R - A Simple Approach for Estimating Geometry in the Presence of Motion]]"
authors: Junyi Zhang, Charles Herrmann, Junhwa Hur, Varun Jampani, Trevor Darrell, Forrester Cole, Deqing Sun, Ming-Hsuan Yang
venue: ICLR 2025 (arXiv:2410.03825, v1 2024-10-04)
date: 2024-10-04
tags: [dust3r-family, dynamic-scene, camera-pose-estimation, video-depth, global-optimization, optical-flow, crcd-camera-motion]
updated: 2026-11-30
---
## TL;DR

[[UC Berkeley]] / [[Google DeepMind]] bring DUSt3R to **dynamic video**: neither the network nor the loss is changed; the only rule added is that "each pointmap corresponds to one time instant", and with the encoder frozen, the decoder and DPT head are fine-tuned on PointOdyssey / TartanAir / Spring / Waymo. At inference, a video graph is built with a sliding temporal window ($w=9$, stride 2), and global alignment is extended to three terms: alignment + camera trajectory smoothness + optical flow projection on static regions, optimized with Adam for 300 steps. Relative poses are solved from the pointmaps by PnP + RANSAC. Sintel ATE is 0.108, with no need for ground-truth intrinsics.

## Key contributions / claims

- **Dynamics enter the network through the training data, rather than being cut out at the input**: DUSt3R with inputs masked by ground-truth masks is actually worse (Sintel ATE 0.417).
- **Static mask = thresholded difference between the camera-induced flow and the SEA-RAFT optical flow**, which shares its origin with the Sampson filtering of [[Endo3R - Unified Online Reconstruction from Dynamic Monocular Endoscopic Video|Endo3R]], but compares the full 2D displacement. The paper does not give the threshold α; the official code applies per-pair min-max normalization, uses 0.35, and then refines with SAM2, which differs in form from Eq. 3.
- **The pose gains come from the two new losses**: removing the smoothness term raises RPE rot from 0.732° to 1.456°. However, frame-to-frame rotation is not leading (Sintel RPE rot is worse than CasualSAM and ParticleSfM), the TUM / ScanNet evaluation clips are only 90 frames long, and there is no long-sequence evaluation.
- ⚠️ **Per-video optimization is expensive**: for 60 frames, about 30 s of pairwise prediction + about 1 min of optimization; pure feed-forward runs at about 40 FPS but is sensitive to the anchor frame. By linear extrapolation, a full CRCD session is infeasible in both time and GPU memory (speculation of the note author).
- ⚠️ **The two numbers on SCARED are not comparable**: Abs Rel 0.198 / 18.68 FPS in the Endo3R table (the paper does not state whether optimization is included), versus "w/ Opt" 0.098 / ATE 21.774 mm / 0.3 FPS in the [[SurgCUT3R - Surgical Scene-Aware Continuous Understanding of Temporal 3D Representation|SurgCUT3R]] table.
- **Relation to this project**: this project has not yet run MonST3R on CRCD. What is worth borrowing is its **optimization objective** (pose graph optimization with overlapping chunks + smoothness + static optical flow), to replace the hard anchor correction of `fuse_poses` (speculation of the note author).

## Involves

- Entities: [[UC Berkeley]] · [[Google DeepMind]] · [[CRCD Dataset]]
- Concepts: [[Geometric Foundation Model (GFM)]] · [[SLAM]] · [[6-DoF Pose Estimation]] · DUSt3R / SEA-RAFT / Sintel / TUM-dynamics (no page)

## Related sources

- [[Endo3R - Unified Online Reconstruction from Dynamic Monocular Endoscopic Video]] — uses this paper as a depth baseline and ablation comparison; its Sampson dynamic filtering is a close relative of this paper's optical flow mask
- [[SurgCUT3R - Surgical Scene-Aware Continuous Understanding of Temporal 3D Representation]] — reports this paper's "w/ Opt" results on SCARED; takes an online, pose-head approach, in contrast to this paper's per-video optimization
- [[SaLon3R - Structure-aware Long-term Generalizable 3D Reconstruction from Unposed Images]] — an online successor also in the DUSt3R lineage (built on CUT3R)

> For details, see the original text: `source_path`. Local PDF [[MonST3R - A Simple Approach for Estimating Geometry in the Presence of Motion.pdf]]. This card only synthesizes and cross-references; it does not reproduce the full text.
