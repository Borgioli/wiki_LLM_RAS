---
type: source
aliases:
  - "UC-NeRF: Uncertainty-aware Conditional Neural Radiance Fields from Endoscopic Sparse Views"
  - UC-NeRF
  - Guo 2024 (UC-NeRF)
  - Uncertainty-aware NeRF for sparse endoscopic views
domains: [Surgery Robotics]
source_path: "[[Notes_UC-NeRF - Uncertainty-aware Conditional Neural Radiance Fields from Endoscopic Sparse Views]]"
authors: Jiaxin Guo, Jiangliu Wang, Ruofeng Wei, Di Kang, Qi Dou, Yun-hui Liu
venue: IEEE TMI 2024 (arXiv:2409.02917v2; the PDF page header is still the template placeholder)
date: 2024-09 (exact v1 date to be verified; v2 is 2024-11-09)
tags: [nerf, novel-view-synthesis, sparse-view, multi-view-stereo, uncertainty, endoscopic-reconstruction]
updated: 2026-11-29
---
## TL;DR

Endoscopic NeRF faces both **sparse views** and **photometric inconsistency** (non-Lambertian reflection, a light source that moves with the camera), and the two amplify shape-radiance ambiguity: color can be fitted while geometry comes out wrong. UC-NeRF, from [[Chinese University of Hong Kong|CUHK]] (Guo / Dou / Liu, in collaboration with Tencent AI Lab), first uses a "consistency learner" built on the CasMVSNet backbone to construct a cost volume at the **target view** (supervised by SfM sparse depth weighted by reprojection error), and derives the per-pixel uncertainty $U$ from whether the depth probability is unimodal; it then fuses two branches according to $U$, a base branch (no view input) and an adaptive branch (with view input + deep features); finally, SfM depth governs scale, while DPT monocular depth constrains either gradients or smoothness, partitioned by $U$. On SCARED, PSNR 26.40, Abs Rel 0.053 and δ<1.25 0.965 are all the best in the table; generalizable training takes about 2.2 GPU-hours.

## Key contributions / claims

- **Color and density are gated in opposite directions**: where $U$ is high, color is handed to the adaptive branch (to express specular highlights) and density to the base branch (geometry does not change with view), which decouples appearance from geometry where photometry is unreliable.
- **Constraint strength is allocated by reliability**: high-$U$ regions use a scale-invariant depth gradient loss to borrow shape from DPT, while low-$U$ regions get only edge-aware smoothing.
- In the component ablation (with MVSNeRF as baseline), the largest step comes from the consistency learner (RMSE 5.069 → 1.875); adding the adaptive branch by direct summation actually raises it slightly to 1.895, and adding uncertainty gating lowers it to 1.524.
- ⚠️ **Poses are given in advance by COLMAP**, scenes are static or quasi-static, and **frames are hand-picked** (60–80% overlap, with blur and occlusion removed): the "sparsity" is a controlled sparsity.
- ⚠️ The authors state that SfM depth "preserves the real scale", which generally does not hold for monocular COLMAP (it is consistent only within a scene); median scaling in the evaluation masks the absolute scale.
- ⚠️ $U$ is validated only qualitatively (Fig. 4), with no correlation with true error and no calibration metric; whether gradients are backpropagated through it is not made clear. On Hamlyn, all methods have poor depth (UC-NeRF Abs Rel 0.530) and the source of the ground truth is not stated; the main text has several typos in table numbers / citation numbers.

## Involves

- Entities: [[Chinese University of Hong Kong]] · [[Hamlyn Centre]] (Hamlyn dataset) · [[CRCD Dataset]] · [[Jiaxin Guo]]
- Concepts: [[Uncertainty Quantification]] · NeRF / volume rendering · multi-view stereo (MVSNet / CasMVSNet) · conditional / generalizable NeRF (PixelNeRF, MVSNeRF) · monocular depth prior (DPT)

## Related sources

- [[Free-SurGS - SfM-Free 3D Gaussian Splatting for Surgical Scene Reconstruction]] — follow-up from the same group, responding to "where do the poses come from": removes SfM
- [[Ada-Tracker - Soft Tissue Tracking via Inter-Frame and Adaptive-Template Matching]] — paper from the same batch by Guo / Dou / Liu (2D tissue tracking)
- [[Scale-aware Monocular Reconstruction via Robot Kinematics and Visual Data in Neural Radiance Fields|Scale-aware NeRF (KV-EndoNeRF)]]— uses robot kinematics to fix the scale of NeRF, directly targeting this paper's weak premise that "SfM preserves the real scale"; the "next lead" in the notes
- [[Endo3R - Unified Online Reconstruction from Dynamic Monocular Endoscopic Video|Endo3R]]— online pose estimation, responding to this paper's premise that poses are an input; its pointmap confidence and this paper's $U$ are two implementations of the same kind of signal
- [[EndoWave - Rational-Wavelet 4D Gaussian Splatting for Endoscopic Reconstruction|EndoWave]] · [[SurgSigma - A Spectrum of Large-Scale Multimodal Data and Foundation Models for Surgical Intelligence|SurgΣ]]— papers by Jiaxin Guo from the same batch

> For details see the original: `source_path`. Local PDF [[UC-NeRF - Uncertainty-aware Conditional Neural Radiance Fields from Endoscopic Sparse Views.pdf]]. This card only provides synthesis and cross-references and does not reproduce the full text.
