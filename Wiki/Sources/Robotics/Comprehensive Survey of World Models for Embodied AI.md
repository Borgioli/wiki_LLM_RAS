---
type: source
domains: [Robotics]
source_path: "[[Notes_A Comprehensive Survey on World Models for Embodied AI]]"
authors: Xinqing Li, Xin He, Le Zhang, Min Wu, Xiaoli Li, Yun Liu
venue: arXiv:2510.16732v2
date: 2025-11
tags: [world-model, embodied-AI, survey, diffusion, RSSM, 3DGS]
updated: 2026-06-04
---

## TL;DR

Jointly produced by Nankai, UESTC, A\*STAR and other institutions, this is the first survey to propose a **unified three-axis taxonomy** for world models in robotics and autonomous driving. The three axes are: functionality (decision-coupled vs. general-purpose), temporal modeling (sequential inference vs. global difference prediction), and spatial representation (global latent vector → token sequence → spatial latent grid → decomposed rendering/3DGS). It includes comparison tables of ~80 representative models.

## Key Contributions / Claims

- The three-axis coordinate system assigns any model a label such as "Dec/Seq/GLV", enabling side-by-side comparison of methods from different fields
- The RSSM lineage (PlaNet → Dreamer v1–v3) is still evolving, but the focus has shifted to transferability and language conditioning
- Tokenization is the mainstream trend for Dec/Glo; Diffusion+DiT dominates large-scale general-purpose video generation
- 3DGS / NeRF decomposed rendering is the high-fidelity frontier, but scales poorly to dynamic scenes
- Mamba/SSM is emerging as a third class of backbone architecture, offering linear-time long-horizon temporal modeling
- Open challenges: data fragmentation, real-time inference cost of Transformer/Diffusion, error accumulation

## Involves

- Entities: [[Dreamer]] · [[V-JEPA 2]] · [[ManiGaussian]]
- Concepts: [[World Model]] · [[Sim-to-Real Transfer]] · [[Diffusion Policy]] · [[Chain-of-Thought for Robotics]]

## Related sources

- [[VLA Model Survey - An Action Tokenization Perspective]]
- [[Comprehensive Survey on a Unified Understanding of Robot Manipulation]]

> For details, see the original: Notes_A Comprehensive Survey on World Models for Embodied AI.md
