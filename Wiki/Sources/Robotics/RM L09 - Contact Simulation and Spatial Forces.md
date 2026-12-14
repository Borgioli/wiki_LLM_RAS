---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.4210-Robotic Manipulation/lecture_09_contact_sim_claude]]"
authors: Russ Tedrake
venue: MIT 6.4210 Robotic Manipulation (Fall 2023)
date: 2023
tags: [course, robotics, manipulation]
updated: 2026-06-08
---
## TL;DR
The opening lecture of the "manipulation in clutter" stage, covering the physics behind contact simulation. It generalizes three-dimensional forces to six-dimensional **spatial forces (spatial force / wrench)**, presents the three rules of spatial algebra and the Coulomb friction cone, and explains why the point contact model blows up under deep penetration and how Hydroelastic Contact solves this smoothly by integrating a pressure field. Only by understanding these can simulated objects stack stably without "falling through the floor / escaping / being blasted away."

## Key Contributions / Claims
- **3D force → 6D wrench**: $F=[\tau; f]$, structurally symmetric with spatial velocity; the moment is the aggregate of the lever arms of translational forces about a reference point, and the notational convention (point of application + expressed-in frame) must be stated explicitly.
- **Spatial force of gravity**: expressed at the center of mass as $[0,0,0,0,0,-mg]$, with zero moment part.
- **Three rules of spatial algebra**: addition (same point, same frame), changing the point ($\tau$ gains $r\times f$), changing the frame (rotation matrix acts on both parts); static equilibrium $\sum F=0$ is solved for the distribution of normal forces.
- **Contact frame**: positive $z$ aligned with the contact normal, normal force $f_{C_z}\ge0$ (push only, no pull); the normal is defined by the signed distance function gradient $\hat n=\nabla\phi$, and $\phi>0\Rightarrow f=0$ (no contact at a distance).
- **Coulomb friction cone** (ice cream cone): $\|f_{xy}\|\le\mu f_z$; sticking mode takes the minimum-norm equilibrium force, sliding mode takes the maximum-dissipation force.
- **Limitations of point contact**: under deep penetration the deepest point/normal jumps discontinuously → abrupt force changes → the simulation blows up; the four-legged table reveals the **underdetermination** of contact forces (statically indeterminate), and the simulator implicitly takes the minimum-norm solution.
- **Hydroelastic Contact**: integrating the pressure field over the overlap region yields a continuous, smooth wrench; in Drake, red arrows = hydroelastic contact, green arrows = point contact; the YCB dataset + "drop from the sky" initialization generate cluttered scenes.

## Mentions
- Entities: [[Russ Tedrake]] · [[Drake]] · [[Toyota Research Institute]]
- Concepts: [[Contact Mechanics]] · [[Rigid Body Transforms]] · [[Robot Manipulation]]

## Related sources
- Previous lecture [[RM L08 - Point Cloud Registration and ICP]] · Next lecture [[RM L10 - Clutter Clearing and Task Planning]]
- Contact and friction cones are related across courses: [[UR L15 - Contact and the SLIP Model]]; wrench/[[Manipulator Equations|manipulator equations]] → [[RM L15 - Arm Control and Inverse Dynamics]] · [[UR L01 - Underactuation and Manipulator Equations]]

> For details see the original: `source_path`.
