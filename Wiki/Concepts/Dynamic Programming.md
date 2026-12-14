---
type: concept
aliases:
  - Dynamic Programming
  - DP
  - Value Iteration
  - Bellman equation
domains:
  - Robotics
tags:
  - concept
  - control
  - optimal-control
  - reinforcement-learning
updated: 2026-08-03
sources: 7
---

**Dynamic Programming (DP)** formalizes optimal control as the minimization of an **additive cost** $\sum_n \ell(s_n,a_n)$ (or $\int\ell\,dt$), and its core is the **optimal cost function (cost-to-go / value function)** $J^*(s)=\min_a[\ell(s,a)+J^*(f(s,a))]$. This **Bellman equation** is both a **necessary and sufficient condition** for optimality (a $J$ satisfying it is optimal, up to a constant offset) and the heart of the **Value Iteration** algorithm: repeatedly write the right-hand side back into the left-hand side until convergence. Once $J^*$ is available, control reduces to "going downhill" - choose the action that makes $J^*$ decrease fastest, $\pi^*(s)=\arg\min_a[\ell+J^*(f)]$.

## Why It Matters

- **The value function is a sufficient statistic for control**: all the complexity of planning is compressed into the shape of $J^*$; when the conditions are met, it also serves as a [[Lyapunov Stability|Lyapunov function]] for the closed-loop system.
- **A common root of two communities**: DP is both a cornerstone of classical optimal control and the predecessor of [[Reinforcement Learning]] (Q-learning, Actor-Critic); value iteration and Q-learning are structurally identical, except that "computing with a model" is replaced by "estimating from samples".
- **Algorithmic robustness**: starting from any initial value, both asynchronous and batch updates converge (the contraction property of the Bellman operator), up to at most a constant that does not affect the policy.


## Prerequisites

- [[Value Function]] → [[Markov Decision Process (MDP)]] → (this concept)

[[Value Function]] must come first: DP is not a class of algorithms but the various unfoldings of a single idea, **performing fixed-point iteration on the value function**. [[Markov Decision Process (MDP)]] provides the stochastic framework that replaces "cost" with "expected return" - without it, the correspondence between DP and [[Reinforcement Learning]], "computing with a model vs. estimating from samples", cannot be made.

## Variants / Lineage

- **Discrete / tabular**: grid worlds, closely related to Dijkstra's shortest path (DP solves for all starting points simultaneously).
- **Continuous time**: taking the limit of value iteration → [[Hamilton-Jacobi-Bellman Equation]] (HJB PDE).
- **Linear-quadratic special case**: HJB reduces to the algebraic Riccati equation, i.e., the [[Linear Quadratic Regulator (LQR)]].
- **Fitted Value Iteration (Fitted VI)**: approximates $J^*$ with a neural network to mitigate the curse of dimensionality.
- **Stochastic generalization**: when transitions become probability distributions, this is the [[Markov Decision Process (MDP)]].

## vs.

- Compared with [[Trajectory Optimization]]: DP seeks a global feedback policy "for all initial states" and suffers from the **curse of dimensionality** (number of grid points $\sim n^d$, with a practical upper limit of $d\approx5\!\sim\!7$); trajectory optimization gives up globality, solves only for a single initial state, and scales linearly with dimension.

## Related

- [[Hamilton-Jacobi-Bellman Equation]] — the continuous-time Bellman equation
- [[Markov Decision Process (MDP)]] — stochastic DP
- [[Linear Quadratic Regulator (LQR)]] — special case solvable in closed form
- [[Reinforcement Learning]] — sample-based DP when no model is available
- [[Cross-Entropy Method (CEM)]]
- [[Maximum Likelihood Estimation (MLE)]]
- [[Richard S. Sutton]]
- [[Temporal-Difference Learning]]
- [[Value Function]]

## Appears in

- [[UR L03 - Dynamic Programming and Continuous Optimal Control]]
- [[UR L04 - HJB Equation]]
- [[UR L06 - Value Iteration and LQR]]
- [[RM L19 - Reinforcement Learning and MDPs]]
- [[UR L01 - Underactuation and Manipulator Equations]]
- [[UR L18 - Sampling-Based Planning]]

## Next

- [[Hamilton-Jacobi-Bellman Equation]] —— the result of taking the continuous-time limit of value iteration; the step from discrete tables to PDEs.
- [[Linear Quadratic Regulator (LQR)]] —— the only commonly used special case of HJB with a closed-form solution, and also the yardstick for testing all approximate methods.
- [[Trajectory Optimization]] —— trades globality for dimensionality: DP suffers from the $n^d$ curse of dimensionality (practical upper limit $d\approx5\!\sim\!7$), while trajectory optimization solves only for a single initial state.
