---
type: concept
aliases:
  - GFM
  - Geometric Foundation Model
domains: [Robotics, LLM & Deep Learning]
tags: [concept, 3d-vision, foundation-model]
updated: 2026-11-30
sources: 7
---

A **Geometric Foundation Model (GFM)** is a class of feed-forward transformers that regress dense 3D geometry directly from one or more RGB images (per-pixel depth, point maps in a shared world frame, and camera intrinsics and extrinsics) without camera calibration or test-time optimization. Representative works include VGGT and [[Depth Anything 3 (DA3)]]. It is the realization of the [[Foundation Model]] in the direction of 3D vision.

## Why It Matters

- **Makes 3D explicit**: conventional [[Vision-Language-Action Model (VLA)]] and video [[World Model]] approaches both operate in 2D image/latent space, where depth, scale, and occlusion can only be disambiguated implicitly; a GFM provides an off-the-shelf dense 3D prior and is the fastest route to injecting geometric understanding into a robot policy.
- **Pretraining scale**: GFMs are trained on massive amounts of multi-view images. Their shallow layers learn to "look at geometry," and their deep layers learn to decode latent features into depth via a DPT head; this multi-layer structure is itself a reusable geometry processor.
- **Ways of integrating with robots (three, in increasing order of complexity)**:
  1. **Static feature extraction**: distill/align the GFM's last-layer features into a VLA backbone (Spatial Forcing, ROCKET), or directly replace the encoder;
  2. **Attaching a lightweight action head**: connect an action regression head to the GFM's last-layer features (GP3, VGGT-DP);
  3. **Repurposing it as the backbone**: convert the GFM's entire multi-layer structure into a unified "perception + prediction + decoding" pipeline ([[Geometric Action Model (GAM)]]). The first two only treat the GFM as a static feature source; only the third puts its multi-layer geometric structure to work for temporal prediction and action generation.

## Key Variants / Lineage

- **VGGT**: Visual Geometry Grounded Transformer, multi-view feed-forward 3D reconstruction.
- **[[Depth Anything 3 (DA3)]]**: the backbone adopted by GAM (DA3-Giant, fine-tuned on Track4World).
- **DPT head**: the dense prediction head with which a GFM decodes dense geometry from intermediate-layer hidden states; GAM reuses it as is as its "future geometry decoder."

## vs.

- **vs. [[World Model]]**: a GFM by itself only performs single-step "current frame → 3D geometry" perception and does not model temporal dynamics; [[Geometric Action Model (GAM)]] converts it into a world model that can predict future geometry.
- **vs. [[Foundation Model]]**: a GFM is a subclass of Foundation Model that focuses on 3D geometric output rather than language/general-purpose vision.
- **vs. explicit point cloud encoders**: point cloud policies require a task-specific encoder trained from scratch; a GFM provides a geometric prior pretrained at large scale and generalizes better.

## Related

- [[Depth Anything 3 (DA3)]]
- [[Geometric Action Model (GAM)]]
- [[Foundation Model]]
- [[World Model]]
- [[Vision-Language-Action Model (VLA)]]
- [[Robot Manipulation]]

## Appears in

- [[Geometric Action Model (GAM)]]
- [[Endo3R - Unified Online Reconstruction from Dynamic Monocular Endoscopic Video|Endo3R]]: an online version of DUSt3R-family pointmap models for surgical endoscopy
- [[SaLon3R - Structure-aware Long-term Generalizable 3D Reconstruction from Unposed Images|SaLon3R]]: attaches a Gaussian head to a frozen CUT3R, with geometry and poses supplied entirely by the backbone
- [[SurgCUT3R - Surgical Scene-Aware Continuous Understanding of Temporal 3D Representation|SurgCUT3R]]: surgical-domain fine-tuning of CUT3R (persistent state + pose head): stereo pseudo-GT + hierarchical inference with dual global/local models
- [[NRGS-SLAM - Monocular Non-Rigid SLAM for Endoscopy via Deformation-Aware 3D Gaussian Splatting|NRGS-SLAM]]: treats the GFM (SpatialTrackerV2) as a noisy prior rather than as the answer: IRLS + annealed robust geometric loss; removing the prior raises RMSE by about 87%
- [[MonST3R - A Simple Approach for Estimating Geometry in the Presence of Motion|MonST3R]]: DUSt3R fine-tuned for dynamic scenes, PnP poses + global optimization over video
