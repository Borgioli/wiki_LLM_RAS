---
type: source
aliases:
  - World Action Models Survey
  - Dream Less Act More
domains: [Robotics]
source_path: "[[Notes_World Action Models A Survey]]"
authors: Qiuhong Shen, Shihua Zhang, Yue Liao, Qi Li, Zhenxiong Tan, Shizun Wang, Shuicheng Yan, Xinchao Wang (corresponding author)
venue: preprint, arXiv 2606.20781 (cs.RO, 2026, 57 pages)
date: 2026-06-18
tags: [survey, world-action-model, world-model, vla, video-generation, taxonomy, inference-efficiency]
updated: 2026-10-16
census_count: 109
---

## TL;DR

The NUS group (Xinchao Wang's lab) presents the first systematic survey of **[[World Action Model (WAM)]]**, a new direction with muddled terminology; its subtitle, "**Dream Less, Act More**", is the central thesis. WAM is defined very tightly: a model counts as a WAM only when its **predicted future observations are actually used to generate actions / score actions / train the action pathway**. This cleanly separates it from the [[Vision-Language-Action Model (VLA)|VLA]] `p(a|o,l)`, which "does not predict the future", and the ordinary [[World Model]] `p(o'|o,a,l)`, which "predicts the future but is not action-facing". Two complementary perspectives organize the whole survey: (1) **three design philosophies** (classified by what must be generated before the action is decoded: Render-and-Decode / Latent-Only / Video-Generation-Free); (2) a **four-axis anatomy** `(Φ, F, B, D)` = (predictive substrate / action coupling / backbone / deployment regime). The census (Tables 1–2, spanning PDF pp. 30–32) places all 109 WAMs on a 4-tuple grid and is the most practical artifact for navigating the field.

## Key Contributions / Claims

- **A formal definition of WAM**: the "action-facing future contract" of `p_Θ(o',a|o,l)` is the necessary and sufficient condition for promoting a world model to a WAM; neither a VLA with an auxiliary future loss that discards the future head at inference nor a simulator used only as an RL environment counts.
- **The 4-tuple `(Φ,F,B,D)` is a reusable lens**: substrate (pixel/feature/geometric/affordance) × coupling (conditioned-rollout/joint/post-head) × backbone (diffusion/AR/JEPA/hybrid/LLM-VLM) × deployment (open/chunked/single/interactive).
- **Core trend = "Dream Less, Act More"**: substrates are moving from heavy pixels to lighter, action-facing representations; strong WAMs all "generate less of the future and truncate early". Rendering full pixel sequences is a latency killer, and its visual metrics correlate only weakly with downstream success rate, which speaks directly to [[Inference Efficiency]] concerns.
- **5 properties (the tests on real robots)**: interactability / causality (preventing future leakage) / persistence (preventing drift) / physical plausibility (executable by the embodiment ≠ visually realistic) / generalization; **7 mutually coupled open challenges**, with a call for "accuracy-at-budget" evaluation.
- **A pure video generation model ≠ WAM**: Wan/CogVideoX fix only Φ and B; they become WAMs only once a wrapper supplies the action coupling F and the deployment mechanism D (the CosmosPolicy/VidMan pattern).

## Related Entries

- Entities: [[National University of Singapore]] · [[V-JEPA 2]]
- Sources/methods: [[Geometric Action Model (GAM)]] · [[Qwen-RobotWorld]] (see Related sources)
- Concepts: [[World Action Model (WAM)]] · [[World Model]] · [[Vision-Language-Action Model (VLA)]] · [[Inverse Dynamics Model (IDM)]] · [[Action-Free Training]] · [[Latent Video Diffusion]] · [[Diffusion Transformer (DiT)]] · [[Latent Action Model]] · [[Affordance]] · [[Point Cloud]] · [[Inference Efficiency]] · [[Representation Learning]]

## Related sources

- [[WAM Evolution — A Walkthrough of 109 WAMs]] (a narrative version of this paper's Tables 1–2 combined with a quick-reference table: four ways of threading them together = vertically by the three philosophies / horizontally by pain points / chronologically / by lineage family, covering paper by paper what was done, what progressed, why, what was solved, and what came next, with a four-axis `(Φ,F,B,D)` quick-reference table of all 109 papers appended)
- [[Comprehensive Survey of World Models for Embodied AI]] (companion piece: its three dynamics/simulator-centric axes vs. this paper's four action-centric axes)
- [[Geometric Action Model (GAM)]] (a concrete instance within this framework: geometric substrate + joint generation + hybrid + high-frequency closed loop)
- [[Qwen-RobotWorld]] · [[LaST-HD - Latent Physical Reasoning from Human Data]] · [[VLA Model Survey - An Action Tokenization Perspective]]
- [[VPP2]] — ⚠️ **Outside this survey's frozen corpus** (the corpus includes VPP v1). Under the three philosophies it belongs to **Latent-Only**; ⭐ its conclusion is a direct challenge to the survey's entire problem domain: "step outside the architectural choices of action modeling, and put the focus on learning generalizable video prediction and preserving it during action learning"

> For details, see the original notes: `source_path` (includes section-by-section PDF page anchors, Eq.1–37, the Tables 1–2 census, and the 7 challenges). This card only synthesizes and cross-references; it does not reproduce the full text.
