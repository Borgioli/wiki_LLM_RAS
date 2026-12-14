---
type: concept
aliases: [Partially Observable Markov Decision Process, POMDP, Belief State, Partially Observable MDP]
domains: [Robotics]
tags: [concept, control, mdp, estimation, planning]
updated: 2026-06-08
sources: 4
---
A **Partially Observable Markov Decision Process (Partially Observable MDP, POMDP)** is an MDP in which the state $s$ cannot be observed directly and can only be perceived indirectly through noisy observations $o$. The agent maintains a **belief state** $b[n]=P(s[n]\mid \text{entire history})$, the posterior distribution over states.

## Why it matters
- Makes clear "why memory is necessary": because the current observation is not sufficient for decision-making, history must be aggregated; the belief state is a **sufficient statistic of the past history**.
- **Key conclusion**: the optimal policy can depend only on the belief state $\pi(b)$, so a POMDP is equivalent to an MDP defined on the (continuous, high-dimensional) belief space. In principle it can be solved by dynamic programming, but the dimensionality explosion of the belief space makes exact solution extremely hard.
- It is a unified theoretical framework for problems such as output feedback, visuomotor control, and active perception.

## vs.
- Difference from [[Markov Decision Process (MDP)]]: an MDP assumes the state is **fully observable**, and the policy $\pi(s)$ uses the state directly; in a POMDP the state is hidden, the policy $\pi(b)$ uses the belief distribution, and a posterior update must additionally be maintained (Bayes filter / Kalman).
- Relationship to [[Output Feedback Control]]: a POMDP is the stochastic/discrete version of output feedback, the belief update is the observer, and LQG is its linear-Gaussian special case.

## Related
- [[Markov Decision Process (MDP)]]
- [[Output Feedback Control]]
- [[Dynamic Programming]]
- [[Stochastic Optimal Control]]
- [[Kalman Filter]]

## Appears in
- [[UR L22 - Output Feedback and POMDPs]]
