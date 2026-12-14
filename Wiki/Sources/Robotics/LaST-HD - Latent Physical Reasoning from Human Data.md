---
type: source
aliases:
  - LaST-HD
domains: [Robotics]
source_path: "[[Notes_LaST-HD]]"
authors: Jiaming Liu, Yinxi Wang, Chenyang Gu, Siyuan Qian, … Shanghang Zhang (corresponding author)
venue: Technical Report, arXiv 2606.23685 (cs.RO, 2026)
date: 2026-06-22
tags: [vla, human-to-robot, latent-reasoning, world-model, cross-embodiment, flow-matching, dagger]
updated: 2026-06-24
---

## TL;DR

The thesis of LaST-HD: to transfer human-hand demos to robots, geometric/kinematic retargeting alone is not enough; one has to **align at the level of physical dynamics**. The same grasp looks completely different in joint space on a human hand and on a robot arm, but its *physical consequences* on the environment are shared. So instead of imitating human hand joints, it trains an **action-conditioned world model (Ctrl-World) as an "alignment bridge"**: the last-step denoising features from its deepest U-Net layer serve as **domain-invariant latent supervision**, supervising the latent reasoning expert of a "reasoning-before-acting" VLA (cosine loss), while the action expert generates actions with [[Flow Matching]]. It is accompanied by the **OOL Glove** motion-capture glove (<100g / >200Hz / sub-millimeter RMS, 4–5× faster than teleoperation) + a **mixed-to-human recipe** (Stage 1 human-robot mixed co-training, Stage 2 human-hand online correction in failure states = a human-hand version of [[Covariate Shift|DAgger]] + balanced replay). Results: in-domain mean of **0.73** over 6 real-world tasks / 3 embodiments (including a 54-DoF dexterous hand) (π0.5=0.62, LaST₀=0.63, Cosmos-Policy=0.52); **60 human-hand demos ≈ 5× real-robot data**, and **just 20 minutes of human-hand data brings a new scene to >90%**.

## Key Contributions / Claims

- **Pushes "alignment" from the action/representation level to the physical-dynamics level**: it accepts that human-hand and robot action values cannot be aligned, and instead aligns the "forward-dynamics consequences" (world-model latent features). This is orthogonal and complementary to the *numerical action alignment* ([[Camera-Frame Action Representation]]) of [[Qwen-RobotManip]].
- **World model as a "supervision source" rather than a "policy"**: the authors state explicitly that its latent features are not compact enough and that action conditioning causes information leakage, so they take only latent-space supervision and do not output actions directly from it. This is a third usage within [[World Action Model (WAM)]], beyond "post-prediction".
- **Layer-by-layer ablation evidence for implicit alignment**: W/o Latent 60% < SigLIP future features 63% < WM latent features without action conditioning 66% < **action-conditioned WM latent features 73%**.
- **OOL Glove + online correction**: failure states are supplemented with *human-hand* correction demos (not robot teleoperation), with a frozen world model + balanced replay; it takes effect within 1–2 epochs.

## Involved

- Entities: [[Peking University]] · [[Chinese University of Hong Kong]] · [[Physical Intelligence|π₀ (baseline)]]
- Concepts: [[World Model]] · [[World Action Model (WAM)]] · [[Vision-Language-Action Model (VLA)]] · [[Cross-Embodiment Generalization]] · [[Human Data]] · [[Flow Matching]] · [[Latent Dynamics]] · [[Chain-of-Thought|Reasoning-before-Acting]] · [[Inverse Dynamics Model (IDM)]] · [[Teleoperation]]
- [[Motion Retargeting]]

## Related sources

- [[Qwen-RobotManip]] (also tackles human-to-robot cross-embodiment, but takes the numerical action alignment route)
- [[World Action Models - A Survey]] (this paper is a WAM instance of "world model as a supervision source")
- [[Geometric Action Model (GAM)]] · [[DreamGen - Video World Models for Robot Learning]] · [[DreamerV3 - Mastering Diverse Domains through World Models]]

> For details, see the original: `source_path` (with section-by-section PDF page anchors, Tables 1–2, ablation numbers, and Relevant Citations). This card only synthesizes and cross-references; it does not reproduce the full text.
