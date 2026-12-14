---
type: entity
category: system
aliases:
  - Dreamer
  - DreamerV3
domains:
  - Robotics
  - Projects
tags: []
updated: 2026-10-08
sources: 13
---

A model-based RL series (DreamerV1–V3) built on the [[Recurrent State Space Model (RSSM)]]. Its core idea is "learning in imagination": imagined trajectories are unrolled inside a compressed latent world model and used to train the policy, without frequent interaction with the real environment.

## Key facts

- **Institution**: [[Google DeepMind]] (led by Danijar Hafner); V1 (2019) → V2 (2020) → V3 (2023).
- **[[Recurrent State Space Model (RSSM)]]**: a recurrent state space model with a GRU at its core, which maintains both deterministic (recurrent) and stochastic states, balancing expressiveness and stability.
- **"Learning in imagination"**: virtual trajectories are rolled out in latent space, and the Actor-Critic computes gradients on these imagined trajectories, greatly reducing the consumption of real-environment samples.
- **DreamerV3** improvements: the symlog transform to handle differences in reward magnitude, KL balancing, and free nats — allowing a single hyperparameter configuration to reach SOTA simultaneously across heterogeneous environments such as Atari, DeepMind Control Suite, and Minecraft.
- **Data efficiency**: reaches human-level performance on Atari in 200K steps, several times the sample efficiency of model-free RL.
- **Limitations**: the world model's reconstruction error remains a bottleneck on high-resolution real images; long-horizon planning is still difficult.
- **Difference from [[Genie]]**: Dreamer requires an explicit reward signal; Genie is entirely annotation-free and discovers actions on its own through an [[Inverse Dynamics Model (IDM)]].
- **In the [[Projects]] domain**: the Boardgame Robot project draws on Dreamer's world model approach for board game planning.
- **[[V-JEPA 2]]** is the point of comparison for Meta's approach of action-free video pretraining.

## Related

- [[Recurrent State Space Model (RSSM)]] — Dreamer's core world model architecture
- [[World Model]] — Dreamer is a representative latent world model system
- [[Genie]] — a video world model of the same kind, but without action annotations
- [[V-JEPA 2]] — a JEPA-based video world model for comparison
- [[Latent Video Diffusion]] — a related direction in latent-space video generation
- [[Google DeepMind]] — the institution behind it
- [[Embodied Intelligence]] — the target application
- [[Robot Manipulation]] — one of the downstream application scenarios
- [[Cross-Entropy Method (CEM)]]
- [[Richard S. Sutton]]
- [[Value Function]]
- [[Yann LeCun]]
- [[Variational Autoencoder (VAE)]]

## Appears in

- [[PlaNet - Learning Latent Dynamics for Planning from Pixels]] (the origin of RSSM, but it only does CEM planning and does not learn a policy)
- [[DreamerV3 - Mastering Diverse Domains through World Models]] (the third generation of the Dreamer series, a single set of hyperparameters across domains + a suite of robustness techniques)
- [[World Models (Ha & Schmidhuber)]] (the follow-up that upgrades "training inside a dream" to differentiable latent imagination)
- [[Topic-by-Topic Survey Suite]]
- [[Comprehensive Survey of World Models for Embodied AI]]
- [[PLDM (Planning with a Latent Dynamics Model)]] — appears as the **reconstruction-based world model** baseline (DreamerV3, **24.0 ± 6.9** on good-quality Two-Rooms data, versus 97.4 ± 1.3 for PLDM). ⚠️ ==The authors themselves acknowledge that this comparison is **flawed** — DreamerV3 was designed for a very different data setting==. More convincing is the **"Reconstruction"** row in the same table: **an architecture identical to PLDM's (not an RSSM), with only VICReg replaced by a reconstruction term**, which scores 26.2%.
