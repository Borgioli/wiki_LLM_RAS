---
type: entity
category: benchmark
aliases: [ManiSkill, ManiSkill3, ManiSkill 2, ManiSkill benchmark]
domains: [Robotics]
tags: [entity, benchmark, simulator, manipulation, gpu-parallel]
updated: 2026-08-03
sources: 3
---
**ManiSkill** is a GPU-parallelized robot **manipulation simulation platform and benchmark** that appears repeatedly in this vault's surveys in two roles: first, as a standard simulation benchmark for evaluating [[Vision-Language-Action Model (VLA)]] / manipulation policies, and second, as a **training ground** for training contact-rich dexterous policies.

## Key Facts

- **A fixed member of the standard benchmark list**: several VLA and manipulation surveys list it alongside [[LIBERO]] / [[CALVIN]] / [[SimplerEnv]] / MetaWorld / RLBench when enumerating simulation benchmarks; the lists in manipulation-oriented surveys further add BEHAVIOR-1K / RoboCasa / Genesis. The consensus criticism across papers is that these benchmarks are **not directly comparable with one another**, and that the metrics are still dominated by short-horizon binary success rates, lacking the dimensions of long horizon, robustness and safety.
- **ManiSkill3 is listed as one of the cross-embodiment simulation environments**, in the same class as RoboCasa, VIKI-Bench, Robosuite, LIBERO, ARNOLD, VLABench, [[RoboTwin]] 2.0, SoftGym, HomeRobot, BEHAVIOR-1K, BiGym and HumanoidGen.
- **Empirical evidence of its use as a training ground (two independent works converging on the same choice)**: DexDrummer (Stanford, 2026) trains a bimanual, dexterous-hand drumming policy in ManiSkill - the high level generates parameterized motion primitives from MIDI, and the low level uses [[Residual Reinforcement Learning]] to correct the tracking error of cross-drum transitions; HandelBot (Stanford & Amazon FAR, 2026) in Stage 0 trains a base policy $\pi_{\text{sim}}$ with [[Proximal Policy Optimization (PPO)]] in ManiSkill and extracts an open-loop trajectory, and only in Stage 2 learns residuals with TD3 on the real robot.
- **The reason for choosing it is throughput**: both papers rely on its GPU-parallelized rollouts and large-scale dense rewards to get contact-rich tasks working; on the hardware side, both use 2× [[Franka Panda]] + Tesollo DG-5F 20-DOF hands, which constitutes a de facto standard platform.
- **Measured sim-to-real gap**: when HandelBot deploys the ManiSkill-trained policy directly on the real robot, it frequently presses the wrong keys because of mismatched key-press dynamics; only after "structured policy refinement + real-robot residual RL" is F1 raised by an average of **1.8×** (Twinkle 81 vs 32, Ode to Joy 85 vs 69, Prelude in C 85 vs 63), and this requires only 30 minutes of real-world interaction data - ManiSkill's role in this pipeline is that of a "structural prior for global motion coordination", not the end point.

## Related

- [[LIBERO]] · [[CALVIN]] · [[SimplerEnv]] · [[RoboTwin]] -- neighbors on the same benchmark list
- [[Isaac Sim]] · [[MuJoCo]] · [[Drake]] -- several other classes of simulation backend (each with a different emphasis: rendering fidelity / contact accuracy / differentiability)
- [[Proximal Policy Optimization (PPO)]] · [[Residual Reinforcement Learning]] · [[Sim-to-Real Transfer]] · [[Domain Randomization]]
- [[Dexterous Manipulation]] · [[Contact Mechanics]] · [[Franka Panda]] · [[Cross-Embodiment Generalization]]

## Appears in

- [[Survey of Dexterous Hand Music Performance Papers]]
- [[Survey 02 - VLA Models]]
- [[Survey 04 - Manipulation]]
