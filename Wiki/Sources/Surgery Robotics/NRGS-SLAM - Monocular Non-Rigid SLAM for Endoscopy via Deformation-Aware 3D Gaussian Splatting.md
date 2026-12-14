---
type: source
aliases:
  - "NRGS-SLAM: Monocular Non-Rigid SLAM for Endoscopy via Deformation-Aware 3D Gaussian Splatting"
  - NRGS-SLAM
  - Shan 2026 (NRGS-SLAM)
  - Deformation-Aware 3DGS Monocular Non-Rigid Endoscopic SLAM
domains: [Surgery Robotics]
source_path: "[[Notes_NRGS-SLAM - Monocular Non-Rigid SLAM for Endoscopy via Deformation-Aware 3D Gaussian Splatting]]"
authors: Jiwei Shan, Zeyu Cai, Yirui Li, Yongbo Chen, Lijun Han, Yun-hui Liu, Hesheng Wang (corresponding), Shing Shin Cheng (corresponding)
venue: arXiv:2602.17182v1 (venue not stated; IEEE journal two-column layout, 20 pages)
date: 2026-02-19
tags: [endoscopic-slam, non-rigid-slam, gaussian-splatting, deformable-reconstruction, camera-pose-estimation, geometric-foundation-model, crcd-camera-motion]
updated: 2026-11-30
---
## TL;DR

[[Chinese University of Hong Kong|CUHK]] (Shing Shin Cheng / Yun-hui Liu) + SJTU (Hesheng Wang) target the **coupling ambiguity** of monocular endoscopy (does pixel displacement come from the camera or from tissue deformation?): a learnable **deformation probability** $w_{d,i}$ is added to each 3D Gaussian and rendered into a per-pixel deformation confidence map $M_{def}$ — tracking trusts only low-deformation regions (weighted PnP coarse estimate + weighted photometric/geometric refinement), and the deformation field moves only high-deformation regions (soft gating $A=A^c+w_d\Delta A$). $w_{d,i}$ has no ground truth and is self-supervised through the photometric energy difference between "rigid / fully deforming" two-hypothesis renderings within a sliding window + Bayesian posterior + log-odds fusion. Monocular ill-posedness is mitigated with depth and 2D/3D trajectory priors from SpatialTrackerV2 (IRLS + annealed robust geometric loss). Mean ATE on StereoMIS Clip is 6.78 mm (second best S3PO 13.65, −50.3%), and −42.8% on full sequences; about 0.9 FPS.

## Key Contributions / Claims

- **Deformation probability is stored in the map** rather than estimated frame by frame: it carries over across viewpoints and serves three places at once, namely down-weighting in tracking, gating the deformation field, and the scope of basis addition/removal.
- **Geometric priors are critical**: removing the SpatialTrackerV2 prior raises StereoMIS RMSE by about 87% — a considerable part of the accuracy comes from the [[Geometric Foundation Model (GFM)|GFM]] rather than from the deformation modeling itself.
- ⚠️ **Only ATE (mm) is reported, with no rotation error**; on P2-3 (static camera + deformation), all methods have near-zero error under Clip, so it does not discriminate between them. The self-supervision relies on correct poses and carries a risk of self-consistent but wrong solutions (the note author's speculation).
- ⚠️ **Suspected citation numbering error in the paper**: the body text says "S3PO [11]", but [11] is PG-SLAM, and S3PO does not appear among the 54 references. The form of ρ, the value of $\pi_d$, the ATE alignment method, and whether FPS includes SpatialTrackerV2 inference are all unspecified; code to be released upon acceptance.
- **For this project (CRCD camera motion)**: the most portable idea is "rigidity weights + weighted PnP" — it can be added directly to stereo PnP; the stationary ECM segments in CRCD provide free region labels for deformation/instruments. Running it directly as a baseline is not recommended (no code, 0.9 FPS, and the monocular premise wastes CRCD's stereo pairs). Falsifiable prediction: if deformation attribution is the main cause of Endo3R G_2_001-type failures, rigidity weighting should mainly improve stationary / small-motion pedal presses.

## Involved

- Entities: [[Chinese University of Hong Kong]] · [[CRCD Dataset]] · [[dVRK (da Vinci Research Kit)]] · Shanghai Jiao Tong University / Jiwei Shan / Shing Shin Cheng (no page) · StereoMIS / C3VDv2 (no page)
- Concepts: [[SLAM]] · [[4D Gaussian Splatting]] · [[Geometric Foundation Model (GFM)]] · [[6-DoF Pose Estimation]] · [[Uncertainty Quantification]] · SpatialTrackerV2 / DefSLAM / NR-SLAM / IRLS (no page)

## Related sources

- [[Endo3R - Unified Online Reconstruction from Dynamic Monocular Endoscopic Video]] — a feed-forward counterpart from the same Yun-hui Liu circle; this card's "deformation being attributed to the camera" is exactly how Endo3R fails on CRCD stationary segments
- [[SurgCUT3R - Surgical Scene-Aware Continuous Understanding of Temporal 3D Representation|SurgCUT3R]] — a feed-forward pose head approach; likewise reports only ATE, with no rotation error
- [[EndoWave - Rational-Wavelet 4D Gaussian Splatting for Endoscopic Reconstruction|EndoWave]] · [[SurgicalGaussian]] — deformable Gaussian reconstruction with known poses; this paper also puts the poses into the optimization
- [[Free-SurGS - SfM-Free 3D Gaussian Splatting for Surgical Scene Reconstruction|Free-SurGS]] — 3DGS with per-scene pose optimization, a counterpart to this paper's online SLAM formulation

> For details see the original: `source_path`. Local PDF [[NRGS-SLAM - Monocular Non-Rigid SLAM for Endoscopy via Deformation-Aware 3D Gaussian Splatting.pdf]]. This card only synthesizes and cross-references; it does not reproduce the full text.
