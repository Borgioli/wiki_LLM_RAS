---
type: source
aliases:
  - "Free-SurGS: SfM-Free 3D Gaussian Splatting for Surgical Scene Reconstruction"
  - Free-SurGS
  - Guo 2024 (Free-SurGS)
  - SfM-free 3DGS reconstruction of surgical scenes
domains: [Surgery Robotics]
source_path: "[[Notes_Free-SurGS - SfM-Free 3D Gaussian Splatting for Surgical Scene Reconstruction]]"
authors: Jiaxin Guo, Jiangliu Wang, Di Kang, Wenzhen Dong, Wenting Wang, Yun-hui Liu
venue: MICCAI 2024 (arXiv:2407.02918v1; neither the arXiv page nor the PDF body states the conference)
date: 2024-07-03
tags: [3d-gaussian-splatting, scene-reconstruction, camera-pose-estimation, sfm-free, optical-flow, endoscopy, crcd-camera-motion]
updated: 2026-11-29
---
## TL;DR

[[4D Gaussian Splatting|3DGS]] usually requires running SfM (COLMAP) first to obtain poses and a sparse point cloud, but the weak texture, specular reflections and illumination variation of endoscopy often make SfM inaccurate or cause it to fail. Free-SurGS from [[Chinese University of Hong Kong|CUHK]] (Yun-hui Liu's group, in collaboration with Tencent AI Lab) initializes the Gaussians by back-projecting the Depth-Anything monocular depth of the first frame, then alternates frame by frame between "fix the Gaussians and estimate the pose ↔ fix the pose and optimize the Gaussians" while progressively growing the scene; the pose is driven by aligning **projected optical flow** (the pixel displacement induced by the rendered depth + candidate pose) with RAFT optical flow, not by photometric gradients. On 9 SCARED scenes of 50–150 frames it reaches PSNR 24.35, RPE_r 1.966° and ATE 5.854 mm, with 1.0 h training and 60 FPS rendering, outperforming 4 NeRF-based SfM-free baselines.

## Key contributions / claims

- **Optical flow loss replaces photometric loss for pose estimation**: in the ablation, ATE is 10.08 mm with photometric only, 7.410 mm with optical flow only, and 5.854 mm with everything enabled, so the geometric constraint does the heavy lifting. In the mapping step, the optical flow loss also pushes back to make the rendered depth more accurate, forming a "tracking–mapping" closed loop (a [[SLAM]]-like structure).
- **Two masks filter optical flow outliers**: a visibility mask from the rendered opacity + a **rigidity mask** based on the Sampson distance of epipolar geometry (using the $t-1\to t$ residual to screen $t\to t+1$), which removes instrument motion, tissue deformation and mismatches without instrument segmentation.
- ⚠️ **All baselines are NeRF-based**: there is no quantitative comparison with CF-3DGS, which is also 3DGS-based (and is the direct source of this paper's pose-as-point-cloud-transformation approach), or with COLMAP, so the source of the gains cannot be disentangled; GPU memory of 3.8 G is not the lowest (SC-NeRF uses 3.2 G).
- ⚠️ Scenes are only 50–150 frames and only means are reported; frame-by-frame chained estimation has no BA / loop closure, and drift over long sequences is untested; "real-time" refers to rendering at 60 FPS, while training takes 1.0 h per scene.
- ⚠️ Static scene assumption (the authors acknowledge that severe deformation cannot be handled); the body text does not explain how monocular depth is converted and aligned to millimeter scale; the rigidity mask depends on an accurate pose for the previous frame, and degenerates under pure rotation / a stationary camera (inference by the note author).

## Related

- Entities: [[Chinese University of Hong Kong]] · [[SurgicalGaussian]] · [[CRCD Dataset]] · [[Jiaxin Guo]]
- Concepts: [[4D Gaussian Splatting]] · [[Differentiable Rendering]] · [[SLAM]] · [[Camera Calibration]] · optical flow (RAFT) · epipolar geometry / Sampson distance · monocular depth prior (Depth-Anything)

## Related sources

- [[Ada-Tracker - Soft Tissue Tracking via Inter-Frame and Adaptive-Template Matching]] — same first author, likewise built around RAFT optical flow and likewise using consistency checks to reject outliers
- [[UC-NeRF - Uncertainty-aware Conditional Neural Radiance Fields from Endoscopic Sparse Views]] — earlier work from the same group, which assumes COLMAP poses are known; this paper removes exactly that premise
- [[Endo3R - Unified Online Reconstruction from Dynamic Monocular Endoscopic Video|Endo3R]]— the note author regards this paper as its methodological predecessor: per-scene optimization → feed-forward online reconstruction
- [[EndoWave - Rational-Wavelet 4D Gaussian Splatting for Endoscopic Reconstruction|EndoWave]] · [[Scale-aware Monocular Reconstruction via Robot Kinematics and Visual Data in Neural Radiance Fields|Scale-aware NeRF (KV-EndoNeRF)]] · [[SurgSigma - A Spectrum of Large-Scale Multimodal Data and Foundation Models for Surgical Intelligence|SurgΣ]]— Jiaxin Guo papers from the same batch
- [[Predictive Latent Models for Deformable Surgical Scene Dynamics (Source Card)]] — classifies Free-SurGS under "Family C: deformable 3D reconstruction" as a scene representation
- [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]] — the application dataset envisioned in §7 of the notes

> For details see the original: `source_path`. Local PDF [[Free-SurGS - SfM-Free 3D Gaussian Splatting for Surgical Scene Reconstruction.pdf]]. This card only synthesizes and cross-references; it does not reproduce the full text.
