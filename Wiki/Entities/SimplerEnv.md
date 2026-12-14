---
type: entity
category: benchmark
aliases: [SimplerEnv, SIMPLER, SimplerEnv benchmark]
domains: [Robotics]
tags: [entity, benchmark, evaluation, VLA, manipulation]
updated: 2026-08-03
sources: 6
---
**SimplerEnv** is one of the simulated manipulation evaluation suites most often reported in [[Vision-Language-Action Model (VLA)]] papers. Its distinguishing feature is that **its tracks are named after real robot platforms** (`Google robot` / `Fractal` and `WidowX` / `Bridge`), so papers often use suffixed forms such as SimplerEnv-WidowX, SimplerEnv-Bridge, and SimplerEnv-VA.

## Key Facts

- **Place in the evaluation landscape**: alongside [[LIBERO]], [[CALVIN]], MetaWorld, RLBench, [[ManiSkill]], RoboCasa, and BEHAVIOR-1K, it is one of the mainstream simulation benchmarks for manipulation; `Towards a Unified Understanding of Robot Manipulation` classifies it under **single-embodiment sims** (as opposed to cross-embodiment suites).
- **What it is actually used to report** (numbers from [[Survey of VLA Papers]]): XVLA reaches **54%** on SimplerEnv-WidowX with 0.9B parameters and only 1% of them trainable via LoRA; Xiaomi-Robotics-0 reaches **85.5%** on SimplerEnv-VA; PLD's Probe-Learn-Distill self-improvement pipeline gains **+50%** on SimplerEnv; FutureVLA gains **+11.4%** on Google robot and **+22%** on WidowX; MemoryVLA surpasses CogACT and [[π₀ (pi-0)]] on SimplerEnv-Bridge / Fractal.
- **Structural problems called out by name**: surveys repeatedly criticize **evaluation fragmentation**. LIBERO / SimplerEnv / CALVIN / RoboCasa / [[RoboTwin]] differ enormously in tasks, cameras, and control frequency, so **absolute numbers cannot be compared directly across papers**, and authors often report selectively. [[Survey 08 - Evaluation and Perception]] further points out that none of these suites measures the full capability of the **perception-action closed loop**, and not a single one uniformly covers all five dimensions of generalization / long horizon / safety / real time / cross-embodiment.
- **The evaluation approach it represents is being challenged**: [[WorldEval]] uses a video-generation world model as a proxy for policy evaluation and reports that it **consistently outperforms the real-to-sim approach** on both correlation and MMRV, even when the visual gap between real and simulation is minimized.

## Related

- [[LIBERO]] · [[CALVIN]] · [[ManiSkill]] · [[RoboTwin]] — sister benchmarks that often appear together
- [[Vision-Language-Action Model (VLA)]] · [[OpenVLA]] · [[π₀ (pi-0)]] · [[RT-1]] — model families evaluated with it
- [[Agent Evaluation]] · [[WorldArena]] · [[Sim-to-Real Transfer]] · [[Robot Manipulation]]
- [[Open X-Embodiment]] — the training-side counterpart (unified data vs. non-unified evaluation)

## Appears in

- [[Survey of VLA Papers]]
- [[Survey 02 - VLA Models]]
- [[Survey 04 - Manipulation]]
- [[Survey of Future Frame Prediction and Visual Imagination]]
