---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.8210-Underactuated Robotics/lecture_04_dp2_claude]]"
authors: Russ Tedrake
venue: MIT 6.8210 Underactuated Robotics (Spring 2024)
date: 2024
tags: [course, robotics, control]
updated: 2026-06-08
---
## TL;DR
Pushing the discrete Bellman equation to the continuous limit yields the [[Hamilton-Jacobi-Bellman Equation]]: after Euler integration and a first-order Taylor expansion, the $u$-independent $J^*(x)$ terms cancel on both sides, leaving only the gradient coupling term $\frac{\partial J^*}{\partial x}f$. This is the fundamental reason why the HJB is so concise. The lecture gives the sufficiency theorem (a constructive proof of optimality) and discusses the limitations regarding weak solutions.

## Key Contributions / Claims
- Five-step continuous-limit derivation → HJB: $0=\min_u[\ell(x,u)+\frac{\partial J^*}{\partial x}f(x,u)]$; the nested composition $J^*\!\circ f_d$ in the discrete equation is replaced by gradient coupling in the continuous version, which is friendlier to function approximation.
- Physical meaning: along the optimal policy, $\frac{dJ^*}{dt}=-\ell(x,u^*)$, i.e., the cost goes downhill at a rate exactly equal to the instantaneous cost.
- **Sufficiency theorem** (Megretski version): if a differentiable positive-definite $J$ satisfies the HJB everywhere, then $J-J(x^*)$ is the optimal cost function and the argmin is the optimal policy. This is the constructive "verification certificate" paradigm.
- Hand verification on the double integrator reveals where $\sqrt3$ comes from; LQR is the analytical special case of the HJB under a quadratic value assumption (connects to [[Linear Quadratic Regulator (LQR)]]).
- **Limitations regarding weak solutions**: the minimum-time cost has kinks at the Bang-Bang switching surface and is not differentiable there, so the standard sufficiency theorem fails and viscosity solution theory is needed.
- Discounting / contraction mapping guarantees convergence of value iteration; MDPs and policy iteration are natural generalizations of [[Dynamic Programming]].

## Related
- Entities: [[Russ Tedrake]]
- Concepts: [[Hamilton-Jacobi-Bellman Equation]] · [[Dynamic Programming]] · [[Linear Quadratic Regulator (LQR)]] · [[Markov Decision Process (MDP)]]

## Related sources
- Previous lecture: [[UR L03 - Dynamic Programming and Continuous Optimal Control]]
- Next lecture: [[UR L05 - Acrobot and Cart-Pole]]

> For details, see the original: `source_path`.
