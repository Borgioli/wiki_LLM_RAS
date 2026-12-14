---
type: concept
aliases: [Policy Gradient, REINFORCE, PPO, Proximal Policy Optimization, TRPO, Trust Region Policy Optimization]
domains: [Robotics]
tags: [concept, control, reinforcement-learning]
updated: 2026-10-26
sources: 10
---
**Policy Gradient** is a class of reinforcement learning methods that directly compute the gradient of the expected return with respect to a parameterized stochastic policy $\pi_\alpha$ and perform gradient ascent on it. Its mathematical cornerstone is the **log-likelihood trick**: $\nabla_\alpha \mathbb{E}_{x\sim p_\alpha}[f(x)] = \mathbb{E}[f(x)\nabla_\alpha\ln p_\alpha(x)]$ - the gradient can be estimated by Monte Carlo sampling, which **only requires the ability to simulate, not the system gradient**. This is exactly where the "black-box optimization" character of RL comes from.

## Why It Matters
- **Randomized smoothing**: placing a distribution over the parameters is equivalent to convolving the non-smooth reward $f$ with a Gaussian kernel, $J(\alpha)=(f*\mathcal{N})(\alpha)$, which makes the "zero gradient almost everywhere" landscape of contact tasks differentiable - this is the fundamental reason why policy gradients can handle contact-rich manipulation.
- **Counterintuitive**: in problems with contact discontinuities, the zeroth-order estimator (REINFORCE) is an **unbiased** estimate of the smoothed objective, whereas the first-order gradient from a differentiable simulator is instead **biased/high-variance** (it averages gradients that are zero almost everywhere).
- **Variance reduction**: introduce a baseline $b$ (the optimal one being the value function $V^\pi$) and the **advantage function** $A^\pi(s,a)=Q^\pi-V^\pi$; GAE uses $\lambda$ to trade off bias against variance.
- **LQR landscape theory**: $J(K)$ is nonconvex but "benign" (gradient dominance/PL condition), so local optima are global optima; when extended to LQG (output feedback), saddle points appear, and global convergence remains an open problem.


## Prerequisites

- [[Reinforcement Learning]] → [[Value Function]] → (this concept)

[[Value Function]] is a prerequisite rather than an alternative: the policy gradient family **almost always consumes the advantage** $A^\pi = Q^\pi - V^\pi$, and the optimal choice of baseline is precisely the value function. So-called "methods not based on value functions" merely do not use it to select actions; variance reduction still relies entirely on it.

## Variants / Lineage
- **REINFORCE** (Williams 1992): the original policy gradient, with extremely high variance.
- **TRPO → PPO**: use a trust region (KL constraint) to prevent policy collapse; **PPO-Clip** approximates the constraint by clipping the probability ratio $\mathrm{clip}(r_t,1\!-\!\varepsilon,1\!+\!\varepsilon)$, and is the de facto on-policy standard in manipulation.
- Contrast with off-policy (SAC/TD3, experience replay, high sample efficiency) and offline (CQL/IQL) methods.

## vs.

- **vs. value function methods (the DQN / SAC family)**: value methods first learn $Q$ and then derive actions via $\arg\max$, so they are **naturally suited only to discrete actions** and struggle with constraints; policy gradients parameterize the policy directly, so continuous high-dimensional actions, stochastic policies and action constraints can all be expressed directly. The price is **low sample efficiency** (on-policy data is discarded after use) and high variance. Robot manipulation leans toward the former precisely because actions are inherently continuous.
- **vs. differentiable simulation**: **this is the most counterintuitive point, and the one most worth remembering.** Intuitively, "having an analytic gradient" should beat "sampling-based estimation", but in problems with contact discontinuities it is exactly the opposite: zeroth-order REINFORCE is an **unbiased** estimate of the smoothed objective, while the first-order gradient from a differentiable simulator is instead **biased and high-variance** (it averages gradients that are zero almost everywhere).
- **vs. evolution strategies / CMA-ES**: both are zeroth-order methods, but evolution strategies add noise in **parameter space**, while policy gradients add noise in **action space**. The latter can exploit temporal structure (step-by-step credit assignment), whereas the former cannot at all, but is naturally parallel and does not require a differentiable policy.
- **vs. [[Cross-Entropy Method (CEM)]]**: CEM replans online at every step and learns no parameters; policy gradients amortize the cost into the weights, paying offline and being cheap online.

## Related
- [[Reinforcement Learning]]
- [[Markov Decision Process (MDP)]]
- [[Linear Quadratic Regulator (LQR)]]
- [[Evolution Strategies (CMA-ES)]] — a black-box policy optimization alternative that likewise needs no system gradient
- [[Direct Preference Optimization (DPO)]]
- [[Proximal Policy Optimization (PPO)]]
- [[Cross-Entropy Method (CEM)]]
- [[Exploration vs Exploitation]]
- [[Residual Reinforcement Learning]]
- [[Richard S. Sutton]]
- [[Temporal-Difference Learning]]
- [[Value Function]]

## Appears in
- [[RM L20 - Policy Gradients and PPO]]
- [[RM L19 - Reinforcement Learning and MDPs]]
- [[UR L21 - Robust Policies]]
- [[SuperMimic]] -- on the same world model, the pathwise derivative (BPTT) needs about 64× fewer imagined steps than the likelihood ratio (PPO)
- [[Terminal-RSI]] -- turn-boundary GAE; observation tokens do not serve as recursion nodes

## Next

- [[Proximal Policy Optimization (PPO)]] -- from the high variance of REINFORCE to the usable de facto on-policy standard, the trust region step in between is the key.
- [[GRPO]] -- a further simplification of the same line at LLM scale: even the value network is dropped, and the within-group mean is used as the baseline.
- [[Contact Mechanics]] -- back to the robotics side: randomized smoothing matters precisely because contact makes the reward landscape have zero gradient almost everywhere.
