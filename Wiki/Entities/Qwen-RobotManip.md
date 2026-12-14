---
type: entity
category: system
aliases: [Qwen-RobotManip, Tongyi Manipulation]
domains: [Robotics]
tags: [entity, system, vla, manipulation, cross-embodiment, qwen-robot]
updated: 2026-06-21
sources: 4
---

The manipulation model of the [[Qwen Team]] Qwen-Robot Suite: a general-purpose [[Vision-Language-Action Model (VLA)|VLA]] foundation model built on [[Qwen-VL|Qwen3.5-4B]] + a [[Flow Matching]] [[Diffusion Transformer (DiT)|DiT]] action expert.

## Key facts
- **Core claim**: "alignment first, then scale" — alignment is a prerequisite for data scaling; if actions from heterogeneous embodiments are numerically inconsistent, adding data = interference.
- **Three-dimensional alignment**: an 80-dim canonical state-action vector (representation) + [[Camera-Frame Action Representation|camera-frame delta pose]] + CaPE (motion) + [[In-Context Policy Adaptation]] (behavior).
- **Data**: human-to-robot synthesis renders ~1,933h of human hand demos into ~24,808h across 15 platforms; the manipulation corpus is purely open-source with zero private collection, ~38,100h.
- **OOD evaluation**: outperforms π₀.₅ across the board (C2R Hard +21.5, RoboTwin-IF +22.6, cross-embodiment 3.2×); **first place** among generalists on [[RoboChallenge]] Table30-v1 (45%/59.83); real-robot ID 88.6% / OOD 87.5%.
- Argues that standard benchmarks cannot measure the value of pretraining + introduces the new benchmarks RoboTwin-IF / RoboTwin-XE.

## Related
- [[Qwen Team]] · [[Qwen-VL]]
- [[Qwen-RobotNav]] · [[Qwen-RobotWorld]] (same suite)
- [[π₀ (pi-0)]] · [[GR00T N1]] · [[RoboChallenge]] · [[Open X-Embodiment]]
- [[Vision-Language-Action Model (VLA)]] · [[Camera-Frame Action Representation]] · [[In-Context Policy Adaptation]] · [[Cross-Embodiment Generalization]] · [[Flow Matching]]
- [[EgoVerse]]

## Appears in
- [[Qwen-RobotManip (paper)]] (source card)
- [[Robotics]]
