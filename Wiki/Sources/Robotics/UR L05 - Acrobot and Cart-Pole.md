---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.8210-Underactuated Robotics/lecture_05_acrobot_cartpole_claude]]"
authors: Russ Tedrake
venue: MIT 6.8210 Underactuated Robotics (Spring 2024)
date: 2024
tags: [course, robotics, control]
updated: 2026-06-08
---
## TL;DR
Complete dynamic modeling (kinematics / energy / Lagrange / manipulator equations) of three classic underactuated systems (the [[Acrobot]], the [[Cart-Pole]], and the planar quadrotor), followed by a two-stage control paradigm: linearization about the equilibrium point + LQR stabilization, plus nonlinear swing-up. Core insight: "underactuated ≠ uncontrollable", and linearization is a surprisingly good approximation over a region far larger than the local neighborhood.

## Key Contributions / Claims
- All three systems reduce to the [[Manipulator Equations]] $M(q)\ddot q+C\dot q=\tau_g+Bu$: Acrobot $B=[0,1]^T$ (elbow-actuated), Cart-Pole $B=[1,0]^T$ (cart-actuated), and $\operatorname{rank}(B)=1<2$, which is [[Underactuation]].
- The Cart-Pole accelerations $\ddot x,\ddot\theta$ can be solved for explicitly because $M(q)$ is invertible; the planar quadrotor has 3 DoF / 2 inputs, so horizontal acceleration can only be achieved indirectly by tilting the body.
- Linearization at the fixed point (error coordinates are required to eliminate the affine term) → full-rank controllability matrix → the Acrobot/Cart-Pole upright points are controllable → local exponential stability with the [[Linear Quadratic Regulator (LQR)]].
- Partial feedback linearization (PFL): collocated PFL is globally valid; non-collocated PFL requires strong inertial coupling ($\cos\theta\neq0$).
- Swing-up uses energy shaping ($u=k\dot\theta\cos\theta\tilde E$, with LaSalle guaranteeing $\tilde E\to0$), then switches to LQR once inside the region of attraction.
- Engineering pitfalls: a discount factor can cause LQR to return destabilizing gains; the Acrobot is non-minimum phase (right-half-plane zero); stiction and backlash.

## Related
- Entities: [[Russ Tedrake]] · [[Drake]]
- Concepts: [[Underactuation]] · [[Manipulator Equations]] · [[Linear Quadratic Regulator (LQR)]] · [[Acrobot]] · [[Cart-Pole]] · [[Energy Shaping Control]] · [[Feedback Linearization]]

## Related sources
- Previous lecture: [[UR L04 - HJB Equation]]
- Next lecture: [[UR L06 - Value Iteration and LQR]]

> For details, see the original: `source_path`.
