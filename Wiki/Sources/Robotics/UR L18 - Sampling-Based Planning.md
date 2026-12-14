---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.8210-Underactuated Robotics/lecture_18_sampling_planning_claude]]"
authors: Russ Tedrake
venue: MIT 6.8210 Underactuated Robotics (Spring 2024)
date: 2024
tags: [course, robotics, control]
updated: 2026-06-08
---
## TL;DR
This lecture deals with planning methods that "avoid the curse of dimensionality, sidestep local minima, and still come with completeness guarantees": sampling-based motion planning. It starts from A* incremental search, goes through PRM and RRT/RRT*, and then generalizes them to kinodynamic systems with dynamics constraints, revealing the fundamental failure of the Euclidean distance metric in state space, as well as the line of improvements that use cost-to-go (LQR / Frazzoli) as the metric.

## Key Contributions / Claims
- **Two flaws of fixed discretization**: the curse of dimensionality of a $10^n$ grid, plus a **lack of completeness** (if a narrow passage is not sampled, it is falsely reported that no solution exists); the local minima of trajectory optimization make it likewise incomplete.
- **A\* = complete + optimal**: it expands the graph incrementally using an admissible heuristic $\tilde h(v)\le h(v)$ (e.g., straight-line distance); the more accurate the heuristic, the fewer nodes are expanded; it is the first method in the planning toolbox that is both complete and optimal.
- **PRM**: builds a graph by random sampling of configuration space and then runs A*; probabilistically complete, and PRM* is asymptotically optimal; but it requires a precomputed roadmap, and in dynamical systems straight-line connections are infeasible, edges must be directed, and the Euclidean metric fails.
- **RRT** (Kuffner & LaValle 2002): grows a tree incrementally from the start; the **Voronoi bias** produces a fractal expansion that "explores broadly first, then fills in deeply"; probabilistically complete (but this is a very weak property), and RRT* becomes asymptotically optimal once rewiring is added.
- **The difficulty of kinodynamic RRT**: Euclidean distance is an extremely poor measure of reachability (an inverted pendulum must first build up momentum), which leads to extremely dense trees, a failing Voronoi bias, and very low efficiency.
- **Three-step improvement framework**: improve the sampling distribution (goal bias / frontier of the reachable set), improve the distance metric (LQR cost matrix / Frazzoli unconstrained cost-to-go), and improve the extension step (trajectory optimization + relaxed initial conditions); the main thread is "driving sampling with some approximation of cost-to-go".
- **GCS + IRIS**: use sample points as seeds and inflate convex polytopes with IRIS, select the seeds via the maximum cliques of the visibility graph, and obtain a convex cover of configuration space: another path for embedding dynamics into sampling-based planning.

## Involves
- Entities: [[Russ Tedrake]] · [[MIT]] · [[Drake]]
- Concepts: [[Sampling-Based Motion Planning]] · [[A* Search]] · [[Linear Quadratic Regulator (LQR)]] · [[Trajectory Optimization]] · [[Dynamic Programming]]

## Related sources
- Previous lecture: [[UR L17 - Mixed-Integer Programming and Obstacle Avoidance]] (GCS / IRIS appear again in this lecture)
- Next lecture: [[UR L19 - Stochastic Dynamics]]
- Cross-course: [[RM L12 - Motion Planning (Sampling-Based)]] (the same sampling-based planning topic from the perspective of the manipulation course)

> For details, see the original: `source_path`.
