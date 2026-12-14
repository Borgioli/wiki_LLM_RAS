---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.4210-Robotic Manipulation/lecture_06_grasp_selection_claude]]"
authors: Russ Tedrake
venue: MIT 6.4210 Robotic Manipulation (Fall 2023)
date: 2023
tags: [course, robotics, manipulation, grasping]
updated: 2026-06-08
---

## TL;DR

Grasping in clutter (bin picking): facing **unknown objects in unknown poses**, select a good grasp from the point cloud alone. Distill the core insights from the classical grasp analysis of the 1980s/90s (form closure/force closure, spatial force wrench, friction cone, Minkowski sum), then generalize them into an **antipodal grasp heuristic** for unknown objects -- candidates can be found as long as point cloud normals can be estimated.

## Key Contributions / Claims

- **Form closure vs. force closure**: form closure (caging by pure geometry, the strongest but hard to achieve with two fingers); [[Force Control|force closure]] is more practical -- once Coulomb friction is accounted for, any external wrench can be resisted by the contact forces.
- **Contact mechanics**: static equilibrium $\tau_g(q)=-\sum_i J_i^T F^{c_i}$; spatial force/wrench $F=[\tau;f]\in\mathbb{R}^6$, shifting the point of application $\tau^{B_q}=\tau^{B_p}+{}^{B_q}p^{B_p}\times f$ (the force is unchanged, the torque varies with the moment arm).
- **Coulomb friction cone** $\sqrt{f_x^2+f_y^2}\le\mu f_z$ → six-dimensional **contact wrench cone**; the cone can be moved to the center of mass by a matrix transformation (which is how contact point locations affect grasp quality).
- **Minkowski sum**: force closure criterion for $n$ contacts $\mathcal{K}_{total}=\bigoplus_i\mathcal{K}_i=\mathbb{R}^6$; grasp quality metric = radius of the largest inscribed ball within the convex hull.
- **Antipodal grasp heuristic**: the normals at the two contact points are antipodal and collinear $\hat n_1\approx-\hat n_2,\,\frac{p_2-p_1}{\|\cdot\|}\parallel\hat n_1,\,\|p_2-p_1\|\le w_{gripper}$, turning model-based grasping into data-driven grasping (ten Pas 2017, Dex-Net 2.0, GraspNet).
- **Least-squares normal estimation**: take the eigenvector of the smallest eigenvalue of the $K$-nearest-neighbor covariance $W=\sum(p^i-p^*)(p^i-p^*)^T$; the eigenvalues also give curvature (largest eigenvalue = direction of minimum curvature). The order of point cloud preprocessing is critical: cropping → normal estimation (must be done on each camera's separate point cloud so that normals are flipped correctly) → merging → voxel downsampling.
- Candidate grasp sampling + scoring (antipodal term $-\sum(n^i_{G_x})^2$ + preference for top-down grasps + hard collision constraints); at the task level, an FSM / behavior tree drives continuous emptying of the bin.

## Related Topics

- Entities: [[Russ Tedrake]] · [[Drake]] · [[Ken Goldberg]]
- Concepts: [[Grasp Synthesis]] · [[Contact Mechanics]] · [[Pick and Place]] · [[Point Cloud]] · [[Robot Manipulation]]

## Related sources

- Previous lecture: [[RM L05 - Inverse Kinematics as Optimization]] · Next lecture: [[RM L07 - Geometric Perception and Depth Sensing]]
- Same topic: [[RM L09 - Contact Simulation and Spatial Forces]] (contact mechanics/wrench simulation)

> For details, see the original: `source_path`.
