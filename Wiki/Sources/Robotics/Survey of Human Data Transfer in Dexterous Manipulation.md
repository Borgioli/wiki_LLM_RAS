---
type: source
domains: [Robotics]
source_path: "[[Robotics/Papers/Dexterous Manipulation/_SURVEY]]"
authors:
venue:
date:
tags: [survey, dexterous-manipulation, human-data, retargeting, egocentric-video]
updated: 2026-08-03
---

## TL;DR

A self-written survey in the vault covering five papers (DexUMI / DexMimicGen / VideoManip / EgoScale / UniDex), built around a single question: **how to turn human hand data, at scale, into policies for multi-fingered dexterous hands**. The five papers bridge the embodiment gap from five different entry points: a hardware exoskeleton, simulation data synthesis, RGB-only video reconstruction, scaling laws for large-scale pretraining, and a unified action space. Their shared conclusion is that the bottleneck in dexterous manipulation has moved from "algorithms" to "data sources and embodiment alignment".

## Key Contributions / Claims

- **DexUMI (Xu et al., CoRL 2025)**: wearable exoskeleton + visual replacement (SAM2 segmentation + ProPainter inpainting + compositing the robot hand). Bi-level optimization adjusts both joint positions and link lengths to align the fingertip workspace; **reading joint angles directly from encoders is more accurate than visual retargeting**, and relative fingertip trajectories are more robust than absolute positions. Averages 86% over 4 tasks, with data collection **3.2×** as efficient as teleoperation.
- **DexMimicGen (Jiang et al., ICRA 2025)**: extends [[MimicGen]] to bimanual dexterous settings, defines three subtask types (Parallel / Coordination / Sequential), and uses SE(3) equivariance to synthesize **21K** simulation demonstrations from ~60 source demonstrations; real-world Can Sorting goes from 0% → **90%**.
- **VideoManip (Chen et al., 2026)**: device-free; reconstructs explicit 3D hand-object trajectories from RGB-only video (MoGe-2 + HaMeR + FoundationPose + ContactOpt), then trains DP3. Averages 62.86% over 7 real-robot tasks, beating the retargeting baseline by 15.87%; argues that **explicit 3D reconstruction + contact optimization > the hallucinations of video generation**.
- **EgoScale (NVIDIA, 2026)**: a **20,854-hour** egocentric pretraining set (20× larger than prior ones), in three stages (VLA pretraining on human video → alignment with 50h of human + 4h of robot data → downstream fine-tuning). It reports a clean log-linear **scaling law** `L = 0.024 − 0.003·ln(D)` (R²=0.9983), +54% in average downstream success rate, and +30% when transferred across embodiments to the three-fingered hand of the Unitree G1.
- **UniDex (Zhang et al., 2026)**: an aggregated dataset of 9M frames / 52K trajectories / 8 hand types + the **FAAS function-actuator-aligned action space** (82-dimensional) + a 3D VLA (Uni3D + Gemma + [[Flow Matching]]). Task Progress of 81% on 5 tool-use tasks, twice the 38% of [[π₀ (pi-0)]]; 60% zero-shot from Inspire → Oymotion.
- **Convergence on a common tech stack**: retargeting, egocentric video, hand pose estimation (HaMeR / WiLoR / Manus gloves), [[Diffusion Policy]] and VLA action heads, SAM2 visual domain adaptation, DemoGen spatial augmentation.
- **Common shortcomings**: the tactile modality is generally missing or suffers from drift; all are limited to tabletop workspaces; none handles the combination of both hands + multiple objects + whole-body locomotion; in reconstruction-based methods, errors accumulate along the cascade.

## Related

- Entities: [[MimicGen]] · [[NVIDIA]] · [[UMI]] · [[GR00T N1]] · [[π₀ (pi-0)]] · [[Danfei Xu]]
- Concepts: [[Dexterous Manipulation]] · [[Human Data]] · [[Teleoperation]] · [[Imitation Learning]] · [[Cross-Embodiment Generalization]] · [[Scaling Laws]] · [[Diffusion Policy]] · [[Flow Matching]] · [[Tactile Sensing]]
- [[DexMimicGen]]
- [[Egocentric Video]]
- [[Embodiment Gap]]
- [[Motion Retargeting]]
- [[Segment Anything (SAM)]]

## Related sources

- Surveys in the same domain: [[Survey 04 - Manipulation]] (a survey of 9 manipulation papers, including a section on IL for dexterous hands)
- Architecture side: [[Survey of VLA Papers]] (the action heads / pretraining recipes of the five papers here mostly come from that line of work)
- Human data: [[LaST-HD - Latent Physical Reasoning from Human Data]]
- Foundation models: [[GR00T N1 - An Open Foundation Model for Generalist Humanoid Robots]] · [[π0 - A Vision-Language-Action Flow Model for General Robot Control]]

> For details, see the original: `source_path`.
