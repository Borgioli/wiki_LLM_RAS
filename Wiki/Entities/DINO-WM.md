---
type: entity
category: system
aliases: [DINO-WM, DINOv2 World Model, DINO World Model]
domains: [Robotics, LLM & Deep Learning]
tags: [entity, world-model, jepa, planning, frozen-encoder]
updated: 2026-10-08
sources: 8
---
**DINO-WM (DINOv2 World Model, Zhou et al. 2024)** is a latent-space [[World Model]] that uses a **frozen DINOv2 encoder** as its visual front end and trains only an action-conditioned predictor. It is the flagship example on the JEPA route of "dealing with [[Representation Collapse|collapse]] by sidestepping it rather than solving it", and it has been the number-one comparison baseline for almost all subsequent lightweight world model papers.

## Key Facts

- **Architecture**: a frozen DINOv2 extracts patch representations -> a **causal Transformer** predictor autoregressively predicts the representations of future frames, conditioned on the patch representations of past frames + action + proprioception. The action embedding is injected by **concatenating it to every patch** (384-dim ViT-S patch + 10-dim action = 394 dims, with the action vector replicated 196 times).
- **Why it does not collapse**: the encoder is fixed, so the outputs are inherently non-degenerate. The price is the characterization Lucas Maes gives in [[CS25 L02 - JEPA and World Models]] -- **this is essentially "supervised dynamics learning", not end-to-end self-supervision**.
- **Planning method**: encode the current frame and the goal frame -> roll out an action sequence with the predictor -> **backpropagate** the L2 distance between the terminal state and the goal **into the action sequence** (or switch to sampling-based optimization such as MPPI), i.e., [[Model Predictive Control (MPC)]]-style online planning.
- **Where the slowness comes from**: the predictor has to ingest **196 patches × 384 dims**, and the quadratic complexity of attention makes a full plan take **~47 seconds**; LeWorldModel processes only 1 CLS vector and takes < 1 second, hence the claim that it is "about **50×** faster" ([[Survey of World Model Papers]] records 48×). Even when the planning FLOP budgets of the two are equalized, LeWorldModel remains competitive.
- **Boundary between strengths and weaknesses**: on PushT it is beaten by LeWorldModel, which has no proprioception and half the parameter count, and it **drops sharply once proprioception is removed** (heavily dependent on proprioception); but **DINO-WM still has the edge on OGBench Cube** -- the speaker attributes this to DINOv2 being pretrained on about 124 million natural images, which gives a better prior for 3D objects.
- **Targeted optimization**: Sparse Imagination goes squarely after the **K×M×H** rollout cost of ViT patch world models like DINO-WM, using random token dropout at inference time + Randomized Grouped Attention at training time, cutting PushT planning from 173s -> 82s.
- **Swapping in slots does not work**: OC-DINO-WM, which directly replaces patches with object representations, instead drops sharply (due to the change from a causal to a bidirectional Transformer, and because velocity/acceleration cannot be defined from a single static frame).

## Related

- [[Violation of Expectation (VoE)]] · [[LeJEPA]]
- [[JEPA (Joint Embedding Predictive Architecture)]] · [[LeJEPA]] · [[V-JEPA 2]] -- other answers from the same family of approaches
- [[World Model]] · [[Latent Dynamics]] · [[Representation Collapse]] · [[Self-Supervised Learning]]
- [[Vision Transformer (ViT)]] · [[Object-Centric Representation]] · [[Token Pruning]]
- [[Model Predictive Control (MPC)]] · [[Cross-Entropy Method (CEM)]] -- the two optimizers used for planning with it

## Appears in

- [[LeWorldModel (LeWM)]] -- the number-one comparison baseline: on Push-T, pixels-only LeWM surpasses DINO-WM+prop, which gets proprioception, and plans **48×** faster (about 200× fewer tokens); however, DINO-WM is still slightly ahead on the 3D OGBench-Cube, and its DINOv2 pretraining (~124M images) gives it an advantage in probing some physical quantities -- the paper itself provides this fairness note in a table footnote
- [[CS25 L02 - JEPA and World Models]]
- [[Survey of World Model Papers]]
- [[Survey of Future Frame Prediction and Visual Imagination]]
- [[H-JEPA (Hierarchical JEPA)]] -- a positioning contrast beyond Fig 9c: DINO-WM represents "frozen pretrained encoder + learned dynamics", while this paper represents "end-to-end + hierarchy".
- [[RoboJEPA (Scaling Robotic Latent World Models)]] -- in its Related Work, this paper explicitly places itself in the DINO-WM line (frozen vision backbone + CEM planning toward an image goal), differing only in scale: ==DINO-WM's predictor is about 20M and DINO-world's largest is 1.1B, whereas RoboJEPA is 8B==.
- [[HWM (Hierarchical Planning with Latent World Models)]] -- serves as the **second backbone** (Push-T): frozen DINOv2 + a 25M causal ViT for the low level, with the high level scaled up to 75M. ⭐ It also carries the conclusion that "hierarchy does not come down to capacity": ==scaling the single-level DINO-WM from **44M to 98M** actually drops the Push-T score from 55/17 to **35/15**, whereas the 94M hierarchical version gets 78/61==.
