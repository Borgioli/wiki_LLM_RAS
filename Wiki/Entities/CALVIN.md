---
type: entity
category: benchmark
aliases: [CALVIN, CALVIN Benchmark]
domains: [Robotics]
tags: [benchmark, manipulation, language-conditioned, long-horizon, simulation]
updated: 2026-08-03
sources: 7
---
**CALVIN** is a simulation benchmark for language-conditioned, long-horizon tabletop manipulation. Together with [[LIBERO]] / [[SimplerEnv]] / [[ManiSkill]] / MetaWorld / RLBench, it forms the standard evaluation suite for [[Vision-Language-Action Model (VLA)]] papers. Its distinguishing features are **multi-environment splits + a task-chain metric**: the environments are divided into A/B/C/D, the mainstream protocol is **ABC→D** (train on A/B/C, evaluate zero-shot on the unseen D), and the score is not a single-shot success rate but the **average completed task length** (0–5) over 5 consecutive subtasks.

## Key Facts

- **How numbers are reported and their magnitude**: MoWM achieves an average task length of **4.10** and a stage-5 success rate of 0.675 on CALVIN ABC→D, 5.7%–13.4% higher than the strongest baselines (π0 / VPP); FLOWER, with 950M parameters and 200 H100-hours of pretraining, reaches a new SOTA of **4.53** on CALVIN ABC — the latter is precisely where the "small parameter count, high performance" argument lands.
- **Used as a long-horizon stress test**: the stage-5 success rate is singled out and reported separately, because failures in chained tasks accumulate along the chain; [[Survey of Video Latent Compression and Embodied World Models]] therefore lists "world-model-based rollout evaluation / VLM-as-critic latent-space tree search" as a direction for improving stage-5 robustness.
- **Also a probe of cross-scene generalization**: ABC→D, like the randomized setting of [[RoboTwin]] 2.0, deliberately tests unseen scenes; but both lines of work acknowledge that going from simulation to real hardware (AgileX, Agilex-Aloha-2) still requires targeted fine-tuning.
- **Named limitation (1): fragmentation**: [[Survey 08 - Evaluation and Perception]] judges that embodied evaluation is fragmented across **mutually incommensurable** suites such as LIBERO / CALVIN / R2R, and that none of them measures the perception-action closed loop. [[Survey of VLA Papers]] puts it more specifically: tasks, cameras, and control frequencies differ enormously across suites, absolute numbers **cannot be compared directly across papers**, and each party often reports selectively.
- **Named limitation (2): simulation only**: [[Survey of Inference Efficiency Papers]] points out that all three VLA acceleration works were validated only on LIBERO/CALVIN (the KERV authors state that "no real-robot adaptation was done because of limited VLA generalization"), and calls for a unified embodied inference-efficiency benchmark covering latency, success rate, acceptance length, and energy consumption.
- **Place in the taxonomy**: in the classification of [[Comprehensive Survey on a Unified Understanding of Robot Manipulation]], CALVIN belongs to **single-embodiment sims** (listed alongside MetaWorld, RLBench, Robomimic, and VIMA-Bench), and therefore does not serve a cross-embodiment evaluation function — that side relies on [[Open X-Embodiment]]-type datasets and real hardware.

## Related

- [[LIBERO]] · [[SimplerEnv]] · [[ManiSkill]] · [[RoboTwin]] — simulation benchmarks that appear side by side in the same set of papers
- [[Vision-Language-Action Model (VLA)]] · [[Agent Evaluation]] · [[Robot Manipulation]]
- [[World Model]] · [[Sim-to-Real Transfer]] — the still-unclosed gap between CALVIN scores and real-robot performance

## Appears in

- [[Survey 02 - VLA Models]] — listed as one of the consensus VLA evaluation suites
- [[Survey 04 - Manipulation]] — list of benchmarks in the manipulation field
- [[Survey 08 - Evaluation and Perception]] — cited as an example in the argument about evaluation fragmentation
- [[Survey of VLA Papers]] — FLOWER's 4.53 SOTA and the "benchmark fragmentation" criticism
- [[Survey of Video Latent Compression and Embodied World Models]] — MoWM's main ABC→D results
- [[Survey of Inference Efficiency Papers]] — the "validated only in simulation" gap
