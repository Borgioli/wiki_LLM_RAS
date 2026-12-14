---
type: source
aliases:
  - PlaNet
  - Learning Latent Dynamics for Planning from Pixels
  - Hafner 2019 PlaNet
  - Deep Planning Network
domains: [Surgery Robotics]
source_path: "[[Notes_Learning Latent Dynamics for Planning from Pixels (PlaNet)]]"
authors: Danijar Hafner, Timothy Lillicrap, Ian Fischer, Ruben Villegas, David Ha, Honglak Lee, James Davidson
venue: ICML 2019 (arXiv 1811.04551)
date: 2018-11-12
tags: [world-model, rssm, latent-dynamics, cem-planning, model-based-rl, latent-overshooting, plwm-background, milestone-paper]
updated: 2026-09-22
---
## TL;DR
PlaNet ([[Danijar Hafner]] et al., including [[David Ha]]) is a **purely model-based** continuous-control agent: seeing only 64×64 pixels, it first learns a set of [[Latent Dynamics]], then selects actions in latent space through **online MPC planning with CEM** — **no policy or value network is learned at any point**. The core contribution is the first proposal of the **[[Recurrent State Space Model (RSSM)]]**: the latent state is split into a **deterministic GRU path $h_t$ (long-term memory) + a stochastic Gaussian path $s_t$ (uncertainty / multiple futures)**, and ablations show that neither path can be dropped (a purely deterministic GRU is worst, a purely stochastic SSM is second worst; without the stochastic component "it does not learn"). On six DM-Control tasks, it **matches, with 1,000 episodes, D4PG trained on 100,000 episodes** (40×–500+× per task, about 200× as averaged in the abstract), training for 10–20 hours on a single V100. It is the paradigm starting point for the entire [[Dreamer]] family and the surgical [[RopeDreamer]].

## Key Contributions / Claims
- **RSSM dual-path state**: the deterministic $h_t$ (GRU) acts as an "information highway" responsible for memory across many steps, while the stochastic $s_t$ (Gaussian latent) injects uncertainty at every step; the observation and reward models are conditioned on both. It is the backbone of the whole [[Dreamer]] lineage (from DreamerV2 onward the stochastic latent is replaced with a categorical one, but the skeleton is unchanged).
- **Plan in latent space without decoding pixels**: reward is modeled as a function of the latent, so when CEM evaluates thousands of candidate sequences, the rollouts stay entirely in the low-dimensional latent space with no image generation — this is the fundamental reason online MPC is feasible for visual tasks, and also the premise for surgical world models being able to afford long-horizon rollouts.
- **CEM-MPC (the planning vs policy trade-off)**: replan at every step ($H{=}12,I{=}10,J{=}1000,K{=}100$); the advantage is that rewards/tasks can be swapped in a plug-and-play manner, at the cost of heavy online computation and blindness to returns beyond the horizon. The Discussion plants two seeds, "learn a value function to approximate returns beyond the horizon" + gradient-based planning — exactly what Dreamer went on to do.
- **Training objective ELBO = reconstruction term + KL complexity term** (the KL trains the one-step transition), estimated with a single reparameterized sample; the encoder is a filtering posterior, and all observation information must pass through stochastic sampling to prevent a deterministic shortcut.
- **Latent overshooting**: aligning multi-step priors with posteriors in latent space improves multi-step prediction consistency without decoding pixels; however, **the final RSSM agent does not need it**, and it mainly benefits other architectures (as a general regularizer).

## Involves
- Entities: [[Danijar Hafner]] · [[David Ha]] · [[Google DeepMind]] · [[Dreamer]] · [[RopeDreamer]]
- Concepts: [[Recurrent State Space Model (RSSM)]] · [[Latent Dynamics]] · [[World Model]] · [[Model Predictive Control (MPC)]] · [[Partially Observable MDP (POMDP)]] · [[Evolution Strategies (CMA-ES)]] (CEM is likewise population-based optimization)
- [[Cross-Entropy Method (CEM)]]
- [[Exploration vs Exploitation]]
- [[Value Function]]
- [[Variational Autoencoder (VAE)]]

## Related sources
- [[Hidden Markov Neural Networks (HMNN)]] — the same predict/correct variational filtering mathematics applied to **weights** rather than hidden states; reading them side by side clarifies the line between "what is state and what is a parameter"
- [[World Models (Ha & Schmidhuber)]] — the preceding paper; a VAE+MDN-RNN offline world model, which PlaNet advances to end-to-end latent dynamics + online CEM planning, replacing the purely stochastic MDN-RNN with the RSSM
- [[DreamerV3 - Mastering Diverse Domains through World Models]] — the following paper; inherits the RSSM skeleton and replaces CEM with actor-critic training in imagination
- [[RopeDreamer]] — RSSM applied to the dynamics of surgical deformable cables/sutures
- [[Background Roadmap - PLWM Getting-Started Roadmap]] — second paper in the classic world-model chain

> For the RSSM dual-path derivation, the ELBO/latent overshooting formulas, the CEM algorithm, and the 200× sample-efficiency table, see the raw notes.
