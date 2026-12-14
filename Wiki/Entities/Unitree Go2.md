---
type: entity
category: system
aliases: [Go2, Unitree Go2 Quadruped]
domains: [Robotics]
tags: [quadruped, legged-robot, locomotion, hardware]
updated: 2026-07-14
sources: 1
---

Unitree Go2 is a low-cost 12-DoF quadruped robot (3 joints per leg) from Unitree Robotics. It is one of the most commonly used affordable quadruped platforms in academic [[Locomotion]] research and sim-to-real experiments, and it offers both a simulation model and deployable physical hardware.

## Key facts
- **12 degrees of freedom** (4 legs × 3 joints), consumer/developer-grade pricing, with SDK and ROS support; it is the quadruped sibling of the [[Unitree G1]] (29-DoF humanoid).
- In [[Claude Plays Robotics]], it serves as an evaluation platform both in **simulation** ([[MuJoCo]]) and on **physical hardware**: the new generation of LLMs achieves "limited but meaningful whole-body control", and corridor navigation on the real robot can succeed, but often fails at distance judgment, turning-point identification, and self-localization.
- A typical control stack spans multiple abstraction layers: directly setting joint torques / writing Python controllers / supervising pretrained locomotion policies / training one's own policy. The article uses exactly this to demonstrate that "the control interface determines how strong or weak performance is".

## Related
- [[Unitree G1]]
- [[Locomotion]]
- [[Humanoid Robotics]]
- [[Sim-to-Real Transfer]]
- [[MuJoCo]]
- [[ANYmal]]
- [[Whole-Body Control (WBC)]]

## Appears in
- [[Claude Plays Robotics]]
