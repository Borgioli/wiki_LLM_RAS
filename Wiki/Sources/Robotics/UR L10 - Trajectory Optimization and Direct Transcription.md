---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.8210-Underactuated Robotics/lecture_10_trajopt1_claude]]"
authors: Russ Tedrake
venue: MIT 6.8210 Underactuated Robotics (Spring 2024)
date: 2024
tags: [course, robotics, control]
updated: 2026-06-08
---
## TL;DR
Foundations of trajectory optimization. The core paradigm shift: abandon "finding a global policy for all $\bx$" (DP/LQR suffer from the curse of dimensionality) and instead **solve only for the optimal trajectory from a single initial condition $\bx_0$**, so that the parameterization is discretized only along the time dimension and the problem size grows linearly with the state dimension. The focus is on direct transcription, with comparisons to LQR and MPC.

## Key Contributions / Claims
- **From policies to trajectories**: DP grids blow up exponentially as $O(k^n)$; the number of decision variables in trajectory optimization grows linearly as $O(N(n+m))$, at the cost of giving up global optimality.
- **Continuous-time formulation**: $\min\ \ell_f(\bx(t_f))+\int\ell(\bx,\bu)dt$ s.t. $\dot\bx=f(\bx,\bu),\ \bx(t_0)=\bx_0$; the terminal cost can be taken as $\bx^TP\bx$ from infinite-horizon LQR.
- **Direct transcription**: treat all $\bx[\cdot],\bu[\cdot]$ as decision variables and write the dynamics as linear equality constraints → a convex QP for linear systems; natively supports input/state constraints (whereas LQR does not).
- Direct shooting (eliminating $\bx$) has fewer decision variables but is numerically ill-conditioned and destroys the sparsity structure; multiple shooting is a compromise.
- With nonlinear dynamics the formulation is unchanged but convexity is lost → an NLP, solved with SQP (SNOPT), which guarantees only local optimality; the initial guess is critical.
- Minimum-time double integrator: QP feasibility + bisection search over $N$; the gap between $2.84$ and $2.828$ seconds comes from **control parameterization error** (the ZOH staircase), not integration error.
- MPC: receding horizon, executing only the first step; the terminal equality constraint $\bx[N]=\bx^*$ guarantees recursive feasibility, and the optimal cost is a Lyapunov function.

## Involves
- Entities: [[Russ Tedrake]] · [[Drake]]
- Concepts: [[Trajectory Optimization]] · [[Direct Transcription]] · [[Linear Quadratic Regulator (LQR)]] · [[Model Predictive Control (MPC)]]

## Related sources
- Previous lecture: [[UR L09 - Computing Lyapunov Functions (Sum of Squares)]] · Next lecture: [[UR L11 - Direct Collocation and Pseudospectral Methods]]
- Related: [[RM L11 - Motion Planning (Optimization-Based)]]

> For details, see the original text: `source_path`.
