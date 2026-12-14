---
type: entity
category: system
aliases:
  - ACT
  - Action Chunking with Transformers
  - ACT / ALOHA
domains:
  - Surgery Robotics
  - Robotics
tags: []
updated: 2026-09-20
sources: 11
---

A low-cost bimanual fine manipulation system jointly released by [[Stanford University]], UCB, and Meta. It combines a CVAE with the [[Action Chunking]] mechanism, is a milestone for [[Imitation Learning]] in the field of [[Robot Manipulation]], and is also a direct predecessor of [[π₀ (pi-0)]].

## Key facts

- **Core idea**: [[Action Chunking]] — the policy predicts a sequence of *k* action steps at once instead of deciding frame by frame, which greatly reduces [[Covariate Shift]] and smooths motion trajectories.
- **Architecture**: a CVAE encoder distills a style latent variable from demonstrations → a [[Transformer]] decoder generates action chunks; at inference time the CVAE encoder is discarded and only the decoder is used.
- **Hardware**: paired with ALOHA (A Low-cost Open-source Hardware System for Bimanual Teleoperation), a low-cost bimanual platform at about $20k USD per set.
- **Data efficiency**: 50 human teleoperated demonstrations are enough to learn millimeter-level fine manipulation tasks (picking up napkins, pulling out an egg yolk separator, etc.).
- **Temporal resolution**: 50 Hz control frequency, close to that of [[π₀ (pi-0)]], although the latter extends to more complex multi-stage tasks.
- **Authors**: [[Tony Zhao]] (first author), [[Sergey Levine]], et al.; published at RSS 2023.
- [[MimicGen]] can use ACT demonstrations to automatically augment them into large-scale synthetic trajectory datasets.

## Related

- [[Action Chunking]] — the core mechanism concept of ACT
- [[Imitation Learning]] — ACT belongs to the behavior cloning framework
- [[Covariate Shift]] — one of the main motivations for Action Chunking
- [[Diffusion Policy]] — a parallel manipulation policy paradigm from the same period, modeling multimodal action distributions with diffusion models
- [[π₀ (pi-0)]] — directly inherits the Action Chunking idea and extends it to [[Flow Matching]] + VLA
- [[Transformer]] — decoder backbone
- [[Vision-Language-Action Model (VLA)]] — ACT is an embodiment-side implementation of early VLA ideas
- [[Tony Zhao]] — first author
- [[Sergey Levine]] — co-author
- [[Stanford University]] — primary affiliated institution
- [[MimicGen]] — can augment synthetic data from ACT demonstrations
- [[Open X-Embodiment]] — includes ALOHA/ACT-related trajectory data
- [[GR00T N1]] — a later general-purpose humanoid policy head that continues the Action Chunking tradition
- [[Variational Autoencoder (VAE)]]

## Appears in

- [[GAIL - Generative Adversarial Imitation Learning]]
- [[Comprehensive Survey on a Unified Understanding of Robot Manipulation]]
- [[Overcoming Imperfect Kinematics via Sim-to-Real Visuomotor Learning]] — both the inspiration for the student architecture (4 enc + 1 dec Transformer, multimodal tokenization) and the baseline in the camera viewpoint perturbation experiment (15% vs. 40% for the proposed method at ±10°; the comparison is not entirely like-for-like)
- [[SurgiPose - Surgical Tool Kinematics from Monocular Video]] — downstream policy (ACT + SRT hybrid-relative actions + wrist cameras); trained on video-estimated kinematics, it succeeded 7/10 and 6/10, versus 10/10 and 8/10 with the ground-truth version
- [[Surgical Robot Transformer (SRT)]] — the main policy on the dVRK (chunk 100, 4 image streams, no proprioceptive input); clearly stronger than Diffusion Policy under the same setup
- [[CLAW - Continuous Latent Action World Models|CLAW]] (UChicago + TTIC 2026-06: continuous 32-dimensional latent actions + a gradient-reversal adversarial pathway in place of the VQ bottleneck; Crafter planning 68.33 %, 26.67 % with the adversarial term removed)
