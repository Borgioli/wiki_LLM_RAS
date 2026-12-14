---
type: source
aliases:
  - "SurgCUT3R: Surgical Scene-Aware Continuous Understanding of Temporal 3D Representation"
  - SurgCUT3R
  - Xu 2026 (SurgCUT3R)
  - Surgical Scene-Aware CUT3R
domains: [Surgery Robotics]
source_path: "[[Notes_SurgCUT3R - Surgical Scene-Aware Continuous Understanding of Temporal 3D Representation]]"
authors: Kaiyuan Xu, Fangzhou Hong, Daniel Elson, Baoru Huang (corresponding author)
venue: arXiv:2603.06971v1 (the paper does not state a venue; the project page URL contains "ICRA26", so presumably ICRA 2026, to be verified)
date: 2026-03-07
tags: [endoscopic-reconstruction, monocular-depth, camera-pose-estimation, dust3r-family, online-reconstruction, geometric-foundation-model, pseudo-ground-truth, crcd-camera-motion]
updated: 2026-11-30
---
## TL;DR

[[Hamlyn Centre]] (Imperial; [[Daniel Elson]] / Baoru Huang) transfers the general-purpose online reconstruction model CUT3R (persistent latent state + **pose head**) to surgical endoscopy **without modifying the network**, changing only three things: ① **stereo pseudo-GT** — SCARED / StereoMIS rectified stereo pairs → FoundationStereo disparity → $D=bf/d$ metric depth, paired with the dataset poses; ② **hybrid supervision** — pseudo-labels + MegaSaM-style geometric self-consistency (optical flow + temporal depth consistency); ③ **hierarchical inference** — two models that differ only in training frame interval (global ≤12 frames, local ≤3 frames), with sparse global anchors correcting dense local segments. SCARED Abs Rel 0.057 (MegaSaM 0.056), ATE 5.514 mm (MegaSaM 2.002), 19.7 FPS (MegaSaM 0.7).

## Key contributions / claims

- **Direct pose regression** (quaternion + translation), without going through pointmap → PnP; a fixed-size recurrent state rather than a memory that grows and is then pruned — the two structural differences from [[Endo3R - Unified Online Reconstruction from Dynamic Monocular Endoscopic Video|Endo3R]] (attribution by the note author).
- **Source of the gains**: the self-consistency loss yields only a very small gain (Sq Rel 0.423 → 0.410); the pose improvement comes mainly from hierarchical inference (single-model ATE 9.361 → 5.514 mm, ablations all on SCARED).
- ⚠️ **Only translational ATE/RTE (mm) is reported, with no rotation error at all**; on StereoMIS, ATE ranks only third among feed-forward methods. Training uses only 5 SCARED subsets for 7 epochs, so "large-scale" refers more to the potential of the pipeline.
- ⚠️ 12 / 3 are the maximum frame sampling intervals in **training**, not inference settings; the paper does not give the inference anchor interval, and the official pipeline uses anchor_step = 16. λ, w, training resolution, ATE alignment method, and whether 19.7 FPS includes both models are all unspecified.
- **Measured on CRCD** (this project): local seq16 512 has a median per-press rotation error of **1.70°**, better than stereo PnP at 3.67° and Endo3R at 4.52°, second only to the RCM fit at 1.10°; it does not over-rotate (magnitude ratio about 0.9–1.2) and instead slightly under-rotates on large rotations; about 0.1 s/frame.
- ⚠️ **Hierarchical inference helps in only 1/5 of trials on CRCD** (C_2 16 → 7.7°); on G_2, the anchor interval of about 100+ video frames far exceeds the global training range, so the anchors drift to about 50° and drag down the fused result → the hierarchical framework trusts the anchors unconditionally, so anchor self-checking + interval control are needed.
- **Reusable recipe**: CRCD comes with rectified stereo pairs + ECM kinematics, which exactly satisfies the conditions for in-domain fine-tuning with "stereo pseudo-depth + ground-truth poses" (the note's next lead).

## Involves

- Entities: [[Hamlyn Centre]] · [[Imperial College London]] · [[Daniel Elson]] · [[CRCD Dataset]] · Baoru Huang / Kaiyuan Xu (no page) · NTU S-Lab (no page)
- Concepts: [[Geometric Foundation Model (GFM)]] · [[SLAM]] · [[6-DoF Pose Estimation]] · [[Camera Calibration]] · [[Surgical Foundation Models]] · CUT3R / DUSt3R / MegaSaM / FoundationStereo (no page)

## Related sources

- [[Endo3R - Unified Online Reconstruction from Dynamic Monocular Endoscopic Video]] — same track (this paper's [33]): pointmap + PnP + dual memory; over-rotates and collapses on long sequences on CRCD, the comparison baseline for this paper
- [[SaLon3R - Structure-aware Long-term Generalizable 3D Reconstruction from Unposed Images|SaLon3R]] — general-scene online 3DGS, likewise built on the CUT3R state + pose head
- [[Scale-aware Monocular Reconstruction via Robot Kinematics and Visual Data in Neural Radiance Fields]] — uses kinematics to fix metric scale, complementary to this paper's "stereo-based scale"
- [[NRGS-SLAM - Monocular Non-Rigid SLAM for Endoscopy via Deformation-Aware 3D Gaussian Splatting|NRGS-SLAM]] — optimization-based counterpart: deformation-probability-weighted tracking decouples camera and tissue motion; likewise reports only ATE
- [[MonST3R - A Simple Approach for Estimating Geometry in the Presence of Motion|MonST3R]] — comparison baseline in this paper (w/ Opt: Abs Rel 0.098, ATE 21.774 mm, 0.3 FPS); per-video optimization approach
- [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]] — test dataset for the comparison in §9 of the note

> For details, see the original: `source_path`. Local PDF [[SurgCUT3R - Surgical Scene-Aware Continuous Understanding of Temporal 3D Representation.pdf]]. This card only provides synthesis and cross-references and does not reproduce the full text.
