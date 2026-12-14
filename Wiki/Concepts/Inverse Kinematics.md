---
type: concept
aliases: [Inverse Kinematics, IK, Differential IK, Jacobian Pseudoinverse, Differential Inverse Kinematics]
domains: [Robotics, Surgery Robotics]
tags: [concept, manipulation, kinematics, optimization]
updated: 2026-10-25
sources: 16
---
**Inverse Kinematics (IK)** solves for the joint configuration or joint velocities that achieve a desired end-effector pose/velocity. It is the bridge that turns "planning in end-effector space" into "joint commands" the robot can execute. Forward kinematics $X^G=f_{\text{kin}}(q)$ gives $q\to$ pose; IK solves the inverse problem, which is in general nonlinear and nonconvex, and may have multiple solutions or none.

## Why it matters
- **Differential IK**: from the geometric Jacobian $V^G=J^G(q)\,v$, the desired end-effector velocity is inverted through the **Moore-Penrose pseudoinverse** $v=[J^G]^+V^{G_d}$. The pseudoinverse is the analytical solution (via SVD) of the least-squares problem $\min_v\|J^Gv-V^{G_d}\|^2$, and gives the minimum-norm solution under redundancy.
- **Singularities**: as $\sigma_{\min}(J)\to0$ (e.g., two links fully extended), $\|J^+\|\to\infty$ and joint velocities blow up; the smallest singular value is a better measure of proximity to a singularity than "rank".
- **IK as constrained optimization**: once the pseudoinverse is viewed as an optimization, constraints can be added naturally: a **convex QP** with velocity/position/acceleration limits, or joint centering via null-space projection (exploiting redundant degrees of freedom).
- Global IK (reaching an arbitrary pose) is a **nonconvex** problem, sharing with motion planning the same local-minimum difficulty of "go around to the left or to the right".


## Prerequisites

- [[Forward Kinematics]] → (this concept)

The only prerequisite, but the relationship is much stronger than "related": IK solves for precisely $f^{-1}$, and with the Jacobian $J=\partial f/\partial q$, the pseudoinverse of differential IK, the singularity criterion ($\sigma_{\min}(J)\to 0$), and null-space projection are **all products of differentiating the FK map**. Establish $f$ first, then talk about inverting it.

## Variants / Lineage
- **Pseudoinverse controller**: simple, but unstable near singularities and ignores physical joint limits.
- **Constrained differential IK (QP)**: Drake `DifferentialInverseKinematics`, which supports a direction-preserving formulation (stops rather than deviates when it cannot move along the desired direction).
- **IK as nonlinear programming**: when an exact joint solution is required, it is solved as a constrained optimization in `MathematicalProgram`.

## vs.
- Relationship to [[Sampling-Based Motion Planning]] / [[Trajectory Optimization]]: IK solves for a single-point configuration and often serves as a keyframe seed or constraint for motion planning/trajectory optimization.

## Related
- [[Rigid Body Transforms]]
- [[Trajectory Optimization]]
- [[Sampling-Based Motion Planning]]
- [[Differential Inverse Kinematics]]
- [[Position-Based Visual Servoing (PBVS)]]
- [[Whole-Body Control (WBC)]]
- [[Forward Kinematics]]

## Appears in
- [[RM L04 - Rotation Representations and Spatial Velocity]]
- [[RM L05 - Inverse Kinematics as Optimization]]
- [[RM L11 - Motion Planning (Optimization-Based)]]
- [[RM L03 - Spatial Representations and Pose Transforms]]
- [[RM L07 - Geometric Perception and Depth Sensing]]
- [[RM L15 - Arm Control and Inverse Dynamics]]
- [[Overcoming Imperfect Kinematics via Sim-to-Real Visuomotor Learning]] — "IK Replay" as an open-loop baseline: demonstration trajectories replayed through dVRK IK achieve 20/20 at the original position but 0/20 with a ±4 cm translation, exposing the configuration-dependent error of the kinematic model
- [[Preserving Operator Intent Under Actuation Constraints]] — direct pseudoinverse IK does not guarantee motor feasibility; it is replaced by a constrained QP with execution progress $\alpha$ (task scaling), with motor velocity / torque constraints written back into joint space via the transmission matrix $B$

## Next

- [[Trajectory Optimization]] —— IK only solves for a single-point configuration; taking "a sequence of configurations" as decision variables and adding dynamics constraints leads to trajectory optimization.
- [[Sampling-Based Motion Planning]] —— another path: global IK and motion planning share the same nonconvex difficulty ("go around to the left or to the right"), and sampling methods are the mainstream means of getting around it.
- [[Whole-Body Control (WBC)]] —— here the null space of the redundant degrees of freedom is put to systematic use (layering of primary + secondary tasks).
