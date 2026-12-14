---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.8210-Underactuated Robotics/lecture_21_robust_policy_claude]]"
authors: Russ Tedrake
venue: MIT 6.8210 Underactuated Robotics (Spring 2024)
date: 2024
tags: [course, robotics, control]
updated: 2026-06-08
---
## TL;DR
Two major topics: robust control (worst-case analysis) and policy search. On the robust side: replace the probability distribution describing uncertainty with a **bounded set** $w\in\mathcal{W}$, propagate it through linear systems using polytopes (AH-polytope / Zonotope), Tube MPC, dissipation inequalities / $L_2$ gain, and $\mathcal{H}_\infty$ design via a modified Riccati equation. On the policy side: although the LQR policy gradient problem is nonconvex, it has no local minima (PL inequality), and the lecture then lays out the REINFORCE→Actor-Critic→TRPO→PPO lineage.

## Key Contributions / Claims
- **Three uncertainty paradigms**: stochastic control (distribution $p_w$, expected cost) / robust control (bounded set $\mathcal{W}$, worst-case bounds, no distribution needed but conservative) / gain bounds (bounded $L_2$ norm, relative worst case, less conservative).
- **From stochastic to worst case**: $w\in\mathcal{W}$ admits an "adversary" interpretation; instead of tracking distributions, we track **the set in which the state lies**; under additive uncertainty, the goal is to enter an **invariant set** rather than converge to a point.
- **Propagating polytopes through linear systems**: $\mathbb{X}_{n{+}1}=A\mathbb{X}_n\oplus\mathbb{W}$ (Minkowski sum); **AH-polytopes** are closed under affine transformations and Minkowski sums, with Zonotopes as a special case; visual rule of thumb — in figures from the literature, polytope propagation = robust control, ellipsoid propagation = Gaussian covariance.
- **Tube MPC**: polytope containment constraints (the linear encoding of Sadraddini & Tedrake 2019) guarantee that the state reaches the goal set in the worst case; open-loop planning is conservative, and disturbance-feedback parameterization (Youla / Q) adds feedback gains while preserving convexity.
- **Dissipation inequalities / $L_2$ gain**: with supply rate $s=\gamma^2\|w\|^2-\|z\|^2$, integrating from a zero initial value yields $\int\|z\|^2\le\gamma^2\int\|w\|^2$; certifying an $L_2$ gain is as hard as finding a Lyapunov function (linear = Riccati, polynomial = SOS, general = neural networks).
- **Robust objective design**: minimax modified Riccati equation (with an extra $\gamma^{-2}B_wB_w^T$ term) + line search over $\gamma$ = $\mathcal{H}_\infty$; comparison of $\mathcal{H}_2$ (stochastic LQR / expectation) vs $\mathcal{H}_\infty$ (robust / worst case).
- **Policy search**: the LQR cost is nonconvex in $K$ (the set of stabilizing $K$ is nonconvex, Fazel's counterexample), but it satisfies the PL inequality and therefore has no spurious local minima; general nonlinear problems use Monte Carlo + adjoint gradients; domain randomization ≈ an implicit implementation of robust control.

## Involves
- Entities: [[Russ Tedrake]] · [[MIT]] · [[Pieter Abbeel]] · [[Sergey Levine]]
- Concepts: [[Robust Control]] · [[Stochastic Optimal Control]] · [[Model Predictive Control (MPC)]] · [[Linear Quadratic Regulator (LQR)]] · [[Policy Gradient]] · [[Sums-of-Squares Optimization]] · [[Lyapunov Stability]] · [[Domain Randomization]]

## Related sources
- Previous lecture: [[UR L20 - Stochastic Optimal Control]]
- Next lecture: [[UR L22 - Output Feedback and POMDPs]] (approaches the more fundamental problem that "the state is not fully knowable")

> For details, see the original text: `source_path`.
