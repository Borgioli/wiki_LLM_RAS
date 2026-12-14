---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.8210-Underactuated Robotics/lecture_03_dp1_claude]]"
authors: Russ Tedrake
venue: MIT 6.8210 Underactuated Robotics (Spring 2024)
date: 2024
tags: [course, robotics, control]
updated: 2026-06-08
---
## TL;DR
The course's first formal encounter with control synthesis: it formalizes the control problem as minimizing an additive cost over trajectories and introduces the core tool that runs through the whole course, the **optimal cost function / value function** $J^*(x)$. The Bellman equation is a necessary and sufficient "certificate" of optimality; [[Dynamic Programming]] value iteration turns it from a verification tool into a computational tool, and it connects directly to the [[Markov Decision Process (MDP)]] and to Q-learning in reinforcement learning.

## Key Contributions / Claims
- Control = optimization: continuous additive cost $J=\int_0^T\ell(x,u)\,dt$; "minimizing cost" in control theory and "maximizing reward" in RL differ only by a minus sign.
- Minimum-time problem for the double integrator: the optimal solution is **Bang-Bang** (along parabolic arcs + switching curve), guaranteed by the control entering linearly in $u$ + the Pontryagin maximum principle; adding $u^TRu$ makes it smooth.
- Additive cost → principle of optimality → Bellman equation $J^*(s)=\min_a[\ell(s,a)+J^*(f(s,a))]$; $J^*$ is a "sufficient statistic" for control, and control reduces to greedy descent.
- Value iteration converges from any initial value (up to at most a constant offset); it is a "flood fill" backward propagation outward from the goal; related to Dijkstra, but it computes the global solution for all initial states.
- The continuous limit gives the HJB; grid discretization + barycentric interpolation = a kind of stochastic [[Markov Decision Process (MDP)]].
- Fundamental limitations: the curse of dimensionality (grid $\sim n^d$, practical upper limit $d\approx5\!-\!7$), and the need for an accurate model and full-state observation.

## Related
- Entities: [[Russ Tedrake]] · [[Drake]]
- Concepts: [[Dynamic Programming]] · [[Markov Decision Process (MDP)]] · [[Hamilton-Jacobi-Bellman Equation]] · [[Reinforcement Learning]]
- [[Value Function]]

## Related sources
- Previous lecture: [[UR L02 - Nonlinear Dynamics and Phase Portraits]]
- Next lecture: [[UR L04 - HJB Equation]]
- Cross-course: [[RM L19 - Reinforcement Learning and MDPs]] (the RL perspective on the same Bellman / value function)

> For details, see the original text: `source_path`.
