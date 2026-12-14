---
type: concept
aliases:
  - Markov Decision Process
  - MDP
domains:
  - Robotics
tags:
  - concept
  - reinforcement-learning
  - optimal-control
updated: 2026-08-03
sources: 7
---

**Markov Decision Process (MDP)** is the standard form of sequential stochastic decision-making, described by the five-tuple $(\mathcal S,\mathcal A,P,R,\gamma)$: state space $\mathcal S$, action space $\mathcal A$, transition probability $P(s'\mid s,a)$, reward $R(s,a)$, and discount factor $\gamma\in[0,1)$. The goal is to maximize the **expected cumulative discounted return** $J(\pi)=\mathbb E_{\tau\sim\pi}[\sum_t\gamma^t r_t]$. In robot manipulation, $\mathcal S$ contains the robot joint states + the states of all objects in the environment, and $\mathcal A$ is the motor commands; $\gamma\to1$ is equivalent to a finite-horizon problem.

## Why It Matters

- **Value functions and Bellman**: the state value $V^\pi(s)$ and action value $Q^\pi(s,a)$ satisfy $Q^\pi(s,a)=R(s,a)+\gamma\,\mathbb E_{s'}[V^\pi(s')]$; the optimal solution satisfies the Bellman optimality equation $V^*(s)=\max_a[R+\gamma\mathbb E_{s'}V^*]$, $\pi^*(s)=\arg\max_a Q^*$.
- The **advantage function** $A^\pi=Q^\pi-V^\pi$ reduces gradient variance in Actor-Critic (A2C/A3C, PPO) and is the core quantity of [[Policy Gradient]].
- **Unifying control and learning**: the MDP is the natural generalization of [[Dynamic Programming|dynamic programming]] to stochastic transitions, and also the standard model for [[Reinforcement Learning|reinforcement learning]]; RL is a subset of optimal control that emphasizes stochasticity, black-box solvers, sample-based updates, and neural network policies.


## Prerequisites

- **(No prerequisites -- this concept is the root of the chain)**

It is a **formalization of the problem** (state, action, transition, reward, discount), not a corollary of anything, so it has no upstream. Leaving this empty is informative: the first brick of the entire chain [[Value Function]] → [[Dynamic Programming]] → [[Reinforcement Learning]] → [[Policy Gradient]] in the vault is here, and the design motivation of [[Recurrent State Space Model (RSSM)]] -- "constructing a state that approximately satisfies the Markov property" -- also traces back to this page.

## Variants / Lineage

- **Deterministic MDP**: the transition degenerates to $s_{t+1}=f(s_t,a_t)$, i.e. classical deterministic optimal control.
- **POMDP (partially observable)**: only $o_t\sim p(\cdot\mid s_t)$ is observed, so decisions must be made in belief space.
- **Continuous MDP**: continuous states/actions, corresponding to HJB and control-affine systems.

## vs.

- Versus deterministic optimal control: the MDP explicitly models the stochasticity of transitions and observations (expected return); removing the expectation gives the deterministic version.
- Versus [[Reinforcement Learning]]: the MDP is the **formalization** of the problem; RL is the family of algorithms that **solve** MDPs when $P,R$ are unknown and only sampling is possible.

## Related

- [[Dynamic Programming]] — solving MDPs when the model is known
- [[Reinforcement Learning]] — solving MDPs when the model is unknown
- [[Policy Gradient]] — policy-based methods that directly optimize $J(\pi)$
- [[Exploration vs Exploitation]]
- [[Maximum Likelihood Estimation (MLE)]]
- [[Richard S. Sutton]]
- [[Temporal-Difference Learning]]
- [[Value Function]]

## Appears in

- [[RM L19 - Reinforcement Learning and MDPs]]
- [[UR L03 - Dynamic Programming and Continuous Optimal Control]]
- [[UR L04 - HJB Equation]]
- [[UR L19 - Stochastic Dynamics]]
- [[UR L20 - Stochastic Optimal Control]]

## Next

- [[Value Function]] -- the first quantity derived from the MDP, and the shared entry point of DP and RL.
- [[Dynamic Programming]] -- how to solve when $P, R$ are known.
- [[Reinforcement Learning]] -- how to solve when $P, R$ are unknown and only sampling is possible; **the relationship between RL and MDP is that of "algorithm" and "problem", not of two methods.**
