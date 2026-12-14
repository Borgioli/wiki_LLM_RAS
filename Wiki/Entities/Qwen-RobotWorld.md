---
type: entity
category: system
aliases: [Qwen-RobotWorld, Tongyi World Model]
domains: [Robotics]
tags: [entity, system, world-model, video-generation, language-conditioned, qwen-robot]
updated: 2026-06-21
sources: 4
---

The world model of the [[Qwen Team]] Qwen-Robot Suite: a [[World Model|world model]] that uses natural language as a unified action interface and a Double-Stream MMDiT for language-conditioned video generation.

## Key facts
- **Core idea**: Treat natural language as the world model action a_t, so that the four domains of manipulation/driving/navigation/H2R all become "the same language-conditioned video generation task" s_{t+1}=f(s_t,a_t), with physical knowledge across domains reinforcing one another.
- **Architecture**: 60-layer double-stream MMDiT (20B) + frozen [[Qwen-VL|Qwen2.5-VL]] action encoding + Wan-VAE; uses an MLLM rather than T5/CLIP, scoring 1.00 on 4/5 physics adherence items.
- **Data**: EWK 8.6M video-text pairs (200M+ frames), action-language mapping unifying 20+ embodiments / 500+ action categories + five-level hierarchical annotation.
- **Performance**: Ranked first in overall score on EWMBench & DreamGen Bench, and the strongest open-source model on WorldModelBench & PBench.
- **Three applications**: Synthetic data engine / policy evaluation environment / action planning signal, serving [[Qwen-RobotManip]] / [[Qwen-RobotNav]] in a closed loop.

## Related
- [[Qwen Team]] · [[Qwen-VL]]
- [[Qwen-RobotNav]] · [[Qwen-RobotManip]] (same suite)
- [[World Model]] · [[Latent Video Diffusion]] · [[Diffusion Transformer (DiT)]] · [[Flow Matching]] · [[Cross-Embodiment Generalization]]

## Appears in
- [[Qwen-RobotWorld (paper)]] (source card)
- [[Robotics]]
