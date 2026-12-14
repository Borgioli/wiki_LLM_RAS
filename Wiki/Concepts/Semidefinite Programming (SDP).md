---
type: concept
aliases:
  - SDP
  - Semidefinite Program
domains: [Robotics]
tags: [concept, optimization, control]
updated: 2026-06-08
sources: 7
---

**Semidefinite Programming (SDP)** is one level in the conic programming hierarchy of convex optimization: under a linear objective and linear constraints, it requires a symmetric matrix variable $X$ to be **positive semidefinite** ($X\succeq0$). It generalizes LP (nonnegative variables) to "nonnegative matrices", can be solved in polynomial time with interior-point methods, and is the computational backend for [[Sums-of-Squares Optimization|SOS]] and [[Lyapunov Stability|Lyapunov]] certificates.

## Why It Matters

- **Optimization hierarchy LP ⊂ SOCP ⊂ SDP**: many control synthesis problems (Lyapunov equations, $H_\infty$, LMIs) are naturally written as SDPs / linear matrix inequalities (LMIs).
- **SOS ≡ SDP**: a polynomial is a sum of squares $\iff$ there exists a positive semidefinite Gram matrix $p(x)=m(x)^TQ\,m(x),\ Q\succeq0$ -- so hard constraints such as "polynomial nonnegativity" are relaxed into computable SDPs (see [[Sums-of-Squares Optimization]]).
- **Physical feasibility constraints**: for example, in [[RM L21 - Parameter Estimation|inertial parameter estimation]], the pseudo-inertia matrix $\succeq0$ is exactly equivalent to "there exists a valid mass distribution", which encodes the prior directly as an SDP constraint.
- Drake's `MathematicalProgram` has built-in SDP / SOS interfaces (see [[Drake]]).

## vs.

- Versus [[Sums-of-Squares Optimization]]: SOS is one **application** solved with SDP (proving polynomial nonnegativity); SDP is the underlying convex conic problem itself.
- Versus [[Mixed-Integer Convex Programming]]: SDP is continuous and convex; MICP adds discrete integer variables on top of convexity (nonconvex, requires branch and bound).

## Related

- [[Sums-of-Squares Optimization]] — uses SDP as its engine
- [[Lyapunov Stability]] · [[Region of Attraction]] — search for certificates with SDP/LMI
- [[Linear Quadratic Regulator (LQR)]] — the Riccati / LMI perspective

## Appears in

- [[UR L08 - Computing Lyapunov Functions (SDP)]]
- [[UR L09 - Computing Lyapunov Functions (Sum of Squares)]]
- [[RM L21 - Parameter Estimation]]
- [[RM L08 - Point Cloud Registration and ICP]]
- [[RM L11 - Motion Planning (Optimization-Based)]]
- [[RM L12 - Motion Planning (Sampling-Based)]]
- [[UR L17 - Mixed-Integer Programming and Obstacle Avoidance]]
