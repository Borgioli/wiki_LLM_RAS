---
type: entity
category: benchmark
aliases: [WorldArena, EWMScore, Embodied World Model Evaluation Framework]
domains: [Robotics]
tags: [entity, benchmark, world-model, evaluation, embodied-ai]
updated: 2026-08-03
sources: 1
---
**WorldArena** (Shang et al., Tsinghua) is a **systematic evaluation framework for embodied world models**. It is the first to extend evaluation from "does the generated video look good" to "is this world model useful for downstream embodied tasks", and it provides a unified index, **EWMScore**.

## Key Facts

- **Three major dimensions**: ① **Video perceptual quality** -- **16 metrics** in total across six sub-dimensions: visual quality / motion quality / content consistency / physics compliance / 3D accuracy / controllability; ② **Embodied task functionality** -- the same world model is tested in each of three roles: **data engine / policy evaluator / action planner**; ③ **Human subjective evaluation**. The three are combined into EWMScore.
- **Evaluation scale**: **14** representative world models, including Wan, CtrlWorld, Veo 3.1, IRASim, CogVideoX, Cosmos-Predict2.5, WoW, GigaWorld-0, TesserAct, RoboMaster, and others.
- **Core conclusion**: **high visual quality ≠ strong downstream task performance**. This gap suggests that current generative backbones have a systematic deficiency in "fine-grained physical details that matter for tasks" (contact, friction, object stability) -- which is exactly what fidelity metrics such as FVD / PSNR in existing benchmarks fail to measure.
- **The scene foundation is the bimanual scenes of [[RoboTwin]] 2.0**. This is both why it can perform "functional utility" evaluation and the **limitation** it is criticized for (limited scale and diversity, with insufficient coverage of dexterous hands / deformable bodies / long-horizon multi-object interaction).
- **Complementary to WorldTest / AutumnBench**: the latter takes a different route -- reward-free interaction + derived challenge environments, purely behavior-based scoring, and independent of the model representation (43 interactive grid environments / 129 tasks). A world model survey lists the convergence of "WorldArena's multi-dimensional functional evaluation + AutumnBench's environment-level probes + WorldTest's behavioral scoring" as the roadmap toward a unified world model benchmark.
- **Already reported as a standard result**: some work in the WAM line of development already reports "RoboTwin 2.0 + WorldArena (EWMScore) + real-robot humanoid" together as a three-part set.

## Related

- [[World Model]] · [[World Action Model (WAM)]] · [[RoboTwin]] · [[LIBERO]]
- [[Policy Evaluation]] · [[Executability Gap]] · [[Autoregressive Video Generation]]
- [[Cosmos-Policy]] · [[Genie]] · [[DreamDojo]]

## Appears in

- [[Survey of World Model Papers]]
