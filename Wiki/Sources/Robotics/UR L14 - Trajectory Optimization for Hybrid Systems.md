---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.8210-Underactuated Robotics/lecture_14_hybrid_trajopt_claude]]"
authors: Russ Tedrake
venue: MIT 6.8210 Underactuated Robotics (Spring 2024)
date: 2024
tags: [course, robotics, control]
updated: 2026-06-08
---
## TL;DR
Treat walking from the computational perspective of trajectory optimization: turn "finding a limit cycle" into trajectory optimization with periodicity constraints, and formalize collision events as a **hybrid system triple** (modes / guards / reset maps), so that for a fixed mode sequence, multiple smooth trajectory segments can be stitched into one unified hybrid trajectory optimization problem.

## Key contributions / claims
- **Finding a limit cycle = optimization**: the region of attraction of passive walking is tiny ("finding a needle in a haystack"), and random simulation is ineffective; instead, use direct collocation to solve for a periodic solution: the periodicity constraint is $\bx[0]=\bx[N]$, **the time step $h$ must be a decision variable**, and adding $h_{\min}>0$ and a non-trivial initial guess avoids degenerate solutions.
- **Hybrid system triple**: modes (smooth ODE within a mode, $\dot\bx_i=f_i$), guards / witness functions (triggered at $\phi_{i,j}(\bx)=0$, with zero-crossing detection), reset maps ($\bx^+=\Delta_{i,j}(\bx^-)$); a single mode can have multiple guards.
- Examples of **mode decomposition**: the flight→heel→full→toe→flight cycle of a foot; SLIP (massless elastic leg, energy conservation, apex map with a stable fixed point).
- Hybrid trajectory optimization with a **fixed mode sequence**: per-segment collocation constraints + guard equalities + reset constraints + prohibition of triggering other guards early; periodicity constraints can be added. The mode sequence is **both a constraint and a source of gradient guidance** (a prior that encodes the topology of the solution).
- **Stitching multiple trajectory segments**: rimless wheel limit cycles, basketball bounce passes / trick shots, and Little Dog quadruped gaits (Muybridge gait diagrams = mode sequences) all use the same framework; Atlas parkour presumably uses a hierarchy (perception determines the mode sequence + online trajectory optimization).
- **Floating-base coordinates + contact forces $\boldsymbol\lambda$ as decision variables**: in the manipulator equations $M\ddot q+C\dot q=\tau_g+Bu+\sum J_i^T\lambda_i$, contact forces enter linearly, which avoids deriving equations by hand for each mode and avoids if-else branching.
- Two routes beyond fixed sequences: complementarity constraints (contact-implicit, non-convex and hard to solve) and MIQP (big-M, exponential complexity); GCS is the frontier.

## Involves
- Entities: [[Russ Tedrake]] · [[Drake]]
- Concepts: [[Hybrid Dynamical Systems]] · [[Trajectory Optimization]] · [[Limit Cycle]] · [[Direct Collocation]] · [[Mixed-Integer Convex Programming]]
- [[Contact-Implicit Trajectory Optimization (CITO)]]

## Related sources
- Previous lecture: [[UR L13 - Walking and Limit Cycles]] · Next lecture: [[UR L15 - Contact and the SLIP Model]]
- Related: [[UR L17 - Mixed-Integer Programming and Obstacle Avoidance]] · [[RM L09 - Contact Simulation and Spatial Forces]]

> For details, see the original: `source_path`.
