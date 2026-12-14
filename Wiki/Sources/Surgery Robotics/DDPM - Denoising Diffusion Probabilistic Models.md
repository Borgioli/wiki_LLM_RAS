---
type: source
aliases:
  - DDPM Source Card
domains: [Surgery Robotics]
source_path: "[[Notes_Denoising Diffusion Probabilistic Models (DDPM)]]"
authors: Jonathan Ho, Ajay Jain, Pieter Abbeel
venue: NeurIPS 2020
date: 2020-06-19
tags: [ddpm, diffusion-model, score-matching, plwm-background, milestone-paper]
updated: 2026-06-16
---
## TL;DR
[[Jonathan Ho]] / [[Pieter Abbeel]] ([[UC Berkeley]] BAIR) turned the 2015 diffusion framework into gold with three engineering decisions: ① the forward variance $\beta_t$ is **fixed** to a linear schedule ($T{=}1000$); ② the reverse network **predicts the noise** $\epsilon$ instead of the mean; ③ training uses an **unweighted MSE** $L_\text{simple}=\mathbb E\|\epsilon-\epsilon_\theta\|^2$ instead of the full ELBO. With a CIFAR-10 FID of 3.17, surpassing most GANs of the time, it is the starting point of the entire [[Denoising Diffusion Probabilistic Models (DDPM)|diffusion model]] family.

## Key Contributions / Claims
- **$\epsilon$-prediction + $L_\text{simple}$**: the key recipe that unlocked performance; transferred as is to action space by [[Diffusion Policy]].
- **Theoretical bridge**: $\epsilon$-prediction $\equiv$ multi-scale denoising score matching; sampling **resembles (the paper uses "resembles", not a strict equivalence)** annealed Langevin dynamics, unifying the three lines of diffusion / score-based / Langevin. At the optimum, $\epsilon_\theta$ is proportional to the negative score of the **noised marginal** $q(x_t)$ (not of the clean data $p(x_0)$).
- **Coarse-to-fine generation**: large-scale structure is determined first, then details are filled in (progressive generation experiments); the price is a weak log-likelihood (3.75 bits/dim), reflecting a "lossy compression bias that favors perceptual quality".
- **Fast-sampling follow-up**: [[Denoising Diffusion Implicit Models (DDIM)|DDIM]] shares $L_\text{simple}$ and switches to deterministic ODE sampling, compressing 1000 steps to ~10–50 steps (Diffusion Policy relies on this for real-time control).
- **Root of the family**: [[Diffusion Transformer (DiT)|DiT]] and Latent Diffusion (LDM) inherit its training objective; π₀ and others switch to [[Flow Matching]] (DDPM is a special case of it, and not all of them reuse $L_\text{simple}$).

## Involves
- Entities: [[Jonathan Ho]] · [[Pieter Abbeel]] · [[UC Berkeley]]
- Concepts: [[Denoising Diffusion Probabilistic Models (DDPM)]] · [[Diffusion Policy]] · [[Flow Matching]] · [[Diffusion Transformer (DiT)]] · [[Transformer]]

## Related sources
- [[Diffusion Policy - Visuomotor Policy via Action Diffusion]] — the direct downstream work that uses DDPM as an action generator
- [[Flow Matching for Generative Modeling]] · [[DiT - Scalable Diffusion Models with Transformers]] — read together as the "Diffusion trio" in the PLWM background

> For the formula derivations and progressive generation experiments, see the original paper.
