---
type: source
aliases:
  - DreamerV3
  - Mastering Diverse Domains through World Models
  - Hafner 2023 DreamerV3
domains: [Surgery Robotics]
source_path: "[[Notes_Mastering Diverse Domains through World Models (DreamerV3)]]"
authors: Danijar Hafner, Jurgis Pasukonis, Jimmy Ba, Timothy Lillicrap
venue: arXiv 2023 (Nature 2025; arXiv 2301.04104)
date: 2023-01-10
tags: [world-model, dreamerv3, rssm, symlog, twohot, latent-imagination, actor-critic, model-based-rl, plwm-background, milestone-paper]
updated: 2026-06-23
---
## TL;DR
DreamerV3 ([[Danijar Hafner]] et al., [[Google DeepMind]]) is the **modern culmination of the [[Recurrent State Space Model (RSSM)]] line**: it takes "learn a world model + train an actor-critic inside its imagination" (inherited from DreamerV1/V2/[[PlaNet - Learning Latent Dynamics for Planning from Pixels|PlaNet]]) and adds a set of **robustification techniques**, achieving **a single set of fixed hyperparameters across 150+ tasks in 8 domains** (continuous/discrete, pixel/vector, dense/sparse rewards, 2D/3D). It is also the **first algorithm to collect diamonds in Minecraft from scratch (no human data/curriculum)**. Three networks run in parallel: the world model (RSSM + discrete categorical latent), the critic, and the actor. What makes "one hyperparameter set across domains" work is a set of five techniques: **symlog/symexp**, **twohot discrete regression**, **free bits + KL balancing**, **percentile return normalization**, and **unimix**. Performance improves monotonically with scale (12M→400M) and replay ratio. The surgical [[RopeDreamer]] directly inherits the whole package from this paper.

## Key Contributions / Claims
- **RSSM + categorical latent**: deterministic recurrent state $h_t$ + discrete stochastic $z_t$ (straight-through gradients); the encoder posterior sees the observation, the dynamics prior guesses blind, and a KL term pulls the two together. It can predict about 45 frames into the future open-loop.
- **symlog/symexp** (symmetric, sign-preserving, compresses large magnitudes, approximately identity near the origin): used for reconstruction/reward/value to stay stable across scales, outperforming alternatives such as truncation/normalization/reweighting; it is the prerequisite for "one hyperparameter set across domains".
- **twohot discrete regression**: turns reward/return regression into classification over exponentially spaced bins; the loss depends only on the probabilities and not on the bin values, so **gradient magnitude is decoupled from target magnitude** (inherited from C51/MuZero); it can additionally represent multimodal returns.
- **KL balancing + free bits** (clipped below 1 nat≈1.44 bits and treated as 0) + a fixed small $\beta_{rep}{=}0.1$: removes the need to hand-tune regularization according to visual complexity; **unimix** (mixing in 1% uniform) prevents categorical degeneracy and avoids $\ln 0$.
- **percentile return normalization** (EMA of the 5th–95th percentile range, with $\max(1,S)$ so that only large values are scaled down): makes a fixed entropy scale usable across reward scales; it normalizes the return rather than the advantage.
- **Key finding**: performance **relies mainly on the world model's unsupervised reconstruction loss** rather than on task-specific reward/value gradients, suggesting that world models can be pretrained on unlabeled (surgical) video.
- **No lookahead planning** (unlike MuZero's tree search / PlaNet's CEM): at deployment, the actor produces an action in a single forward pass.

## Related Items
- Entities: [[Danijar Hafner]] · [[Dreamer]] · [[Google DeepMind]] · [[RopeDreamer]]
- Concepts: [[Recurrent State Space Model (RSSM)]] · [[World Model]] · [[Latent Dynamics]] · [[Reinforcement Learning]] (model-based actor-critic) · [[Policy Gradient]] (Reinforce + entropy)
- [[Cross-Entropy Method (CEM)]]
- [[Self-Supervised Learning]]
- [[Variational Autoencoder (VAE)]]

## Related sources
- [[PlaNet - Learning Latent Dynamics for Planning from Pixels]] — origin of the RSSM (planning only, no policy learning)
- [[World Models (Ha & Schmidhuber)]] — conceptual starting point (VAE+RNN+controller)
- [[Genie - Generative Interactive Environments]] — a non-RSSM generative/discrete-token world model for comparison
- [[RopeDreamer]] — DreamerV3's RSSM + robustification suite applied to surgical deformable objects
- [[Background Roadmap - PLWM Getting-Started Roadmap]] — third paper in the classic world model chain / core milestone

> For the RSSM loss decomposition, the symlog/twohot/free-bits/percentile-norm formulas, and the Minecraft and scaling results, see the raw notes.
