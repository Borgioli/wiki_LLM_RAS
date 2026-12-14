---
type: entity
category: system
aliases: [Unitree G1, G1, Unitree G1 humanoid]
domains: [Robotics]
tags: [humanoid, legged-robot, whole-body-control, hardware]
updated: 2026-10-26
sources: 4
---

Unitree G1 is a low-cost 29-DoF humanoid robot from Unitree Robotics. It is an affordable platform for academic research on [[Humanoid Robotics]] whole-body control (WBC) and humanoid locomotion, and belongs to the same family as the quadruped [[Unitree Go2]].

## Key facts
- A bipedal humanoid with **29 degrees of freedom**; its degrees of freedom and contact modes are far more complex than those of a quadruped, making whole-body balance and motion control substantially harder.
- In [[Claude Plays Robotics]] it serves as a **simulated** humanoid evaluation platform: even for the latest LLMs, humanoid control remains "extremely difficult", clearly harder than for the quadruped [[Unitree Go2]] — highlighting that low-level, high-dimensional embodied control is still a weakness of frontier models.

## Related
- [[Unitree Go2]]
- [[Humanoid Robotics]]
- [[Locomotion]]
- [[GR00T N1]]
- [[Sim-to-Real Transfer]]
- [[Behavior Foundation Model (BFM)]]
- [[EgoVerse]]
- [[Egocentric Video]]
- [[Embodiment Gap]]
- [[Residual Reinforcement Learning]]
- [[Whole-Body Control (WBC)]]

## Appears in
- [[Claude Plays Robotics]]
- [[SuperMimic]] -- a general tracker deployed on G1 without per-motion tuning: side rolls, in-place 360° aerial flips (qualitative only)
