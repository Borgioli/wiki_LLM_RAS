---
type: concept
aliases:
  - CNF
  - Continuous Normalizing Flow
domains:
  - LLM & Deep Learning
  - Surgery Robotics
tags: [generative-model, ode, normalizing-flow]
updated: 2026-06-05
sources: 1
---

A generative model that uses a time-dependent **velocity field** $v_t(x;\theta)$ to define the ODE $\frac{d}{dt}\phi_t(x)=v_t(\phi_t(x))$, continuously deforming a simple prior (Gaussian noise) into the data distribution (Chen et al. Neural ODE, 2018).

## Why It Matters
CNFs are theoretically elegant (exact likelihood can be computed, generation is deterministic), but they were **historically impractical to train**: maximum likelihood training requires numerical ODE integration (simulation) in both the forward and backward passes, which is infeasible in high dimensions. The contribution of [[Flow Matching]] is precisely that it provides a **simulation-free**, stable training method for CNFs (CFM), making this class of models usable at scale for the first time, which in turn underpins the flow-matching action head of [[π₀ (pi-0)|π₀]].

## vs.
- Compared with traditional Normalizing Flows: traditional NFs require the network to be invertible (which restricts the architecture); CNFs parameterize the velocity field with an arbitrary network and obtain invertibility by solving the ODE.
- Compared with [[Denoising Diffusion Probabilistic Models (DDPM)|DDPM]]: DDPM follows stochastic SDE paths; a CNF is a deterministic ODE, and diffusion can be viewed as a special case of it with Gaussian paths.

## Related
- [[Flow Matching]]
- [[Denoising Diffusion Probabilistic Models (DDPM)]]
- [[π₀ (pi-0)]]

## Appears in

- [[Flow Matching for Generative Modeling]]
