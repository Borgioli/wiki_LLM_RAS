---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.4210-Robotic Manipulation/lecture_12_motplan_sampling_claude]]"
authors: Russ Tedrake
venue: MIT 6.4210 Robotic Manipulation (Fall 2023)
date: 2023
tags: [course, robotics, manipulation]
updated: 2026-06-08
---
## TL;DR
Second part of the motion planning series: sampling-based methods (RRT, PRM, RRT*) and GCS, their fusion with optimization. Sampling methods tackle the nonconvex, high-dimensional nature of configuration space with probabilistic completeness, compensating for trajectory optimization's tendency to get stuck in local minima; GCS solves for the discrete path topology and the continuous trajectory simultaneously, combining the strengths of both.

## Key Contributions / Claims
- **Configuration space is nonconvex + high-dimensional**: even a two-link arm already yields an "hourglass shape", and seven degrees of freedom are hard to visualize; in high dimensions gridding blows up exponentially, making sampling the only viable means of exploration.
- **RRT**: a four-line core; fast exploration comes from an implicit **Voronoi bias** -- the probability that a uniform sample falls in a node's Voronoi region is proportional to its volume, so large frontier regions are expanded first.
- **Probabilistic completeness**: when a feasible path of positive measure exists, it is found with probability 1 as the number of samples tends to infinity; narrow passages (Bug Trap) require many samples.
- **RRT-Connect**: bidirectional tree expansion, where the forward tree only needs to meet any node of the backward tree; goal bias $p\approx0.1$.
- **PRM**: for multi-query settings, build the roadmap offline + run Dijkstra/A* shortest path online; KD-tree for nearest neighbors.
- **RRT***: choose the best parent among near neighbors + rewire, asymptotically optimal; radius $r_n=\gamma(\log n/n)^{1/d}$.
- **Post-processing**: shortcutting, polishing with trajectory optimization (the "RRT dance" problem); GCS = IRIS convex regions + Bezier convex hulls + joint discrete-continuous optimization, with an extremely tight convex relaxation.
- **Tedrake's position**: collision-free planning may be the wrong problem formulation; humans allow incidental contact and recover gracefully.

## Involves
- Entities: [[Russ Tedrake]] · [[Drake]]
- Concepts: [[Sampling-Based Motion Planning]] · [[Trajectory Optimization]] · [[Mixed-Integer Convex Programming]] · [[A* Search]] · [[Semidefinite Programming (SDP)]]

## Related sources
- Previous lecture [[RM L11 - Motion Planning (Optimization-Based)]] · Next lecture [[RM L13 - Mobile Manipulation]]
- Related sampling-based planning across courses: [[UR L18 - Sampling-Based Planning]]

> For details see the original: `source_path`.
