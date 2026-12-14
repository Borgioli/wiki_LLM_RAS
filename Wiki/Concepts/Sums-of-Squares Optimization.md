---
type: concept
aliases:
  - SOS
  - Sum-of-Squares Programming
  - SOS Programming
  - Sums-of-Squares Optimization
domains:
  - Robotics
tags:
  - concept
  - control
  - optimization
updated: 2026-06-08
sources: 7
---

**Sums-of-Squares (SOS) optimization** is a technique that provides **computable certificates** of polynomial nonnegativity. To prove that $p(x)\ge0$ holds for all $x\in\mathbb R^n$, the most general form is

$$p(x) = m(x)^T P\,m(x), \quad P\succeq0,$$

where $m(x)$ is a vector of monomial basis functions and $P$ is a positive semidefinite matrix. Since $p=v^TPv\ge0$ when $v=m(x)$, finding such a $P$ proves nonnegativity. This generalizes a "sum of squares" to a "square in the form of a matrix quadratic form".

## Why It Matters

- **SOS ↔ SDP equivalence**: coefficient matching (each monomial coefficient of $p$ = the corresponding coefficient in the expansion of $m^TPm$) is a linear constraint on the elements of $P$, so searching for $P$ is exactly a **semidefinite program** ([[Semidefinite Programming (SDP)]]). SOS is a "syntactic sugar/preprocessing layer" on top of SDP.
- **Turning verification into optimization**: an SOS oracle can find the global minimum of a nonconvex polynomial ($\max\gamma$ s.t. $p(x)-\gamma$ is SOS), and via the **S-procedure** (multiplier polynomials $\lambda(x)$) it can also cast "nonnegativity within a region" as SOS, thereby automatically constructing/searching for [[Lyapunov Stability|Lyapunov functions]] and certifying the [[Region of Attraction|region of attraction]].
- **Verification in Drake**: `MathematicalProgram.AddSosConstraint` / `NewSosPolynomial` verify or search in a single line; the `RegionOfAttraction` interface wraps the entire toolchain.

## Variants / Lineage

- **Sufficient but not necessary**: not all nonnegative polynomials are SOS (a result due to Hilbert), but **the gap is usually negligible for robotics problems**; when necessary, add an $\epsilon$ perturbation (require that $p-\epsilon\|x\|^2$ is SOS) to guarantee strict positive definiteness and numerical robustness.
- **Two forms of the S-procedure**: inequality constraints (nonnegative multipliers) and equality constraints (e.g., $s^2+c^2=1$ to handle the trigonometric substitution $s_i=\sin\theta_i,c_i=\cos\theta_i$ for rigid bodies).
- **Bilinear alternation**: $V$ and the RoA radius $\rho$ are optimized alternately to handle the bilinear nonconvexity.

## vs.

- Compared with grid-based [[Dynamic Programming|value iteration]]: SOS yields **provable global** conclusions and scales with polynomial degree (rather than with a grid over the state dimensions), so it can handle problems of around ten dimensions, but it is limited by SDP size and the SOS gap.

## Related

- [[Lyapunov Stability]] - automatic construction of $V$ with SOS
- [[Region of Attraction]] - certifying the RoA with SOS
- [[Semidefinite Programming (SDP)]] - the underlying solution form of SOS

## Appears in

- [[UR L08 - Computing Lyapunov Functions (SDP)]]
- [[UR L09 - Computing Lyapunov Functions (Sum of Squares)]]
- [[RM L08 - Point Cloud Registration and ICP]]
- [[UR L12 - Trajectory Stabilization and TVLQR]]
- [[UR L21 - Robust Policies]]
- [[UR L22 - Output Feedback and POMDPs]]
- [[UR L23 - Feedback Motion Planning and Funnels]]
