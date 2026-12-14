---
type: concept
aliases:
  - LQR
  - Riccati
  - Time-Varying LQR (TVLQR)
  - TVLQR
  - Linear Quadratic Regulator
domains:
  - Robotics
  - Qualifying Exam
tags:
  - concept
  - control
  - optimal-control
updated: 2026-08-03
sources: 15
---

The **Linear Quadratic Regulator (LQR)** is the closed-form special case of [[Dynamic Programming|dynamic programming]] for **linear systems + quadratic costs**. For $\dot x = Ax+Bu$ and $\ell=x^TQx+u^TRu$, assume the value function has the quadratic form $J^*=x^TSx$; after substituting it into the [[Hamilton-Jacobi-Bellman Equation|HJB]], $S$ satisfies the **algebraic Riccati equation**, and the optimal control is linear state feedback

$$u^* = -R^{-1}B^TS\,x = -Kx.$$

It is the most mature optimal control method: it requires no discretization, scales to high dimensions, is globally optimal within the linear-quadratic framework, and can even directly stabilize the linearized model of an [[Underactuation|underactuated]] system.

## Why It Matters

- **The quadratic value assumption can be verified analytically**: substituting $J^*=x^TSx$ back into the HJB yields the Riccati equation, a textbook application of the HJB sufficiency theorem.
- **Local controller for nonlinear systems**: Taylor-linearize the dynamics at an equilibrium point and solve for the LQR gain $K$ to stabilize the system in a neighborhood of the fixed point (e.g., Cart-Pole inverted balancing); the region of validity is finite, and the region of attraction can be estimated using [[Region of Attraction]].
- **A numerical stress test for interfacing with modern deep RL**: undiscounted infinite-horizon value iteration exposes a divergence trap on LQR, which must be fixed with a discount factor $\gamma$ or optimal input sampling.


## Prerequisites

- [[Manipulator Equations]] → [[Dynamic Programming]] → [[Hamilton-Jacobi-Bellman Equation]] → (this concept)

The three prerequisites provide, respectively, the controlled plant, the principle of optimality, and the continuous-time form. **The order is especially important**: the derivation of LQR is "substitute the guess $J^*=x^TSx$ back into the HJB, find that it is self-consistent, and thereby obtain the Riccati equation". Without the HJB first, there is nowhere to make this substitution, and LQR degenerates into a formula whose origin you cannot remember.

## Variants / Lineage

- **Algebraic Riccati (CARE/DARE)**: infinite horizon, constant gain $K$.
- **Finite-horizon differential Riccati**: integrating backward in time yields a **time-varying gain** $K(t)$.
- **TVLQR (time-varying LQR)**: linearize along a nominal trajectory to obtain $K(t)$ for **trajectory stabilization**; this is the standard way to stabilize the open-loop trajectory output by [[Trajectory Optimization]].
- **Transverse LQR**: designed in the transverse coordinates of a [[Limit Cycle|limit cycle]] to achieve orbital stabilization.

## vs.

- Versus [[Trajectory Optimization]]: constrained LQR is equivalent to a QP; the optimal policy of explicit MPC is piecewise linear, but the number of facets grows exponentially with dimension.

## Related

- [[Dynamic Programming]] — LQR is its closed-form special case
- [[Hamilton-Jacobi-Bellman Equation]] — the starting point of the derivation
- [[Trajectory Optimization]] — TVLQR is used for trajectory stabilization
- [[Region of Attraction]] — estimating the region of validity of an LQR controller
- [[Kalman Filter]]
- [[Temporal-Difference Learning]]
- [[Value Function]]

## Appears in

- [[UR L06 - Value Iteration and LQR]]
- [[UR L12 - Trajectory Stabilization and TVLQR]]
- [[UR L15 - Contact and the SLIP Model]]
- [[RM L20 - Policy Gradients and PPO]]
- [[UR L04 - HJB Equation]]
- [[UR L05 - Acrobot and Cart-Pole]]
- [[UR L10 - Trajectory Optimization and Direct Transcription]]
- [[UR L11 - Direct Collocation and Pseudospectral Methods]]
- [[UR L18 - Sampling-Based Planning]]
- [[UR L20 - Stochastic Optimal Control]]
- [[UR L21 - Robust Policies]]
- [[UR L22 - Output Feedback and POMDPs]]
- [[UR L23 - Feedback Motion Planning and Funnels]]
- [[UR L24 - Imitation Learning Wrap-Up]]
- [[QE Control Systems|QE Control Systems (2024)]] -- Problem 3 performs state feedback by **specifying poles** rather than using a quadratic cost, making it the contrasting counterpart to LQR: pole placement maps directly to time-domain specifications but the gains may be very large (here $k_1=155$), whereas LQR automatically trades off control effort.

## Next

- [[Lyapunov Stability]] -- LQR is only valid in a neighborhood of the equilibrium point; "how large that neighborhood is" must be estimated using [[Region of Attraction]], which in turn is built on Lyapunov functions.
- [[Trajectory Optimization]] -- TVLQR is its most common use: linearizing along a nominal trajectory for stabilization, i.e., the stabilization backend for open-loop trajectories.
- [[Model Predictive Control (MPC)]] -- the modern form after adding constraints and receding-horizon replanning.
