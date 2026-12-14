---
type: entity
category: benchmark
aliases:
  - ORBIT-Surgical
domains:
  - Surgery Robotics
tags:
  - benchmark
  - simulation
  - gpu-parallel
  - surgical-tasks
updated: 2026-09-20
sources: 5
---

ORBIT-Surgical is a GPU-parallel surgical robotics simulation benchmark published by Yu, Moghani et al. at ICRA 2024. Built on [[NVIDIA]] [[Isaac Sim]], it comprises 14 tasks derived from the manipulation protocols of the [[dVRK (da Vinci Research Kit)]] and [[STAR (Smart Tissue Autonomous Robot)]], covering basic surgical skills such as suturing, needle passing and tissue grasping, and supports large-scale reinforcement learning and [[Imitation Learning]] experiments.

## Key facts

- **Publication**: Yu, Moghani et al., ICRA 2024
- **Backend**: [[NVIDIA]] [[Isaac Sim]] (PhysX physics engine)
- **Number of tasks**: 14 surgical manipulation tasks (suturing, needle passing, cutting, tissue manipulation, etc.)
- **Robots**: [[dVRK (da Vinci Research Kit)]] dual PSM arms + [[STAR (Smart Tissue Autonomous Robot)]] configuration
- **Parallel scale**: thousands of parallel environments on a single GPU, with [[Domain Randomization]] support
- **Evaluation baselines**: provides [[Imitation Learning]] ([[ACT (Action Chunking with Transformers)]]) and RL baselines
- **Significance**: the first large-scale GPU-parallel benchmark in surgical robotics, filling the gap left in the surgical domain by general-purpose robotics benchmarks such as [[MimicGen]]

## Related

- [[dVRK (da Vinci Research Kit)]] — primary robot platform
- [[STAR (Smart Tissue Autonomous Robot)]] — the second robot system included
- [[Isaac Sim]] — simulation engine
- [[NVIDIA]] — technology provider
- [[ACT (Action Chunking with Transformers)]] — the IL baseline provided
- [[MimicGen]] — general-purpose robot demonstration augmentation tool, conceptually complementary
- [[Sim-to-Real Transfer]] — the ultimate goal of the benchmark
- [[Domain Randomization]]
- [[Cosmos-H-Surgical]] — generates further augmentations on top of this kind of simulation data

## Appears in

- [[Lit Review - Autonomous Surgery Robotics]]
- [[Overcoming Imperfect Kinematics via Sim-to-Real Visuomotor Learning]] — used as the training base: PPO teacher run in 8192 parallel environments (about 40 h, single RTX 5090), DAgger student run in 200 environments (about 20 h)
