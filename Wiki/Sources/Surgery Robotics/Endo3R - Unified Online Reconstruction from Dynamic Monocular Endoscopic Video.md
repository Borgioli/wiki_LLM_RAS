---
type: source
aliases:
  - "Endo3R: Unified Online Reconstruction from Dynamic Monocular Endoscopic Video"
  - Endo3R
  - Guo 2025 (Endo3R)
  - Unified Online Reconstruction from Monocular Endoscopic Video
domains: [Surgery Robotics]
source_path: "[[Notes_Endo3R - Unified Online Reconstruction from Dynamic Monocular Endoscopic Video]]"
authors: Jiaxin Guo, Wenzhen Dong, Tianyu Huang, Hao Ding, Ziyi Wang, Haomin Kuang, Qi Dou, Yun-hui Liu (corresponding author)
venue: MICCAI 2025 Oral (arXiv:2504.03198v1; PDF v1 does not state the venue, taken from the project page)
date: 2025-04-04
tags: [endoscopic-reconstruction, monocular-depth, camera-pose-estimation, dust3r-family, online-reconstruction, geometric-foundation-model, crcd-camera-motion]
updated: 2026-11-30
---
## TL;DR

[[Chinese University of Hong Kong|CUHK]] (Yun-hui Liu / Qi Dou) uses Spann3R-style attention memory to turn DUSt3R's "two images → two pointmaps" into **frame-by-frame online reconstruction**: for each frame, it regresses a pointmap anchored in the **coordinate frame of the 1st frame** plus confidence, the pose is **solved from the pointmap by PnP** (the network has no pose head), and depth is the z value after transforming back into the current frame. Memory is split into short-term / long-term buffers, and dynamic tokens are removed using the Sampson distance before entering long-term memory; unlabeled videos are trained on with a dynamics-aware flow loss + Video Depth Anything pseudo-depth. SCARED Abs Rel 0.124 (MonST3R 0.198), Hamlyn zero-shot 0.170, about 19 FPS; pose is evaluated only over 5-frame windows (ATE 0.112 mm).

## Key Contributions / Claims

- **Unified feed-forward geometric model** (the [[Geometric Foundation Model (GFM)|GFM]] route): a single forward pass outputs a global pointmap, video depth with consistent relative scale, and intrinsics and extrinsics, with no need for priors or offline optimization; "scale-consistent" refers to relative scale between frames, not metric scale.
- **Uncertainty-aware dual memory**: a Sampson check (inherited from Free-SurGS) filters out instrument / deformation tokens, and long sequences are pruned by confidence top-K. In the ablation, "w/ Uncertain." goes from 0.198 → 0.165, but it adds the memory architecture and the filtering together without separating them; the ablation reports depth only.
- ⚠️ **Pose = PnP(pointmap)**: any systematic distortion in the pointmap turns directly into pose error, with no downstream geometric constraint to correct it; the Sampson filter also uses the model's own pose, so once the pose drifts it may wrongly delete the rigid background and form a positive feedback loop (speculation by the note author).
- ⚠️ **The flow loss cancels out if the formula is taken literally**: after substituting Eq. 4 into Eq. 5, the pointmap of frame $i$ cancels, so it only constrains the self-consistency of the frame-$j$ pointmap / pose / intrinsics and **does not separate camera motion from tissue motion** (derivation by the note author; does not hold if the implementation differs, code yet to be checked).
- ⚠️ **CRCD input resolution**: a 224 square input causes severe over-rotation (median rotation error on two-frame pairs about 11°, magnitude ratio about 3.5), while 512×384 gives about 4.5–4.8° (magnitude ratio 1.7–2.2); results with estimated focal length and with known intrinsics are almost identical → the problem lies in the pointmap itself rather than the intrinsics. The error is concentrated in pan, consistent with translation / rotation confusion.
- ⚠️ **Long-sequence collapse**: in a single online inference pass over a whole session, all poses become NaN / identity matrices after about 280–410 frames, whereas 17-frame chunks are all clean; memory pruning starts as early as about frame 31 (estimated by the note author), so it looks more like the memory **contents** degrading than a capacity problem. There is also a case where a static camera was estimated to have rotated 20.2° (tissue changes attributed to the camera).
- ⚠️ The paper does not disclose the training resolution, clip length, memory length, $\beta$, K, or loss weights; pose has only 5-frame windows and no error bars; "rotation < 3°", "dual memory improves by 15–20%", and "Pose Consistency Loss" in the alphaxiv overview cannot be found in the main text.
- **Usage conclusion**: run inference on short clips of about 17 frames + anchor fusion; whole-session robustness is inferior to SurgCUT3R (which has a pose head + fixed-size state).

## Related

- Entities: [[Chinese University of Hong Kong]] · [[CRCD Dataset]] · [[Jiaxin Guo]]
- Concepts: [[Geometric Foundation Model (GFM)]] · [[SLAM]] · [[Camera Calibration]] · [[6-DoF Pose Estimation]] · [[Vision Transformer (ViT)]] · [[Surgical Foundation Models]] · DUSt3R / Spann3R (no page) · [[MonST3R - A Simple Approach for Estimating Geometry in the Presence of Motion|MonST3R]]· epipolar geometry / Sampson distance

## Related sources

- [[Free-SurGS - SfM-Free 3D Gaussian Splatting for Surgical Scene Reconstruction]] — source of the Sampson uncertainty ([13] in this paper); per-scene optimization → the feed-forward online reconstruction of this paper
- [[UC-NeRF - Uncertainty-aware Conditional Neural Radiance Fields from Endoscopic Sparse Views]] · [[Ada-Tracker - Soft Tissue Tracking via Inter-Frame and Adaptive-Template Matching]] — Jiaxin Guo papers from the same batch; [[SurgSigma - A Spectrum of Large-Scale Multimodal Data and Foundation Models for Surgical Intelligence|SurgΣ]] (SurgSigma) is also in the same batch
- [[Scale-aware Monocular Reconstruction via Robot Kinematics and Visual Data in Neural Radiance Fields]] — uses kinematics to fix metric scale ([31] in this paper), filling this paper's gap of having only relative scale
- [[EndoWave - Rational-Wavelet 4D Gaussian Splatting for Endoscopic Reconstruction]] — same batch; its "pose-induced flow vs. observed optical flow" residual can be used to diagnose this paper's over-rotation on CRCD
- [[SaLon3R - Structure-aware Long-term Generalizable 3D Reconstruction from Unposed Images|SaLon3R]] — the same author's follow-up for general scenes: switches to CUT3R state + pose head, abandoning growable memory and PnP
- [[SurgCUT3R - Surgical Scene-Aware Continuous Understanding of Temporal 3D Representation|SurgCUT3R]] — work on Hamlyn in the same line of research (cites this paper as [33]): pose head + fixed state + stereo pseudo-GT; per-press on CRCD, 1.70° versus 4.52° for this paper
- [[MonST3R - A Simple Approach for Estimating Geometry in the Presence of Motion|MonST3R]] — depth baseline for this paper (SCARED Abs Rel 0.198); its optical-flow static mask shares the same origin as this paper's Sampson filtering
- [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]] — the test dataset used for comparison in §8 of the notes

> For details, see the original: `source_path`. Local PDF [[Endo3R - Unified Online Reconstruction from Dynamic Monocular Endoscopic Video.pdf]]. This card only synthesizes and cross-references; it does not reproduce the full text.
