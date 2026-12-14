---
type: source
aliases:
  - DiT Source Card
domains: [Surgery Robotics]
source_path: "[[Notes_Scalable Diffusion Models with Transformers (DiT)]]"
authors: William Peebles, Saining Xie
venue: ICCV 2023
date: 2022-12-19
tags: [dit, diffusion-transformer, adaln-zero, scaling-law, plwm-background, milestone-paper]
updated: 2026-06-05
---
## TL;DR
Peebles & Xie ([[UC Berkeley]] / NYU, work done at [[Meta AI]] FAIR) replaced the **U-Net backbone of diffusion models with a pure Transformer** ([[Diffusion Transformer (DiT)]]), showing that the convolutional inductive bias is not necessary and reaping the benefits of the Transformer [[Scaling Laws|scaling law]]. The core engineering finding is **adaLN-Zero**: the timestep/class is regressed into the LayerNorm scale/shift plus a **zero-initialized** residual scaling, so that every block starts out as an identity mapping (inheriting the idea from [[ResNet - Deep Residual Learning|ResNet]]). DiT-XL/2 achieved a SOTA FID of 2.27 on ImageNet 256².

## Key Contributions / Claims
- **U-Net → Transformer**: the backbone is swapped at the architecture level, while the objective level remains [[Denoising Diffusion Probabilistic Models (DDPM)|DDPM]] (inherited via ADM).
- **adaLN-Zero**: the best of the four conditioning injection methods; the "identity start" is key to performance and stability.
- **Gflops ↔ FID strong negative correlation (−0.93)**: more compute yields better generation, and **a large model + few sampling steps** beats a small model with many steps, which is the basis for model selection in compute-constrained scenarios.
- **Downstream**: the standard backbone for Stable Diffusion 3 and the [[Cosmos-H-Surgical|Cosmos]] video world model / IDM.

## Involves
- Entities: [[UC Berkeley]] · [[Meta AI]]
- Concepts: [[Diffusion Transformer (DiT)]] · [[Denoising Diffusion Probabilistic Models (DDPM)]] · [[Transformer]] · [[Scaling Laws]] · [[Latent Video Diffusion]]

## Related sources
- [[Denoising Diffusion Probabilistic Models (DDPM)|DDPM]] (objective level) · [[Flow Matching for Generative Modeling]] — the Diffusion trio
- [[Transformer - Attention Is All You Need]] · [[ResNet - Deep Residual Learning]] — sources of the backbone and identity initialization
- [[Cosmos-H-Surgical]] — uses DiT as the backbone of the video world model / IDM

> For the comparison of the four adaLN-Zero variants and the scaling experiments, see the original paper.
