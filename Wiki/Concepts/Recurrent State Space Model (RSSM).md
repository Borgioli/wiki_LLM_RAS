---
type: concept
aliases:
  - RSSM
  - Recurrent State Space Model
  - Recurrent State Space Model (RSSM)
  - RSSM (Recurrent State Space Model)
domains:
  - Surgery Robotics
tags: []
updated: 2026-08-03
sources: 12
---

The **Recurrent State Space Model (RSSM)** is the core architectural component of the [[Dreamer]] family of world models, proposed by Hafner et al. (2019). The RSSM decomposes the latent state z_t into two components: a **deterministic recurrent component** h_t (modeled by a GRU/LSTM, carrying the deterministic history of the past) and a **stochastic component** z_t (sampled from the posterior/prior distribution, modeling unpredictable randomness), thereby striking a balance between prediction accuracy and the diversity of imagined trajectories.

## Why It Matters

The RSSM addresses the respective shortcomings of purely deterministic recurrent models (unable to model uncertainty) and purely stochastic latent-variable models (difficult to train). By rolling out imagined trajectories in the RSSM latent space, [[Dreamer]] achieves highly data-efficient model-based RL: only a small amount of real interaction is needed, and the bulk of learning takes place in "dreams". [[RopeDreamer]] extends the RSSM to [[Deformable Linear Objects (DLO)]] scenarios, embedding rope kinematic priors (skeleton-point tracking constraints) in the deterministic component, which significantly improves prediction accuracy for ropes and catheters.


## Prerequisites

- [[Latent Dynamics]] → [[Markov Decision Process (MDP)]] → (this concept)

[[Markov Decision Process (MDP)]] is a prerequisite that is easily skipped: the entire design motivation of the RSSM is **how to construct a state that approximately satisfies the Markov property under partial observability** —— the deterministic GRU component carries the history, and the stochastic latent variable takes on the uncertainty. If you do not read with the question "the Markov property is a precondition for planning" in mind, this hybrid structure looks like nothing more than an arbitrary splicing of two kinds of model.

## Variants / Lineage

- **RSSM (DreamerV1)**: the original version, CNN encoder + GRU recurrent state + Gaussian latent variable.
- **DreamerV2 RSSM**: introduces discrete latent variables (categorical z_t), used with straight-through gradients, giving greater expressive power.
- **DreamerV3 RSSM**: introduces the symlog transform and adaptive KL balancing, generalizing across multiple domains without hyperparameter tuning.
- **[[RopeDreamer]] RSSM + DLO prior**: incorporates skeletal kinematic constraints into the h_t recursion, specifically modeling the continuity and inextensibility of [[Deformable Linear Objects (DLO)]].

## vs.

- **vs. pure Transformer World Models** (e.g. [[Genie]], IRIS): Transformers model long-range dependencies with attention and do not rely on recursion; the recurrent structure of the RSSM is well suited to sequential inference and has more stable computational cost, but its long-term memory is limited by the GRU hidden size.
- **vs. [[Latent Video Diffusion]]**: Latent Video Diffusion models video prediction as a diffusion process, with high generation quality but slow inference; RSSM rollout inference is fast and suited to real-time in-the-loop planning.
- **vs. feedforward MLP models**: the RSSM models temporal structure explicitly, whereas an MLP model maps s_t directly to s_{t+1}, ignoring history, and suits tasks with a strong Markov property.

## Related

- [[Dreamer]]
- [[World Model]]
- [[RopeDreamer]]
- [[Deformable Linear Objects (DLO)]]
- [[Deformable Object Dynamics]]
- [[Latent Video Diffusion]]
- [[Genie]]
- [[V-JEPA 2]]
- [[Transformer]]
- [[SurgWM (Surgical Vision World Model)]]
- [[Cross-Entropy Method (CEM)]]
- [[Variational Autoencoder (VAE)]]

## Appears in

- [[PlaNet - Learning Latent Dynamics for Planning from Pixels]] — where the RSSM was first proposed (dual path: deterministic GRU $h_t$ + stochastic $s_t$)
- [[DreamerV3 - Mastering Diverse Domains through World Models]] — the modern version of the RSSM (discrete categorical latent + symlog/twohot + imagination actor-critic)
- [[World Models (Ha & Schmidhuber)]] — the spiritual predecessor of the RSSM (VAE + MDN-RNN trained separately, later welded by PlaNet into a jointly trained RSSM)
- [[Background Roadmap - PLWM Getting-Started Roadmap]]
- [[Notes - Predictive Latent World Models]]
- [[RopeDreamer]]

## Next

- [[Dreamer]] —— the complete realization of the RSSM: roll out and train the policy in "dreams", driving the number of real interactions extremely low.
- [[Value Function]] —— Dreamer's key increment over PlaNet is precisely the critic: amortizing the return beyond the horizon into a function.
- [[Latent Video Diffusion]] —— the contrasting route: the RSSM's low-dimensional state rollout is fast but lacks high-fidelity vision, and diffusion is the reverse. Surgical scenes need texture, so this trade-off is very real.
