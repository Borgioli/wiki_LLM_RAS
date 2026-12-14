---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.8210-Underactuated Robotics/lecture_15_contact_claude]]"
authors: Russ Tedrake
venue: MIT 6.8210 Underactuated Robotics (Spring 2024)
date: 2024
tags: [course, robotics, control]
updated: 2026-06-08
---
## TL;DR
The most in-depth lecture on hybrid system stability and contact dynamics. Using SLIP (the spring-loaded inverted pendulum) as the benchmark, it performs LQR / deadbeat control directly on the Poincaré map; it then generalizes the Poincaré section to **transverse coordinates** (phase variable + normal projection), using transverse LQR to correctly solve the orbital stabilization problem for limit cycles; finally, it systematically reviews contact modeling (floating-base coordinates, contact forces in the manipulator equations, friction cones) and contact-implicit trajectory optimization.

## Key Contributions / Claims
- **Limitations of the smooth toolbox**: Collisions make velocities jump instantaneously and dynamics discontinuous, requiring formalization with the hybrid system triple (modes/guards/reset maps).
- **SLIP assumptions**: Massless leg/toe (no collision energy loss), perfectly elastic spring, infinite friction, leg angle can be commanded instantaneously (the only control input) → energy is conserved throughout, so stabilization is only possible on the constant-energy manifold.
- **Apex map**: Taking the apex ($\dot y=0$) as the section, energy conservation reduces the Poincaré map to two or even one dimension $\bx_P[n+1]=P(\bx_P[n],u[n])$ (no analytical expression, evaluated by numerical simulation).
- **Discrete LQR / deadbeat control**: Numerically difference at the fixed point to obtain $A,B$, and discrete LQR converges asymptotically; deadbeat requires exact arrival in one step (solving a nonlinear root-finding equation); Harwood's blind open-loop deadbeat (sweeping the touchdown angle according to a time schedule) echoes the passive mechanical stiffness of cockroaches.
- **Gait symmetry**: The steady-state touchdown angle $\theta^*_{\rm td}$ makes compression and rebound in the stance phase mirror-symmetric (i.e., the fixed point of the map).
- **Transverse coordinates**: Phase $\tau(\bx)=\arg\min\|\bx-\bx^*(\tau')\|$ + transverse state; transverse linearization yields an LPV system, and the periodic Riccati equation gives $K(\tau)$; "find the nearest point, then apply normal feedback" is wrong in time-varying LQR but right in transverse LQR. Validated by compass gait experiments.
- Contact modeling: Contact forces $\sum J_i^T\lambda_i$ in the floating-base manipulator equations, impulse-momentum collisions, friction cones (second-order cone / polyhedral approximation); contact-implicit optimization uses the complementarity constraints $\phi\ge0,\lambda\ge0,\phi\lambda=0$.

## Related Items
- Entities: [[Russ Tedrake]] · [[Drake]]
- Concepts: [[Hybrid Dynamical Systems]] · [[Contact Mechanics]] · [[Limit Cycle]] · [[Linear Quadratic Regulator (LQR)]] · [[Poincaré Map]]

## Related sources
- Previous lecture: [[UR L14 - Trajectory Optimization for Hybrid Systems]] · Next lecture: [[UR L16 - Humanoid Robots and ZMP]]
- Cross-course: [[RM L09 - Contact Simulation and Spatial Forces]] (contact force / spatial force modeling)

> For details, see the original: `source_path`.
