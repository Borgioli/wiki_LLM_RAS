---
type: source
aliases: [Qwen-RobotNav, Qwen RobotNav, Tongyi Navigation]
domains: [Robotics]
source_path: "[[Notes_Qwen-RobotNav]]"
authors: Qwen Team (Jiazhao Zhang, Gengze Zhou, Hale Yin, Yiyang Huang, Zixing Lei, Qihang Peng, … Xiong-Hui Chen, Chenfei Wu)
venue: Technical Report (Qwen-Robot Suite), Alibaba — 2026-06-17
date: 2026-06-17
tags: [qwen-robot, navigation, vln, objnav, agentic-system, qwen3-vl, context-modeling]
updated: 2026-06-21
---
> This card is the **paper source card** for [[Qwen-RobotNav]]; for the **entity page** of the same name (a summary of model facts), see [[Qwen-RobotNav]] (Entities/).


## TL;DR

[[Qwen-RobotNav]] redefines "multi-task navigation" as **an observation context modeling problem rather than an architecture design problem**: it adds only a 4-layer MLP action head on top of [[Qwen-VL|Qwen3-VL]], unifies VLN / PointNav / ObjNav / Tracking / autonomous driving as 8-waypoint trajectory regression, and then exposes a **parameterized observation encoding interface** (token budget B, temporal decay γ, per-camera weights w_c, sampling mode). All knobs are randomized during training → at inference, a higher-level agent can reconfigure them arbitrarily, with zero architectural changes. Camera and temporal identity are expressed with natural language tags. 15.6M samples (85% trajectory + 15% VL) are co-trained to prevent collapse. SOTA: 76.5% SR on VLN-CE RxR, 90.0% TR on EVT-Bench, 91.4 PDMS on NAVSIM, 75.6% on HM3Dv2 ObjNav; when wrapped in a two-layer agentic system (Qwen3.6-Plus planning + dual memory), EQA surpasses prior work by +10.8%/+15.4% with −77% steps. It is the "navigation leg" of [[Qwen Team]]'s concurrent Qwen-Robot trio.

## Key Contributions / Claims

- **context modelling > architecture design**: the bottleneck in multi-task navigation is "how to consume the observation stream", which is solved with a controllable, training-randomized parameter interface rather than by piling on architecture; the same weights switch zero-shot between global-history and recency modes.
- **Unified representation**: five task families + autonomous driving share the same spatial-planning substrate (8-waypoint head), and are distinguished across [[Embodiment]]s only by natural language prompts ("you are a robot/car") — a realization of [[Cross-Embodiment Generalization]] in the navigation dimension.
- **Token allocation knobs + training randomization**: γ temporal decay + constrained allocation expose "how much history to remember, and at what resolution" as continuous control axes, which is the foundation for the agentic system to dynamically reconfigure the model.
- **Agentic two layers + dual memory**: the upper-level [[Qwen Team|Qwen3.6-Plus]] planner decomposes subgoals and dynamically switches task mode/config; the harness compresses rollouts into trajectory evidence + an evidence notebook, simplifying long-horizon EQA from a heavyweight memory module to configuration-based calls.
- **Data**: skeleton-based exploration trajectories (simulating real search), VLM-in-the-loop open-vocabulary annotation, [[Qwen Team|Qwen-Image-Edit]] sim2real style transfer, and supplementation with automatic T2V generation.
- **Limitations**: token allocation is still heuristic; tracking SR is inferior to specialized trackers; zero-shot closed-loop AD (AlpaSim) lags behind specialized models and relies heavily on historical priors; real-robot results are mostly qualitative demonstrations.

## Involves

- Entities: [[Qwen Team]] · [[Qwen-RobotManip]] · [[Qwen-RobotWorld]] · [[Qwen-VL]] · [[NavFoM]] · [[Open X-Embodiment]]
- Concepts: [[Visual Language Navigation]] · [[Vision-Language-Action Model (VLA)]] · [[Cross-Embodiment Generalization]] · [[Foundation Model]] · [[Agent Loop]] · [[Embodiment]] · [[KV Cache]]

## Related sources

- [[Qwen-RobotManip]] · [[Qwen-RobotWorld]] (same suite) · [[Comprehensive Survey on a Unified Understanding of Robot Manipulation]] · [[Topic-by-Topic Survey Suite]]

> For details, see the original: `source_path` (includes section-by-section PDF page anchors, Algorithm 1, Tables 1–9). This card only provides synthesis and cross-references; it does not reproduce the full text.
