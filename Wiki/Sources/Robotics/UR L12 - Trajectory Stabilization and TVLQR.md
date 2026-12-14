---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.8210-Underactuated Robotics/lecture_12_traj_stab_claude]]"
authors: Russ Tedrake
venue: MIT 6.8210 Underactuated Robotics (Spring 2024)
date: 2024
tags: [course, robotics, control]
updated: 2026-06-08
---
## TL;DR
Trajectory stabilization: how to turn the open-loop nominal trajectory obtained from [[Trajectory Optimization|trajectory optimization]] into a closed-loop controller that rejects disturbances. The core tool is **time-varying LQR (TVLQR)**: time-varying linearization along the nominal trajectory + finite-horizon Riccati; a time-varying Lyapunov function is then used to quantify the "trajectory funnel", which characterizes the admissible range of initial error.

## Key contributions / claims
- **Open-loop playback is fragile**: in underactuated systems, integration errors/disturbances are amplified exponentially, so that directly replaying $\bu_0(t)$ almost certainly fails even in simulation → feedback is a must.
- **TVLQR**: in the error coordinates $\bar\bx=\bx-\bx_0(t)$, $\dot{\bar\bx}=A(t)\bar\bx+B(t)\bar\bu$ (time-varying linearization); integrating the finite-horizon Riccati differential equation backward yields $S(t),K(t)$; the control law $\bu=\bu_0(t)-K(t)(\bx-\bx_0(t))$ is precomputed offline and extremely lightweight online.
- $\lambda_{\max}(S(t))$ is the trajectory's "difficulty signal": it increases sharply at bottlenecks where control authority is weak (e.g., cart-pole at $\cos\theta=0$), corresponding to the narrowest part of the funnel.
- **Trajectory funnel / time-varying Lyapunov function**: $V(t,\bar\bx)=\bar\bx^TS(t)\bar\bx$, invariant set $\mathcal F(t)=\{V\le\rho(t)\}$; the generalized invariance condition $\dot V\le\dot\rho$ allows the funnel to expand.
- SOS + time sampling to verify the maximal funnel $\rho(t)$; one can only prove convergence to a small tube around the trajectory (the trajectory itself has numerical dynamics violations).
- Case study: a fixed-wing UAV imitating bird perching (post-stall flat-plate aerodynamics), where TVLQR automatically produces nontrivial compensations such as diving/pulling up early; developed further into LQR-Trees.
- Limitations: relies on time synchronization (clockwork), and freezing/lagging destroys stability → periodic systems require phase coordinates. iLQR reveals the duality between stabilization and trajectory optimization.

## Involves
- Entities: [[Russ Tedrake]] · [[Drake]]
- Concepts: [[Linear Quadratic Regulator (LQR)]] · [[Time-Varying LQR (TVLQR)]] · [[Lyapunov Stability]] · [[Region of Attraction]] · [[Sums-of-Squares Optimization]] · [[Feedback Motion Planning]]

## Related sources
- Previous lecture: [[UR L11 - Direct Collocation and Pseudospectral Methods]] · Next lecture: [[UR L13 - Walking and Limit Cycles]]
- Related: [[UR L23 - Feedback Motion Planning and Funnels]] · [[RM L15 - Arm Control and Inverse Dynamics]]

> For details, see the original: `source_path`.
