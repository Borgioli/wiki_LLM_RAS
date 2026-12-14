---
type: source
aliases:
  - DAgger Source Card
  - DAgger Algorithm
  - DAgger
  - Dataset Aggregation
  - No-Regret Online Learning
domains: [Surgery Robotics]
source_path: "[[Notes_DAgger - A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning]]"
authors: Stéphane Ross, Geoffrey J. Gordon, J. Andrew Bagnell
venue: AISTATS 2011
date: 2010-11-02
tags: [dagger, imitation-learning, covariate-shift, no-regret, behavioral-cloning, plwm-background]
updated: 2026-06-04
---
## TL;DR

Formalizes the core failure of behavioral cloning, "covariate shift" (BC error compounds at O(T²ε)), and uses **Dataset Aggregation** to reduce sequential decision making to no-regret online learning, bringing the total cost down to a linear O(Tε). It is the standard answer to "why imitation learning cannot rely on BC alone", and also the conceptual foundation for understanding the exposure bias problem in world model rollouts.

## Key Contributions / Claims

- Rigorously proves the quadratic error accumulation theorem for BC, and gives a linear bound for DAgger
- In each round, collect states with the current policy, have the expert label them, merge them into the dataset, and retrain: an extremely simple design with theoretical guarantees
- In long-horizon surgical manipulation (suturing/knot tying), compounding error is the first wall one hits, and DAgger is the earliest principled fix

## Involves

- Entities: [[Carnegie Mellon University]]
- Concepts: [[Imitation Learning]] · [[Behavioral Cloning]] · [[Covariate Shift]] · [[No-Regret Online Learning]] · [[Dataset Aggregation]]

## Related sources

- [[GAIL Source Card]] — distribution matching perspective, a counterpoint to and extension of DAgger
- [[ACT-ALOHA Source Card]] — action chunking is another approach that compresses T to mitigate compounding error
- [[Diffusion Policy Source Card]] — the multimodal policy modeling route
- [[Notes - Predictive Latent World Models]]

> See the original paper for details; local PDF [[DAgger - A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning.pdf]]
