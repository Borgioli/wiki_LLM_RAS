---
type: source
domains: [Robotics]
source_path: "[[Robotics/Survey/06_Navigation]]"
authors: 
venue: 
date: 
tags: [survey, navigation, VLN, foundation-model, safety]
updated: 2026-08-03
---

## TL;DR

The navigation volume of the vault's survey suite (original manuscript in English), which strings 6 navigation survey/foundation-model papers into a single line of field evolution: **task-specific VLN models (2022) → LLMs integrated into the whole pipeline (2024–2026) → unified cross-embodiment foundation models ([[NavFoM]]) → rising safety awareness → simulator infrastructure**. The volume's core judgment is that these 6 papers are complementary rather than redundant: TOFRA provides the broadest unified formalization, the VLN survey provides in-depth coverage of the pre-LLM era, the safety survey fills the almost blank dimension of attack and defense, the LLM navigation survey provides full-stack integration for the post-LLM era, NavFoM provides runnable empirical evidence for a unified model, and the simulator survey provides the sim-to-real foundation.

## Key Contributions / Claims

- **The TOFRA framework** (SJTU / Harbin Engineering University / Tsinghua / HKUST, 2025) decomposes navigation into five stages, Transition–Observation–Fusion–Reward-policy–Action, accompanied by a three-dimensional classification of intelligence (perceptual / social / motion intelligence). Observed trends: state representations are moving from vectors to Lie groups and quaternions to preserve geometric consistency; observation is shifting from static and passive to adaptive and active; sensor fusion is moving from fixed parameters to adaptive ones, and from modality-specific to general-purpose.
- **The VLN survey** (UC Santa Cruz / Adelaide / USC, 2022) uses a two-axis taxonomy: **communication complexity** (initial instruction / oracle guidance / dialogue) × **task objective** (fine-grained navigation / coarse-grained navigation / navigation + object interaction). Methods fall into three classes: representation learning, action strategy learning, and data-centric learning; metrics are divided into goal-oriented (SR, SPL, oracle SR) and path fidelity (CLS, nDTW, SDTW). Three major challenges: data scarcity, generalization to unseen environments, and the [[Sim-to-Real Transfer|sim-to-real]] gap. **Explicit limitation: it was written before the LLM/VLM wave and does not cover the foundation-model route.**
- **The safety survey** (University of Exeter, 2025) is the first systematic survey of embodied navigation safety. The attack surface is divided into the physical layer (adversarial patches, lighting, object perturbations; white-box vs. black-box) and the model layer (reward/training manipulation in RL, federated learning vulnerabilities, LLM jailbreaks/backdoors/prompt injection); defenses are divided into detection and removal, adversarial training, certified defenses and EADF, prompt alignment, and RAG detection. **The conclusion is glaring: existing defenses were all designed for other tasks and are not suited to real-time navigation decisions; formal verification frameworks for navigation safety are almost completely absent.**
- **The LLM navigation survey** (East China Normal University, 2026, ACM Computing Surveys) is organized by environment (indoor / road / off-road), presents a full-stack pipeline of perception → planning → control → interaction → coordination, and classifies LLM control paradigms into four categories: code generation (Code-as-Policies), intermediate representations (SayPlan / VoxPoser), direct prediction (RT-2), and hybrid (LLM-TAMP). Judgment: LLMs push perception from "driven by low-level sensing" toward "driven by semantic reasoning", but feasibility verification on the planning side is insufficient, and robustness and real-time performance are poor, so they **cannot replace traditional perception**; LLM memory (ReMEmbR / NavGPT) eliminates the external memory module but is limited by context length.
- **[[NavFoM]]** (Peking University / Galbot / BAAI / Adelaide, 2025): the first cross-embodiment, cross-task navigation foundation model, trained on 8 million samples. TVI tokens handle heterogeneous camera configurations, and BATS performs budget-aware temporal sampling following a forgetting curve; the architecture is DINOv2+SigLIP → Grid Average Pooling → cross-modal projection → Qwen2-7B → action MLP. It achieves 57.4% (single-view) / 64.4% (multi-view) SR on VLN-CE RxR and 45.2% zero-shot SR on HM3D-OVON, and is competitive on NAVSIM and EVT-Bench; a single model covers quadrupeds, humanoids, drones, wheeled robots, and vehicles. Training cost is 56×H100×~72h. **Limitations: weak at long-range outdoor navigation over >300 m, and the action space is simplified to waypoints.**
- **The simulator survey** (City University of Hong Kong / Melbourne / Hamburg, 2025) compares Habitat-Sim / AI2-THOR / iGibson / CARLA / [[Isaac Sim]] side by side and proposes a four-perspective evaluation (scale invariance, order invariance, safety compliance, energy efficiency). Judgment: the visual sim-to-real gap is being narrowed by photorealistic rendering, while **the physics gap remains the main obstacle**; navigation memory is divided into explicit (metric maps, graphs) and implicit (latent representations, foundation models, [[World Model|world models]]), among which world-model-style memory is singled out as the most promising frontier.
- **Cross-paper open problems**: cross-embodiment generalization (NavFoM is only a start), LLM real-time performance (too slow for closed-loop control, requiring hybrid solutions), safety and robustness (jailbreaks + missing verification frameworks), degradation in open-world long-horizon navigation, unified evaluation (which needs to cover efficiency / safety / path quality / generalization simultaneously), and multi-agent cooperative navigation (collaboration under communication constraints has barely been touched).

## Related Pages

- Entities: [[NavFoM]] · [[Peking University]] · [[Tsinghua University]] · [[Isaac Sim]]
- Concepts: [[Visual Language Navigation]] · [[Foundation Model]] · [[Cross-Embodiment Generalization]] · [[Sim-to-Real Transfer]] · [[Embodied Intelligence]] · [[World Model]] · [[Reinforcement Learning]]

## Related sources

- [[Topic-by-Topic Survey Suite]] - the full survey suite to which this volume belongs (Chinese index side)
- [[Qwen-RobotNav (paper)]] - a single-paper card in the navigation direction
- [[The State of Simulation for Physical AI]] - another perspective on simulator infrastructure
- [[RM L22 - Foundation Models and LLM Planning]] - course-side explanation of using LLMs for planning
- [[Embodied Intelligence - Synergy of Morphology, Action, Perception, and Learning]]

> For details, see the original text: `source_path`.
