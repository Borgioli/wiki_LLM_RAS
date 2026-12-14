---
type: source
domains: [Robotics]
source_path: "[[Robotics/Papers/Video Latent Compression/_SURVEY]]"
authors: 
venue: 
date: 
tags: [survey, world-model, latent-action, VLA, video-compression]
updated: 2026-08-03
---

## TL;DR

A comparative survey reading MoWM and Motus side by side, organized around one trade-off: **pixel-level video world models preserve appearance but are stuffed with control-irrelevant redundancy, while pure latent-space world models are compact and motion-sensitive but lose spatial precision**. The survey's argument is that these two papers offer two solutions to the same problem (MoWM takes the route of pixel-latent space **fusion**, Motus the route of a **unified latent action** world model), and both attempt to compress high-dimensional video into action-aware representations that then drive the manipulation policy.

## Key Contributions / Claims

- **MoWM (Tsinghua / Manifold AI, 2026)**: a two-stage hybrid. Stage one trains in parallel an SVD pixel world model and a 24-layer latent world model based on [[V-JEPA 2]] ViT-g (~400M, SwiGLU-FFN, L1 loss); stage two freezes both, concatenates the U-Net multi-scale upsampling features with the projected latent features, fuses them as a **residual** through a learnable gating matrix, and feeds the result into a [[Diffusion Policy]]-style action denoiser.
- **MoWM's key insight and numbers**: latent features have "stronger dynamics" and pixel features have "more precise spatial information", and **concatenation fusion is more stable than cross-attention** (it avoids forcing alignment across semantic spaces). On CALVIN ABC→D, the average task length is 4.10 and the stage-5 value is 0.675, 5.7%–13.4% higher than the strongest baselines; real-robot clothes folding on AgileX runs at 110 ms/50 steps; concat fusion gains +11.2% over the pure pixel baseline.
- **Motus (Tsinghua / PKU / Horizon Robotics, 2025)**: uses [[Mixture-of-Transformers (MoT)]] to chain a generation expert (Wan 2.2 5B), an action expert, and an understanding expert (Qwen3-VL-2B) through Tri-model Joint Attention, sharing self-attention while each keeps its own FFN; UniDiffuser-style rectified flow assigns independent timesteps to video and action, so that at inference time **a single set of weights switches among five modes: VLA / WM / IDM / VGM / joint prediction**.
- **Motus's latent action construction**: DPFlow computes optical flow → converted to RGB → DC-AE encodes it into 4×512 tokens → projected to **14 dimensions** (matching the typical robot arm action dimensionality); 90% label-free self-supervision + 10% weakly supervised alignment with real actions. It uses Action-Dense Video-Sparse sampling (video frame rate about 1/6 of the action frame rate) to prevent overfitting to video tokens.
- **Motus's numbers**: an average of 87.02% across 50 tasks in RoboTwin 2.0 randomized, 45 points higher than the 43.84% of π₀.₅ (the [[π₀ (pi-0)]] series) and about 14 points higher than X-VLA; real-robot AC-One partial success rate 14.79% → 63.22%; 97.6 SOTA on LIBERO-Long; IDM mode MSE 0.014 (vs. 0.044 for ResNet18+MLP).
- **Shared technical patterns**: both use web-scale video priors to make up for the scarcity of robot data; both use "heterogeneous experts sharing attention while retaining independent FFNs"; both use diffusion/flow-matching action heads; both must handle the frequency mismatch between video frame rate and action chunks.
- **Common shortcomings (explicitly pointed out by the survey)**: nobody has studied the **lower bound on the compression rate of video latent space**, i.e. how many bits/frame are actually enough to preserve action decodability; both also lack a quantification of robustness under out-of-distribution perturbations.
- **Individual limitations**: MoWM's gating weights are fixed, and its latent tokens need an additional 8.04M deconvolutional decoder to be visualized; the scalability of Motus's 14-dimensional latent action to dexterous hands/humanoids is questionable, optical flow is sensitive to reflections and occlusion, and on fine-grained subtasks such as Keyboard the w/o pretrain variant actually comes out ahead (100% vs 82.5%).

## Related Items

- Entities: [[Tsinghua University]] · [[Peking University]] · [[Qwen Team]] · [[V-JEPA 2]] · [[π₀ (pi-0)]] · [[LIBERO]]
- Concepts: [[World Model]] · [[Latent Action Model]] · [[Mixture-of-Transformers (MoT)]] · [[Flow Matching]] · [[Diffusion Policy]] · [[Latent Video Diffusion]] · [[Cross-Embodiment Generalization]] · [[Vision-Language-Action Model (VLA)]]
- [[CALVIN]]
- [[RoboTwin]]
- [[Self-Supervised Learning]]

## Related sources

- Sister survey: [[Survey of Future Frame Prediction and Visual Imagination]] (same batch, focusing on future-frame supervision and sparse imagination)
- [[Comprehensive Survey of World Models for Embodied AI]] · [[World Action Models - A Survey]]
- [[Genie - Generative Interactive Environments]] (a precedent for latent action learning)

> For details, see the original: `source_path`.
