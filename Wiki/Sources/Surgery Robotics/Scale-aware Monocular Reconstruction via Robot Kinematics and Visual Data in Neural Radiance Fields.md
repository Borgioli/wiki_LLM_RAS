---
type: source
aliases:
  - "Scale-aware monocular reconstruction via robot kinematics and visual data in neural radiance fields"
  - KV-EndoNeRF
  - Scale-aware NeRF
  - Wei 2024 (KV-EndoNeRF)
  - Kinematics-scaled monocular endoscopic NeRF reconstruction
domains: [Surgery Robotics]
source_path: "[[Notes_Scale-aware Monocular Reconstruction via Robot Kinematics and Visual Data in Neural Radiance Fields]]"
authors: Ruofeng Wei, Jiaxin Guo, Yiang Lu, Fangxun Zhong, Yunhui Liu, Dong Sun, Qi Dou
venue: Artificial Intelligence Surgery 2024;4:187-98 (Open Access; doi:10.20517/ais.2024.12; not on arXiv)
date: 2024-08-16
tags: [monocular-reconstruction, nerf, metric-scale, robot-kinematics, depth-estimation, scared, camera-pose]
updated: 2026-11-30
---
## TL;DR

Monocular endoscopic SfM / self-supervised depth can only recover structure "up to scale". KV-EndoNeRF from [[Chinese University of Hong Kong|CUHK]] (the Qi Dou / Yunhui Liu groups) exploits the fact that "the endoscope is mounted on a robot, so the camera pose can be computed from [[Forward Kinematics|kinematics]]": for each pair of adjacent frames, compare the relative translation magnitudes from kinematics and SfM, and take the logarithmic average to obtain a global scale $\lambda$ (Eq. 2) → scale the SfM sparse depth and fine-tune a monocular depth network to obtain coarse scene depth → use the coarse depth as a Gaussian prior to guide NeRF sampling → post-filter by rendering error + TSDF fusion to produce a metric mesh. On SCARED, the median scaling factor is **0.95 ± 0.07** (other methods: 2.12–77.77), and the 3D RMSE without scaling is 1.259 ± 0.257 mm.

## Key contributions / claims

- **Kinematics as the scale source**: scale is injected through the SfM sparse depth and poses, while the dense shape comes from a monocular depth network fine-tuned within the scene; NeRF itself has no depth loss, and metric scale is preserved through the scaled poses and guided sampling (ablation: Scale 21.83 → 0.89).
- **Shape error and scale error are reported separately**: after median scaling, shape error is mixed relative to COLMAP, with each winning on some counts (Abs Rel 0.048 vs 0.044); the real contribution is in the Scale column. ⚠️ COLMAP is evaluated only on its sparse points, so it is not fully comparable with dense methods.
- ⚠️ **Kinematic error is not modeled**, and only translation magnitude is used, discarding direction and rotation (acknowledged by the authors); the implicit camera–end-effector hand-eye extrinsics are not explained in the main text.
- ⚠️ **Degeneracy in stationary / pure-rotation segments**: the ratio is unstable when the translation in the denominator is close to zero; a moving average suppresses noise but does not fix this (added by the note author).
- ⚠️ Static-scene assumption; only one keyframe (40–80 frames) is selected per dataset, and the ablation covers only one scene with no "without kinematics" row; it is not stated whether the 1.259 mm is computed after registration; runtime and code are not provided.
- **Implications for CRCD** (note author's inference / suggestion): Endo3R's "scale from camera centres" is a variant of Eq. 2; the clips whose translation direction is off by 30.1° / 45° and for which only a 60 mm depth can be assumed very likely fall in the small-displacement degenerate regime of Eq. 2, which can be remedied with a trial-level constant scale or stereo median depth. Rotation metrics are independent of scale and hand-eye translation; before reporting translation, the uncertainty of the G_CORR translational extrinsics must be propagated.

## Related

- Entities: [[Chinese University of Hong Kong]] · [[da Vinci]] · [[dVRK (da Vinci Research Kit)]] · [[CRCD Dataset]] · [[Jiaxin Guo]]
- Concepts: [[Forward Kinematics]] · [[Hand-Eye Calibration]] · [[Camera Calibration]] · [[SLAM]] · [[Geometric Foundation Model (GFM)]] · NeRF volume rendering / SfM (COLMAP) / TSDF fusion (no page)

## Related sources

- [[Endo3R - Unified Online Reconstruction from Dynamic Monocular Endoscopic Video]] — cites this paper ([31]); it has only relative scale and needs exactly this kind of external scale source
- [[UC-NeRF - Uncertainty-aware Conditional Neural Radiance Fields from Endoscopic Sparse Views]] — NeRF line of work from the same group, assumes COLMAP poses are known
- [[Free-SurGS - SfM-Free 3D Gaussian Splatting for Surgical Scene Reconstruction]] · [[EndoWave - Rational-Wavelet 4D Gaussian Splatting for Endoscopic Reconstruction]] · [[Ada-Tracker - Soft Tissue Tracking via Inter-Frame and Adaptive-Template Matching]] — Jiaxin Guo papers from the same batch; [[SurgSigma - A Spectrum of Large-Scale Multimodal Data and Foundation Models for Surgical Intelligence|SurgΣ]] (SurgSigma) is from the same batch
- [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]] — similar data (da Vinci, porcine tissue, with endoscope kinematics)

> For details, see the original: `source_path`. Local PDF: [[Scale-aware Monocular Reconstruction via Robot Kinematics and Visual Data in Neural Radiance Fields.pdf]]. This card only provides synthesis and cross-references; it does not reproduce the full text.
