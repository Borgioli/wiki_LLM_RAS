---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.4210-Robotic Manipulation/lecture_20_rl2_claude]]"
authors: Russ Tedrake
venue: MIT 6.4210 Robotic Manipulation (Fall 2023)
date: 2023
tags: [course, robotics, manipulation]
updated: 2026-06-08
---
## TL;DR
The second lecture on reinforcement learning deepens the treatment of policy gradients from an optimizer's perspective: the log-likelihood trick, a concrete derivation for Gaussian policies, variance reduction with baselines/advantage functions, and the path from trust regions to PPO-Clip. A profound insight is that reward landscapes in contact tasks are inherently discontinuous, while policy gradients use **randomized smoothing** (convolution with a Gaussian kernel) to turn "zero gradient almost everywhere" into a smooth objective that can be optimized -- here the zeroth-order estimator even outperforms the first-order gradients of differentiable simulation.

## Key Contributions / Claims
- **Log-likelihood trick**: $\nabla_\alpha\mathbb{E}_{p_\alpha}[f]=\mathbb{E}[f\cdot\nabla_\alpha\ln p_\alpha]$, which can be estimated by Monte Carlo and only requires the ability to simulate, not the system gradients.
- **Gaussian policy derivation**: $x=\alpha+\beta,\ \beta\sim\mathcal{N}(0,\sigma^2)$ yields the update $\alpha\leftarrow\alpha-\eta f(\alpha+\beta)\beta/\sigma^2$.
- **Baselines / advantage functions**: subtracting any baseline independent of $x$ leaves the expectation unchanged but reduces variance; the optimal baseline is $V^\pi$, combined with GAE($\gamma,\lambda$) to tune the bias-variance trade-off.
- **Trust regions → PPO-Clip**: TRPO constrains the KL divergence but requires the Fisher inverse; PPO approximates this by clipping the probability ratio $\min(r_t\hat A_t,\text{clip}(r_t,1\pm\varepsilon)\hat A_t)$, which prevents policy collapse and has become the de facto on-policy standard.
- **Discontinuous rewards in contact tasks + randomized smoothing**: $J(\alpha)=(f*\mathcal{N}(0,\sigma^2))(\alpha)$ smooths the objective; the zeroth-order estimate is unbiased, whereas the first-order one is biased with finite samples and can even have higher variance; domain randomization is implicit smoothing.
- Also covers SAC/TD3 (off-policy), offline RL (CQL/IQL), residual RL, and the benign nonconvex landscape of LQR (Fazel 2018).

## Related Topics
- Entities: [[Russ Tedrake]] · [[Drake]] · [[Pieter Abbeel]]
- Concepts: [[Policy Gradient]] · [[Reinforcement Learning]] · [[Linear Quadratic Regulator (LQR)]] · [[Sim-to-Real Transfer]] · [[Domain Randomization]] · [[Dexterous Manipulation]]
- [[Residual Reinforcement Learning]]
- [[Temporal-Difference Learning]]

## Related sources
- Previous lecture: [[RM L19 - Reinforcement Learning and MDPs]] · Next lecture: [[RM L21 - Parameter Estimation]]
- Cross-course: [[UR L03 - Dynamic Programming and Continuous Optimal Control]] · [[UR L06 - Value Iteration and LQR]] · [[UR L19 - Stochastic Dynamics]]

> For details, see the original: `source_path`.
