---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.8210-Underactuated Robotics/lecture_01_intro_claude]]"
authors: Russ Tedrake
venue: MIT 6.8210 Underactuated Robotics (Spring 2024)
date: 2024
tags: [course, robotics, control]
updated: 2026-06-08
---
## TL;DR
The opening lecture of the course sets up the three pillars of "dynamics / nonlinear control / optimization", uses a matrix rank criterion to rigorously distinguish full actuation from [[Underactuation]], and uses the [[Manipulator Equations]] to unify all subsequent algorithms under a single framework. The core creed: "exploit the dynamics rather than cancel them" -- passive dynamic walkers and fish swimming in vortex streets both show that natural dynamics are a resource, not a disturbance.

## Key Contributions / Claims
- Rigid-body system dynamics are **control-affine**: $\ddot{q}=f_1(q,\dot q)+f_2(q,\dot q)\,u$; fully actuated $\iff \operatorname{rank}(f_2)=\dim q$ (full row rank), otherwise underactuated.
- [[Manipulator Equations]]: $M(q)\ddot q+C\dot q=\tau_g+Bu$, with $M$ symmetric positive definite. After substitution, the full-actuation criterion reduces to the purely structural $\operatorname{rank}(B)=m$.
- Fully actuated systems can be turned into double integrators via [[Feedback Linearization]] (dynamic inversion); however, torque saturation / model error / contact constraints can degrade them to underactuated.
- Typical underactuated systems: torque-limited simple pendulum, [[Acrobot and Cart-Pole|Acrobot]] ($B=[0,1]^T$), Cart-Pole, planar quadrotor (the $3\times2$ $f_2$ can never have full row rank), legged robots ($N<N+6$).
- A first taste of energy-shaping swing-up: $u=-k\dot\theta\tilde E$, with $\dot{\tilde E}=-k\dot\theta^2\tilde E$ converging exponentially to the energy of the homoclinic orbit.
- A view of engineering history: ASIMO cancels the dynamics with high gains (cost of transport about 20 times that of humans) vs passive dynamic walkers (close to human efficiency).

## Involves
- Entities: [[Russ Tedrake]] · [[MIT]] · [[Drake]]
- Concepts: [[Underactuation]] · [[Manipulator Equations]] · [[Feedback Linearization]] · [[Dynamic Programming]]

## Related sources
- Next lecture: [[UR L02 - Nonlinear Dynamics and Phase Portraits]]
- Cross-course: [[RM L15 - Arm Control and Inverse Dynamics]] (manipulator equations / inverse dynamics from the manipulation side)

> For details, see the original text: `source_path`.
