---
type: source
domains: [Robotics]
source_path: "[[Notes_A Survey on Vision-Language-Action Models An Action Tokenization Perspective]]"
authors: Yifan Zhong et al.
venue: arXiv:2507.01925
date: 2025-07
tags: [VLA, action-tokenization, survey]
updated: 2026-06-04
---

## TL;DR

The most systematic survey in the VLA field, from the PKU-PsiBot Joint Laboratory at Peking University (70 pages, 320 references). Core insight: all VLA models, however different their architectures, can be abstracted as an "action tokenization pipeline"; they differ in how action tokens are defined and represented. This abstraction places SayCan, OpenVLA, π₀ and DriveVLM in a single coordinate system for comparison.

## Key Contributions / Claims

- Proposes an 8-category taxonomy of action tokens: language description, code, [[Affordance|affordance]], trajectory, goal state, latent representation, raw action, reasoning
- Three-tier data pyramid: web/human videos (bottom) → simulation synthesis (middle) → real robot data (top); OXE ≈ 1/200,000 of LLM corpora
- Recommended hierarchical VLA architecture: language + code (top-level planning) → affordance + trajectory + goal state (mid-level grounding) → raw action (low-level execution)
- 6 major future directions: token synthesis, VLA→Agent, IL→RL, full dexterity, safety alignment, data scalability

## Involves

- Entities: [[RT-2]] · [[OpenVLA]] · [[π₀ (pi-0)|pi-0]] · [[SayCan]] · [[GR00T N1]] · [[Open X-Embodiment]]
- Concepts: [[Vision-Language-Action Model]] · [[Action Tokenization]] · [[Imitation Learning]] · [[Flow Matching]] · [[Affordance]]

## Related sources

- [[Comprehensive Survey of World Models for Embodied AI]]
- [[Comprehensive Survey on a Unified Understanding of Robot Manipulation]]
- [[Claude Plays Robotics]] (uses VLA/MolmoAct as the high-level manipulation interface for the LLM)

> For details, see the original: Notes_A Survey on Vision-Language-Action Models An Action Tokenization Perspective.md
