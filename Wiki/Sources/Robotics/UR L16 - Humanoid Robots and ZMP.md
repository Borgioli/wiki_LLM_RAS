---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.8210-Underactuated Robotics/lecture_16_humanoid_claude]]"
authors: Russ Tedrake
venue: MIT 6.8210 Underactuated Robotics (Spring 2024)
date: 2024
tags: [course, robotics, control]
updated: 2026-06-08
---
## TL;DR
Moving from simple walkers to high-degree-of-freedom humanoid robots. The counterintuitive core argument: with more degrees of freedom, the problem actually becomes **easier** at the level of abstraction, because foot placement can be planned hierarchically, approximately independently of center-of-mass motion. A thought experiment about a "spacecraft with thrusters" leads to centroidal dynamics, which lands on the three-step ZMP (Zero-Moment Point) planning pipeline (the industry standard from ASIMO to DRC-Atlas).

## Key Contributions / Claims
- **From simple walkers to humanoids**: rimless wheel→compass gait→kneed walker→humanoid; the tools (hybrid dynamics / limit cycles / hybrid LQR) stay the same but the scale grows dramatically; high degrees of freedom decouple foot placement from joint angles, and this is the abstraction that made things work in the ASIMO era.
- **Spacecraft thought experiment**: rigid body + thrusters, with forces parameterized in the world frame → the translational equations are affine and amenable to linear MPC; thrusters fire only in specific regions (feet produce force only on the ground) → **a mix of discrete decisions (where to fire / step) + continuous decisions (thrust magnitude)**.
- **Massless legs**: feet = movable thrusters, and the centroidal dynamics are the same as the spacecraft's; unilateral constraints on ground contact forces + friction cones → the CoP (center of pressure) must lie within the **support polygon** (the convex hull of the contact points).
- **Centroidal dynamics are exact**: with the centroidal momentum matrix $\mathbf A(\bq)$, $\dot L=\mathbf A\ddot\bq+\dot{\mathbf A}\dot\bq=\sum F$ is not an approximation.
- **ZMP**: on flat ground ZMP = CoP; when $\ddot z=\ddot\theta=0$, the ZMP equation $\ddot x=g(x-x_{cp})/(z-z_{cp})$ is affine and amenable to linear MPC/LQR; it is **non-minimum phase** (to move forward, first move the CoP backward).
- **Three-step ZMP planning pipeline**: footstep planning (DRC used **mixed-integer convex optimization** to choose stepping stones) → CoM trajectory (obtained by analytically integrating from the CoP, `ZmpPlanner`) → inverse kinematics + whole-body control QP.
- Two independent reasons for the bent-knee gait: it avoids kinematic singularities, and it maintains a constant height so that the linearization holds + the footfall impulse tends to zero. Centroidal dynamics goes beyond ZMP; RL has succeeded on quadrupeds (light feet / point contacts / small sim-to-real gap), but this is still hard to reproduce on humanoids.

## Related Topics
- Entities: [[Russ Tedrake]] · [[Drake]] · [[MIT]]
- Concepts: [[Locomotion]] · [[Zero-Moment Point (ZMP)]] · [[Mixed-Integer Convex Programming]] · [[Reinforcement Learning]] · [[Hybrid Dynamical Systems]]
- [[Whole-Body Control (WBC)]]

## Related sources
- Previous lecture: [[UR L15 - Contact and the SLIP Model]] · Next lecture: [[UR L17 - Mixed-Integer Programming and Obstacle Avoidance]]
- Related: [[UR L14 - Trajectory Optimization for Hybrid Systems]] · [[RM L09 - Contact Simulation and Spatial Forces]]

> For details, see the original: `source_path`.
