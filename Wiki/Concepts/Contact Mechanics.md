---
type: concept
aliases: [Contact Dynamics, Coulomb Friction, Friction Cone]
domains: [Robotics]
tags: [concept, manipulation, contact, simulation]
updated: 2026-08-03
sources: 8
---
**Contact Mechanics** studies the modeling, constraints, and simulation of contact forces between rigid bodies, and is the physical foundation of grasping, force control, and manipulation simulation. Its core objects are the 6-dimensional **spatial force (wrench)** $F=[\tau;f]$ and contact forces constrained by the **Coulomb friction cone**; the goal is to answer "which objects are in contact, how much force should be applied at the contact points, and how do the forces make the objects move".

## Why It Matters
- **Contact frame convention**: the positive $z$ axis lies along the contact normal (subgradient $\hat n=\nabla\phi$), and the normal force is nonnegative $f_{C_z}\ge0$ (it can only push, not pull); there is no contact at a distance, $\phi>0\Rightarrow f=0$.
- **The Coulomb friction cone** $\sqrt{f_{C_x}^2+f_{C_y}^2}\le\mu f_{C_z}$ is an "ice cream cone": the harder you press, the larger the tangential force that can be resisted. There are two modes: sticking (take the minimum-norm balancing force) and sliding (take the force on the cone surface in the direction of maximum dissipation).
- **Static equilibrium** $\tau_g(q)=-\sum_i J_i^T(q)F^{c_i}$ is the basis of grasp analysis and force control for box flipping.
- **Indeterminacy (the four-legged table paradox)**: rigid-body frictional mechanics has fewer constraints than unknowns, so contact forces are not unique; simulators implicitly choose the minimum-norm solution, but it may switch discontinuously under tiny changes in the contact points (the Painlevé paradox reveals that the rigid-body assumption itself is inconsistent).


## Prerequisites

- [[Manipulator Equations]] → (this concept)

A single prerequisite, and a necessary one: the static equilibrium equation on this page, $\tau_g(q) = -\sum_i J_i^T(q)F^{c_i}$, is written within the framework of the manipulator equations: contact forces are mapped back to joint torques through the Jacobian transpose. Without that notation, the friction cone and the wrench are just geometric figures that cannot be connected to the question of what forces the robot can apply.

## Variants / Lineage
- **Point contact model**: under deep penetration, the deepest point/normal **jumps**, causing the simulation to "explode"; the engineering fix is to pre-embed small spheres at the corners.
- **Hydroelastic Contact**: a continuous resultant wrench is obtained by surface integration over the pressure field in the overlap region, eliminating the jumps at the root (Drake's red arrows vs. the green arrows of point contact).
- Polyhedral approximation of the friction cone → linear complementarity problem (LCP, Lemke / Stewart-Trinkle time stepping).
- **Hybrid systems perspective**: discrete switching between contact modes makes manipulation inherently a [[Hybrid Dynamical Systems]] problem.

## vs.
- Relationship to [[Grasp Synthesis]]: grasp synthesis is the application of contact mechanics (friction cones, wrench cones) to static stability criteria; [[Force Control]], by contrast, uses the friction cone for dynamic, active force regulation.

## Related
- [[Grasp Synthesis]]
- [[Force Control]]
- [[Hybrid Dynamical Systems]]
- [[Manipulator Equations]]
- [[Tactile Sensing]] — the sensing side of contact forces (physical modeling ↔ perception)
- [[Contact-Implicit Trajectory Optimization (CITO)]]
- [[ManiSkill]]
- [[Whole-Body Control (WBC)]]
- [[Compliance]]

## Appears in
- [[RM L09 - Contact Simulation and Spatial Forces]]
- [[RM L06 - Grasp Selection and Force Closure]]
- [[RM L14 - Force Control]]
- [[UR L15 - Contact and the SLIP Model]]
- [[RM L23 - Soft Robotics and Tactile Sensing]]

## Next

- [[Force Control]]: the direct use of the friction cone: write it into a QP as a constraint, with contact forces as the control variables.
- [[Compliance]]: moving from "how contact happens" (modeling) to "how to deal with it" (design and control).
- [[Hybrid Dynamical Systems]]: discrete switching between contact modes makes manipulation inherently a hybrid system; the four-legged table paradox and the Painlevé paradox both suggest that the rigid-body assumption itself is inconsistent.
