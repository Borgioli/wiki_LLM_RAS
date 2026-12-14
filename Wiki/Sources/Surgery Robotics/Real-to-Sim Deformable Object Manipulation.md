---
type: source
aliases:
  - Real-to-Sim DOM Source Card
domains: [Surgery Robotics]
source_path: "[[Notes_Real-to-Sim Deformable Object Manipulation- Optimizing Physics Models with Residual Mappings for Robotic Surgery]]"
authors: Xiao Liang, Fei Liu, Yutong Zhang, Yuelei Li, Shan Lin, Michael Yip
venue: arXiv (extension of IEEE T-Mech / RA-L line)
date: 2024-05-29
tags: []
updated: 2026-06-04
---
## TL;DR

A physics simulation calibration framework based on "residual mapping + online stiffness optimization", rather than an end-to-end learned world model. It embeds a differentiable residual mapping module in the PBD (Position-Based Dynamics) simulation loop, uses point cloud observations at each step to estimate the sim-to-real discrepancy, and updates the non-uniform local stiffness k online via gradient descent, handling both thin-shell and volumetric tissue geometries. On 4 dVRK trajectories it reduces the Chamfer distance from about 2.5 mm to about 1.3 mm, and it serves as the "physics engine calibration layer" in the PLWM stack.

## Key Contributions / Claims

- First to update both state (residual) and parameters (stiffness) online, handling thin-shell + volumetric tissue in a unified way
- Spatially varying local stiffness k_i, capable of modeling tissue heterogeneity
- Validated on a real dVRK + chicken skin/chicken breast, reducing deformation prediction error by 30–50% compared with a pure PBD baseline

## Involves

- Entities: [[UC San Diego]] · [[Michael Yip]] · [[dVRK]]
- Concepts: [[Position-Based Dynamics (PBD)]] · [[Real-to-Sim Transfer]] · [[Deformable Tissue Dynamics]] · [[Online Optimization]] · [[Residual Learning]]

## Related sources

- [[G-DOOM - Learning Latent Graph Dynamics]] · [[RopeDreamer]] · [[Notes - Predictive Latent World Models]]
- [[PhysCoRe - Physics-Corrected Residual World Models|PhysCoRe]]: an everyday-object version of the same approach (MPM + feed-forward material inference + grid velocity residual), replacing this paper's online stiffness optimization with feed-forward inference

> See the original text for details.
