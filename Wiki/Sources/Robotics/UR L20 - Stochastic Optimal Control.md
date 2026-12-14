---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.8210-Underactuated Robotics/lecture_20_stochastic_ctrl_claude]]"
authors: Russ Tedrake
venue: MIT 6.8210 Underactuated Robotics (Spring 2024)
date: 2024
tags: [course, robotics, control]
updated: 2026-06-08
---
## TL;DR
Designing optimal control for stochastic systems: when the state is a random variable, it must first be "collapsed" into a scalar objective. This lecture systematically surveys a range of objectives, including expectation / worst case / L2 gain / risk-sensitive (VaR, CVaR, LEQG) / regret, and then follows a logical chain along the "boundary of solvability": finite MDPs, stochastic LQR (separation theorem), whitening filters (LQG), and $\mathcal{H}_\infty$ design.

## Key Contributions / Claims
- **Spectrum of objective functions**: expected cost (the mainstream in RL; expectation commutes with addition, preserving the Bellman recursion), worst-case / guaranteed-cost control (requires only noise bounds rather than a distribution), $L_2$ gain (the relative worst case; under Gaussian noise it equals the $\mathcal{H}_\infty$ norm), risk-sensitive VaR/CVaR, and Regret.
- **Finite MDPs**: the master equation reduces to the stochastic matrix form $b[n{+}1]=T(a)b[n]$, and the stationary distribution = the eigenvector with eigenvalue 1; the second-largest eigenvalue characterizes metastability and the mean first-passage time to failure.
- **Stochastic LQR separation theorem**: for IID Gaussian disturbances, $S_n$ satisfies exactly the same DARE as in deterministic LQR, and the optimal law $u^*=-Kx$ is unchanged; noise only adds a control-independent cost "tax" $c_n=c_{n{+}1}+\mathrm{tr}(S_{n{+}1}\Sigma_w)$.
- **Colored noise → whitening filter**: augment the joint system with the state of the wind-field low-pass filter to recover IID noise; running LQR on the augmented system + estimating the hidden state = LQG (LQR + Kalman, separation principle); Doyle's theorem: LQG does not have the gain-margin guarantees of LQR.
- **$\mathcal{H}_\infty$ / robust LQR**: a minimax differential game with adversary $w^*=\gamma^{-2}B_w^TSx$; the modified Riccati equation only adds the term $\gamma^{-2}B_wB_w^T$; performing a line search over $\gamma$ until the Riccati equation has no positive definite solution yields the $\mathcal{H}_\infty$ norm (proved via the dissipation inequality + supply rate).
- **Risk-sensitive LEQG** (Jacobson 1973): the exponential cost $\tfrac1\sigma\log E[e^{\sigma\sum\ell}]$ reduces to LQG as $\sigma\to0$, while $\sigma>0$ is risk-averse and approaches $\mathcal{H}_\infty$. Whittle unified LQG and $\mathcal{H}_\infty$ as a continuous spectrum of LEQG.
- **Stochastic trajectory optimization**: multiple particles share one control sequence + the noise is frozen, stochastically smoothing the contact-discontinuous cost landscape.

## Related Topics
- Entities: [[Russ Tedrake]] · [[MIT]] · [[Drake]]
- Concepts: [[Stochastic Optimal Control]] · [[Robust Control]] · [[Linear Quadratic Regulator (LQR)]] · [[Markov Decision Process (MDP)]] · [[Model Predictive Control (MPC)]] · [[Master Equation]]
- [[Kalman Filter]]

## Related sources
- Previous lecture: [[UR L19 - Stochastic Dynamics]]
- Next lecture: [[UR L21 - Robust Policies]] (worst-case analysis tools under bounded uncertainty)

> For details, see the original: `source_path`.
