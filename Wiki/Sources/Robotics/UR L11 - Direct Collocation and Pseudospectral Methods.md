---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.8210-Underactuated Robotics/lecture_11_trajopt2_claude]]"
authors: Russ Tedrake
venue: MIT 6.8210 Underactuated Robotics (Spring 2024)
date: 2024
tags: [course, robotics, control]
updated: 2026-06-08
---
## TL;DR
Advanced trajectory optimization: more refined transcription methods (direct collocation, pseudo-spectral methods) and tailored solvers that exploit temporal structure (iLQR/DDP), plus practical topics such as SQP, warm starting, and local vs. global optima.

## Key Contributions / Claims
- **Direct Collocation**: states use piecewise cubic Hermite splines and inputs are piecewise linear; a **collocation constraint** $\dot\bx(t_c)=f(\bx(t_c),\bu(t_c))$ is imposed at the interval midpoint, which is equivalent to Simpson integration (third-order accuracy), with about two function evaluations per segment. Drake wraps this as `DirectCollocation`.
- **Pseudo-spectral methods**: replace piecewise polynomials with a few high-order **global polynomials**; a Lagrange interpolation basis ($\phi_i(t_j)=\delta_{ij}$ at the collocation points) + Gauss-Lobatto (Chebyshev) collocation points avoid the Runge phenomenon; $p$-type spectral convergence, but it is still local optimization. For infinite horizons, time remapping + Gauss-Radau collocation points can be used.
- iLQR: linearize the dynamics and quadratize the cost, then backward Riccati + forward simulation; DDP uses a second-order approximation of the dynamics (much of the literature confuses the two).
- SQP (SNOPT/IPOPT): linearized constraints + quadratized objective, BFGS quasi-Newton Hessian, automatic differentiation (forward mode) to supply gradients; backpropagation corresponds to the adjoint equations.
- Warm starting and time shifting are used for real-time MPC; numerical landscape engineering (e.g., using squared distance instead of distance to avoid gradient singularities) is as important as the initial guess.
- Root cause of local optima: going around an obstacle is a discrete topological choice (strong local minima); GCS (Graphs of Convex Sets) is a step toward global methods.

## Involves
- Entities: [[Russ Tedrake]] · [[Drake]]
- Concepts: [[Trajectory Optimization]] · [[Direct Collocation]] · [[Linear Quadratic Regulator (LQR)]]

## Related sources
- Previous lecture: [[UR L10 - Trajectory Optimization and Direct Transcription]] · Next lecture: [[UR L12 - Trajectory Stabilization and TVLQR]]
- Related: [[RM L11 - Motion Planning (Optimization-Based)]]

> For details, see the original: `source_path`.
