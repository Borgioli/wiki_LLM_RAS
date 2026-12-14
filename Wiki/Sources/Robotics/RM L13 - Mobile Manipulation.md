---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.4210-Robotic Manipulation/lecture_13_mobile_claude]]"
authors: Russ Tedrake
venue: MIT 6.4210 Robotic Manipulation (Fall 2023)
date: 2023
tags: [course, robotics, manipulation]
updated: 2026-06-08
---
## TL;DR
Moving from a fixed base to mobile manipulation. Mobility greatly expands the reachable workspace ("move the base, and many problems solve themselves"), but brings three major perception challenges (partial view, unknown environment, and estimating the robot's own state), as well as planning challenges such as nonholonomic constraints and coordinate singularities. The environment is represented with OctoMap, and by modeling the floating base as prismatic joints at the root, all the planning algorithms can be reused.

## Key Contributions / Claims
- **Platform lineage**: PR2, Stretch, Spot with Arm, TRI/HSR/Eve, etc.; the market is still lacking in options.
- **Three changes in perception**: partial view (relying on onboard sensors) → machine-learned shape completion + active perception; unknown environment → model-free representations; unknown camera pose → **SLAM** (Bayesian filtering that fuses IMU/odometry/camera, with a trend toward vision-only VIO/monocular depth/NeRF).
- **Environment representation**: voxel grids are updated directly from sensors, and sphere-voxel collision detection is extremely fast; **Octree/OctoMap** provides a multi-resolution hierarchy with log-odds updates $l_t=l_{t-1}+\log\frac{p}{1-p}-l_0$, solving the memory explosion problem.
- **Floating base**: add $x/y/z$ prismatic joints at the root, going from 7→10 DOF; IK, trajectory optimization, and sampling-based planning require no changes.
- **Holonomic vs. nonholonomic constraints**: omnidirectional wheels (mecanum/omni) are equivalent to a prismatic base; ordinary wheels are nonholonomic. The differential-drive/unicycle model is $\dot x=u_1\cos\theta,\dot y=u_1\sin\theta,\dot\theta=u_2$, with the no-lateral-slip constraint $\dot x\sin\theta-\dot y\cos\theta=0$.
- **Nonholonomic planning**: trajectory optimization includes the constraint as an equality; sampling-based methods connect states with steering functions (Dubins/Reeds-Shepp) and use minimum time as the distance metric.
- **Joint planning + coordinate singularities**: the base and arm are planned together in the joint configuration space; continuous rotational joints require special handling, otherwise they wind around by $2\pi$ (a lesson from falls at the DARPA DRC).

## Involves
- Entities: [[Russ Tedrake]] · [[Drake]] · [[Toyota Research Institute]]
- Concepts: [[Robot Manipulation]] · [[Trajectory Optimization]] · [[Sampling-Based Motion Planning]] · [[SLAM]] · [[Octree]]

## Related sources
- Previous lecture [[RM L12 - Motion Planning (Sampling-Based)]] · Next lecture [[RM L14 - Force Control]]
- Cross-course link on where force control lands (the feet of walking robots): [[UR L16 - Humanoid Robots and ZMP]]

> For details, see the original text: `source_path`.
