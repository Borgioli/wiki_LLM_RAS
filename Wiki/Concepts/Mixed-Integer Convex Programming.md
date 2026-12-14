---
type: concept
aliases:
  - MICP
  - Mixed-Integer Programming
  - MIP
  - MIQP
domains: [Robotics]
tags: [concept, optimization, planning, control]
updated: 2026-06-08
sources: 5
---

**Mixed-Integer Convex Programming (MICP)** introduces **discrete integer variables** on top of convex optimization (LP/QP/SDP) to encode "either-or" combinatorial decisions, typically passing left or right of an obstacle, turning a contact mode on or off, or choosing which convex region to place a foothold in. The integer variables make the feasible set nonconvex, so **branch-and-bound** is needed to find the global solution.

## Why It Matters

- **The fundamental difficulty of obstacle avoidance**: obstacles cut the configuration space into nonconvex "free convex pieces", and "which side to pass on" is a discrete choice; the big-M formulation expresses disjunctive constraints as linear integer constraints (see [[UR L17 - Mixed-Integer Programming and Obstacle Avoidance]]).
- **Contact and gait planning**: the contact mode sequence of legs/feet is discrete, and continuous dynamics + discrete modes = mixed-integer (see [[Hybrid Dynamical Systems]], [[UR L16 - Humanoid Robots and ZMP]]).
- **The quality of the convex relaxation determines efficiency**: the tighter the relaxation (e.g. shortest-path LP, GCS graphs of convex sets), the faster branch-and-bound runs; MICP solvers (Gurobi / Mosek) are built on this.

## vs.

- Versus [[Trajectory Optimization]]: continuous trajectory optimization finds a local optimum; MICP gives the (expensive) global optimum when discrete decisions are added.
- Versus [[Sampling-Based Motion Planning]]: sampling-based methods are probabilistically complete but not optimal; MICP is provably optimal under a convex decomposition, but is limited by the dimension/number of integers.

## Related

- [[Trajectory Optimization]] — MICP is its extension to include discrete decisions
- [[Hybrid Dynamical Systems]] — source of the discrete modes
- [[Semidefinite Programming (SDP)]] — convex relaxation layer
- [[Contact-Implicit Trajectory Optimization (CITO)]]

## Appears in

- [[UR L17 - Mixed-Integer Programming and Obstacle Avoidance]]
- [[UR L16 - Humanoid Robots and ZMP]]
- [[RM L11 - Motion Planning (Optimization-Based)]]
- [[RM L12 - Motion Planning (Sampling-Based)]]
- [[UR L14 - Trajectory Optimization for Hybrid Systems]]
