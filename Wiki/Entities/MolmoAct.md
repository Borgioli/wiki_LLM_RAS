---
type: entity
category: system
aliases: [MolmoAct VLA]
domains: [Robotics]
tags: [VLA, manipulation, policy, open-model]
updated: 2026-07-14
sources: 1
---

MolmoAct is a [[Vision-Language-Action Model (VLA)]] (from the lineage of Allen AI's Molmo vision-language models) that extends a pretrained VLM into a manipulation policy capable of outputting robot actions.

## Key facts
- It follows the open VLA approach of "VLM backbone + action output" (cf. [[OpenVLA]] / [[RT-2]] / [[π₀ (pi-0)|pi-0]]) and can serve as a pretrained manipulation policy under high-level supervision.
- In [[Claude Plays Robotics]], it acts as the **high-level manipulation interface**: the LLM does not control the joints directly, but instead supervises MolmoAct, a pretrained policy, and decides when to accept or veto its suggestions. This policy-control configuration lets newer-generation models achieve far higher success rates on [[LIBERO]] grasping than with direct control, making it a key instance supporting the claim that "the control interface determines how strong or weak a model is".

## Related
- [[Vision-Language-Action Model (VLA)]]
- [[OpenVLA]]
- [[Robot Manipulation]]
- [[LIBERO]]
- [[Action Tokenization]]

## Appears in
- [[Claude Plays Robotics]]
