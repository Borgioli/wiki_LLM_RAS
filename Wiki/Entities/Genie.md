---
type: entity
category: system
aliases:
  - Genie
  - Genie (Google DeepMind)
domains:
  - Surgery Robotics
tags: []
updated: 2026-11-20
sources: 12
---

An action-label-free interactive video [[World Model]] (Generative Interactive Environments) released by [[Google DeepMind]], which automatically learns latent action representations from large-scale unlabeled video and is the direct source of the [[SurgWM (Surgical Vision World Model)]] architecture.

## Key facts

- **Core question**: How can an interactive world model be learned from pure video data without any explicit action labels?
- **Architecture**: Three modules: a video tokenizer (compresses frames into discrete tokens) → an [[Inverse Dynamics Model (IDM)]] (infers latent actions from adjacent frames) → a temporal dynamics model (predicts the next frame).
- **Training data**: Uses only video (game footage, robot videos, etc.), with no action annotation required; the IDM is the key to automatically discovering action semantics from the data.
- **Interactivity**: At inference time the user can inject latent actions and the model generates the corresponding next frame, in effect a game engine for controllable video generation.
- **Genie 2** (2024): Extends to 3D-consistent scene generation, supporting longer horizons and more realistic physics.
- **Surgical application**: [[SurgWM (Surgical Vision World Model)]] directly adopts Genie's three-module architecture (tokenizer + IDM + dynamics) and transfers it to a predictive world model for laparoscopic surgical video.
- Difference from [[Dreamer]]: Dreamer is RL that requires explicit reward signals, whereas Genie uses no actions or rewards at all and relies on the IDM for self-supervision.

## Related

- [[World Model]] — Genie is a representative interactive video world model
- [[Inverse Dynamics Model (IDM)]] — the core module with which Genie automatically discovers latent actions
- [[Latent Video Diffusion]] — belongs to the same family of latent-space video generation
- [[SurgWM (Surgical Vision World Model)]] — a directly derived system in the surgical domain
- [[Dreamer]] — also a video world model, but requires action annotation + RL
- [[V-JEPA 2]] — Meta's alternative route to pretraining on unlabeled video
- [[Google DeepMind]] — the releasing organization
- [[Embodied Intelligence]] — Genie's core motivation is training embodied intelligent agents
- [[WorldArena]]
- [[Variational Autoencoder (VAE)]]

## Appears in

- [[Genie - Generative Interactive Environments]] (source card: ICML 2024 Best Paper, video-only → frame-level controllability)
- [[DreamGen - Video World Models for Robot Learning]] (its latent action model is the intellectual origin of LAPA)
- [[CLAW - Continuous Latent Action World Models|CLAW]] (UChicago + TTIC 2026-06: a continuous 32-dimensional latent action + a gradient-reversal adversarial pathway in place of the VQ bottleneck; Crafter planning 68.33 %, 26.67 % with the adversarial term removed)
- [[SurgTransfer - Multi-Step Latent Action Modeling for Action Transfer|SurgTransfer]] (unifies the LAMs of Genie / AdaWorld into three "historical observations → predicted observations" forms, with the discrete autoregressive LAM as one of its baselines)
