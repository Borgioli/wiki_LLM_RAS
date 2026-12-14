---
type: concept
aliases: [Contact-Implicit Trajectory Optimization, CITO, Complementarity-Constrained Trajectory Optimization]
domains: [Robotics]
tags: [concept, trajectory-optimization, contact, locomotion, control]
updated: 2026-08-03
sources: 2
---
**Contact-Implicit Trajectory Optimization (CITO)** is a class of trajectory optimization that **does not enumerate the contact mode sequence in advance**: it writes "whether contact occurs" as a **complementarity constraint** $\phi(\mathbf{x}) \ge 0,\ \lambda \ge 0,\ \phi(\mathbf{x})\cdot\lambda = 0$ (either the contact force is zero or the contact gap is zero), and hands it to the solver to be solved simultaneously with the motion and contact forces. It was systematically formulated by Posa, Cantu & [[Russ Tedrake]] (2014, IJRR).

## Why it matters

Standard [[Hybrid Dynamical Systems|hybrid system]] trajectory optimization requires a human to first hard-code the mode sequence (e.g., for a foot: flight → heel → full → toe → flight), and then set up collocation points, guard equalities and reset constraints for each segment. This sequence is **both a constraint and a source of gradient guidance**: it encodes a topological prior about the solution, which is exactly why it works so well, and also exactly where its ceiling lies.

**What happens without it**: every new terrain, gait or multi-contact manipulation requires a human to specify the contact sequence again; yet "where to make contact, with which surface, and in what order" is precisely the part of contact-rich manipulation that we most want the machine to discover on its own. CITO hands this combinatorial choice to continuous optimization, and can therefore plan **contact, forces and motion** simultaneously (the exact words of [[Survey 05 - Locomotion]]).

The cost is very real: the zero level set of $\phi \cdot \lambda = 0$ is the union of two coordinate-axis segments, which is **non-convex**, and the gradient degenerates at $(\phi,\lambda)=(0,0)$, which is extremely unfriendly to SQP-type solvers. The verdict in Tedrake's course is that "once you start dealing with complementarity constraints, things get decidedly worse for the solver"; the locomotion survey likewise assesses it as "computationally expensive". So in practice it is usually an **extension of, rather than a replacement for,** the fixed-mode-sequence method.

## Variants / lineage

- **Posa et al. (2014)** *A Direct Method for Trajectory Optimization of Rigid Bodies Through Contact* (IJRR 33(1):69–81): the foundational work; Posa, Kuindersma & Tedrake (2016, ICRA) followed it up with trajectory stabilization for constrained systems.
- **Parallel route: MIQP**. The same "disjunctive constraint" can also be explicitly converted into a mixed-integer program, encoding guard triggering with binary variables $b_k$ + big-M. This preserves convexity and allows global search, but the complexity is exponential (see [[Mixed-Integer Convex Programming]]). GCS (Graph of Convex Sets) is the frontier of this line.
- **Shared modeling premise**: floating-base coordinates + taking the contact forces $\boldsymbol\lambda$ directly as decision variables, $M\ddot q + C\dot q = \tau_g + Bu + \sum J_i^T\lambda_i$: the contact forces enter the equations linearly, which avoids hand-deriving the dynamics mode by mode and writing if-else branches.

## vs.

- **vs. hybrid trajectory optimization with a fixed mode sequence**: the latter treats the mode sequence as a **known input**, so the problem stays smooth and easy to solve, but it can only solve for the topology you have already thought of; CITO treats the mode sequence as an **output**, at the cost of moving the non-convexity into the constraints.
- **vs. [[Mixed-Integer Convex Programming]]**: both go beyond fixed sequences, but in opposite directions: CITO stays **continuous but non-convex**, while MIQP introduces variables that are **discrete but globally searchable**.
- **vs. the general form of [[Trajectory Optimization]]**: CITO is simply its specialization to the particular case of "non-differentiable contact"; mechanisms such as direct collocation and using the time step $h$ as a decision variable are shared.
- **vs. [[Model Predictive Control (MPC)]]**: MPC is an execution framework of "repeatedly re-solving over a short horizon", whereas CITO is a problem formulation that "packs contact decisions into a single solve"; putting CITO inside an MPC loop is exactly where its high computational cost hurts the most.

## Related

- [[Hybrid Dynamical Systems]] · [[Contact Mechanics]] · [[Limit Cycle]]
- [[Trajectory Optimization]] · [[Mixed-Integer Convex Programming]] · [[Model Predictive Control (MPC)]]
- [[Locomotion]] · [[Humanoid Robotics]] · [[Whole-Body Control (WBC)]]
- [[Russ Tedrake]] · [[Drake]]

## Appears in

- [[UR L14 - Trajectory Optimization for Hybrid Systems]]
- [[Survey 05 - Locomotion]]
