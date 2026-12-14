---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.4210-Robotic Manipulation/lecture_19_rl1_claude]]"
authors: Russ Tedrake
venue: MIT 6.4210 Robotic Manipulation (Fall 2023)
date: 2023
tags: [course, robotics, manipulation]
updated: 2026-06-08
---
## TL;DR
The first lecture on reinforcement learning places RL within the big picture of three paths, namely sense-plan-act / behavior cloning / RL, and argues that **RL is a subset of optimal control** (emphasizing stochasticity, black-box solvers, stochastic updates, and neural network policies). It establishes the MDP formalism, discounted return, value functions, and the Bellman optimality equation, and derives the policy gradient from the intuition of weight perturbation.

## Key Contributions / Claims
- **The three paths are connected**: SPA (strong structure) / BC (human demonstrations) / RL (simulation + reward); the final stage of RL often uses BC as the transition from state feedback to image feedback.
- **MDP 5-tuple** $(\mathcal{S},\mathcal{A},P,R,\gamma)$; the objective is to maximize the expected discounted return $J(\pi)=\mathbb{E}[\sum\gamma^t r_t]$.
- **Value functions**: $V^\pi$, $Q^\pi$, advantage $A^\pi=Q^\pi-V^\pi$; **Bellman optimality equation** $V^*(s)=\max_a[R+\gamma\mathbb{E}V^*(s')]$.
- **RL as a subset of optimal control**: the price is sacrificing efficiency for generality: in the linear case there is an analytical LQR solution, whereas black-box RL requires a large number of system evaluations.
- **Weight perturbation → policy gradient**: the expectation of $\alpha\leftarrow\alpha+\eta(f_1-f_0)w$ is proportional to the true gradient; high variance motivates the shift from weight noise to action noise, which naturally leads to REINFORCE.
- **Reward design pitfalls** (background utility, Kaelbling): simulator crashes get exploited as a policy, and hitting walls goes unpenalized; a positive bias + reward shaping is needed.

## Involves
- Entities: [[Russ Tedrake]] · [[Drake]] · [[MIT]]
- Concepts: [[Markov Decision Process (MDP)]] · [[Reinforcement Learning]] · [[Dynamic Programming]] · [[Policy Gradient]] · [[Stochastic Optimal Control]] · [[Sim-to-Real Transfer]] · [[Domain Randomization]]
- [[Value Function]]

## Related sources
- Previous lecture: [[RM L18 - Visuomotor Policies and Behavior Cloning]] · Next lecture: [[RM L20 - Policy Gradients and PPO]]
- Cross-course: [[UR L03 - Dynamic Programming and Continuous Optimal Control]] · [[UR L06 - Value Iteration and LQR]]

> For details, see the original text: `source_path`.
