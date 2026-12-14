---
type: concept
aliases: [Variational Inference, VI, Variational Bayes, ELBO, Evidence Lower Bound]
domains: [Surgery Robotics, LLM & Deep Learning]
tags: [concept, bayesian, optimization, elbo]
updated: 2026-09-22
sources: 2
---
**Variational Inference (VI)** turns "computing the posterior" from an **integration problem** into an **optimization problem**: from a prespecified, tractable family of distributions $\mathcal Q$, pick a $q_\theta$ to approximate the intractable true posterior $p(z\mid D)$, using minimal $\mathrm{KL}(q_\theta\|p)$ as the criterion. Since this KL contains the unknown evidence $\log p(D)$, what is actually maximized is its equivalent, the **evidence lower bound (ELBO)** $\mathbb E_{q}[\log p(D\mid z)]-\mathrm{KL}(q\|p(z))$.

## Why It Matters / Motivation

- **What problem it solves / where it comes from**: the denominator of Bayesian inference, $p(D)=\int p(D\mid z)p(z)dz$, cannot be computed in non-conjugate, high-dimensional, nonlinear settings. MCMC is asymptotically correct but slow, and its convergence is hard to judge; **particle filtering/SMC runs into the curse of dimensionality in high dimensions** ([[Hidden Markov Neural Networks (HMNN)|HMNN]] rules out SMC for exactly this reason). VI buys scalability by "accepting the best solution within a restricted family".
- **What would happen if it disappeared** (counterfactual): the training objectives of [[Variational Autoencoder (VAE)]], [[Bayesian Neural Network]], and [[Denoising Diffusion Probabilistic Models (DDPM)|DDPM]] would all lose the basis for their derivation: the loss functions of all three are special cases of the same ELBO under different latent variable structures. Without VI, deep generative models would be left with only the adversarial route of GANs and the pure likelihood (autoregressive) route.

## Prerequisites
- [[Backpropagation]] → **KL divergence and Jensen's inequality** → (this concept) → [[Variational Autoencoder (VAE)]]

Why the order cannot be reversed: the ELBO **is a lower bound** entirely thanks to Jensen; and it is **trainable** entirely thanks to reparameterization, which replaces $\nabla_\theta\mathbb E_{q_\theta}[\cdot]$ with $\mathbb E_{\epsilon}[\nabla_\theta\cdot]$. If you skip these two steps and go straight to the VAE loss, you will misremember "reconstruction term + KL term" as a cobbled-together weighted sum, and fail to see that it is a derived bound.

## Variants / Lineage
- **Mean-field VI**: $q$ factorizes completely across latent variables. The most common, and also the most prone to underestimating posterior variance.
- **Reparameterized / stochastic VI**: $z=h(\theta,\epsilon)$, with $\epsilon\sim\nu$ and $\nu$ **not depending** on $\theta$. This is the fundamental reason VI became usable in the deep learning era; it is also because of this requirement that the DropConnect rate $\gamma^v$ in [[Hidden Markov Neural Networks (HMNN)|HMNN]] must be fixed and cannot be learned.
- **Sequential VI / assumed density filtering**: instead of approximating the joint posterior in one shot, it pushes the previous step's approximation forward as the prior **one time step at a time**, then projects back onto $\mathcal Q$ (Sorenson & Stubberud 1968; Minka 2001). The cost is that errors accumulate step by step, usually with no guarantee on the rate of accumulation. Both [[Hidden Markov Neural Networks (HMNN)|HMNN]] and VCL belong to this branch.
- **$\beta$-VAE style weighting**: put a weight on the KL term in exchange for disentanglement or a different reconstruction/compression trade-off.

## vs.
- **Difference from MCMC**: **the most easily confused counterpart**. MCMC is asymptotically unbiased, slow, and its convergence is hard to diagnose; VI is biased (the bias depends on the expressiveness of $\mathcal Q$), fast, and its convergence is easy to judge. "Whether you need asymptotic correctness" is the basis for choosing a side.
- **Difference from the [[Kalman Filter]]**: the KF is an **exact** filtering recursion in the linear Gaussian case; VI is a general-purpose substitute that lets the same predict/correct structure keep running after the KF's assumptions break down (nonlinear activations, non-Gaussianity). The two coincide in the linear Gaussian case.
- **Difference from EM**: EM can be viewed as a special case of VI (the E step takes the exact posterior rather than an approximation within a restricted family).

## Related
- [[Variational Autoencoder (VAE)]] · [[Bayesian Neural Network]] · [[Denoising Diffusion Probabilistic Models (DDPM)]]
- [[Kalman Filter]] · [[Hidden Markov Model]] · [[Uncertainty Quantification]] · [[Continual Learning]]

## Appears in
- [[Hidden Markov Neural Networks (HMNN)]] - uses VI as **filtering**: $\tilde\pi_t:=\mathcal V_{\mathcal Q}C_tP\tilde\pi_{t-1}$, where $\mathcal V_{\mathcal Q}\rho:=\arg\min_{q\in\mathcal Q}\mathrm{KL}(q\|\rho)$ is the operator notation for the "project back onto the variational family" step
- [[QE Neural Networks - Week 6]] - Week 6 of ECE/CS 559 Fall 2026: from autoencoders to VAE (reparameterization / ELBO)

## Next
- [[Bayesian Neural Network]] - the most direct application of VI in deep learning: take the latent variables to be the network weights themselves.
