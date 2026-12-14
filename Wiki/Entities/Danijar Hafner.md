---
type: entity
category: person
aliases:
  - Danijar Hafner
domains:
  - Surgery Robotics
  - Robotics
tags: []
updated: 2026-06-23
sources: 3
---

Machine learning researcher ([[Google DeepMind]] / University of Toronto), lead first author of the [[Dreamer]] series and [[PlaNet - Learning Latent Dynamics for Planning from Pixels|PlaNet]], and the originator of the [[Recurrent State Space Model (RSSM)]]. His main research thread is model-based RL: learning policies by "imagining" inside a compressed latent world model, and making this paradigm robust enough that a single set of hyperparameters works across domains.

## Key facts

- **PlaNet (2019, first author)**: first proposed the [[Recurrent State Space Model (RSSM)]] (two paths: a deterministic GRU $h_t$ + a stochastic Gaussian $s_t$) and performed purely model-based continuous control through CEM planning in latent space; co-authors include [[David Ha]].
- **Dreamer series (V1 2019 / V2 2020 / V3 2023, first author)**: replaced PlaNet's "planning" with "training an actor-critic in imagination"; DreamerV3 uses a set of robustness techniques (symlog/twohot/free-bits/percentile-norm) to achieve **150+ tasks across 8 domains with a single set of hyperparameters**, and collected diamonds in Minecraft from scratch.
- **Lineage and influence**: RSSM has been passed down via DreamerV3 all the way to the surgical [[RopeDreamer]] (DLO/suture dynamics); his finding that "unsupervised reconstruction dominates performance" supports pretraining world models on unlabeled video.

## Related

- [[Recurrent State Space Model (RSSM)]] — the core world model architecture he proposed
- [[Dreamer]] — the model-based RL series he led
- [[World Model]] · [[Latent Dynamics]] — core research directions
- [[David Ha]] — PlaNet co-author
- [[Google DeepMind]] — affiliated institution
- [[RopeDreamer]] — downstream application of RSSM in surgery
- [[Cross-Entropy Method (CEM)]]

## Appears in

- [[PlaNet - Learning Latent Dynamics for Planning from Pixels]]
- [[DreamerV3 - Mastering Diverse Domains through World Models]]
