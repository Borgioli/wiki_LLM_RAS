---
type: entity
category: benchmark
aliases: [LIBERO]
domains: [Robotics]
tags: [entity, benchmark, manipulation, imitation-learning]
updated: 2026-10-16
sources: 15
---

**LIBERO** is an imitation learning benchmark for robot manipulation and lifelong robot learning: it provides a collection of language-conditioned manipulation tasks (multiple suites, multiple tasks, in simulation) and is one of the commonly used evaluations for [[Vision-Language-Action Model (VLA)]] and manipulation policies. [[Geometric Action Model (GAM)]] reaches **97.6%** on LIBERO.

> ⚠️ Note: 97.6% is the score of a dedicated VLA (GAM); in [[Claude Plays Robotics]], an LLM directly controlling the joints achieves only 0–5.5%. These are different control interfaces (dedicated policy vs. direct LLM control), so do not conflate them.

## Key facts

- Type: language-conditioned manipulation benchmark (multi-task suites, simulated environment).
- Use: standard evaluation for [[Vision-Language-Action Model (VLA)]] / [[Imitation Learning]] / world-action policies.

## Related

- [[Vision-Language-Action Model (VLA)]]
- [[Imitation Learning]]
- [[Geometric Action Model (GAM)]]
- [[OpenVLA]]
- [[CALVIN]]
- [[Cholecystectomy]]
- [[Finite Scalar Quantization (FSQ)]]
- [[Layer Skipping]]
- [[ManiSkill]]
- [[RL Post-Training (for VLA)]]
- [[RoboTwin]]
- [[SimplerEnv]]
- [[VIMA]]
- [[WorldArena]]

## Appears in

- [[Geometric Action Model (GAM)]] (97.6%, dedicated VLA)
- [[Claude Plays Robotics]] (direct LLM control 0–5.5%; large improvement after adding MolmoAct VLA supervision)
- [[VPP2]] — ⭐ the clearest example of reporting all three tiers, ID / Pro / OOD, together: ID is 98.8, while the strongest baseline reaches only 11.0 on Pro
- [[La-JEPA - Compact Robot Policies with Latent World Modeling|La-JEPA]] -- discovers and corrects instruction contamination in LIBERO-Plus, and re-evaluates several open-source baselines
