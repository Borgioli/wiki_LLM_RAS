---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.8210-Underactuated Robotics/lecture_06_dp3_lqr_claude]]"
authors: Russ Tedrake
venue: MIT 6.8210 Underactuated Robotics (Spring 2024)
date: 2024
tags: [course, robotics, control]
updated: 2026-06-08
---
## TL;DR
Third lecture on dynamic programming: it generalizes grid-based value iteration to function approximation (neural fitted value iteration) and uses the [[Linear Quadratic Regulator (LQR)]], whose closed-form solution is known, as a stress test. Core conclusion: LQR is exactly the closed-form special case of [[Dynamic Programming]]: a linear system plus a quadratic cost makes the value function exactly the quadratic form $x^TSx$, and the [[Hamilton-Jacobi-Bellman Equation]] reduces to the algebraic Riccati equation.

## Key Contributions / Claims
- Bottleneck of grid methods: the curse of dimensionality (Atlas $\sim60$ dimensions $\Rightarrow10^{120}$ grid points); switch to a neural network value approximation $\hat J(x;\alpha)$.
- **Two timescales**: target values are computed with the old parameters $\alpha_{\text{old}}$ (target network), preventing divergence from "chasing a moving target".
- Linear function approximators (polynomials / RBF / barycentric interpolation / frozen last network layer) come with the Tsitsiklis–Van Roy 1997 convergence guarantee; barycentric interpolation is a special case.
- LQR derivation: quadratic value assumption → optimal law $u^*=-R^{-1}B^TSx$ → algebraic Riccati equation $SA+A^TS-SBR^{-1}B^TS+Q=0$.
- Undiscounted infinite-horizon value iteration can diverge (sampled $u$ not optimal → unbounded cost); two fixes: a discount factor $\gamma$ (equivalent to $\sqrt\gamma A$, pretending the system is more stable, which is risky) or computing the optimal $u$ with the current $S$.
- Finite horizon → differential Riccati equation (backward integration); time-varying LQR stabilizes a nominal trajectory; LQR is only local, with a limited region of attraction.

## Related Entities and Concepts
- Entities: [[Russ Tedrake]] · [[Drake]]
- Concepts: [[Linear Quadratic Regulator (LQR)]] · [[Dynamic Programming]] · [[Hamilton-Jacobi-Bellman Equation]] · [[Reinforcement Learning]]
- [[Temporal-Difference Learning]]
- [[Value Function]]

## Related sources
- Previous lecture: [[UR L05 - Acrobot and Cart-Pole]]
- Next lecture: [[UR L07 - Lyapunov Stability]]
- Cross-course: [[RM L19 - Reinforcement Learning and MDPs]] (RL perspective on value iteration / function approximation)

> For details, see the original: `source_path`.
