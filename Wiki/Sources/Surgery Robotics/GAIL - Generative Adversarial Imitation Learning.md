---
type: source
aliases:
  - GAIL Source Card
  - GAIL
domains: [Surgery Robotics]
source_path: "[[Notes_Generative Adversarial Imitation Learning (GAIL)]]"
authors: Jonathan Ho, Stefano Ermon
venue: NeurIPS 2016
date: 2016-06-10
tags: [gail, imitation-learning, occupancy-measure, adversarial-training, IRL, plwm-background]
updated: 2026-06-08
---
## TL;DR

Reformulates imitation learning as **occupancy measure ([[Occupancy Measure]]) matching**: the core identity `RL ∘ IRL_ψ = argmin_π −H(π) + ψ*(ρ_π − ρ_πE)` shows that "running IRL and then RL" is equivalent to matching occupancy measures under a divergence determined by ψ, with the cost being an intermediate variable that can be eliminated. When ψ_GA is chosen, the divergence is exactly **Jensen-Shannon**, and the optimization is isomorphic to a [[Generative Adversarial Network (GAN)|GAN]]: the discriminator distinguishes expert (s,a) from policy (s,a), and the policy uses `c=log D` as its cost for [[TRPO]] updates. On high-dimensional MuJoCo tasks (the 376-dimensional Humanoid), a small number of expert trajectories is enough to reach expert level, while BC cannot achieve 60%.

## Key Contributions / Claims

- **Occupancy measure matching is a unifying view**: `RL ∘ IRL = occupancy measure matching`; it resists compounding error because what is matched is the *distribution over entire trajectories* rather than single-step actions.
- **ψ is the protagonist**: different cost regularizers ψ yield different algorithms: constant ψ → exact matching (not scalable), indicator-function ψ → [[Apprenticeship Learning]] (FEM/MWAL/LPAL, cost subspace too narrow), ψ_GA → JS divergence (both scalable and capable of exact imitation).
- **The discriminator is the cost**: an implicit reward is distilled from expert trajectories, with no need for manual design; this laid the foundation of "adversarial distribution matching" and gave rise to the AIRL / DAC / ValueDICE / IQ-Learn lineage (which inherits GAN instabilities such as mode collapse).
- **Fundamental trade-off**: saves expert data but **burns environment interactions** (on-policy + adversarial inner loop). It pays off when a good simulator is available (dVRK / Endora), but is limited in purely offline settings or in real surgery, where rollouts are impossible.
- **Significance for surgical IL**: establishes the language of "imitation = distribution matching" and the idea of "a discriminator distilling a reward"; however, mainstream surgical policies ([[SRT-H]] / [[ACT (Action Chunking with Transformers)|ACT]] / [[Diffusion Policy]]) have mostly returned to BC. Reading GAIL helps you judge when to choose adversarial IL and when to choose BC + DAgger.
- **Experiments (9 tasks, classic control + MuJoCo)**: on the high-dimensional Humanoid (376-dim), BC is <60% while GAIL reaches expert level; overall it "**almost** always dominates all baselines" (the wording is "nearly always"; at a few small data points, such as Walker with 4 trajectories, GTAL is slightly better); the only exception is Reacher, where BC is actually more sample-efficient (a simple task is not worth burning environment interactions on). It is sample-efficient on the expert side (~50 (s,a) pairs per trajectory).

## Involves

- Entities: [[Stanford University]] · [[Jonathan Ho]] · [[Stefano Ermon]] · [[Pieter Abbeel]] (source cited for Apprenticeship Learning)
- Concepts: [[Imitation Learning]] · [[Occupancy Measure]] · [[Generative Adversarial Network (GAN)]] · [[TRPO]] · [[Inverse Reinforcement Learning (IRL)]] · [[Apprenticeship Learning]] · [[World Model]] (the occupancy measure is the model-free dual of the quantity a world model aims to model)

## Related sources

- [[DAgger - Imitation Learning via Dataset Aggregation]] — a complementary characterization of compounding error (GAIL uses a discriminator + rollouts to supply the missing off-distribution state signal; DAgger re-queries the expert)
- [[Diffusion Policy Source Card]] · [[ACT-ALOHA - Action Chunking with Transformers]] — the subsequent surgical/robotic IL mainstream, which mostly returned to BC
- [[Notes - Predictive Latent World Models]]

> **Relevant Citations (alphaxiv)**: Goodfellow 2014 (source of the GAN structure) · Schulman 2015 (TRPO optimization core) · Ziebart 2008 (MaxEnt IRL) · Abbeel & Ng 2004 (Apprenticeship Learning = the ψ=δ_C special case). See the original text for details, derivations and discussion questions.
