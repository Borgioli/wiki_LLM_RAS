---
type: entity
category: system
aliases: [Cosmos-Policy]
domains: [Robotics]
tags: [entity, world-action-model, video-diffusion, baseline]
updated: 2026-10-16
sources: 6
---

**Cosmos-Policy** is a [[World Action Model (WAM)|World-Action Model]] built on the [[NVIDIA]] Cosmos video diffusion backbone: a policy that generates the future in video latents and decodes actions. [[Geometric Action Model (GAM)]] uses it as its main WAM baseline: GAM runs a single feed-forward pass with no diffusion denoising and is about **55×** faster than Cosmos-Policy.

## Key facts

- Approach: video-diffusion WAM ([[Latent Video Diffusion]] / [[Diffusion Transformer (DiT)]] backbone); inference requires multi-step denoising → high latency (see [[Inference Efficiency]]).
- In the four-axis taxonomy of [[World Action Models - A Survey]], it belongs to the Latent-Only / diffusion / joint-generation category.

## Related

- [[World Action Model (WAM)]]
- [[Geometric Action Model (GAM)]]
- [[NVIDIA]]
- [[Latent Video Diffusion]]
- [[Inference Efficiency]]
- [[DreamDojo]]
- [[Executability Gap]]
- [[Value Function]]
- [[WorldArena]]

## Appears in

- [[Geometric Action Model (GAM)]] (WAM speed / robustness comparison baseline)
- [[VPP2]] — comparison baseline: LIBERO-ID 98.5 vs VPP2 98.8, but LIBERO-OOD 10.5 vs 63.9
