---
type: source
domains: [Robotics]
source_path: "[[Notes_Deep Reinforcement Learning for Robotics A Survey of Real-World Successes]]"
authors: Chen Tang, Ben Abbatematteo, Jiaheng Hu, Rohan Chandra, Roberto Martín-Martín, Peter Stone
venue: arXiv:2408.03539v3
date: 2024-09
tags: [DRL, reinforcement-learning, sim-to-real, locomotion, survey]
updated: 2026-06-04
---

## TL;DR

Produced by UT Austin + Sony AI, this is the only survey dedicated to **real-world hardware validation** of DRL (2019–2024). Its core contributions are a 4-axis taxonomy (competency × problem formulation × solution approach × level of maturity) and an L0–L5 maturity scale. Main finding: mature DRL success stories share an extremely convergent "recipe", and breaking out of that recipe is where the research opportunities lie.

## Key Contributions / Claims

- L0–L5 maturity scale: quadruped locomotion has reached L4–L5 (commercialized by ANYbotics and Boston Dynamics); manipulation is still at L1–L3
- Recipe for success: zero-shot sim-to-real + PPO (on-policy) + dense shaped rewards + [[Privileged Learning|privileged learning]] teacher/student + [[Domain Randomization]] + curriculum learning
- Quadrotor flight control is strong but covers narrow scenarios; bipedal maturity is significantly lower than quadrupedal
- In manipulation, sim-to-real succeeds on constrained tasks (assembly, in-hand manipulation); open-world pick-and-place remains extremely challenging
- Where the recipe fails (no good simulator, rewards hard to shape) is where the research opportunities are

## Related Topics

- Entities: [[ANYmal]] · [[OpenAI Dactyl]]
- Concepts: [[Deep Reinforcement Learning]] · [[Sim-to-Real Transfer]] · [[Privileged Learning]] · [[Domain Randomization]] · [[Locomotion]]
- [[Human-Robot Collaboration (HRC)]]
- [[Residual Reinforcement Learning]]
- [[Claude (Anthropic)|Claude]]

## Related sources

- [[Comprehensive Survey on a Unified Understanding of Robot Manipulation]]
- [[Topic-by-Topic Survey Suite]]
- [[Claude Plays Robotics]] ("the control interface determines maturity" can be compared with the L0–L5 maturity levels)

> For details, see the original: Notes_Deep Reinforcement Learning for Robotics A Survey of Real-World Successes.md
