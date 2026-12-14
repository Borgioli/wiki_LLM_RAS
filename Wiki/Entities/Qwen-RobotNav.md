---
type: entity
category: system
aliases: [Qwen-RobotNav, Tongyi Navigation]
domains: [Robotics]
tags: [entity, system, navigation, vln, agentic, qwen-robot]
updated: 2026-06-21
sources: 3
---

The navigation model of the [[Qwen Team]] Qwen-Robot Suite: a scalable navigation foundation model built on [[Qwen-VL|Qwen3-VL]] that unifies VLN / PointNav / ObjNav / Tracking / autonomous driving into 8-waypoint trajectory regression.

## Key facts
- **Core claim**: multi-task navigation is a problem of observation context modeling. The model exposes a parameterized observation encoding interface (token budget B, temporal decay γ, per-camera weights, sampling mode), and randomization during training allows an upper-level agent to reconfigure it arbitrarily at inference time with zero architectural changes.
- The same weights switch zero-shot between global-history and recency modes; camera/temporal identity is expressed with natural-language tags, and cross-[[Embodiment]] differences are distinguished by the prompt alone.
- **SOTA**: VLN-CE RxR 76.5% SR, EVT-Bench 90.0% TR, NAVSIM 91.4 PDMS, HM3Dv2 ObjNav 75.6% (RGB only).
- **Agentic system**: upper-level Qwen3.6-Plus planning + RobotNav reactive executor + two-tier memory (trajectory evidence + evidence notebook); on EQA it beats prior work by +10.8%/+15.4% with 77% fewer steps (−77%).
- In contrast to [[NavFoM]] (uniform subsampling) / ABot-N0 (sliding window), it argues for "controllable context vs. fixed strategy".

## Related
- [[Qwen Team]] · [[Qwen-VL]]
- [[Qwen-RobotManip]] · [[Qwen-RobotWorld]] (same suite)
- [[NavFoM]]
- [[Visual Language Navigation]] · [[Cross-Embodiment Generalization]] · [[Foundation Model]] · [[Agent Loop]]

## Appears in
- [[Qwen-RobotNav (paper)]] (source card)
- [[Robotics]]
