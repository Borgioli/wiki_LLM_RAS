---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.4210-Robotic Manipulation/lecture_15_manip_ctrl_claude]]"
authors: Russ Tedrake
venue: MIT 6.4210 Robotic Manipulation (Fall 2023)
date: 2023
tags: [course, robotics, manipulation]
updated: 2026-06-08
---
## TL;DR
Takes the controllers understood thoroughly on the point-mass model in the previous lecture and actually puts them to work on a real robot arm with joints and distributed mass. Starting from the full **manipulator equations**, it builds a controller toolbox layer by layer: PD → joint stiffness (gravity compensation) → inverse dynamics (computed torque) → Cartesian impedance → operational space control (OSC). Each step is a natural progression of "find a term that can be canceled, then cancel it."

## Key Contributions / Claims
- **Manipulator equations**: $M(q)\ddot q+C(q,\dot q)\dot q=\tau_g(q)+u+\sum_i J_i^T f^{c_i}$; the inertia matrix $M(q)\succ0$ (kinetic energy $\frac12\dot q^TM\dot q\ge0$), hence invertible.
- **Forward/inverse dynamics**: forward $u\to\ddot q$ (simulation), inverse $\ddot q_d\to u$ (control); $u=M\ddot q_d+C\dot q-\tau_g$ gives perfect acceleration tracking.
- **PD**: has a gravity-induced steady-state error $\tilde z=mg/k_p$ + phase lag.
- **Joint stiffness control**: $u=-\tau_g+K_p(q_d-q)+K_d(\dot q_d-\dot q)+\tau_{ff}$ eliminates steady-state error, allows lower gains, and behaves like a spring-mass-damper; better than a PID integral term (no windup).
- **Inverse dynamics control = computed torque**: adds acceleration feedforward + inertia shaping, so the error dynamics $\ddot{\tilde q}+K_d\dot{\tilde q}+K_p\tilde q=0$ are uniform across configurations; numerically more stable in simulation (large time steps), while stiffness control is used on real hardware.
- **Cartesian impedance / OSC**: principle of virtual work $\tau=J^Tf^{B_E}$ (transpose, not pseudoinverse), end-effector effective inertia $M_E=(JM^{-1}J^T)^{-1}$; the null-space projection $P=I-J^T M_E JM^{-1}$ performs joint centering in the acceleration null space, and multiple task priorities can be stacked (Khatib 1987).
- **Quasi-static approximate force control + RCC**: force balance at low speeds, with the center of compliance placed at the contact point.

## Involves
- Entities: [[Russ Tedrake]] · [[Drake]]
- Concepts: [[Manipulator Equations]] · [[Force Control]] · [[Inverse Kinematics]] · [[Robot Manipulation]]

## Related sources
- Previous lecture [[RM L14 - Force Control]] · Next lecture [[RM L16 - Deep Perception and Object Segmentation]]
- Cross-course links on the manipulator equations: [[UR L01 - Underactuation and Manipulator Equations]]; contact forces/wrench → [[RM L09 - Contact Simulation and Spatial Forces]]

> For details, see the original text: `source_path`.
