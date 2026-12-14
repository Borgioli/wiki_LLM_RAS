---
type: entity
category: system
aliases: [OpenAI Dactyl, Dactyl, Dexterous Hand In-Hand]
domains: [Robotics]
tags: [entity, robotics, dexterous-manipulation, DRL, sim-to-real]
updated: 2026-06-08
sources: 1
---
OpenAI's dexterous manipulation system that uses the Shadow Hand for in-hand object reorientation. It is a landmark example of DRL + sim-to-real succeeding on a constrained, high-DoF manipulation task.

## Key facts
- Task: rotating a block/object to a target pose with a single hand (in-hand reorientation), using a 24+ DoF dexterous hand, trained purely in simulation and then transferred zero-shot to a real Shadow Hand.
- **Core techniques**: PPO + large-scale [[Domain Randomization]] (ADR, automatic domain randomization) + [[Privileged Learning]]; follow-up work (solving the Rubik's Cube) raised the task difficulty.
- Stands for the conclusion that "sim-to-real can succeed on constrained tasks (assembly, in-hand manipulation)"; however, open-world pick-and-place remains extremely challenging and is highly sensitive to simulator quality and reward shaping.
- A foundational demo of the DRL approach to [[Dexterous Manipulation]], sharing the same sim-to-real recipe as [[ANYmal]] (on the locomotion side).

## Related
- [[Dexterous Manipulation]]
- [[Deep Reinforcement Learning]]
- [[Sim-to-Real Transfer]]
- [[Domain Randomization]]
- [[Privileged Learning]]
- [[ANYmal]] — the locomotion-side counterpart using the same recipe

## Appears in
- [[Survey of Real-World DRL Robotics Successes]]
- [[Robotics]]
