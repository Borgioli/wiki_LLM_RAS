---
type: entity
category: system
aliases: [ANYmal, ANYbotics]
domains: [Robotics]
tags: [entity, robotics, locomotion, quadruped, DRL]
updated: 2026-06-08
sources: 3
---
A quadruped robot from ANYbotics (an ETH Zurich spin-off), it is the most mature commercial case of DRL motion control deployed in the real world: it has reached L4–L5 maturity and is used for industrial inspection.

## Key facts
- Commercialized by ANYbotics, a spin-off of ETH Zurich / Robotic Systems Lab; typical applications are autonomous industrial inspection in power plants, oil and gas, mines, and similar sites.
- **The benchmark for the successful DRL recipe**: zero-shot [[Sim-to-Real Transfer]] + PPO (on-policy) + dense reward shaping + [[Privileged Learning]] teacher/student + [[Domain Randomization]] + curriculum learning; this recipe has converged for quadruped [[Locomotion]].
- Alongside Boston Dynamics, it is a representative example of quadruped locomotion reaching L4–L5 commercial deployment; maturity in the manipulation field is still stuck at L1–L3.
- The academic origin is ETH's "learning to walk / run" series (Hutter group), which demonstrated that end-to-end DRL policies can generalize robustly over rough terrain.

## Related
- [[Locomotion]]
- [[Deep Reinforcement Learning]]
- [[Sim-to-Real Transfer]]
- [[Privileged Learning]]
- [[Domain Randomization]]
- [[OpenAI Dactyl]] — the manipulation-side DRL sim-to-real counterpart

## Appears in
- [[Survey of Real-World DRL Robotics Successes]]
- [[Robotics]]
