---
type: source
aliases:
  - Genie
  - Generative Interactive Environments
  - Genie (Bruce et al. 2024)
domains: [Surgery Robotics]
source_path: "[[Notes_Genie - Generative Interactive Environments]]"
authors: Jake Bruce, Michael Dennis, Ashley Edwards, Jack Parker-Holder, Yuge (Jimmy) Shi, et al. (24 authors, Google DeepMind)
venue: ICML 2024 (Best Paper) (arXiv 2402.15391)
date: 2024-02-23
tags: [world-model, genie, latent-action-model, st-transformer, video-tokenizer, maskgit, unsupervised, plwm-background, milestone-paper]
updated: 2026-06-23
---
## TL;DR
[[Genie]] ([[Google DeepMind]]) is an **11B-parameter** **foundation [[World Model]]** trained **entirely from unlabeled Internet videos**, which upgrades "passive video generation" into "interactive environments that can be controlled frame by frame". It has three components: ① a **video tokenizer** (VQ-VAE + ST-transformer, which compresses video into discrete tokens); ② a **[[Latent Action Model]] (LAM)**: it infers a **discrete latent action** from adjacent frames **without supervision** (the codebook has only $|A|{=}8$, to enforce playability) - essentially an [[Inverse Dynamics Model (IDM)]]; ③ a **dynamics model**: a [[MaskGIT]] decoder-only transformer that predicts the next frame's tokens in parallel. **The magic**: the LAM is **discarded at inference time** and replaced by discrete actions input by the user - so even "videos without action labels" can yield a **controllable** world model. It was trained on 30k hours of 2D platformer game videos; scaling is smooth (40M→2.7B), and the approach also transfers to RT1 robot videos, learning semantically consistent latent actions. For surgery: endoscopic videos inherently lack action annotations, and the LAM is the direct template for [[SurgWM (Surgical Vision World Model)]].

## Key Contributions / Claims
- **video-only → frame-level controllability** (Table 1): in contrast to "World Models (the Ha/Dreamer family) = Video + Actions" and "Video Models (Phenaki) = Video + Text, video-level" - Genie's actions are not given but are **learned latent variables**.
- **LAM (the soul of the system)**: the encoder takes in past frames + the future frame to infer a continuous action, while the decoder receives only past frames + the action to reconstruct the future; the bottleneck forces the latent action to encode "the real changes between frames"; VQ quantizes to $|A|{=}8$; ablations show that **a LAM fed with pixels outperforms one fed with tokens** (tokenization loses motion information and harms controllability).
- **ST-transformer used throughout all three components**: spatial attention (within a single frame) + temporal causal attention (across frames); the dominant compute cost scales **linearly with the number of frames** rather than with the square of the total token count - making long video generation feasible.
- **dynamics = MaskGIT**: mask-then-predict training, with ~25 steps of parallel decoding per frame at inference; using an **additive embedding** (rather than concat) for latent actions is better for controllability.
- **Transfer to robotics + an engine for agents**: a 2.5B model trained on RT1 alone, without any labels, learns semantically consistent latent actions (down/up/left); with the frozen LAM labeling expert videos, ~200 real action samples are enough for BC to approach the oracle (CoinRun) - hard evidence that "Internet videos unlock data for RL".
- **Limitations**: it can hallucinate futures, has a memory of only 16 frames, runs at ~1FPS, is computationally expensive, and checkpoints/datasets are not open-sourced. For surgery: the core issues are the interpretability of latent actions and their alignment with real instrument degrees of freedom (it is better suited to data augmentation/representation pretraining than to direct closed-loop control).

## Involves
- Entities: [[Genie]] · [[Google DeepMind]] · [[SurgWM (Surgical Vision World Model)]]
- Concepts: [[Latent Action Model]] · [[Inverse Dynamics Model (IDM)]] · [[World Model]] · [[MaskGIT]] · [[VQ-VAE]] · [[Action-Free Training]] · [[Latent Video Diffusion]] (a related family of video world models, for comparison)
- [[Variational Autoencoder (VAE)]]

## Related sources
- [[DreamerV3 - Mastering Diverse Domains through World Models]] — the preceding paper; an RL world model with action inputs, forming a paradigm contrast with Genie's "video-only, learned actions"
- [[World Models (Ha & Schmidhuber)]] — the starting point of the paradigm with action inputs
- [[Surgical Vision World Model (SurgWM)]] — a direct derivative that brings Genie's three components (tokenizer+LAM+MaskGIT) to endoscopy
- [[DreamGen - Video World Models for Robot Learning]] — the following paper; the Genie LAM is the intellectual source of its LAPA pseudo-labeling route
- [[Background Roadmap - PLWM Getting-Started Roadmap]] — the fourth paper in the classic world model chain

> For the LAM inference mechanism, ST-transformer/MaskGIT details, scaling curves, and RT1 transfer, see the raw notes.
