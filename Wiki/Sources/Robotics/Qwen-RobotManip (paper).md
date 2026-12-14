---
type: source
aliases: [Qwen-RobotManip, Qwen RobotManip, Tongyi Manipulation]
domains: [Robotics]
source_path: "[[Notes_Qwen-RobotManip]]"
authors: Qwen Team (Alibaba Tongyi Lab)
venue: Technical Report (Qwen-Robot Suite), Alibaba — 2026-06-16
date: 2026-06-16
tags: [qwen-robot, vla, manipulation, cross-embodiment, alignment, flow-matching, camera-frame-delta-pose, ood-evaluation]
updated: 2026-06-21
---
> This card is the **paper source card** for [[Qwen-RobotManip]]; for the **entity page** of the same name (a summary of model facts), see [[Qwen-RobotManip]] (Entities/).


## TL;DR

The thesis of [[Qwen-RobotManip]] is **"alignment first, then scale" (alignment is a prerequisite for data scaling)**: if the same physical action is numerically inconsistent across heterogeneous embodiments, adding data only produces interference rather than synergy. It attaches a [[Flow Matching]] [[Diffusion Transformer (DiT)|DiT]] action expert to [[Qwen-VL|Qwen3.5-4B]] and proposes **unified alignment along three dimensions**: (1) representation: an 80-dimensional canonical state-action vector + per-dim binary mask; (2) motion: [[Camera-Frame Action Representation|camera-frame delta pose]] (visually similar actions → numerically close) + CaPE; (3) behavior: [[In-Context Policy Adaptation]] (history serves as an implicit embodiment identifier). Human-to-robot synthesis renders ~1,933h of human hand demos into ~24,808h across 15 platforms, building up ~38,100h from a **manipulation corpus that is purely open-source, with zero private collection**. It finds that **standard benchmarks cannot measure the value of pretraining**, and switches to an OOD suite + the newly proposed RoboTwin-IF/XE. It surpasses π₀.₅ across the board and ranks **first** among generalists on [[RoboChallenge]] Table30-v1 (45%/59.83). It is the "manipulation leg" of the [[Qwen Team]] Qwen-Robot trio.

## Key contributions / claims

- **Alignment = prerequisite for scaling (core claim, confirmed by ablation)**: with a unified representation, OOD MSE decreases log-linearly with data and downstream SR rises monotonically; without UnifiedSpace, the scaling curve collapses. [[Scaling Laws]] in [[Robot Manipulation]] only hold after alignment.
- **[[Camera-Frame Action Representation]]**: EEF actions are expressed in the camera frame, so actions that look similar in the image are numerically close → on RoboTwin-XE zero-shot cross-embodiment, EEF is higher overall than joint-space and 3.2× higher than π₀.₅.
- **[[In-Context Policy Adaptation]]**: uses the most recent H executed chunks as a behavioral profile of the current episode, with no parameter updates; stochastic context sampling prevents the "copy the most recent action" shortcut.
- **Evaluation methodology contribution**: argues that standard in-distribution benchmarks cannot measure the value of pretraining (training from scratch can catch up), and that OOD is the true north star; newly proposes RoboTwin-IF (diagnoses genuine language conditioning, guards against VLA-to-VA degradation) / RoboTwin-XE (cross-embodiment zero-shot).
- **Zero private data**: human-to-robot synthesis ([[Open X-Embodiment]] + EgoDex/VITRA/EgoVerse human hand videos → 15 platforms) + five-stage curation.
- **Emergent capabilities**: zero-shot instruction following, robustness to perturbations, bimanual coordination, **autonomous retry and error correction**.
- **Limitations**: depends on camera intrinsic and extrinsic calibration; in-context adaptation requires more denoising steps and is hesitant at the start; precise contact-rich tasks remain weak.

## Related

- Entities: [[Qwen Team]] · [[Qwen-RobotNav]] · [[Qwen-RobotWorld]] · [[Qwen-VL]] · [[RoboChallenge]] · [[π₀ (pi-0)]] · [[GR00T N1]] · [[Open X-Embodiment]]
- Concepts: [[Vision-Language-Action Model (VLA)]] · [[Camera-Frame Action Representation]] · [[In-Context Policy Adaptation]] · [[Cross-Embodiment Generalization]] · [[Flow Matching]] · [[Diffusion Transformer (DiT)]] · [[Foundation Model]] · [[Scaling Laws]] · [[Human Data]] · [[Sim-to-Real Transfer]] · [[Supervised Fine-Tuning]]
- [[EgoVerse]]
- [[RoboTwin]]

## Related sources

- [[Qwen-RobotNav]] · [[Qwen-RobotWorld]] (same suite) · [[VLA Model Survey - An Action Tokenization Perspective]] · [[Comprehensive Survey on a Unified Understanding of Robot Manipulation]] · [[Geometric Action Model (GAM)]]

> For details, see the original: `source_path` (includes section-by-section PDF page anchors, Eq.1–13, Table 1–20). This card only synthesizes and cross-references; it does not reproduce the full text.
