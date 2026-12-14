---
type: source
domains: [Surgery Robotics, Robotics]
source_path: "[[Notes_GR00T N1 - An Open Foundation Model for Generalist Humanoid Robots]]"
authors: Johan Bjorck, Fernando Castañeda, Nikita Cherniadev, Yuke Zhu, Linxi "Jim" Fan, et al. (NVIDIA; the only affiliation on the PDF cover is NVIDIA, GEAR Lab to be verified)
venue: arXiv 2503.14734 (NVIDIA technical report)
date: 2025-03-27
tags: [vla, vla-foundations, plwm-background, dual-system, diffusion-transformer, flow-matching, latent-action, data-pyramid, cross-embodiment, humanoid]
updated: 2026-07-23
aliases: [GR00T N1 Paper, Isaac GR00T]
---
## TL;DR

NVIDIA's open-source **foundation model for humanoid robots** (a VLA), built around a **dual-system architecture**: System-2 is a pretrained VLM (Eagle-2) that does slow thinking and interprets vision and language; System-1 is a diffusion transformer (DiT) + flow matching that produces fast actions, outputting motor commands at high frequency; the two systems are trained jointly end to end. To get around the fact that "there is no internet-scale data for humanoids" (data island), it proposes a **data pyramid**: bottom = human egocentric video + web, middle = simulation (DexMimicGen) + neural trajectories (synthetic robot video produced by video generation), top = scarce real-robot teleoperation; for video without action labels, it uses **latent action (LAPA/VQ-VAE) + IDM** to back-label pseudo-actions and feed them into training. **This is the direct predecessor of Cosmos-H-Surgical, whose VLA policy is precisely GR00T N1.5.**

## Key Contributions / Claims

- **Cosmos-H-Surgical directly uses GR00T N1.5 as its policy backbone** (input frame + prompt + state → 16 future frames × 20-dimensional bimanual actions); you need to read GR00T to understand what the surgical policy head is doing.
- **Dual-system "slow planning + fast execution"** is a natural counterpart to surgery's "first work out where to suture, then fine-tune the instruments at high frequency"; the flow-matching action head is inherited from π₀, with low latency at K=4 steps.
- **Data pyramid + two back-labeling routes** (latent action is cross-embodiment and needs no ground truth; IDM is trained on real-robot data and is embodiment-specific) = a template for solving surgical data scarcity, and exactly the methodological blueprint for Cosmos-H's use of SATA video + IDM pseudo-kinematics.
- **On average ahead of** Diffusion Policy / BC-Transformer in both the mean over three simulation benchmarks and the mean on the real GR-1 (with exceptions on individual tasks); outstanding data efficiency: 10% of real-robot data (42.6%) ≈ Diffusion Policy with the full data (46.4%), which is the most desirable property for surgery, where real-robot data is absurdly expensive.

## Related

- Entities: [[GR00T N1]] · [[NVIDIA]] · [[Open X-Embodiment]] · [[Isaac Sim]] · [[Genie]]
- Concepts: [[Vision-Language-Action Model (VLA)]] · [[Flow Matching]] · [[Diffusion Transformer (DiT)]] · [[Latent Action Model]] · [[Inverse Dynamics Model (IDM)]] · [[World Model]] · [[Action Chunking]] · [[Cross-Embodiment Generalization]]
- [[DexMimicGen]]
- [[Dual-System Architecture (System 1 - System 2)]]

## Related sources

- VLA lineage: predecessor [[π0 - A Vision-Language-Action Flow Model for General Robot Control]] → **GR00T N1**; starting points [[RT-1 - Robotics Transformer for Real-World Control at Scale]] / [[RT-2 - Vision-Language-Action Models Transfer Web Knowledge to Robotic Control]] / [[OpenVLA - An Open-Source Vision-Language-Action Model]]
- Direct downstream surgical closed loop: [[Cosmos-H-Surgical]] (VLA policy = GR00T N1.5)
- Parent paradigm of neural trajectories: [[DreamGen - Video World Models for Robot Learning]] · close relative of latent action: [[Genie - Generative Interactive Environments]]
- Roadmap / surveys: [[Background Roadmap - PLWM Getting-Started Roadmap]] · [[Notes - Predictive Latent World Models]]

> See the original for details. Frozen (codex review + PDF check, 2026-07-23).
