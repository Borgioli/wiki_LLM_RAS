---
type: concept
aliases: ["DDPM", "Diffusion Model"]
domains: ["Surgery Robotics", "LLM & Deep Learning"]
tags: ["diffusion", "generative-model", "score-matching"]
updated: 2026-08-23
sources: 10
---

# Denoising Diffusion Probabilistic Models (DDPM)

**Diffusion probabilistic models**: generative models that model complex data distributions by learning a step-by-step **denoising** process. Training involves two stages: **forward diffusion** (a fixed Markov chain that gradually adds Gaussian noise to the data until it becomes pure noise); and **reverse denoising** (training a neural network to predict the noise ε at each step, thereby reversing the forward process).

At inference time, one starts from standard Gaussian noise and repeatedly calls the denoising network, generating a sample over tens to hundreds of iterative steps. Ho et al. (2020) showed that the variational lower bound of DDPM is equivalent to a simple MSE regression at each noise timestep.

## Why It Matters

- Generation quality surpasses GANs, while training is more stable (no adversarial game)
- Together with [[Flow Matching]], it forms the mathematical foundation of [[Diffusion Policy]]: a robot policy can model a multimodal action distribution as a diffusion process
- Video world models such as [[Latent Video Diffusion]] all have this at their core


## Prerequisites

- [[Self-Supervised Learning]] → (this concept)

**Shallow prerequisites are a distinctive feature of this page, and also a selling point of diffusion models**: the training objective is simply "add noise to clean data and have the network predict what was added", a purely self-supervised task that requires no discriminator, no paired labels, and no tractable likelihood. By contrast, with GANs you need to understand the adversarial game before you can make sense of why training collapses.

## Variants / Lineage

| Variant | Key Points |
|------|------|
| DDIM | Deterministic sampling, greatly reduces the number of steps |
| Score-based SDE | Continuous-time formulation, Song et al. |
| [[Flow Matching]] | More direct trajectory interpolation, more efficient training |
| Latent Diffusion (LDM) | Performs diffusion in a VAE latent space, lowering compute cost |
| [[Diffusion Transformer (DiT)]] | Replaces the U-Net backbone with a Transformer, inherits the DDPM training objective |
| [[Diffusion Policy]] | Uses DDPM/DDIM to model robot action distributions |

## vs. Adjacent Concepts

- **vs. GAN**: DDPM carries no risk of mode collapse, but inference is slow (multi-step iteration)
- **vs. VAE**: DDPM achieves higher generation quality, but its sampling is less efficient than the single-step decoding of a VAE
- **vs. [[Flow Matching]]**: Flow Matching replaces the stochastic diffusion path with straight-line trajectories, converges faster, and is gradually displacing DDPM in robot policy learning

## Related

- [[Diffusion Policy]]
- [[Flow Matching]]
- [[Latent Video Diffusion]]
- [[World Model]]
- [[Robot Learning]]
- [[Variational Autoencoder (VAE)]]

## Appears in

- [[Background Roadmap - PLWM Getting-Started Roadmap]] (one of the must-reads for the Diffusion layer)
- [[DDPM - Denoising Diffusion Probabilistic Models]]
- [[DiT - Scalable Diffusion Models with Transformers]]
- [[Diffusion Policy - Visuomotor Policy via Action Diffusion]]
- [[Flow Matching for Generative Modeling]]
- [[Overthink Ep080 - Art and AI]]

## Next

- [[Denoising Diffusion Implicit Models (DDIM)]]: the first result showing that "the number of sampling steps can be far smaller", and the starting point for all the acceleration work that followed.
- [[Diffusion Transformer (DiT)]]: swapping the backbone. The training objective stays the same, while the U-Net is replaced with a scalable Transformer.
- [[Diffusion Policy]]: changing the application. The machinery for "generating images" is moved over to generating action sequences, so that multimodality is no longer averaged away by MSE.
