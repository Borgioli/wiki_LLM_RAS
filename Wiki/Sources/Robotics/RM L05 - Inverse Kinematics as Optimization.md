---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.4210-Robotic Manipulation/lecture_05_pick_place3_claude]]"
authors: Russ Tedrake
venue: MIT 6.4210 Robotic Manipulation (Fall 2023)
date: 2023
tags: [course, robotics, manipulation, optimization]
updated: 2026-06-08
---

## TL;DR

The third lecture on [[Pick and Place]] makes a key turn: it recasts the pseudoinverse from a "magic black box" into a **least-squares optimization problem**, which makes it natural to add joint velocity/position/acceleration limits to a quadratic program (QP), and uses a secondary objective in the null space to exploit redundancy. It closes the pick-and-place control loop and introduces Drake's `DifferentialInverseKinematics`.

## Key contributions / claims

- **Pseudoinverse = closed-form least-squares solution**: $v^*=[J^G]^+V^{G_d}$ is the solution of $\min_v\|J^G v-V^{G_d}\|_2^2$. Seeing this is the foundation of the whole lecture: once the cost function is visible, adding constraints comes naturally.
- **Geometry of singularities**: in the scalar case $\min_x(ax-b)^2$, as $a\to0$ the parabola flattens and the minimizer $b/a\to\infty$; the matrix generalization is $J^TJ=V\Sigma^T\Sigma V^T$, where the smallest singular value approaching zero corresponds to the bowl flattening and the solution going to infinity. Look at $\sigma_{\min}$ rather than the rank.
- **Constraints must go into the optimization**: solving first and then clipping joint by joint (clip-after-solve) is suboptimal; a convex QP with velocity/position/acceleration constraints finds the global optimum within the feasible set, giving more predictable trajectories. Position/acceleration constraints are linearized via the first-order Euler approximation $q_{n+1}\approx q+hv_n$ ($N{=}1$ keeps $q$ constant).
- **Drake MathematicalProgram**: decision variables + quadratic cost + linear constraints, solved in microseconds, so it can be called at every step of the control loop.
- **Null-space task prioritization**: redundancy is both a gift and a responsibility; null-space projection $P=I-J^+J$, with a secondary joint-centering objective $\epsilon\|P(v_n-K(q_0-q))\|^2$, where $\epsilon\approx0.01$ is an empirical value (the two objectives compete when constraints are present). It can be cascaded into multiple levels (30-DoF humanoid).
- **Drake LP formulation**: $\max\alpha$ s.t. $J^Gv_n=\alpha V^{G_d},\,0\le\alpha\le1$: the direction is locked, so the robot may only slow down, never deviate; $v_n{=}0,\alpha{=}0$ is always feasible (the worst case is merely stopping, and no illegal command is sent).
- Enumerates failure modes: blow-up at singularities, trajectory deviation caused by joint limits saturating independently, lagging behind in open loop when $\alpha<1$, and drift from a mistuned $\epsilon$.

## Involves

- Entities: [[Russ Tedrake]] · [[Drake]] · [[iiwa]]
- Concepts: [[Inverse Kinematics]] · [[Differential Inverse Kinematics]] · [[Pick and Place]] · [[Model Predictive Control (MPC)]]

## Related sources

- Previous lecture: [[RM L04 - Rotation Representations and Spatial Velocity]] · Next lecture: [[RM L06 - Grasp Selection and Force Closure]]
- Cross-course: [[UR L17 - Mixed-Integer Programming and Obstacle Avoidance]] (application of mathematical programming to planning)

> For details, see the original: `source_path`.
