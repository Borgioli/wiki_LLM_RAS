---
type: concept
aliases: [Stochastic Control, Master Equation]
domains: [Robotics]
tags: [concept, control, stochastic]
updated: 2026-08-03
sources: 4
---
**Stochastic Optimal Control (SOC)** studies the design of optimal policies for systems with random inputs, $\mathbf{x}[n+1]=f(\mathbf{x}[n],\mathbf{u}[n],\mathbf{w}[n])$. Its core insight is that once the state becomes a random variable, analyzing a single trajectory loses its meaning; one should instead study the **evolution of the probability density** (the master equation), and seek the optimum after "reducing" the random variable to some scalar objective.

## Why It Matters
- The **Master Equation** $p(x;n+1)=\int p(x\mid x')\,p(x';n)\,dx'$ describes the evolution of the PDF: although the underlying dynamics are nonlinear, the master equation is a **linear operator** on densities (Perron-Frobenius / a stochastic matrix in the discrete case); its fixed point is the **stationary distribution**, the probabilistic analogue of a deterministic "fixed point".
- The choice of objective function determines the strength of the guarantees and the tractability: **expected cost** (fully compatible with value iteration/Bellman, the RL standard), **worst-case cost** (guaranteed-cost control, requires only a bounded noise set), **$L_2$ gain / $\mathcal{H}_\infty$**, **risk-sensitive (VaR/CVaR, LEQG)**, and **regret**.
- **Separation theorem for stochastic LQR**: under IID Gaussian disturbances, the optimal control law is exactly the same as for deterministic LQR ($\mathbf{u}^*=-\mathbf{K}\mathbf{x}$); the noise only adds a control-independent cost "tax" $\mathrm{tr}(\mathbf{S}\boldsymbol{\Sigma}_w)$.
- It explains the robustness of modern RL: optimizing under a stochastic objective (domain randomization, randomized smoothing of contact) copes with real-world disturbances better than optimizing a deterministic trajectory.

## Variants / Lineage
- **LQG** = LQR + Kalman filter (separation principle); however, Doyle's theorem points out that LQG lacks the gain margin guarantees of LQR.
- **$\mathcal{H}_\infty$ / robust LQR**: minimax Riccati (with an additional $\gamma^{-2}\mathbf{B}_w\mathbf{B}_w^T$ term) + line search over $\gamma$.
- **LEQG (risk-sensitive)**: uses a parameter $\sigma$ to interpolate continuously between LQG ($\sigma\to0$) and $\mathcal{H}_\infty$.
- **Stochastic trajectory optimization / iLQG**: a multi-particle, finite-sample approximation of the expectation, with frozen noise, which also naturally smooths contact discontinuities.

## vs.

- **vs. deterministic optimal control ([[Trajectory Optimization]] / [[Linear Quadratic Regulator (LQR)]])**: once noise is added, **analyzing a single trajectory loses its meaning** -- one must turn to studying the evolution of the probability density. There is, however, an elegant exception: under IID Gaussian disturbances, the separation theorem for stochastic LQR yields a control law **exactly the same** as that of deterministic LQR, and the noise only adds a control-independent cost "tax" $\mathrm{tr}(S\Sigma_w)$.
- **vs. [[Reinforcement Learning]]**: **the same problem, different information assumptions.** SOC assumes that the dynamics and noise model are known and uses them to solve the problem analytically or numerically; RL assumes they are unknown and can only sample. RL is the subset of optimal control where the model is unknown, which is also why the [[Markov Decision Process (MDP)]] can serve as the formalization for both.
- **vs. robust control ($\mathcal{H}_\infty$)**: the choice of objective function determines the strength of the guarantees -- expected cost is fully compatible with Bellman but only gives guarantees on average; worst-case cost gives hard guarantees but requires only bounded noise. LEQG interpolates continuously between the two with a single parameter and is the best entry point for understanding this spectrum.
- **vs. [[Domain Randomization]]**: ⚠️ this one is often overlooked -- what DR does in engineering practice is precisely an instance of "optimizing under a stochastic objective" as described on this page. It explains why randomized training copes with real-world disturbances better than optimizing a deterministic trajectory; there is nothing mysterious about it.

## Related
- [[Robust Control]]
- [[Dynamic Programming]]
- [[Markov Decision Process (MDP)]]
- [[Linear Quadratic Regulator (LQR)]]
- [[Kalman Filter]]
- [[Value Function]]

## Appears in
- [[UR L19 - Stochastic Dynamics]]
- [[UR L20 - Stochastic Optimal Control]]
- [[UR L21 - Robust Policies]]
- [[RM L19 - Reinforcement Learning and MDPs]]
