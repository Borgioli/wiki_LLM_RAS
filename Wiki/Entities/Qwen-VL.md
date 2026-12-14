---
type: entity
category: system
aliases: [Qwen-VL, Qwen2.5-VL, Qwen3-VL, Qwen3.5-VL, Qwen3.5-4B, Tongyi Qianwen VL]
domains: [Robotics, LLM & Deep Learning]
tags: [entity, system, vlm, multimodal, qwen, backbone]
updated: 2026-06-21
sources: 6
---

The vision-language model (VLM) family from [[Qwen Team]], natively multimodal with early-fusion visual tokens, serving as the common perception/semantic backbone of the three components of the Qwen-Robot Suite.

## Key facts
- **Backbone playing different roles across the three components**: [[Qwen-RobotNav]] uses **Qwen3-VL** (SigLIP-2 ViT + 2D-RoPE dynamic resolution + DeepStack) as the navigation policy backbone; [[Qwen-RobotManip]] uses **Qwen3.5-4B** as the VLA backbone (connected to a [[Diffusion Transformer (DiT)|DiT]] action expert); [[Qwen-RobotWorld]] uses a **frozen Qwen2.5-VL** as the language action encoder.
- The world knowledge/spatial understanding conferred by large-scale vision-language pretraining is the common premise for the three components to "leverage the VLM to prevent degradation + perform grounding"; action training is paired with VL co-training to prevent catastrophic forgetting.
- Using an MLLM rather than [[Text-to-Image Generation|T5/CLIP]] as the world model's action encoder: deep language understanding parses compound instructions, and internalized world knowledge implicitly constrains physical plausibility (the core design judgment of RobotWorld).

## Related
- [[Qwen Team]]
- [[Qwen-RobotNav]] · [[Qwen-RobotManip]] · [[Qwen-RobotWorld]]
- [[Foundation Model]] · [[Transformer]] · [[Vision-Language-Action Model (VLA)]]
- [[CLIP]]
- [[LLaVA]]
- [[RoPE (Rotary Position Embedding)]]
- [[Thinking Machines]]
- [[Vision Transformer (ViT)]]
- [[Vision-Language Model (VLM)]]

## Appears in
- [[Qwen-RobotNav (paper)]] · [[Qwen-RobotManip (paper)]] · [[Qwen-RobotWorld (paper)]]
