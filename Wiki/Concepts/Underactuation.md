---
type: concept
aliases:
  - Underactuation
  - Underactuated Systems
domains:
  - Robotics
tags:
  - concept
  - control
  - dynamics
updated: 2026-06-08
sources: 4
---

**Underactuation** means that a mechanical system, at some state, **cannot use its control inputs to instantaneously produce an arbitrary desired acceleration**. Writing the rigid-body dynamics in control-affine form $\ddot{q} = f_1(q,\dot q) + f_2(q,\dot q)\,u$, the system is fully actuated if and only if $\operatorname{rank}[f_2] = \dim[q]$ (full row rank); otherwise it is underactuated. In the [[Manipulator Equations]] $M\ddot q + C\dot q = \tau_g + Bu$, we have $f_2 = M^{-1}B$, and since $M^{-1}$ is full rank, **the criterion reduces to the purely structural $\operatorname{rank}(B) = \dim[q]$** — it depends only on the row rank of the actuator selection matrix $B$, independent of the state.

## Why It Matters

- **Underactuation is the norm, not the exception**: legged robots (a floating base with $N+6$ degrees of freedom but only $N$ joint torques), quadrotors (the $3\times2$ $f_2$ can never have full row rank), underwater robots, dexterous hands — almost all interesting robots are underactuated; fully actuated systems such as fixed-base manipulators are the special case.
- **Actions have long-term consequences**: under underactuation, past actions constrain the set of currently reachable accelerations, so planning must use a long horizon. This is the fundamental reason why [[Dynamic Programming]] and [[Trajectory Optimization]] take up so much space.
- **Torque limits turn full actuation into underactuation**: even though a simple pendulum is formally fully actuated, once $|u|\le u_{\max}$ (with $u_{\max}<mgl$) is imposed, it must "pump energy" to swing up, which becomes an underactuated problem.

## Variants / Lineage

- **Insufficient-actuator type**: the number of rows of $B$ > the number of columns (the Acrobot, actuated only at the elbow joint; Cart-Pole).
- **Nonholonomic-constraint type**: underactuation caused by the no-sideslip constraint of wheeled robots, which is essentially different from having too few actuators.
- **Input-saturation-induced type**: nominally fully actuated + torque limits, which effectively degenerates into underactuation in the saturation region.

## vs.

- Versus **fully actuated**: a fully actuated system can have all its nonlinearities canceled via [[Feedback Linearization]], making it feedback-equivalent to a double integrator; an underactuated system admits no such equivalence transformation and must "exploit the dynamics rather than cancel them".

## Related

- [[Manipulator Equations]] — the algebraic vehicle for the underactuation criterion
- [[Linear Quadratic Regulator (LQR)]] — a tool for stabilizing underactuated systems near an equilibrium point
- [[Russ Tedrake]] — lecturer of 6.8210, "master dynamics, not cancel it"
- [[Feedback Linearization]] — works only for fully actuated systems

## Appears in

- [[UR L01 - Underactuation and Manipulator Equations]]
- [[UR L05 - Acrobot and Cart-Pole]]
- [[RM L18 - Visuomotor Policies and Behavior Cloning]]
- [[UR L02 - Nonlinear Dynamics and Phase Portraits]]
