---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.8210-Underactuated Robotics/lecture_09_computing_lyap2_claude]]"
authors: Russ Tedrake
venue: MIT 6.8210 Underactuated Robotics (Spring 2024)
date: 2024
tags: [course, robotics, control]
updated: 2026-06-08
---
## TL;DR
A lecture on the complete toolchain for using SOS (sum-of-squares) optimization to solve for Lyapunov functions and regions of attraction (ROA). Core idea: write the positivity certificate as $f(x)=\mathbf{m}(x)^T\mathbf{P}\mathbf{m}(x),\ \mathbf{P}\succeq 0$, which turns "finding/verifying a Lyapunov function" into a convex SDP; handle region constraints with the S-procedure, and use bilinear alternation to search over $V$ and $\rho$ simultaneously, estimating nonconvex ROAs.

## Key contributions / claims
- **Positivity certificate = sum of squares (SOS)**: a monomial basis $\mathbf{m}(x)$ + coefficient matching (linear constraints) + $\mathbf{P}\succeq 0$ makes SOS ↔ SDP equivalent; Drake's `AddSosConstraint` / `NewSosPolynomial` perform the conversion automatically.
- **SOS is a sufficient but not necessary condition**: there is a gap (Hilbert), but no gap in the univariate case, and it is usually negligible in robotics engineering practice.
- The SOS oracle is surprisingly powerful: it can find the global minimum of a nonconvex polynomial ($\min\gamma\ \text{s.t.}\ p-\gamma$ SOS, with the decision variables in coefficient space).
- The **S-procedure** turns region constraints into global SOS: use SOS multipliers $\lambda$ for inequality constraints and arbitrary polynomial multipliers for equality constraints; the basic ROA formulation is $-\dot V+\lambda(V-\rho)$ is SOS.
- $\rho$ as a decision variable → bilinear and nonconvex; convexity is recovered with the equality-constrained formulation (Parrilo) or bilinear alternation, and a convex SDP can find a nonconvex ROA (time-reversed Van der Pol).
- Numerical accuracy relies on an **$\varepsilon$ perturbation**: $-\dot V-\varepsilon x^Tx$ is SOS handles solver tolerances.
- Rigid-body dynamics are inherently polynomial: substitute $s_i=\sin\theta_i,c_i=\cos\theta_i$ + the equality constraint $s^2+c^2=1$ (using the equality S-procedure), and use the implicit dynamics form to avoid rational fractions.

## Involves
- Entities: [[Russ Tedrake]] · [[Drake]] · [[MIT]]
- Concepts: [[Sums-of-Squares Optimization]] · [[Lyapunov Stability]] · [[Region of Attraction]] · [[Semidefinite Programming (SDP)]]

## Related sources
- Previous lecture: [[UR L08 - Computing Lyapunov Functions (SDP)]] · Next lecture: [[UR L10 - Trajectory Optimization and Direct Transcription]]
- Related: [[UR L07 - Lyapunov Stability]] · [[UR L12 - Trajectory Stabilization and TVLQR]] (SOS funnel verification)

> For details, see the original text: `source_path`.
