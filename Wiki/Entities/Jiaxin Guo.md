---
type: entity
category: person
aliases:
  - Jiaxin Guo
  - CUHK CURI Jiaxin Guo
  - wrld
domains:
  - Surgery Robotics
tags: [endoscopic-reconstruction, camera-pose, 3d-vision]
updated: 2026-11-30
sources: 8
---

Postdoctoral researcher at the [[Chinese University of Hong Kong|CUHK]] T Stone Robotics Institute (CURI) (PhD in Mechanical and Automation Engineering, CUHK, 2021–2025; advisor Yun-hui Liu; long-term collaboration with Qi Dou of CUHK CSE). The main line of work is **3D/4D reconstruction and camera pose in endoscopic scenes**, expanding in recent years to world models and generative representations. Homepage wrld.github.io; code on GitHub under `wrld`.

## Key facts

- **Research trajectory** (based on notes already in this vault): 2D soft tissue tracking [[Ada-Tracker - Soft Tissue Tracking via Inter-Frame and Adaptive-Template Matching|Ada-Tracker]] (ICRA 2024) → sparse-view NeRF [[UC-NeRF - Uncertainty-aware Conditional Neural Radiance Fields from Endoscopic Sparse Views|UC-NeRF]] (TMI 2024, poses still supplied by COLMAP) → SfM-free 3DGS [[Free-SurGS - SfM-Free 3D Gaussian Splatting for Surgical Scene Reconstruction|Free-SurGS]] (MICCAI 2024, per-scene pose optimization) → feed-forward online reconstruction [[Endo3R - Unified Online Reconstruction from Dynamic Monocular Endoscopic Video|Endo3R]] (MICCAI 2025 Oral, poses solved from pointmaps via PnP). A single line running "pose as input → optimization variable → feed-forward output".
- **Collaborative works**: [[Scale-aware Monocular Reconstruction via Robot Kinematics and Visual Data in Neural Radiance Fields|KV-EndoNeRF]] (Ruofeng Wei as first author, using robot kinematics to fix the scale) · [[EndoWave - Rational-Wavelet 4D Gaussian Splatting for Endoscopic Reconstruction|EndoWave]] (led by XJTLU) · SurgΣ (NUS / CUHK / SJTU / NVIDIA, 12th of 16 authors).
- **General scenes**: [[SaLon3R - Structure-aware Long-term Generalizable 3D Reconstruction from Unposed Images|SaLon3R]] (IJCV 2026) — the general-scene version of Endo3R, with the backbone replaced by a frozen CUT3R (fixed state + pose head) and an online 3DGS with voxel-based redundancy removal at the output end.
- **Not included in this vault**: non-surgical works such as SurgTAP-3D (TRO 2026, no public PDF), MT-ViT (ROBIO 2024, paywalled), BridgeDepth / DispViT (stereo depth), and DINO-Tok / MGVQ (visual tokenizers).
- **Relation to this project**: Endo3R is being used as a baseline for [[CRCD Dataset|CRCD]] camera motion estimation (see the ⚠️ entry in the Endo3R source card).

## Related

- [[Chinese University of Hong Kong]] — affiliation
- [[SLAM]] · [[4D Gaussian Splatting]] · [[Geometric Foundation Model (GFM)]] — method lineage

## Appears in

- [[Ada-Tracker - Soft Tissue Tracking via Inter-Frame and Adaptive-Template Matching]]
- [[UC-NeRF - Uncertainty-aware Conditional Neural Radiance Fields from Endoscopic Sparse Views]]
- [[Free-SurGS - SfM-Free 3D Gaussian Splatting for Surgical Scene Reconstruction]]
- [[Endo3R - Unified Online Reconstruction from Dynamic Monocular Endoscopic Video]]
- [[Scale-aware Monocular Reconstruction via Robot Kinematics and Visual Data in Neural Radiance Fields]]
- [[EndoWave - Rational-Wavelet 4D Gaussian Splatting for Endoscopic Reconstruction]]
- [[SurgSigma - A Spectrum of Large-Scale Multimodal Data and Foundation Models for Surgical Intelligence|SurgΣ]] — 12th of 16 authors (not a lead author)
- [[SaLon3R - Structure-aware Long-term Generalizable 3D Reconstruction from Unposed Images|SaLon3R]] — the general-scene version of Endo3R (IJCV 2026)
