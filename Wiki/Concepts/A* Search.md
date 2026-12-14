---
type: concept
aliases: [A* Algorithm, A-star, Heuristic Search, A* Search]
domains: [Robotics]
tags: [concept, planning, search]
updated: 2026-08-03
sources: 2
---
**A\* Search** is an incremental heuristic search algorithm for finding the shortest path on a graph $G=(V,E)$. It orders the nodes awaiting expansion by $f(v)=g(v)+\tilde h(v)$, where $g$ is the cost already incurred and $\tilde h$ is a heuristic estimate of the cost to the goal; as long as $\tilde h$ is an **admissible heuristic (one that never overestimates the true cost-to-go)**, A* is guaranteed to find the optimal solution without having to traverse the entire graph.

## Why It Matters
- It uses a "cost-to-go estimate" to guide the search, bridging graph search and optimal control (e.g., the LQR cost-to-go).
- The classic admissible heuristic is the straight-line Euclidean distance in navigation: the actual constrained path can never be shorter than the straight line.
- Its incremental, dynamics-aware variants (LQR-RRT, etc.) extend this idea to motion planning for continuous dynamical systems.

## vs.

- **vs. Dijkstra**: A* is simply **Dijkstra with a heuristic added** (setting $\tilde h \equiv 0$ reduces it to Dijkstra). What the heuristic buys is a large reduction in the number of expanded nodes, at the price of having to guarantee **admissibility** (never overestimate): overestimating breaks the optimality guarantee. This is the only condition you need to remember.
- **vs. [[Sampling-Based Motion Planning]] (the RRT family)**: A* requires a **discrete graph**, so in a continuous high-dimensional configuration space one must discretize first, and the required discretization scales exponentially with dimension. Sampling-based methods give up optimality and completeness (retaining only probabilistic completeness) in exchange for scalability in dimension. This is exactly why robot arm planning takes the latter route.
- **vs. [[Dynamic Programming]]**: DP computes the optimal cost to the goal from **all** start states (a global value function), whereas A* solves only for **this one current** start and relies on the heuristic to prune most of the state space. This is the same trade-off as that of [[Trajectory Optimization]] relative to DP: giving up globality in exchange for scalability.
- **vs. [[Value Function]]**: ⚠️ an isomorphism worth pointing out: the heuristic $\tilde h$ is a **lower-bound estimate** of the cost-to-go, while the value function is its exact value. From this perspective, "learning a heuristic" and "learning a value function" are the same thing.

## Related
- [[Sampling-Based Motion Planning]]
- [[Russ Tedrake]]

## Appears in
- [[UR L18 - Sampling-Based Planning]]
- [[RM L12 - Motion Planning (Sampling-Based)]]
