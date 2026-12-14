---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.8210-Underactuated Robotics/lecture_07_lyapunov1_claude]]"
authors: Russ Tedrake
venue: MIT 6.8210 Underactuated Robotics (Spring 2024)
date: 2024
tags: [course, robotics, control]
updated: 2026-06-08
---
## TL;DR
A central lecture in nonlinear control theory: a shift from the "absolute best" of optimal control to "good enough". [[Lyapunov Stability]] offers a shortcut: as long as we can find an "energy-like" function $V(x)$ that decreases monotonically along trajectories, we can prove stability without solving for the trajectories. The Lyapunov conditions are an inequality relaxation of the equality constraint in the [[Hamilton-Jacobi-Bellman Equation]], so $V$ is much easier to find than the optimal cost function.

## Key Contributions / Claims
- Starting from the total energy of the damped pendulum: $\dot E=-b\dot\theta^2\leq0$ (negative semidefinite), use LaSalle's invariance principle to complete the rigorous argument and prove convergence to a fixed point.
- Three kinds of stability: i.s.L. ⊂ asymptotic stability ⊂ exponential stability.
- Lyapunov's direct method: $V\succ0,\dot V\preceq0\Rightarrow$ i.s.L.; $\dot V\prec0\Rightarrow$ asymptotic stability; adding **radial unboundedness** $V\to\infty\Rightarrow$ global.
- Geometric core: the sublevel sets of $V$ are invariant sets; this is precisely the mechanism for proving i.s.L. and estimating the [[Region of Attraction]].
- Linear systems: the Lyapunov equation $PA+A^TP=-Q$ has a unique positive definite solution $\iff A$ is stable; this can be used to construct a candidate $V$ from the linearization of a nonlinear system.
- Exponential stability $\dot V\leq-\alpha V\Rightarrow V(t)\leq V(0)e^{-\alpha t}$; for pendulum swing-up, $V=\frac12\tilde E^2$ is used to derive the energy shaping law.

## Involves
- Entities: [[Russ Tedrake]]
- Concepts: [[Lyapunov Stability]] · [[Region of Attraction]] · [[Hamilton-Jacobi-Bellman Equation]] · [[Energy Shaping Control]]

## Related sources
- Previous lecture: [[UR L06 - Value Iteration and LQR]]
- Next lecture: [[UR L08 - Computing Lyapunov Functions (SDP)]]

> For details, see the original text: `source_path`.
