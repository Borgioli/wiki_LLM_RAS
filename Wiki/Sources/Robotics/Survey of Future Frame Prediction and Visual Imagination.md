---
type: source
domains: [Robotics]
source_path: "[[Robotics/Papers/Future Frame/_SURVEY]]"
authors: 
venue: 
date: 
tags: [survey, world-model, VLA, future-prediction, planning]
updated: 2026-08-03
---

## TL;DR

A comparative survey of two papers, on the theme of building "visual imagination" (predicting how the environment evolves under actions) into robot policies. The main argument: there are two complementary routes to future frame prediction. FutureVLA treats it as **auxiliary supervision during pre-training** of a [[Vision-Language-Action Model (VLA)]] (answering "how to make a VLA internalize the future"), while Sparse Imagination treats it as an **explicit rollout engine for test-time MPC** (answering "how to make visual world model planning affordable to run"). The survey's verdict is that **"what to predict" matters more than "whether to predict"**, and that the future signal must be structurally decoupled to avoid being drowned out by task-irrelevant visual detail.

## Key Contributions / Claims

- **FutureVLA (JVPM framework)**: uses the WAN 3D-VAE to encode 17 consecutive frames into temporal tokens, which Joint Visuomotor Gating splits into visual tokens and motion tokens; the visual stream is supervised to reconstruct the **first-frame** latent (rather than future frames), while the motion stream draws spatial constraints from the static scene via gated cross-attention. This deliberately avoids the **visual dominance** of WorldVLA-style full-frame reconstruction.
- **FutureVLA numbers**: 98.3% average on LIBERO; SimplerEnv Google robot +11.4%, WidowX +22%; +26.7% over [[π₀ (pi-0)]] on 4 real-robot [[Franka Panda]] tasks. Ablations show that directly using multi-frame tokens as supervision actually lowers performance (62.5% → 58.4%).
- **Temporal granularity is a hard constraint**: 17 consecutive frames are significantly better than LAPA / Villa-X-style sparse pairs of 2/5 frames; yet 21 frames degrade again due to the mismatch with 16-step [[Action Chunking]].
- **Sparse Imagination**: applies random dropout to [[Vision Transformer (ViT)]] patch tokens at inference time, and uses **Randomized Grouped Attention** during training (tokens are randomly split into two groups, with intra-group attention) to force the model to accept arbitrary sparse inputs, breaking the K×M×H rollout cost of DINO-WM-type models.
- **Sparse Imagination numbers**: PushT planning time 173s → 82s (−52.6%); on real-robot LeRobot PickPlace, SmolVLA success rate 60% → 80% and latency 19.1s → 10.4s.
- **Counterintuitive conclusion**: random sampling consistently outperforms attention-based/learned importance pruning (LTRP / STAR / ATC). Static importance metrics suffer from a "**blind spot problem**": when an object of interest falls into a region the system systematically ignores, candidate action features become indistinguishable and CEM selection collapses.
- **Shared gap**: both sidestep **error accumulation** in imagination (FutureVLA predicts only one chunk, and Sparse Imagination has a planning horizon of only H=5), so long-horizon drift is unverified.
- **Directions proposed by the survey**: adaptive sparsity; bringing "decoupling static vision from dynamic motion" into world model rollout (sparsifying only the motion tokens); and listing the end-to-end latency budget as a first-class evaluation metric instead of looking only at success rate.

## Related

- Entities: [[π₀ (pi-0)]] · [[GR00T N1]] · [[Franka Panda]] · [[LIBERO]] · [[Open X-Embodiment]]
- Concepts: [[Vision-Language-Action Model (VLA)]] · [[World Model]] · [[Model Predictive Control (MPC)]] · [[Vision Transformer (ViT)]] · [[Action Chunking]] · [[Latent Video Diffusion]]
- [[Cross-Entropy Method (CEM)]]
- [[DINO-WM]]
- [[SimplerEnv]]
- [[Token Pruning]]

## Related sources

- Companion survey: [[Survey of Video Latent Compression and Embodied World Models]] (likewise built around the theme of "compressing into action-relevant latent representations")
- [[World Action Models - A Survey]] · [[Comprehensive Survey of World Models for Embodied AI]]
- [[DreamerV3 - Mastering Diverse Domains through World Models]] (the prototype for doing RL with latent imagination)

> For details, see the original text: `source_path`.
