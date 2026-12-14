---
type: concept
aliases:
  - HJB Equation
  - HJB
  - Hamilton-Jacobi-Bellman
  - Hamilton-Jacobi-Bellman Equation
domains:
  - Robotics
tags:
  - concept
  - control
  - optimal-control
updated: 2026-06-08
sources: 5
---

The **Hamilton-Jacobi-Bellman equation (HJB)** is the optimality condition for continuous-time optimal control, i.e., the limit of the discrete [[Dynamic Programming|Bellman equation]] as the grid step size $h\to0$. For the infinite-horizon problem $\min_u\int_0^\infty\ell\,dt$ s.t. $\dot x=f(x,u)$, the optimal cost-to-go function satisfies

$$0 = \min_u\left[\ell(x,u) + \frac{\partial J^*}{\partial x}f(x,u)\right]$$

Physical meaning: when moving along the optimal policy, the directional derivative of the cost function along the direction of system evolution is exactly equal to the negative of the instantaneous cost. The key to the limit derivation is that, after Taylor expansion, the $J^*(x)$ terms that do not depend on $u$ cancel from both sides, **leaving only the gradient coupling term** -- this is precisely why the HJB is more concise than its discrete version.

## Why It Matters

- **Sufficiency theorem (verification certificate)**: if there exists a continuously differentiable, positive definite (zero only at the goal) $J(x)$ that satisfies the HJB everywhere, then it is the optimal cost function, and the $\pi(x)$ that attains the minimum is the optimal policy. **Constructing a candidate function that satisfies the HJB rigorously proves global optimality**, with no need to solve from scratch.
- **Analytical closed-form solution**: for a control-affine system $\dot x=f_1+f_2u$ with a quadratic input cost $u^TRu$, the minimization over $u$ has the closed-form solution $u^*=-\tfrac12R^{-1}f_2^T(\partial J^*/\partial x)^T$; for linear systems it reduces to the [[Linear Quadratic Regulator (LQR)]].
- **Numerical solution is grid-based value iteration**: the HJB is a PDE in $J^*$, integrated backward in time; the finite-horizon version is $-\partial J^*/\partial t = \min_u[\ell+\partial_x J^*\,f]$.

## Variants / Lineage

- **Finite-horizon HJB**: $J^*$ additionally depends on time $t$ and must be solved backward in time.
- **Discounted HJB**: $\tfrac1\tau J^* = \min_u[\ell+\partial_x J^* f]$, where the extra $\tfrac1\tau J^*$ on the left-hand side guarantees a bounded, unique solution.
- **Weak solutions / viscosity solutions**: $J^*$ is often not smooth everywhere (there are kinks at switching curves), and the concept of viscosity solutions is needed to make this rigorous.

## vs.

- Compared with [[Lyapunov Stability]]: the Lyapunov conditions are a **relaxed version** of the HJB -- they give up optimality and only require $\dot V\le0$ to prove stability, which is far easier than solving the HJB.

## Related

- [[Dynamic Programming]] — the HJB is its continuous-time limit
- [[Lyapunov Stability]] — a relaxation of the HJB
- [[Linear Quadratic Regulator (LQR)]] — the linear-quadratic closed-form solution of the HJB
- [[Temporal-Difference Learning]]
- [[Value Function]]

## Appears in

- [[UR L04 - HJB Equation]]
- [[UR L06 - Value Iteration and LQR]]
- [[UR L08 - Computing Lyapunov Functions (SDP)]]
- [[UR L03 - Dynamic Programming and Continuous Optimal Control]]
- [[UR L07 - Lyapunov Stability]]
