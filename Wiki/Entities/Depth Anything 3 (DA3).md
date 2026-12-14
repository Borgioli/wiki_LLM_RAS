---
type: entity
category: system
aliases: [Depth Anything 3, DA3, Depth Anything 3 (DA3)]
domains: [Robotics]
tags: [entity, geometric-foundation-model, depth, 3d-geometry]
updated: 2026-06-25
sources: 2
---

**Depth Anything 3 (DA3)** is the third-generation **geometric foundation model** of the Depth Anything series ([[Geometric Foundation Model (GFM)]]): a feed-forward transformer that directly regresses dense 3D geometry (depth / point map / camera parameters) from single- / multi-view RGB. [[Geometric Action Model (GAM)]] uses its **Giant** version as the unified backbone of a robot policy: perception, future prediction, and action decoding are all carried out within DA3's 3D geometric latent space.

## Key facts

- Category: geometric foundation model (alongside VGGT, a representative work of [[Geometric Foundation Model (GFM)]]).
- Output: dense depth / point map / camera pose; comes with a DPT depth head (GAM reuses it to decode future depth).
- Usage (GAM): split at around layer 12, with the shallow layers serving as the observation encoder and the deep layers fusing the predicted future tokens into the 3D prior.

## Related

- [[Geometric Foundation Model (GFM)]]
- [[Geometric Action Model (GAM)]]
- [[Point Cloud]]
- [[6-DoF Pose Estimation]]

## Appears in

- [[Geometric Action Model (GAM)]] (DA3-Giant as the world-action backbone)
- [[Geometric Foundation Model (GFM)]] (one of the representative works)
- [[Surg-UniWorld]] -- DA3 depth as one of the control modalities
