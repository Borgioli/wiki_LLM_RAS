---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.8210-Underactuated Robotics/lecture_19_stochastic_dyn_claude]]"
authors: Russ Tedrake
venue: MIT 6.8210 Underactuated Robotics (Spring 2024)
date: 2024
tags: [course, robotics, control]
updated: 2026-06-08
---
## TL;DR
The first lecture of the stochastic control module: building probability theory into the dynamics equations. The core shift in understanding is that once noise is added, the concept of a "stationary fixed point" breaks down, and the correct analytical viewpoint is the **evolution of the probability density** (the Master Equation) rather than a single trajectory. The lecture develops tools such as stationary distributions, Markov chains, ergodicity and metastability, and reveals the stochastic smoothing effect in contact dynamics.

## Key contributions / claims
- **Formalization of stochastic dynamics**: $x[n{+}1]=f(x[n],u[n],w[n])$, isolating the randomness into the input $w$; the most common case, **additive noise** $x[n{+}1]=f(x[n],u[n])+w[n]$, is easy to analyze; the continuous-time counterpart is Brownian motion / the Wiener process (requires Itô calculus), and this lecture mainly uses discrete time.
- **Master Equation**: $p_x(x;n{+}1)=\int p(x|x')p_x(x';n)dx'$ describes the evolution of the PDF; although $f$ is nonlinear, the Master Equation is a **linear operator** (Perron-Frobenius); the continuous-time counterpart is Fokker-Planck (drift term + diffusion term).
- **Potential flow viewpoint + bistable example** $\dot x = x-x^3$: a single trajectory escapes randomly between the two wells and does not converge, but the probability distribution converges to a stable bimodal distribution: "individual chaos, collective order" (an analogy to Asimov's psychohistory, and the arcsin stationary distribution of the Logistic map).
- **Existence of stationary distributions**: a balance between stabilizing forces (dissipation) and diffusive forces (noise); for linear Gaussian systems $\sigma_*^2=\sigma_w^2/(1-a^2)$, which exists if and only if $|a|<1$ (consistent with deterministic stability, and corresponding to the Kalman variance prediction step).
- **Metastability**: $\dot x=-x+x^3$ with unbounded Gaussian noise has no stationary distribution, as probability keeps leaking out: "every robot ever built will eventually fail"; analyzed using the second eigenvalue of the transition matrix and first escape times (Katie Byl's walking robots).
- **Stochastic contact smoothing**: the hard contact projection $q[n{+}1]=\max(q[n]+w[n],0)$ (ReLU form) becomes smooth in expectation, producing "force at a distance" and nonzero gradients, which explains the unexpected success of RL on contact tasks (Suh et al. 2022).

## Related
- Entities: [[Russ Tedrake]] · [[MIT]] · [[Drake]]
- Concepts: [[Stochastic Optimal Control]] · [[Master Equation]] · [[Markov Decision Process (MDP)]] · [[Limit Cycle]] · [[Domain Randomization]]
- [[Kalman Filter]]

## Related sources
- Previous lecture: [[UR L18 - Sampling-Based Planning]]
- Next lecture: [[UR L20 - Stochastic Optimal Control]] (designs optimal control policies from the distributional viewpoint of this lecture)

> For details, see the original text: `source_path`.
