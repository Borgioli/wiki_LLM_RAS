---
type: concept
aliases:
  - Apprenticeship Learning
  - Feature Expectation Matching
  - FEM
domains:
  - Surgery Robotics
  - Robotics
tags: [imitation-learning, irl, occupancy-measure]
updated: 2026-06-05
sources: 1
---

A class of imitation learning methods: instead of fitting actions directly, learn a policy whose **feature expectations / [[Occupancy Measure|occupancy measure]]** match those of the expert (Abbeel & Ng, 2004). The cost is restricted to a convex subspace `C` spanned by a finite set of basis functions, and the requirement is that "the policy is no worse than the expert anywhere on `C`."

## Why It Matters
It is an early form of the line of work that treats [[Imitation Learning]] as distribution matching. [[GAIL - Generative Adversarial Imitation Learning|GAIL]] uses the `RL ∘ IRL_ψ` framework to prove that it is exactly the special case **ψ = δ_C (indicator function of the cost subspace)**, thereby exposing its fundamental weakness: if the true cost does not lie in the subspace `C`, then "no worse than the expert on `C`" does not imply "policy = expert." This analysis directly motivated GAIL to introduce ψ_GA, which "allows any negative cost" → JS divergence.

## Variants / Lineage
- **FEM** (Feature Expectation Matching, `C_linear`) · **MWAL / GTAL** (game-theoretic, Syed & Schapire 2007, `C_convex`) · **LPAL** (linear programming, Syed et al. 2008).
- Downstream: [[GAIL - Generative Adversarial Imitation Learning|GAIL]] replaces the "narrow subspace" with an adversarial discriminator, unifying and surpassing this family.

## vs.
- Compared with [[GAIL - Generative Adversarial Imitation Learning|GAIL]]: apprenticeship learning = ψ=δ_C (restricted cost); GAIL = ψ_GA (JS divergence, any negative cost), which is more flexible and can imitate exactly.
- Compared with [[Inverse Reinforcement Learning (IRL)]]: apprenticeship learning does not require recovering the "true cost"; it only needs to match feature expectations on `C`.

## Related
- [[Imitation Learning]]
- [[GAIL - Generative Adversarial Imitation Learning]]
- [[Occupancy Measure]]
- [[Inverse Reinforcement Learning (IRL)]]
- [[Pieter Abbeel]]

## Appears in

- [[GAIL - Generative Adversarial Imitation Learning]]
