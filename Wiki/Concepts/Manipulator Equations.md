---
type: concept
aliases:
  - Manipulator Equations
  - Manipulator Dynamics
domains:
  - Robotics
tags:
  - concept
  - control
  - dynamics
updated: 2026-08-03
sources: 6
---

**Manipulator Equations** are the standard equations of motion for any rigid-body mechanical system, derived from Lagrangian mechanics, with a highly regular structure:

$$M(q)\ddot{q} + C(q,\dot{q})\dot{q} = \tau_g(q) + Bu + \sum_i J_i^T(q)\,f^{c_i}$$

where $M(q)$ is the inertia (mass) matrix, $C(q,\dot q)\dot q$ the Coriolis and centrifugal forces, $\tau_g(q)$ the generalized gravity forces, $B$ the actuator selection matrix, $u$ the joint torques, and $J_i^T f^{c_i}$ the term that maps contact forces back into joint space through the transpose of the contact Jacobian (omitted when there is no contact). It unifies almost all of the subsequent algorithms in the course under a single framework.

## Why It Matters

- **Properties of the inertia matrix**: $M(q)$ is always **symmetric positive definite** (because the kinetic energy is $T=\tfrac12\dot q^T M\dot q\ge0$), so it is invertible and $M^{-1}$ is also positive definite. This is a basic premise for inverse dynamics, feedback linearization, and the underactuation criterion.
- **A unified criterion for full vs. underactuation**: rewrite into control-affine form $\ddot q = M^{-1}(\tau_g - C\dot q) + M^{-1}B\,u$; fully actuated $\iff \operatorname{rank}(B)=\dim[q]$ (see [[Underactuation]]).
- **Forward vs. inverse dynamics**: forward dynamics $(u,q,\dot q)\to\ddot q$ is used for simulation; inverse dynamics $(\ddot q_d,q,\dot q)\to u$ is the core of computed-torque control and inverse dynamics control.


## Prerequisites

- [[Forward Kinematics]] → (this concept)

**This is the root of the control track, and it has only one prerequisite**: kinematics answers "joint angles → pose," while dynamics answers "torques → accelerations." The order cannot be reversed: the dependence on $q$ in $M(q)$ and $C(q,\dot q)$ comes entirely from the geometry of the kinematic chain, and is a byproduct of the chain of composed FK transforms.

## Variants / Lineage

- **Floating-base form**: legged/humanoid robots add the 6 degrees of freedom of the torso, so $B$ does not have full row rank → necessarily underactuated.
- **Form with contact constraints**: the contact phase adds a $J^T\lambda$ term and friction cone/complementarity constraints, leading into [[Hybrid Dynamical Systems]] and [[Contact Mechanics]].
- **Operational space (OSC) form**: projecting onto end-effector coordinates yields the task-space inertia matrix $\Lambda$, used for Cartesian impedance and [[Force Control]].

## vs.

- Compared with the general state equation $\dot x = f(x,u)$: the manipulator equations are a **structured special case** of it that explicitly exposes $M,C,\tau_g,B$, making specialized algorithms that "exploit the dynamics" far more powerful than black-box methods.

## Related

- [[Underactuation]] — determined by the row rank of $B$
- [[Force Control]] — control of the contact force term $J^T f^c$
- [[Contact Mechanics]] — constraint forces and friction cones in the contact phase
- [[Russ Tedrake]] · [[Drake]] — Drake's symbolic engine can automatically generate the manipulator equations for arbitrary multi-link systems

## Appears in

- [[UR L01 - Underactuation and Manipulator Equations]]
- [[UR L05 - Acrobot and Cart-Pole]]
- [[RM L15 - Arm Control and Inverse Dynamics]]
- [[RM L09 - Contact Simulation and Spatial Forces]]
- [[RM L14 - Force Control]]
- [[RM L21 - Parameter Estimation]]

## Next

- [[Underactuation]] — once you write down the control-affine form given on this page, $\ddot q = M^{-1}(\tau_g - C\dot q) + M^{-1}Bu$, $\operatorname{rank}(B)$ splits robots into two worlds; the underactuated half is the subject of the entire Underactuated Robotics course.
- [[Force Control]] — a direct application of the operational space form (task-space inertia $\Lambda$).
- [[Contact Mechanics]] — after adding $J^T\lambda$ and friction cones, the equations turn from an ODE into a complementarity problem; this is where the step up in difficulty lies.
