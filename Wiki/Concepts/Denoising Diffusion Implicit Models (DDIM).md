---
type: concept
aliases:
  - DDIM
  - Denoising Diffusion Implicit Models
domains:
  - Surgery Robotics
  - LLM & Deep Learning
tags: []
updated: 2026-06-25
sources: 2
---

**DDIM (Denoising Diffusion Implicit Models)** rewrites the reverse process of [[Denoising Diffusion Probabilistic Models (DDPM)|DDPM]] as a family of **non-Markovian** sampling processes that are deterministic (or have adjustable stochasticity): it reuses the same trained denoising network but generates samples in fewer steps (~10–50 steps vs ~1000 for DDPM), and at η=0 sampling is fully deterministic (a one-to-one correspondence between latent and sample). It was proposed by Song et al. (ICLR 2021).

## Why it matters

DDPM has a good training objective but samples slowly (on the order of a thousand forward passes per sample). DDIM **leaves training unchanged and modifies only sampling**, turning diffusion from a "research toy" into a deployable tool. This is especially critical for real-time control: diffusion policies such as [[Diffusion Policy]] require few-step sampling to fit into a robot control loop. The deterministic mapping also brings reproducibility and the ability to interpolate in latent space.

**Counterfactual**: Without few-step/deterministic samplers like DDIM, a diffusion model would have to pay for roughly a thousand denoising steps for every action step and could never reach [[Inference Efficiency|real-time control frequencies]]; online deployment of diffusion policies and video world models would be out of the question.

## Prerequisites

[[Denoising Diffusion Probabilistic Models (DDPM)]] → (DDIM)

— DDIM is a reformulation of DDPM sampling; only after understanding DDPM's forward noising / reverse denoising and the `ε`-prediction objective can one meaningfully talk about "non-Markovian accelerated sampling".

## Variants / lineage

- **DDIM** (η=0, the deterministic ODE view): can be regarded as a discretization of the probability flow ODE.
- **DPM-Solver / higher-order ODE solvers**: push the step count down further, to single digits.
- **[[Flow Matching]] / Rectified Flow**: directly learn straight-line ODE paths; they share DDIM's goal of "deterministic few-step sampling" but use a different training paradigm.
- **Consistency Models**: single-step distillation for extreme acceleration.

## vs.

- **vs. [[Denoising Diffusion Probabilistic Models (DDPM)]]**: same training objective / same network; DDPM sampling is Markovian, stochastic, and takes many steps, whereas DDIM is non-Markovian, can be deterministic, and takes few steps.
- **vs. [[Flow Matching]]**: both provide "few-step, deterministic" sampling; Flow Matching changes the training objective (learning an OT straight-line field), while DDIM changes only sampling and reuses diffusion training.

## Related

- [[Denoising Diffusion Probabilistic Models (DDPM)]]
- [[Flow Matching]]
- [[Diffusion Policy]]
- [[Diffusion Transformer (DiT)]]
- [[Latent Video Diffusion]]
- [[Inference Efficiency]]
- [[Jonathan Ho]]

## Appears in

- [[DDPM - Denoising Diffusion Probabilistic Models]] (DDIM as DDPM's close relative for accelerated sampling)
- [[Diffusion Policy - Visuomotor Policy via Action Diffusion]] (few-step sampling enables real-time control)

## Next

- [[Flow Matching]] — the next step in "few-step / deterministic generation": directly learning straight-line ODE paths (π₀ and others use it for real-time action heads); it is the training-side evolution of DDIM's acceleration idea.
