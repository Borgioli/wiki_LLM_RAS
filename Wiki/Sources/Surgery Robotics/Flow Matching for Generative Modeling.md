---
type: source
aliases:
  - Flow Matching Source Card
domains: [Surgery Robotics]
source_path: "[[Notes_Flow Matching for Generative Modeling]]"
authors: Yaron Lipman, Ricky T. Q. Chen, Heli Ben-Hamu, Maximilian Nickel, Matt Le
venue: ICLR 2023
date: 2022-10-06
tags: [flow-matching, cnf, optimal-transport, plwm-background, milestone-paper]
updated: 2026-06-05
---
## TL;DR
[[Meta AI]] (FAIR) / Weizmann moved generative modeling from "diffusion SDEs" to "directly learning an ODE defined by a **velocity field** $v_t(x)$". The key invention is **Conditional Flow Matching (CFM)**: regress a *per-sample conditional* velocity field $u_t(x\mid x_1)$ (which has a closed form), and prove that its gradient is **exactly the same** as that of the intractable marginal FM objective. This gave [[Continuous Normalizing Flow (CNF)|CNF]] its first stable, **simulation-free** training method. Paired with Optimal-Transport straight-line paths, sampling takes fewer steps (ImageNet-64 FID 14.45 < DDPM; NFE 138 < 264).

## Key contributions / claims
- **CFM theorem**: replace the intractable marginal objective with a tractable conditional one, with the gradient unchanged (Theorem 2).
- **OT straight-line paths**: trajectories are straighter than the "detours" of diffusion → samples can be produced with 10–20 ODE steps, which is the engineering prerequisite for [[π₀ (pi-0)|π₀]] to run closed-loop on real robots.
- **Subsumes DDPM**: the VE/VP paths of diffusion are just two special cases of the Gaussian conditional path; [[Denoising Diffusion Probabilistic Models (DDPM)|DDPM]] is a specialization of flow.
- **Direction convention**: in FM, $t{=}0$ is noise and $t{=}1$ is data, the opposite of DDPM (easy to confuse).

## Related entities and concepts
- Entities: [[Meta AI]] · [[Physical Intelligence]]
- Concepts: [[Flow Matching]] · [[Continuous Normalizing Flow (CNF)]] · [[Denoising Diffusion Probabilistic Models (DDPM)]] · [[Diffusion Policy]]

## Related sources
- [[Denoising Diffusion Probabilistic Models (DDPM)|DDPM]] · [[DiT - Scalable Diffusion Models with Transformers|DiT]] — the diffusion trio
- [[Cosmos-H-Surgical]] — latent evolution uses an FM-style velocity loss (the model itself is still latent diffusion/EDM; do not loosely classify it as flow matching)

> For the CFM derivation, OT coupling, and the unification with score-SDE, see the original paper.
