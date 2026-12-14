---
type: source
aliases:
  - GAM
  - GAM Source Card
domains: [Robotics]
source_path: "[[Notes_Geometric Action Model for Robot Policy Learning]]"
authors: Jisang Han, Seonghu Jeon, Jaewoo Jung, René Zurbrügg, Honggyu An, Tifanny Portela, Marco Hutter, Marc Pollefeys, Seungryong Kim, Sunghwan Hong
venue: arXiv preprint 2606.17046 (cs.RO, 2026)
date: 2026-06-15
tags: [geometric-foundation-model, world-action-model, vla, inference-efficiency]
updated: 2026-10-16
---

## TL;DR

GAM takes a **pretrained geometric foundation model ([[Geometric Foundation Model (GFM)]], here DA3-Giant) as the unified backbone of a robot policy**: perception, future prediction, and action decoding are all carried out within the GFM's own 3D geometric latent space. Method: the GFM is split at layer `L_s=12`; the shallow layers serve as the observation encoder, and a causal transformer is inserted at the split, which, conditioned on language/proprioception/action history, jointly predicts "the next-frame geometry tokens + the next action token" (analogous to next-token prediction). The predicted future tokens are then fed back into the deep layers of the GFM, where the native DPT depth head decodes future depth and a lightweight action head regresses the action chunk. Results: only 1.4B parameters, 6.9 ms per step (≈145 Hz, CUDA Graphs deployment; 17.5 ms in the matched setting), 97.6% on LIBERO, and **83.1% under camera perturbation, +9.7p over the second best**. This upgrades the GFM from a "static feature extractor" to "a world model that predicts the future + an action head".

## Key contributions / claims

- **GFM as backbone rather than feature source**: for the first time, the complete multi-layer structure of a GFM is repurposed into a unified "perception + temporal world modeling + action decoding" pipeline, with only a causal predictor inserted and minimal architectural changes.
- **Actions and future geometry are jointly predicted in a single autoregressive sequence**, sharing the GFM's 3D latent space → geometric world dynamics are internalized into the policy.
- **The split layer has a sweet spot**: `L_s=12` is optimal; performance collapses if it is too shallow (0) or too deep (27/33/39), since the predicted future tokens must pass through sufficiently many GFM layers to be fused with the 3D prior.
- **A win on both efficiency and robustness**: a single feed-forward pass with no diffusion denoising → 55× faster than [[Cosmos-Policy]]; an explicit 3D prior → the smallest performance drop under OOD camera-viewpoint perturbation (↓12.1).
- **Contrast with the "distill the GFM only" approach** (Spatial Forcing / ROCKET): the latter drops to nearly zero under camera perturbation (0.1%), corroborating the value of fully repurposing the GFM.

## Involves

- Entities: [[OpenVLA]] · [[Cosmos-Policy]] · [[Depth Anything 3 (DA3)]] · [[KAIST AI]] · [[ETH Zurich]] · [[LIBERO]]
- Concepts: [[Geometric Foundation Model (GFM)]] · [[World Model]] · [[World Action Model (WAM)]] · [[Vision-Language-Action Model (VLA)]] · [[Action Chunking]] · [[Foundation Model]] · [[Robot Manipulation]] · [[Imitation Learning]] · [[Inference Efficiency]]

## Related sources

- [[World Action Models - A Survey]] (GAM is a concrete WAM instance under that framework: geometric substrate + joint generation + hybrid + single-step high frequency) · [[WAM Evolution — A Walkthrough of 109 WAMs]] (position in the evolutionary lineage + four-axis quick-reference table, used to situate GAM/Cosmos-Policy)
- [[Comprehensive Survey of World Models for Embodied AI]] · [[VLA Model Survey - An Action Tokenization Perspective]] · [[Survey of Real-World DRL Robotics Successes]]
- [[VPP2]] — **the other end of the latency/scale spectrum**: VPP2 is a 14B video foundation model + 0.9B action expert at 0.22 s/chunk; GAM is a 1.4B geometric substrate at 6.9 ms. The two papers give opposite answers to "how abstract should a predictive substrate be"

> For details, see the original text: `source_path` (includes section-by-section PDF page anchors, equations Eq.1–9, and the figures from Table 1/3/4). This card only synthesizes and cross-references; it does not reproduce the full text.
