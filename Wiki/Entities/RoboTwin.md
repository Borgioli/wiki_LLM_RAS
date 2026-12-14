---
type: entity
category: benchmark
aliases: [RoboTwin, RoboTwin 2.0, Bimanual Manipulation Simulation Benchmark]
domains: [Robotics]
tags: [entity, benchmark, simulation, bimanual, domain-randomization, ood-evaluation]
updated: 2026-08-03
sources: 6
---
**RoboTwin** is a **simulation benchmark and synthetic data platform for bimanual robot manipulation**. Version 2.0 centers on domain randomization (two scene tiers, clean → randomized), has become one of the default evaluation arenas for VLA and world model papers, and recurs in the vault's sources in three different roles.

## Key Facts

- **Three roles**: ① the efficient VLA survey lists it alongside RoboGen / RoboCasa / SynGrasp-1B as a **simulation dataset**, counting it among the three pillars of "data and compute are two sides of the same problem"; ② the world model survey uses **RoboTwin 2.0-Plus** to compare the perturbation robustness of WAM vs VLA (LingBot-VA 74.2%); ③ the embodied evaluation scenarios of [[WorldArena]] are built directly on the bimanual scenes of RoboTwin 2.0.
- **The common configuration is the randomized 50 tasks**: Motus average success rate **87.02%** (π₀.₅ 43.84%, X-VLA 72.84%); GigaWorld-Policy improves 95% over π₀.₅; ABot-M0 reports 81.2%.
- **The diagnostic sets derived from it are sharper than the benchmark itself** (Qwen-RobotManip): **RoboTwin-Clean2Rand (C2R)** measures the in-distribution → OOD gap; **RoboTwin-IF** diagnoses whether a model is really doing language conditioning (rather than degenerating into visual pattern matching); **RoboTwin-XE** tests zero-shot cross-embodiment.
- **The most valuable piece of evidence**: StarVLA trained from scratch reaches 85.7% on RoboTwin Easy but collapses to **10.6%** on Clean2Rand, which supports the evaluation methodology conclusion that "**standard in-distribution benchmarks systematically fail to measure pretraining quality**, and OOD is the north star". Data points from the same source: Qwen-RobotManip scores 69.4 on C2R Hard vs 47.9 for π₀.₅, and 23.9 vs 7.5 (3.2×) on RoboTwin-XE.
- **Also a magnifying glass for ablations**: after removing pretrained VL co-training, [[LIBERO]] drops by only 0.9, whereas RoboTwin-C2R hard drops by 8.2 and RoboTwin-IF by 7.0; the larger the distribution shift, the more critical VL co-training becomes.
- **Acknowledged limitations**: the world model survey points out that simulation benchmarks such as RoboTwin / LIBERO / CALVIN are still inadequate for **dexterous hands, deformable objects, and long-horizon multi-object interaction**, while real-robot evaluation is costly and hard to reproduce.

## Related

- [[LIBERO]] · [[CALVIN]] · [[ManiSkill]] · [[SimplerEnv]] -- contemporary simulation benchmarks
- [[WorldArena]] · [[World Action Model (WAM)]] · [[World Model]] -- users on the world model side
- [[Vision-Language-Action Model (VLA)]] · [[Domain Randomization]] · [[Sim-to-Real Transfer]] · [[Cross-Embodiment Generalization]]

## Appears in

- [[Survey 03 - World Models]]
- [[Survey 07 - Efficient VLA]]
- [[Qwen-RobotManip (paper)]]
- [[Survey of Video Latent Compression and Embodied World Models]]
- [[La-JEPA - Compact Robot Policies with Latent World Modeling|La-JEPA]] -- RoboTwin 2.0 clean / randomized tiers, best in the no-embodied-pretraining category
- [[AW-0 - Agentic World Action Models|AW-0]] (Berkeley + NVIDIA 2026-10: joint denoising with a three-expert MoT for code / video / action; RoboTwin clean 80.8 %, real robot 71.1 vs 46.0)
