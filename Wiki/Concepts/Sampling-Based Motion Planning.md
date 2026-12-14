---
type: concept
aliases: [Sampling-Based Planning, RRT, PRM]
domains: [Robotics]
tags: [concept, manipulation, control, planning]
updated: 2026-06-08
sources: 4
---
**Sampling-Based Motion Planning** is a motion planning paradigm that, in high-dimensional configuration/state spaces, replaces grid discretization with random sampling and incrementally builds a search structure to find a collision-free feasible path. Its representative methods are **RRT** (Rapidly-exploring Random Tree) and **PRM** (Probabilistic Roadmap). It avoids both the curse of dimensionality of grid discretization and the local minima of trajectory optimization, in exchange for probabilistic completeness/optimality guarantees.

## Why It Matters
- Trajectory optimization "breaks the curse of dimensionality but has local minima", while fixed discretization is "complete but blows up exponentially" — sampling-based planning uses randomness to mitigate both at once, and remains practical for 7- to 30-dimensional configuration spaces (dual-arm, humanoid).
- The efficiency of **RRT** comes from an implicit **Voronoi bias**: the probability that a uniform sample falls in a node's Voronoi region is proportional to that region's volume, so the tree automatically "explores breadth first, then fills in depth"; goal biasing (sampling the goal about 10% of the time) introduces A*-style goal direction.
- **Probabilistic completeness**: if a feasible path of positive measure exists, it is found with probability 1 as the number of samples tends to infinity — but this is a "fairly weak" property (a random guesser also satisfies it), and practical efficiency is what really matters.
- **RRT\*/PRM\***: achieve **asymptotic optimality** through nearest-neighbor rewiring (radius $r(n)=\gamma(\log n/n)^{1/d}$), remedying the suboptimality caused by the frozen tree structure of standard RRT ("RRT dance").

## Variants / Lineage
- **RRT-Connect**: builds trees bidirectionally to speed up connection, with no need to hit a "needle-point goal".
- **A\***: complete and optimal incremental search on discrete graphs, requiring an admissible heuristic (a lower bound on the cost-to-go); it underlies the online query of PRM.
- **Kinodynamic RRT**: the extend operation instead applies control inputs; however, Euclidean distance fails as a measure of reachability → use the **LQR cost** or a cost-to-go function as the metric (LQR-RRT*, Frazzoli's method).
- **GCS + IRIS**: inflates sample points into convex regions, unifying discrete path selection and continuous trajectory optimization into a mixed-integer convex program (that can almost always be solved via convex relaxation).

## vs.
- Difference from [[Trajectory Optimization]]: the latter examines only a single trajectory, handles continuous constraints well but easily gets trapped in local minima; sampling-based planning has strong global search but natively handles only piecewise-linear paths and requires post-processing (shortcutting / polishing with trajectory optimization).

## Related
- [[Trajectory Optimization]]
- [[Inverse Kinematics]]
- [[Robot Manipulation]]
- [[Dynamic Programming]]
- [[A* Search]]

## Appears in
- [[RM L12 - Motion Planning (Sampling-Based)]]
- [[UR L18 - Sampling-Based Planning]]
- [[RM L13 - Mobile Manipulation]]
- [[UR L17 - Mixed-Integer Programming and Obstacle Avoidance]]
