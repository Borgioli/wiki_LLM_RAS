---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.8210-Underactuated Robotics/lecture_08_computing_lyap1_claude]]"
authors: Russ Tedrake
venue: MIT 6.8210 Underactuated Robotics (Spring 2024)
date: 2024
tags: [course, robotics, control]
updated: 2026-06-08
---
## TL;DR
The turning point from "theory" to "computation": can we algorithmically find [[Lyapunov Stability]] functions and produce certificates that are verifiable over the entire state space? The toolchain is polynomial nonnegativity → (SOS) positive semidefinite matrix constraints → ([[Semidefinite Programming (SDP)]]) convex optimization solvers. Combined with the S-procedure for [[Region of Attraction]] estimation, this turns Lyapunov functions that previously "fell from the sky" into computable objects.

## Key contributions / claims
- [[Hamilton-Jacobi-Bellman Equation|HJB]] is relaxed to the inequality $\dot V\prec0$; there are infinitely many Lyapunov functions, which is the fundamental source of computational tractability.
- Convex optimization hierarchy LP ⊂ QP ⊂ SOCP ⊂ [[Semidefinite Programming (SDP)]]; the core SDP constraint $P(\alpha)\succeq0$ is a convex set.
- Sampling + LP methods hold only at the sample points and cannot give a certificate "for all $x$" (they may miss the inverted fixed point).
- **SOS-SDP equivalence**: $p(x)$ is a sum of squares $\iff\exists Q\succeq0:p=z^TQz$; coefficient matching is a linear constraint → the whole problem is an SDP. "The decision variables are the coefficients, not the states."
- Parameterized candidate $V=m(x)^TPm(x)$; the pendulum system is handled via the $s=\sin,c=\cos$ change of coordinates + the S-procedure for $s^2+c^2=1$, and SOS automatically "discovers" the mechanical energy.
- ROA: inner approximation by a sublevel set + bilinear alternation (fix $V$ and optimize $\rho,\lambda$; fix $\lambda$ and maximize the ellipsoid); the initial value is taken from the $S$ of LQR. The three theoretical gaps (a polynomial $V$ need not exist / a positive polynomial is not necessarily SOS / a common $V$ is sufficient but not necessary) usually do not constitute a bottleneck in engineering practice.

## Involves
- Entities: [[Russ Tedrake]] · [[Drake]]
- Concepts: [[Lyapunov Stability]] · [[Sums-of-Squares Optimization]] · [[Semidefinite Programming (SDP)]] · [[Region of Attraction]]

## Related sources
- Previous lecture: [[UR L07 - Lyapunov Stability]]
- Next lecture: [[UR L09 - Computing Lyapunov Functions (Sum of Squares)]]

> For details, see the original: `source_path`.
