---
type: source
aliases: [Qwen-RobotWorld, Qwen RobotWorld, Tongyi World Model]
domains: [Robotics]
source_path: "[[Notes_Qwen-RobotWorld]]"
authors: Qwen Team (Jie Zhang, Xiaoyue Chen, … Jiazhao Zhang, Xiong-Hui Chen, Chenfei Wu)
venue: Technical Report (Qwen-Robot Suite), Alibaba — 2026-06-16
date: 2026-06-16
tags: [qwen-robot, world-model, video-generation, language-conditioned, mmdit, qwen2.5-vl, cross-embodiment]
updated: 2026-06-21
---
> This card is the **paper source card** for [[Qwen-RobotWorld]]; for the **entity page** of the same name (summary of model facts), see [[Qwen-RobotWorld]] (Entities/).


## TL;DR

[[Qwen-RobotWorld]] is a **language-conditioned video [[World Model|world model]]**: using natural language as a unified action interface, it predicts physically plausible future visual trajectories from the current observation, s_{t+1}=f(s_t,a_t), spanning four domains: manipulation, autonomous driving, indoor navigation, and human-to-robot transfer. Three core designs: ① **Double-Stream MMDiT + MLLM action encoding**: a 60-layer dual-stream diffusion transformer (20B), in which the understanding stream takes frozen [[Qwen-VL|Qwen2.5-VL]] semantics (actions) and the generation stream takes Wan-VAE latents (states), with joint attention at every layer; using an MLLM rather than T5/CLIP, so that deep language understanding and internalized world knowledge implicitly constrain physical plausibility. ② **EWK dataset**: 8.6M video-text pairs (200M+ frames), with an action-language mapping that unifies 20+ embodiments / 500+ action categories, plus five-level hierarchical annotation. ③ **General+Expert progressive curriculum**. It ranks **first in overall score** on EWMBench and DreamGen Bench, and is the strongest open-source model on WorldModelBench and PBench. The unified model supports three applications: synthetic data engine, policy evaluation environment, and action planning signal. It is the "world model leg" of the [[Qwen Team]]'s three-part Qwen-Robot set.

## Key Contributions / Claims

- **The purest implementation of language as the action interface of a world model**: videos of a Franka gripper / autonomous vehicle / navigation agent all become "the same language-conditioned video generation task", and cross-domain physical knowledge is mutually reinforcing rather than conflicting.
- **MLLM action encoder** (frozen [[Qwen-VL|Qwen2.5-VL]]) outperforms the lightweight [[Text-to-Image Generation|T5/CLIP]] encoders: compound instruction parsing + physical constraints (WorldModelBench physics adherence 1.00 on 4/5 items), combined with T2I co-training to prevent cross-frame object deformation.
- **action-language mapping + five-level hierarchical annotation**: unifies heterogeneous embodied videos into a trainable corpus, where every caption is a self-contained action specification.
- **Scene2Robot three-segment conditioning**: reuses the same backbone with zero modification for human-to-robot video editing (three segments: scene + robot reference + generation, fused by joint attention).
- **Three classes of downstream applications** that close the loop by serving the other two reports in the suite (acting as data engine / evaluator for [[Qwen-RobotManip]] / [[Qwen-RobotNav]]); together with the H2R synthesis of RobotManip, it forms complementary "action-side + video-side" data engines.
- **Limitations**: low output resolution drags down general quality scores; long-horizon behavior generalization is relatively weak; downstream value is mostly shown through qualitative demos and not quantified; cost at the 27B scale is not reported; the report provides no code link.

## Related Entries

- Entities: [[Qwen Team]] · [[Qwen-RobotManip]] · [[Qwen-RobotNav]] · [[Qwen-VL]] (for the VLNVerse navigation data, see the [[NavFoM]] lineage)
- Concepts: [[World Model]] · [[Latent Video Diffusion]] · [[Diffusion Transformer (DiT)]] · [[Flow Matching]] · [[Cross-Embodiment Generalization]] · [[Text-to-Image Generation]] · [[Human Data]] · [[Vision-Language-Action Model (VLA)]] · [[Visual Language Navigation]]

## Related sources

- [[Qwen-RobotNav]] · [[Qwen-RobotManip]] (same suite) · [[Comprehensive Survey of World Models for Embodied AI]] · [[Geometric Action Model (GAM)]]

> For details, see the original: `source_path` (includes section-by-section PDF page anchors, Table 1–5, and the five-level annotation prompt templates). This card only provides synthesis and cross-references and does not reproduce the full text.
