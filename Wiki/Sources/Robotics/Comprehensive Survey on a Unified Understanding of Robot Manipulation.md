---
type: source
domains: [Robotics]
source_path: "[[Notes_Towards a Unified Understanding of Robot Manipulation A Comprehensive Survey]]"
authors: Shuanghao Bai, Wenxuan Song, Jiayi Chen et al.
venue: arXiv:2510.10903v1
date: 2025-10
tags: [manipulation, survey, VLA, diffusion-policy, embodied-AI]
updated: 2026-06-04
---

## TL;DR

Jointly produced by XJTU, HKUST(GZ), Westlake University, PKU and others, with 182 pages and ~1200 references, this is currently the most panoramic survey of the manipulation field. Its value lies in serving as a navigation map rather than in depth: the VLA taxonomy figure (Fig.16), the policy decoder taxonomy figure (Fig.19) and the data utilization taxonomy figure (Fig.20) are the best references for a map of the field. It comes with the Graph_Unified_Manipulation_Survey connection graph (~75 nodes).

## Key Contributions / Claims

- Unified taxonomy: task type × high-level planning × low-level control × data bottleneck × generalization
- A new four-way division of low-level control: learning strategy × input modeling × latent learning × policy learning
- [[Diffusion Policy]] is the central node of the graph (19 direct derivatives), followed by [[ACT]] (9)
- RT-1 → RT-2 → OpenVLA is the trunk of the VLA lineage; MimicGen is the root node of synthetic data expansion
- Main bottlenecks: data (collection + utilization) and generalization (environment / task / cross-embodiment)

## Related

- Entities: [[RT-2]] · [[OpenVLA]] · [[Diffusion Policy]] · [[ACT]] · [[MimicGen]] · [[SayCan]]
- Concepts: [[Robot Manipulation]] · [[Imitation Learning]] · [[Cross-Embodiment Generalization]] · [[Dexterous Manipulation]]
- [[CALVIN]]
- [[Residual Reinforcement Learning]]

## Related sources

- [[VLA Model Survey - An Action Tokenization Perspective]]
- [[Survey of Real-World DRL Robotics Successes]]

> For details, see the original: Notes_Towards a Unified Understanding of Robot Manipulation A Comprehensive Survey.md
