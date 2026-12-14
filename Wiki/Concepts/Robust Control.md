---
type: concept
aliases: [Robust Control, H∞]
domains: [Robotics]
tags: [concept, control, robust, uncertainty]
updated: 2026-06-08
sources: 2
---
**Robust Control** is the paradigm of synthesizing controllers under **worst-case uncertainty**: the uncertainty is characterized as a bounded set $w \in \mathcal{W}$ (rather than a probability distribution), and the goal is to provide performance/stability guarantees for all disturbances in that set.

## Why It Matters
- In real engineering, **bounds** such as "wind speed does not exceed 35 mph" are often easier to obtain and to operationalize than an exact disturbance distribution.
- It provides hard guarantees: one can prove that the system will not crash into a mountain or lose stability under bounded disturbances -- a strict requirement for safety-critical tasks.
- It has a rich set of tools: polytopic dynamics propagation, Tube MPC (wrapping an invariant "tube" around the nominal trajectory), dissipation inequalities and $L_2$ gain, and robust LQR / $\mathcal{H}_\infty$ control, which turn the "worst case" into convex problems solvable as SDPs / LMIs.

## vs.
- Difference from [[Stochastic Optimal Control]]: stochastic control uses a probability distribution $p_w(w)$ to minimize the **expected** cost and fully exploits statistical information; robust control uses only a bounded set and guarantees the **worst case**, which is safer but usually more conservative.
- The $L_2$ gain bound (dissipation inequality) is a "relative worst case" between the two, less conservative than a pure robust bound.

## Related
- [[Stochastic Optimal Control]]
- [[Model Predictive Control (MPC)]]
- [[Linear Quadratic Regulator (LQR)]]
- [[Lyapunov Stability]]
- [[Kalman Filter]]
- [[Uncertainty Quantification]]

## Appears in
- [[UR L20 - Stochastic Optimal Control]]
- [[UR L21 - Robust Policies]]
