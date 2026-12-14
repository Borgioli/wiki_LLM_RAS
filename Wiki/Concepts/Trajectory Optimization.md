---
type: concept
aliases:
  - TrajOpt
  - Direct Transcription
  - Direct Collocation
  - Trajectory Optimization
domains:
  - Robotics
tags:
  - concept
  - control
  - optimization
  - planning
updated: 2026-08-03
sources: 10
---

**Trajectory Optimization** gives up the ambition of "finding a feedback policy for all initial states" and **only seeks the optimal trajectory starting from a single given initial state $x_0$**, thereby sidestepping the curse of dimensionality of [[Dynamic Programming|dynamic programming]]. The standard problem:

$$\min_{u(\cdot)}\;\ell_f(x(t_f))+\int_{t_0}^{t_f}\ell(x,u)\,dt \quad\text{s.t.}\quad \dot x=f(x,u),\;\text{input/state constraints}.$$

Key benefit: the parameterization discretizes only along the **single dimension of time**, so problem size grows **linearly** with state dimension ($O(N\cdot n)$) rather than exponentially. This is the mainstream engineering approach to controlling high-dimensional underactuated robots.

## Why It Matters

- **Scales to high dimensions**: humans and high-performance robots cannot possibly traverse the entire state space; they only need to plan one good path from the current initial state.
- **Transition from convex to non-convex**: linear dynamics + quadratic cost → QP (convex); general nonlinear dynamics make the constraints non-convex → nonlinear programming (NLP), handled by SQP solvers (such as SNOPT), where the initial guess is critical.
- **Connection to LQR/DP**: once the open-loop trajectory is found, [[Linear Quadratic Regulator (LQR)|TVLQR]] is used to stabilize along it; constrained LQR is itself equivalent to a QP.


## Prerequisites

- [[Manipulator Equations]] → [[Dynamic Programming]] → (this concept)

[[Dynamic Programming]] is a prerequisite for understanding the **motivation** of this page rather than a tool: the entire reason trajectory optimization exists is that DP's curse of dimensionality makes it impossible to find a global policy for high-dimensional systems. So we give up on "all initial states" and solve only for the current one. Without knowing what has been given up, one cannot see how costly this trade-off is.

## Variants / Family

- **Direct Transcription**: both the state sequence and the control sequence are decision variables, the dynamics equations serve as equality constraints, yielding a sparse QP/NLP.
- **Direct Shooting**: only the controls are decision variables, and the states are eliminated by forward simulation; fewer variables but poor numerical conditioning.
- **[[Direct Collocation|Direct collocation]] (Hermite-Simpson)**: states use piecewise cubic splines and inputs use first-order interpolation, with collocation constraints enforcing dynamic consistency.
- **Multiple Shooting**: segmented shooting, a compromise between transcription and single shooting.
- **Pseudospectral**: global orthogonal polynomial basis, high-order spectral accuracy.
- **Contact-implicit / hybrid**: includes complementarity constraints to handle [[Hybrid Dynamical Systems]].

## vs.

- vs. [[Dynamic Programming]]: DP gives a global feedback policy but suffers from the curse of dimensionality; trajectory optimization gives an open-loop trajectory for a single initial state, which can be high-dimensional but is not globally optimal and requires stabilization.
- vs. [[Model Predictive Control (MPC)]]: MPC repeatedly solves trajectory optimization over a receding horizon, turning the open-loop trajectory into an implicit feedback policy.

## Related

- [[Linear Quadratic Regulator (LQR)]] — trajectory stabilization (TVLQR)
- [[Model Predictive Control (MPC)]] — the receding-horizon version
- [[Hybrid Dynamical Systems]] — hybrid trajectory optimization with contact
- [[Mixed-Integer Convex Programming]] — integer variant for discrete modes/obstacle avoidance
- [[Contact-Implicit Trajectory Optimization (CITO)]]
- [[Cross-Entropy Method (CEM)]]
- [[Whole-Body Control (WBC)]]

## Appears in

- [[UR L10 - Trajectory Optimization and Direct Transcription]]
- [[UR L11 - Direct Collocation and Pseudospectral Methods]]
- [[UR L12 - Trajectory Stabilization and TVLQR]]
- [[UR L14 - Trajectory Optimization for Hybrid Systems]]
- [[RM L11 - Motion Planning (Optimization-Based)]]
- [[RM L12 - Motion Planning (Sampling-Based)]]
- [[RM L13 - Mobile Manipulation]]
- [[UR L17 - Mixed-Integer Programming and Obstacle Avoidance]]
- [[UR L18 - Sampling-Based Planning]]

## Next

- [[Linear Quadratic Regulator (LQR)]] —— TVLQR stabilizes along the computed trajectory; the open-loop trajectory itself cannot be executed directly, so this is a necessary back end.
- [[Model Predictive Control (MPC)]] —— repeatedly solves the problem on this page over a receding horizon, turning the open-loop trajectory into an implicit feedback policy.
- [[Sampling-Based Motion Planning]] —— the other, complementary route: optimization methods are wary of non-convex local minima, sampling methods are wary of dimensionality and optimality, and practical systems often chain the two together.
