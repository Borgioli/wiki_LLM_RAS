---
type: concept
aliases: [Temporal-Difference Learning, TD Learning]
domains: [Robotics, LLM & Deep Learning]
tags: [concept, reinforcement-learning, value-function, bootstrapping, convergence]
updated: 2026-08-03
sources: 3
---
**Temporal-Difference Learning (TD)** updates itself using **its own current estimate**: $V(S_t) \leftarrow V(S_t) + \alpha\,[V(S_{t+1}) - V(S_t)]$. Taking the value of the next state as the target without waiting for the episode to end is called **bootstrapping**; the difference inside the brackets is called the **TD error**.

## Why It Matters

- **It is the first learning rule to appear in RL textbooks**. The tic-tac-toe example in Chapter 1 of [[Richard S. Sutton]] & Barto is exactly this: each state has a $V(s)\in[0,1]$ (initial value 0.5, terminal 1.0/0.0), actions are selected ε-greedily, and **TD updates are performed only after greedy moves** -- this subtle restriction is precisely the lead-in to Exercise 1.4.
- **What happens without it**: only Monte Carlo remains -- you must wait until a game ends and the true return is available before updating, continuing/long-horizon tasks cannot be learned at all, and variance explodes with episode length. TD turns "delayed reward" into something that can be handled incrementally and online.
- **It is the foundation of modern actor-critic**. GAE$(\gamma,\lambda)$ directly arranges TD and MC along a single spectrum: $\delta_t = r_t + \gamma V(s_{t+1}) - V(s_t)$ is the TD residual, $\hat A_t = \sum_l (\gamma\lambda)^l \delta_{t+l}$; $\lambda=0$ reduces to one-step TD (low variance, high bias), and $\lambda=1$ reduces to MC (low bias, high variance). Tuning the bias-variance trade-off in [[Proximal Policy Optimization (PPO)]] means sliding along this spectrum. What SAC minimizes when updating its two Q networks is also the Bellman residual.

## Variants / Lineage

- **TD(λ)** / fitted value iteration → the deep versions: Q-learning, SAC, TD3.
- **Classical convergence result** (Tsitsiklis & Van Roy 1997, covered in UR L06): with a **discrete state space + linear function approximator**, both TD(λ) and fitted value iteration converge to the optimal parameters (those that make the approximate value closest to $J^*$ under a certain weighted norm). All four assumptions are indispensable: discrete state space (may be infinitely large), linear approximator, appropriate step-size schedule, and every state visited infinitely often (ergodicity). Barycentric interpolation is a special case of linear approximation; Munos & Szepesvári 2008 extended this to continuous state-action spaces but required stronger assumptions.
- **Engineering remedies under nonlinear approximation**: **two time scales / target network** -- the target value is computed with old parameters $\alpha_{\text{old}}$, preventing divergence caused by "chasing a moving target".

## vs.

- **vs. Monte Carlo**: MC uses the true return as the target (unbiased, high variance, must wait for the terminal state); TD uses a bootstrapped target (biased, low variance, can be incremental and online). The two are not opposites but the two ends of $\lambda$.
- **vs. [[Dynamic Programming]]**: DP also bootstraps, but requires a known model $p(s',r\mid s,a)$ and takes the expectation over **all** successors; TD uses only the single sampled transition and is model-free.
- **vs. [[Policy Gradient]]**: PG takes the gradient directly with respect to the policy parameters and need not learn a value; TD learns a [[Value Function]]. Modern algorithms use both -- TD trains the critic, and the critic then provides PG with a variance-reducing baseline / advantage (the optimal baseline is exactly $V^\pi$).
- **vs. [[Hamilton-Jacobi-Bellman Equation]] / [[Linear Quadratic Regulator (LQR)]]**: HJB is the analytical form in continuous time, and LQR is its closed-form solution for linear systems + quadratic cost (the value is exactly $x^\top Sx$); TD is the stochastic iterative version of the same Bellman structure under **sampling + function approximation** -- using LQR, whose analytical solution is known, to stress-test TD-type algorithms is precisely the approach of UR L06.

## Related

- [[Reinforcement Learning]] · [[Value Function]] · [[Markov Decision Process (MDP)]] · [[Richard S. Sutton]]
- [[Dynamic Programming]] · [[Hamilton-Jacobi-Bellman Equation]] · [[Linear Quadratic Regulator (LQR)]]
- [[Policy Gradient]] · [[Proximal Policy Optimization (PPO)]] · [[Exploration vs Exploitation]] · [[World Model]]

## Appears in

- [[Sutton & Barto Ch1 - Intro to Reinforcement Learning]] -- the first TD formula in the tic-tac-toe example and the self-check questions
- [[UR L06 - Value Iteration and LQR]] -- the Tsitsiklis-Van Roy convergence theorem, target network, LQR as a stress test
- [[RM L20 - Policy Gradients and PPO]] -- the TD residual and the bias-variance spectrum of GAE$(\gamma,\lambda)$
