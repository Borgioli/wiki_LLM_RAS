---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.8210-Underactuated Robotics/lecture_17_miqp_claude]]"
authors: Russ Tedrake
venue: MIT 6.8210 Underactuated Robotics (Spring 2024)
date: 2024
tags: [course, robotics, control]
updated: 2026-06-08
---
## TL;DR
Planning tasks such as obstacle avoidance inherently mix **discrete decisions** (go left or right around an obstacle) with **continuous optimization** (the optimal trajectory satisfying the dynamics). This lecture starts from the most naive big-M formulation, moves through the shortest-path LP as the canonical example of a "tight relaxation", and builds up to the **Graph of Convex Sets (GCS)** framework from Tedrake's group, which writes combinatorial planning problems as convex programs with extremely tight relaxations that can be solved to global optimality.

## Key contributions / claims
- **Obstacle-avoidance constraints are nonconvex**: trajectory points must lie outside the obstacles (e.g., $\|x\|_1\ge 1$), nonlinear solvers such as SNOPT get trapped in local minima, and the solution depends strongly on the initial guess; $n$ obstacles bring a $2^n$ combinatorial explosion.
- **Big-M formulation**: binary variables $b$ and a sufficiently large constant $M$ encode the disjunctive constraint $C_k^Tx\ge d_k-(1-b_k)M$ as an MICP; it resolves local minima, but the number of integer variables grows linearly with the number of trajectory points (spurious combinatorial complexity) and the quality of the convex relaxation is poor.
- **Convex relaxation = lower bound**: relaxing $b\in\{0,1\}$ to $b\in[0,1]$ gives a convex problem whose optimal cost can only decrease or stay the same; if the relaxed solution happens to be integral, the relaxation is "tight" and convex optimization solves the combinatorial problem directly.
- **Branch-and-bound**: upper bounds / lower bounds / pruning; efficiency depends on the tightness of the relaxation, and tight relaxation → more pruning → a search tree far smaller than $2^m$.
- **The shortest-path LP is the canonical tight relaxation**: the flow conservation constraints form an integral polytope (totally unimodular matrix), so LP vertex solutions are naturally integral; this is the inspiration for GCS (which originated from a rhetorical question by Parrilo).
- **GCS = shortest-path LP + convex sets at nodes + convex costs**: the perspective function is used to convexify the bilinear objective; the relaxation is extremely tight for many planning problems, and often a single LP/SOCP solve plus rounding yields the global optimum. In gait planning, the big-M relaxation reaches only about 7% of the optimum, while GCS reaches about 80%.
- **Applications**: the Bezier convex hull property guarantees collision-free smooth trajectories; piecewise affine systems, quadrotor minimum-snap obstacle avoidance, bipedal footstep planning, and push recovery are all unified within GCS.

## Related
- Entities: [[Russ Tedrake]] · [[MIT]] · [[Drake]]
- Concepts: [[Mixed-Integer Convex Programming]] · [[Trajectory Optimization]] · [[Sampling-Based Motion Planning]] · [[Semidefinite Programming (SDP)]] · [[Zero-Moment Point (ZMP)]] · [[Hybrid Dynamical Systems]]

## Related sources
- Previous lecture: [[UR L16 - Humanoid Robots and ZMP]] (its footstep step is exactly what GCS improves on in this lecture)
- Next lecture: [[UR L18 - Sampling-Based Planning]] (another class of strategies for handling nonconvex planning, complementary to GCS)

> For details, see the original: `source_path`.
