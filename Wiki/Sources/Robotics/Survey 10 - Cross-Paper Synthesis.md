---
type: source
domains: [Robotics]
source_path: "[[Robotics/Survey/10_Synthesis]]"
authors:
venue:
date:
tags: [survey, synthesis, embodied-ai, roadmap, evaluation]
updated: 2026-08-03
---

## TL;DR

The synthesis volume of the vault's survey suite (English original): it compresses all 43 surveys horizontally into a single panorama of the field -- a four-stage architectural evolution timeline, seven VLA architectures and eight classes of action token, the data and evaluation landscape, open challenges ranked by citation frequency, and maturity ratings for each subfield. **This is the best "state of the field on one page" entry point on the robotics side of the whole vault.**

## Key contributions / claims

- **Four-stage evolution**: (1) pre-2023 classical RL/control (PPO/SAC + MPC, with sim-to-real as the core anxiety) → (2) 2023–24 integration of foundation models (SayCan, [[RT-1]]/[[RT-2]], [[OpenVLA]], [[Open X-Embodiment]]) → (3) 2024–25 diversification and efficiency (diffusion/flow matching at 50 Hz, hierarchical VLM planner + DiT policy, TinyVLA/SmolVLA/FAST/LoRA, maturing world models) → (4) 2025–26 industrial evaluation and safety (a 149-item industrial maturity framework, LLM attack surfaces, WAM being more robust than VLA but 4.8× slower).
- **Seven VLA architecture types**: Transformer + discrete token → Transformer + diffusion head → pure DiT → VLM + discrete token → VLM + diffusion head → **VLM + flow matching head** (represented by π-0) → VLM + DiT.
- **Eight classes of action token**: language description / code / affordance (keypoints, bboxes, segmentation) / trajectory / goal state (image or video) / latent representation / raw action / reasoning meta-token.
- **Four world model paradigms**: latent space (PlaNet, [[Dreamer]], JEPA), video generation (Sora, [[Genie]], iVideoGPT), 3D reconstruction augmentation (GaussianWorld, TesserAct), language backbone (LLM as an implicit world model).
- **Three-way tension in decision architectures**: hierarchical (interpretable and modular, but with error accumulation + latency) vs end-to-end (tightly coupled, but poor disturbance rejection, high compute cost and uninterpretable) vs hybrid MLLM-WM (best theoretical coverage, but real-time synchronization is unsolved and it remains conceptual).
- **Challenges ranked by citation count**: data scarcity and heterogeneity (40+ papers) > generalization (35+) > real-time inference (25+, large backbones run at 3–10 Hz while control needs 50+ Hz) > sim-to-real (25+, the visual gap is narrowing, the physics gap is unsolved) > long-horizon planning (20+) > safety and robustness (20+, verification frameworks are almost nonexistent, relying on external guardrails rather than intrinsic safety) > evaluation standardization (15+) > world model integration (10+).
- **Four evaluation gaps**: benchmarks are generally biased toward short-horizon binary success rates; **no unified benchmark simultaneously tests generalization + long horizon + safety + real-time performance + cross-embodiment**; VLM benchmarks are mostly multiple-choice; world model metrics only look at pixel fidelity rather than physical consistency/causality.
- **Maturity ratings (key judgments)**: quadruped locomotion **high** (Level 4–5, already commercially deployed); tabletop manipulation medium (Level 2–3); **dexterous manipulation low-to-medium (Level 1–2)**; indoor VLN medium (50–65% SR in simulation); humanoid loco-manipulation low; industrial deployment low (only 3.6% of surveys take an industrial perspective).
- **Research gaps called out**: continual/lifelong learning is essentially unsolved, uncertainty quantification is almost never done in VLA, hardware-software co-design remains stuck in simulation, and **VLA-specific scaling laws are unknown** (there is no answer to how scale, generalization and efficiency interact).

## Involves

- Entities: [[RT-1]] · [[RT-2]] · [[OpenVLA]] · [[π₀ (pi-0)]] · [[GR00T N1]] · [[Dreamer]] · [[Genie]] · [[V-JEPA 2]] · [[Open X-Embodiment]] · [[LIBERO]] · [[UMI]]
- Concepts: [[World Model]] · [[Vision-Language-Action Model (VLA)]] · [[Foundation Model]] · [[Cross-Embodiment Generalization]] · [[Sim-to-Real Transfer]] · [[Scaling Laws]] · [[Locomotion]] · [[Humanoid Robotics]] · [[Flow Matching]] · [[Domain Randomization]] · [[LoRA]] · [[Action Chunking]] · [[JEPA (Joint Embedding Predictive Architecture)]]
- [[Uncertainty Quantification]]

## Related sources

- Same suite: [[Survey 04 - Manipulation]] · [[Topic-by-Topic Survey Suite]]
- In-depth expansions: [[World Action Models - A Survey]] (the "WAM vs VLA" thread in this volume) · [[Comprehensive Survey of World Models for Embodied AI]] · [[VLA Model Survey - An Action Tokenization Perspective]] · [[Survey of Real-World DRL Robotics Successes]] (source of the maturity grading)
- Adjacent topics: [[Survey of VLA Papers]] · [[Survey of Human Data Transfer in Dexterous Manipulation]]

> For details, see the original: `source_path`.
