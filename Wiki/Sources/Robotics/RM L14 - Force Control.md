---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.4210-Robotic Manipulation/lecture_14_force_ctrl_claude]]"
authors: Russ Tedrake
venue: MIT 6.4210 Robotic Manipulation (Fall 2023)
date: 2023
tags: [course, robotics, manipulation]
updated: 2026-06-08
---
## TL;DR
Fundamentals of force control: when manipulation involves contact (non-prehensile manipulation, edge following, box flipping, peg-in-hole insertion), pure high-gain position control produces dangerous contact forces. Using a 2D point-mass model, the lecture lays out two design philosophies, direct force control and indirect force control (stiffness/impedance/admittance), divides the work by direction using hybrid position/force control, and finally gives the passivity-based safety guarantee for compliant robots.

## Key Contributions / Claims
- **Limitations of position control**: in contact tasks, a stiff robot generates large forces from even slight trajectory deviations; force control is naturally robust to uncertainty in environment geometry (edge following only requires regulating the normal force).
- **Point-mass model + free-body diagram**: $m\ddot q=\tau_g+u+f^{F_c}$; in the quasi-static case $u=-\tau_g-f^c_{desired}$, and when not in contact it automatically accelerates in the direction of the desired force to "seek contact".
- **Box-flipping strategy**: with the bottom corner as the pivot, PID control of the rotation angle + a constrained quadratic program under **friction cone constraints** to find the optimal contact force, robust to errors in geometry/mass estimates.
- **Indirect force control (stiffness control, Salisbury 1980)**: make the robot behave as a virtual spring-damper system, $u=-\tau_g-K_d\dot q-K_p(q-q_d)$ (gravity compensation + PD, with the integral term disabled to prevent force buildup); it can be anisotropic, with stiffness defined in the contact frame.
- **Impedance (Hogan 1985) vs admittance**: impedance control reshapes the effective inertia (in practice it often degenerates to stiffness control); admittance control uses force sensor readings to drive position corrections and suits position-controlled robots + F/T sensors.
- **Hybrid position/force control**: force control in the normal direction, position control in the tangential direction (polishing/assembly/book pushing); robust to errors in the normal estimate.
- **Peg-in-hole insertion**: chamfer + center of compliance; the RCC (Drake 1978) places the center of compliance at the tool tip purely mechanically, with infinite bandwidth. Passivity + passive environment = stability → the basis for cobot safety certification.

## Involves
- Entities: [[Russ Tedrake]] · [[Drake]]
- Concepts: [[Force Control]] · [[Contact Mechanics]] · [[Manipulator Equations]] · [[Robot Manipulation]]

## Related sources
- Previous lecture [[RM L13 - Mobile Manipulation]] · Next lecture [[RM L15 - Arm Control and Inverse Dynamics]]
- Cross-course material on friction cones/contact: [[RM L09 - Contact Simulation and Spatial Forces]] · [[UR L15 - Contact and the SLIP Model]]

> For details, see the original text: `source_path`.
