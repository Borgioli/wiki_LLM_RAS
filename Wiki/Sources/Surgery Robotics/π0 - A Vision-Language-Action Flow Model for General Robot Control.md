---
type: source
domains: [Surgery Robotics, Robotics]
source_path: "[[Notes_π0 - A Vision-Language-Action Flow Model for General Robot Control]]"
authors: Kevin Black, Noah Brown, Danny Driess, Chelsea Finn, Sergey Levine, et al. (Physical Intelligence)
venue: arXiv 2410.24164 (Physical Intelligence tech report)
date: 2026-01-08
tags: [vla, vla-foundations, plwm-background, flow-matching, action-chunking, cross-embodiment, robot-foundation-model, milestone-paper]
updated: 2026-07-23
aliases: [π0 paper, pi0 paper]
---
## TL;DR

Physical Intelligence's general-purpose robot **foundation model**: it takes a pretrained VLM (**PaliGemma 3B**) as the backbone, attaches an **action expert with separate weights (≈300M)** on top, and uses **conditional flow matching** to directly model the continuous action distribution (about 3.3B in total). Unlike the discrete autoregressive tokens of RT-2 / OpenVLA, π₀ outputs a continuous action chunk of length H=50 in parallel in a single pass, paired with 50 Hz high-frequency control, and is designed specifically for dexterous, fine manipulation. Training follows an LLM-style two-stage scheme of pre-training (903M self-collected timesteps + 9.1% open-source, 10,000+ hours) → post-training: out-of-box it outperforms OpenVLA / Octo; on new dexterous tasks it is overall better than OpenVLA / Octo / ACT / Diffusion Policy; on complex multi-stage tasks it is mainly compared against its own ablations (often about 2× from-scratch).

## Key Contributions / Claims

- In the VLA lineage, **the first serious combination of a flow-matching action head with large-scale cross-embodiment pre-training** -- it is one of the conceptual templates for Cosmos-H-Surgical's use of flow matching to generate actions/frames.
- Continuous actions are essential for fine surgical manipulation: flow matching produces an entire chunk in parallel in one pass, with only 10 Euler integration steps (OT straight-line paths), simultaneously resolving the triple bottleneck of discretization: precision, frequency, and multimodality.
- The **separate weights of the action expert** (two-element MoE) protect the VLM's internet-scale semantic priors from being washed out by robot data, with dedicated weights for learning high-frequency motion.
- pre-train/post-train + cross-embodiment (zero-padding to 18 dimensions + $n^{0.43}$ frequency-based down-weighting, with single-arm/dual-arm/mobile manipulators jointly training one model) -- this is precisely the parent paradigm for surgery of "broad, heterogeneous pre-training as the foundation + a small amount of high-quality data for specialization".

## Related Items

- Entities: [[π₀ (pi-0)]] · [[Physical Intelligence]] · [[Open X-Embodiment]] · [[Sergey Levine]] · [[Chelsea Finn]]
- Concepts: [[Vision-Language-Action Model (VLA)]] · [[Flow Matching]] · [[Action Chunking]] · [[Cross-Embodiment Generalization]] · [[Imitation Learning]]
- [[RL Post-Training (for VLA)]]

## Related sources

- VLA lineage: predecessor [[OpenVLA - An Open-Source Vision-Language-Action Model]] → **π₀** → [[GR00T N1 - An Open Foundation Model for Generalist Humanoid Robots]]; starting point [[RT-1 - Robotics Transformer for Real-World Control at Scale]] / [[RT-2 - Vision-Language-Action Models Transfer Web Knowledge to Robotic Control]]
- Mathematical foundation: [[Flow Matching for Generative Modeling]]
- Surgical application: [[Cosmos-H-Surgical]] (the supplementary material shows that its VLA conclusions hold consistently on π₀.₅) · Roadmap [[Background Roadmap - PLWM Getting-Started Roadmap]] · [[Notes - Predictive Latent World Models]]

> See the original for details. Frozen (codex review + PDF verification, 2026-07-23).
