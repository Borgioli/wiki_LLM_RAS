---
type: source
domains: [Robotics]
source_path: "[[Robotics/Survey/02_VLA]]"
authors: 
venue: 
date: 
tags: [survey, VLA, world-model, action-tokenization, benchmark]
updated: 2026-08-03
---

## TL;DR

Volume 02 of the vault's topic-by-topic survey suite (English original): it compiles **6** external surveys on VLA / world models, giving the authors, contributions, taxonomy and main findings of each, and closes with a cross-paper synthesis. The central judgment is that VLA architectures have passed through four stages — discrete bin tokens → VLM backbones → diffusion/flow action heads → **hierarchical (VLM planner + low-level policy)** — and that the last of these is becoming the dominant paradigm; evaluation, meanwhile, lags badly behind architectural evolution.

## Key Contributions / Claims

- **PKU's unified "action token" framework** (Zhong, Bai, et al.): reduces all VLAs to producing a chain of action tokens and lists eight token types — language description, code, affordance, trajectory, goal state, latent representation, raw action, and reasoning (reasoning is a meta-token that enhances the other seven). It predicts that future architectures will be layered: language/code at the top, trajectory/affordance in the middle, and raw actions at the bottom.
- **VLA Anatomy survey** (IROOTECH / KCL / Imperial / TU Darmstadt): organized as a pyramid, with five major challenges: Representation / Execution / Generalization / Safety / Dataset & Evaluation; its core assertion is that **the gap between abstract semantics and embodied physical reality** is the truly fundamental problem, and that safety currently relies mainly on external guardrails rather than intrinsic model design.
- **Survey of VLAs for real-world applications** (University of Tokyo / Oxford / UT Austin, IEEE Access): the only one that connects the full software and hardware stack; it distills **7 sensorimotor architectures** (Transformer + discrete tokens / Transformer + diffusion head / DiT / VLM + discrete tokens / VLM + diffusion head / VLM + flow matching head / VLM + DiT); it points out that diffusion/flow action heads can achieve 50 Hz control.
- **Three-stage evolutionary division** (Cornell / HKUST, covering 80+ models): Foundational Integration (2022–23, RT-1/RT-2/VIMA/Gato) → Specialization & Embodied Reasoning (2024, OpenVLA/Octo/π₀) → Generalization & Safety-Critical Deployment (2025, TinyVLA/FAST). Figures: LoRA cuts the trainable parameters of a 7B backbone to ~20M; FAST tokenization gives up to 15× inference speedup.
- **Survey of world models for embodied AI** (Nankai University / A*STAR): unifies world models under a POMDP formalization, with a three-axis taxonomy of function (decision-coupled vs general-purpose prediction), time (sequential simulation vs global difference prediction) and space (global latent vector / token sequence / spatial latent grid / decomposed rendering such as 3DGS and NeRF). Judgment: RSSM remains the foundation and the Dreamer family is the most influential; SSMs such as Mamba are rising as linear-complexity alternatives; diffusion world models dominate long-horizon generation. **Key gap: metrics look only at pixel fidelity, not at physical consistency / dynamics / causality.**
- **Manipulation-oriented survey from Harbin Institute of Technology (Shenzhen)**: splits methods into Monolithic (single-system RT-2/OpenVLA families; dual-system, either cascaded or parallel) and Hierarchical (Planner-Only in its program/keypoint/subtask forms, and Planner+Policy); it also organizes three RL integration routes, online / offline / hybrid, and training-free acceleration methods such as FlashVLA and EfficientVLA.
- **Consensus list on data and evaluation**: OXE (1M+ trajectories, 22 embodiments), DROID (76K), BridgeData V2 (60K), RT-1 (130K episodes); simulation benchmarks LIBERO / CALVIN / SimplerEnv / MetaWorld / RLBench / ManiSkill. **The consensus gap** is that metrics are still dominated by short-horizon binary success rates and lack long-horizon, robustness and safety dimensions.
- **Nine widely acknowledged open problems**: data scarcity and heterogeneity, 50+ Hz real-time inference, open-world and cross-embodiment generalization, long-horizon planning with error recovery, safety alignment, 3D spatial understanding (most methods are still in 2D), the IL→RL transition, world-model-driven imaginative planning, and evaluation standardization.

## Related

- Entities: [[Peking University]] · [[RT-1]] · [[RT-2]] · [[OpenVLA]] · [[π₀ (pi-0)]] · [[Open X-Embodiment]] · [[LIBERO]] · [[Figure AI]] · [[Dreamer]] · [[Mamba]]
- Concepts: [[Vision-Language-Action Model (VLA)]] · [[Action Tokenization]] · [[World Model]] · [[Affordance]] · [[Flow Matching]] · [[Diffusion Policy]] · [[Diffusion Transformer (DiT)]] · [[Recurrent State Space Model (RSSM)]] · [[State Space Model (SSM)]] · [[Partially Observable MDP (POMDP)]] · [[4D Gaussian Splatting]] · [[LoRA]] · [[Cross-Embodiment Generalization]] · [[Imitation Learning]] · [[Reinforcement Learning]]
- [[CALVIN]]
- [[DROID]]
- [[Dual-System Architecture (System 1 - System 2)]]
- [[ManiSkill]]
- [[RL Post-Training (for VLA)]]
- [[SimplerEnv]]
- [[VIMA]]
- [[Vision-Language Model (VLM)]]

## Related sources

- [[Topic-by-Topic Survey Suite]] — the master card of the suite this volume belongs to
- [[VLA Model Survey - An Action Tokenization Perspective]] — standalone close-reading card for paper 1 in this volume
- [[Comprehensive Survey of World Models for Embodied AI]] — standalone close-reading card for paper 5 in this volume
- [[Comprehensive Survey on a Unified Understanding of Robot Manipulation]] · [[World Action Models - A Survey]]
- [[Survey 08 - Evaluation and Perception]] — the evaluation volume of the same suite, which picks up the evaluation gap identified in this volume

> For details, see the original: `source_path`.
