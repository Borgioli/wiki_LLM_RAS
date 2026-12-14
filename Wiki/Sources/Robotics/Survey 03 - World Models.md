---
type: source
domains: [Robotics]
source_path: "[[Robotics/Survey/03_World_Models]]"
authors: 
venue: 
date: 
tags: [survey, world-model, embodied-ai, taxonomy, benchmark]
updated: 2026-08-03
---

## TL;DR

The world-models volume (English original) of the vault's topic-by-topic survey suite, placing 5 survey/empirical papers side by side for comparison. Its main thread is answering two repeatedly debated questions: **what "world model" actually refers to** (from Craik's 1943 mental model, Ha & Schmidhuber's RNN controller, and the abstract latent representations of [[JEPA (Joint Embedding Predictive Architecture)]], to WAMs that use a video generation backbone directly as the action model), and **whether it is really superior to the [[Vision-Language-Action Model (VLA)]]**. The last paper (Huawei/U. Toronto 2026) provides the first systematic empirical comparison, pulling this debate from a clash of positions back to data.

## Key contributions / claims

- **Three architectural paradigms (cross-paper consensus)**: video-generative (in observable 2D pixel space, [[Genie]], Sora, iVideoGPT), 3D-reconstruction-augmented (explicit geometry, GaussianWorld / EnerVerse / TesserAct), and latent-space (PlaNet → [[Dreamer]] → I-JEPA / [[V-JEPA 2]] / TD-MPC2). A fourth side branch treats the LLM as an implicit world model (semantics, no physics).
- **Four application roles of world models** (Shang et al., Tsinghua/HKUST(GZ)/USTB): offline data generation engine, surrogate RL environment ("learning in imagination"), policy evaluator, and embodied agent acting directly as a planner. The same survey proposes a three-axis taxonomy of 2D/2.5D/3D × action type × application, plus six training paradigms.
- **That survey's position is that "world models are superior to VLAs"**, on the grounds that the physical world is essentially spatiotemporal visual dynamics, whereas VLAs are constrained by unscalable teleoperation data, poor OOD generalization, and a lack of common sense. This is a **judgment not yet supported by empirical evidence**, and it stands in tension with the next item.
- **[P0] WAM vs VLA empirical study (Huawei + U. Toronto, 2026)**: a perturbation-robustness comparison on RoboTwin 2.0-Plus and [[LIBERO]]-Plus. WAMs are markedly more stable (LingBot-VA 74.2%, [[Cosmos-Policy]] 82.2%), attributed to the **spatiotemporal prior** brought by the video backbone; but WAM inference is on average **4.8× slower**; VLAs can match them on some tasks, at the cost of requiring training on large amounts of diverse data; hybrid approaches (MOTUS, VLA-JEPA) sit in between.
- **Simulators and world models are complementary rather than competing** (Long et al., Nanjing University): simulators provide explicit, controllable environments, while world models provide internal representations for prediction and planning. It includes the most detailed cross-platform comparison (MuJoCo has the best physics but no ray tracing/is non-differentiable; [[Isaac Sim]] is full-featured but closed-source; Genesis has ray tracing + differentiability and is open-source), concluding that **no single simulator is superior across the board**. The same paper proposes an IR-L0→IR-L4 grading of robot autonomy.
- **Joint MLLM-WM architecture** (Feng et al., Tsinghua/Fudan, IEEE CAS Magazine): a qualitative comparison table shows that MLLM-only is strong in semantic understanding/task decomposition, WM-only is strong in physical compliance/future prediction, and only the joint architecture is rated "High" on all six dimensions. However, the paper is **purely a conceptual proposal with no experimental validation**.
- **The definitional debate has still not converged** (Ding et al., Tsinghua, ACM CSUR): the core dichotomy is "building implicit representations to **understand** the world" vs "**predicting** future states"; Ha & Schmidhuber lean toward the former, while LeCun argues that the latter must be addressed as well. The same paper points out the fundamental flaws of Sora-like video generation models as true world models: lack of causal reasoning and inability to reliably reproduce correct physics.
- **Widely acknowledged open challenges**: the sim-to-real gap of generated data, inference speed (WAMs ~4.8× slower), violations of physical laws, error accumulation in long-horizon rollouts, weaker fine-grained action/instruction understanding than VLAs, and real-time synchronization in MLLM-WM.

## Involves

- Entities: [[Dreamer]] · [[Genie]] · [[V-JEPA 2]] · [[JEPA (Joint Embedding Predictive Architecture)]] · [[Cosmos-Policy]] · [[LIBERO]] · [[MuJoCo]] · [[Isaac Sim]] · [[Tsinghua University]] · [[David Ha]] · [[Jürgen Schmidhuber]]
- Concepts: [[World Model]] · [[World Action Model (WAM)]] · [[Vision-Language-Action Model (VLA)]] · [[Latent Dynamics]] · [[Recurrent State Space Model (RSSM)]] · [[Autoregressive Video Generation]] · [[Sim-to-Real Transfer]] · [[Embodied Intelligence]] · [[4D Gaussian Splatting]]
- [[RoboTwin]]
- [[Yann LeCun]]

## Related sources

- Same suite: [[Topic-by-Topic Survey Suite]] (Chinese-language overview) · [[Survey 09 - Collaborative Robots and Foundation Models]]
- [[Comprehensive Survey of World Models for Embodied AI]] (standalone long note on paper 1 of this volume) · [[World Action Models - A Survey]] · [[WAM Evolution — A Walkthrough of 109 WAMs]]
- Lineage origins: [[World Models (Ha & Schmidhuber)]] · [[PlaNet - Learning Latent Dynamics for Planning from Pixels]] · [[DreamerV3 - Mastering Diverse Domains through World Models]] · [[Genie - Generative Interactive Environments]]

> For details, see the original: `source_path`.
