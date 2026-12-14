---
type: entity
category: system
aliases: [Multi-Joint dynamics with Contact, MuJoCo physics engine]
domains: [Robotics]
tags: [simulator, physics-engine, contact-dynamics, RL]
updated: 2026-10-26
sources: 5
---

MuJoCo (Multi-Joint dynamics with Contact) is a physics simulation engine known for its accurate and efficient **contact dynamics**. It was acquired and open-sourced by [[Google DeepMind]] in 2021, and is one of the most mainstream simulators for robot [[Reinforcement Learning]], [[Locomotion]], and control research (the default backend for classic control, quadruped, and humanoid environments).

## Key facts
- Specializes in fast differentiable simulation of joint + contact systems, and is widely used for RL benchmarks (e.g., classic control tasks such as hopper, and legged locomotion) and sim-to-real training.
- In [[Claude Plays Robotics]], it serves as the simulation backend hosting the evaluation environments for classic control, [[Unitree Go2]] / [[Unitree G1]] locomotion, and manipulation tasks; the simulation findings were subsequently reproduced on a physical Go2.
- Together with [[Isaac Sim]] (NVIDIA, GPU parallelism + ray-traced rendering), it forms one of the two major robot simulation ecosystems.

## Related
- [[Google DeepMind]]
- [[Reinforcement Learning]]
- [[Sim-to-Real Transfer]]
- [[Isaac Sim]]
- [[Locomotion]]
- [[ARIO Dataset]]
- [[ManiSkill]]
- [[Forward Kinematics]]

## Appears in
- [[Claude Plays Robotics]]
- [[SuperMimic]] -- MuJoCo Warp as the data source (differentiability not required); world model imagination is >10× faster than it
