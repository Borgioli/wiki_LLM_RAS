---
type: source
aliases:
  - "EndoWave: 4D Gaussian Splatting with Rational Wavelet for Endoscopic Reconstruction"
  - "EndoWave: Rational-Wavelet 4D Gaussian Splatting for Endoscopic Reconstruction"
  - EndoWave
  - Wu 2025 (EndoWave)
  - Rational-Wavelet 4D Gaussian Endoscopic Reconstruction
domains: [Surgery Robotics]
source_path: "[[Notes_EndoWave - Rational-Wavelet 4D Gaussian Splatting for Endoscopic Reconstruction]]"
authors: Taoyu Wu, Yiyi Miao, Jiaxin Guo, Ziyan Chen, Sihang Zhao, Zhuoxiao Li, Zhe Tang, Baoru Huang†, Limin Yu†
venue: BIBM 2025 (according to Jiaxin Guo's personal homepage; arXiv:2510.23087v2, the PDF does not state the conference)
date: 2025-10
tags: [endoscopic-reconstruction, 4d-gaussian-splatting, optical-flow, wavelet, deformable-tissue]
updated: 2026-11-30
---
## TL;DR

[[4D Gaussian Splatting|4DGS]] reconstruction of deformable endoscopic scenes from XJTLU (Taoyu Wu et al.; Jiaxin Guo is a [[Chinese University of Hong Kong|CUHK]] collaborator and third author): instead of the "canonical space + deformation network" route, it directly uses the unified spatiotemporal 4D Gaussians of Yang et al. 2023, with learnable phases added to appearance (TEASH); it then adds two supervision terms - rendered optical flow, obtained by alpha compositing the projected displacements of Gaussian centers, is aligned to GMFlow pseudo ground truth (within the forward-backward consistency mask), and a **rational wavelet** multi-band loss, using a two-level decomposition with Gaussian-type filters (scale $(q+1)/q$), suppresses specular highlights and recovers detail. PSNR on EndoNeRF Cutting / Pulling is 38.93 / 38.51 (86 FPS), and 33.26 on StereoMIS (77 FPS).

## Key Contributions / Claims

- **Reconstruction with known poses**: per-frame intrinsics and extrinsics are inputs, and camera motion is not estimated - complementary to Free-SurGS, which jointly optimizes poses, and Endo3R, which estimates poses feed-forward.
- **Clear lead in LPIPS, small lead in PSNR**: on Cutting, PSNR is only 0.62 dB higher than SurgicalGS, while LPIPS is 0.010 (second best 0.032); it is slower than SurgicalGS (194 FPS) and Endo-4DGS (100 FPS), but still real-time.
- **The wavelet loss is plug-and-play**: adding it to Endo-4DGS raises PSNR on the second StereoMIS sequence from 31.49 → 31.72, a small gain but in a consistent direction.
- ⚠️ **Image quality metrics only**: there is no evaluation of depth, surface, or pose, so "geometric consistency" is only an indirect inference; the EndoNeRF camera is static, so "novel view" is actually interpolation at new time instants; only one clip of StereoMIS is used.
- ⚠️ **The ablation is non-additive**: adding only optical flow gives +0.03 dB, adding only the wavelet gives −0.24 dB, and only with all three components does it jump by +1.07 dB; there is no "none of them" baseline row and no variance - single-run fluctuation cannot be ruled out. TEASH is not ablated, and the wavelet hyperparameters and loss weights are not disclosed.
- ⚠️ The StereoMIS LPIPS is inconsistent between the table and the text (0.075 vs 0.0554); references [4] and [23] are duplicates; the source of the baseline numbers is not stated.
- **Parts that can be borrowed for CRCD** (suggested by the note author, not verified): replace the extrinsics in Eq. 6–9 with the pose sequence under test, and compare the flow-field residuals induced by T_kin and by the Endo3R poses respectively, to locate over-rotation frames without depth ground truth; StereoMIS (da Vinci Xi) can serve as a second test set with camera motion (pose ground truth to be verified).

## Involves

- Entities: [[Chinese University of Hong Kong]] · [[CRCD Dataset]] · [[SurgicalGaussian]] (another line of endoscopic 3DGS work; not to be confused with SurgicalGS in this paper's comparison table) · [[Jiaxin Guo]]
- Concepts: [[4D Gaussian Splatting]] · [[Haar Wavelet]] (discrete wavelet / multiresolution analysis) · [[SLAM]] · [[Differentiable Rendering]] · optical flow (GMFlow) and forward-backward consistency check (no page)

## Related sources

- [[Free-SurGS - SfM-Free 3D Gaussian Splatting for Surgical Scene Reconstruction]] — also uses optical flow as a geometric constraint, but additionally estimates camera poses jointly
- [[Endo3R - Unified Online Reconstruction from Dynamic Monocular Endoscopic Video]] — a baseline being run on CRCD; the flow residual in this paper can serve as a diagnostic for its poses
- [[Scale-aware Monocular Reconstruction via Robot Kinematics and Visual Data in Neural Radiance Fields]] · [[UC-NeRF - Uncertainty-aware Conditional Neural Radiance Fields from Endoscopic Sparse Views]] · [[Ada-Tracker - Soft Tissue Tracking via Inter-Frame and Adaptive-Template Matching]] — Jiaxin Guo papers from the same batch; [[SurgSigma - A Spectrum of Large-Scale Multimodal Data and Foundation Models for Surgical Intelligence|SurgΣ]] (SurgSigma) is from the same batch

> For details see the original: `source_path`. Local PDF [[EndoWave - Rational-Wavelet 4D Gaussian Splatting for Endoscopic Reconstruction.pdf]]. This card only provides synthesis and cross-references and does not reproduce the full text.
