---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.4210-Robotic Manipulation/lecture_11_motplan_opt_claude]]"
authors: Russ Tedrake
venue: MIT 6.4210 Robotic Manipulation (Fall 2023)
date: 2023
tags: [course, robotics, manipulation]
updated: 2026-06-08
---
## TL;DR
Part 1 of the motion planning series: optimization-based methods. The main thread is "once you understand how to write IK as constrained optimization, you have mastered trajectory optimization". Starting from constraint-rich IK, it visualizes the nonconvex geometry of collision constraints in configuration space, treats motion planning as joint IK solving over multiple frames, uses the B-spline convex hull property to obtain guarantees over the entire time horizon, and confronts the local minima problem (homotopy classes, good initial guesses). It closes by introducing IRIS + GCS and TOPP.

## Key Contributions / Claims
- **IK = constrained optimization**: $\min\|q-q_0\|^2$ s.t. $X^G=f_{kin}(q)$ + rich constraints (collision avoidance, joint limits, gaze, center of mass); the design philosophy is "keep the objective function simple, and write the real requirements as constraints rather than penalty terms".
- **Minimum-distance collision constraint**: $\min_{pairs}d(q)\ge d_{thr}$; the collision-free region in configuration space is highly nonconvex and multiply connected (Marching Cubes visualizations of the double pendulum and the planar iiwa).
- **Motion planning = multi-frame IK**: find a sequence of ordered points that satisfy the constraints, adding a difference-based smoothness penalty $\sum\|q_{n+1}-q_n\|^2$ and constraints over the entire time horizon.
- **B-spline convex hull property**: control points satisfy a convex constraint → the whole curve satisfies it for all $t$ (joint limits/velocity/acceleration); however, collision constraints are nonconvex and can only be checked at sample points.
- **Local minima**: going around the left and going around the right are different homotopy classes, separated by a collision barrier; two-stage solving (first a collision-free initialization, then adding constraints) is an effective strategy, as shown in the shelf-picking demo.
- **IRIS** (iterative region inflation via semidefinite programming) decomposes collision-free space into convex polytopes; **GCS** fuses path topology selection + continuous trajectories into an MICP with a tight convex relaxation, achieving global optimality.
- **TOPP**: the change of variables $b(s)=\dot s^2$ linearizes the velocity/acceleration/torque constraints, turning time-optimal path parameterization into convex optimization.

## Involves
- Entities: [[Russ Tedrake]] · [[Drake]]
- Concepts: [[Trajectory Optimization]] · [[Inverse Kinematics]] · [[Differential Inverse Kinematics]] · [[Mixed-Integer Convex Programming]] · [[Semidefinite Programming (SDP)]]

## Related sources
- Previous lecture [[RM L10 - Clutter Clearing and Task Planning]] · Next lecture [[RM L12 - Motion Planning (Sampling-Based)]]
- Cross-course links on trajectory optimization: [[UR L10 - Trajectory Optimization and Direct Transcription]] · [[UR L17 - Mixed-Integer Programming and Obstacle Avoidance]]

> For details, see the original text: `source_path`.
