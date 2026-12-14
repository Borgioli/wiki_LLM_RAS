---
type: concept
aliases: [Rigid Body Transforms, Spatial Algebra, Pose, SE(3), Rotation Matrix, Quaternion, Spatial Velocity, Quaternion Kinematics]
domains: [Robotics]
tags: [concept, manipulation, kinematics]
updated: 2026-06-08
sources: 6
---
**Rigid Body Transforms** are the mathematical language for describing the position and orientation of rigid bodies and for composing/converting them between different coordinate frames; they are the foundation of robotic manipulation. Tedrake stresses that the vast majority of kinematics errors are not algorithmic errors but **notational confusion**, and therefore adopts **Monogram notation** ${}^Ap^C_F$ (measured from $A$ to $C$, expressed in $F$), ${}^BR^A$, and ${}^BX^A$ to make explicit the three layers of meaning: "measurement origin / target point / expressed-in frame."

## Why It Matters
- **The three rules of spatial algebra** make frame operations as mechanical as ordinary algebra: position addition (endpoints join, same frame), changing the expressed-in frame with a rotation matrix (no origin offset needed), and composition and inversion by "joining endpoints" $\,{}^AX^B\cdot{}^BX^C={}^AX^C$, $[{}^AX^B]^{-1}={}^BX^A$.
- They are a unified tool for deriving pick-and-place keyframe poses (pregrasp/grasp/place) and for transforming point clouds from the camera frame to the world frame (camera extrinsics).
- **Spatial velocity (twist)** ${}^AV^B_C=[\omega;\,\mathrm{v}]\in\mathbb{R}^6$ is structurally symmetric with **spatial force (wrench)**, providing a unified 6-dimensional representation for differential kinematics and contact force analysis.
- **The key invariant $\dot q\neq v$**: a floating base uses a 7-dimensional configuration (including a 4-dimensional unit quaternion) but a 6-dimensional velocity (including a 3-dimensional angular velocity), so conversions such as `MapQDotToVelocity` are needed; this is a common point of confusion in Drake.

## Variants / Lineage
- **Lineage of rotation representations**: rotation matrix (SO(3), 9 parameters with 6 constraints, no singularities); Roll-Pitch-Yaw (3 parameters, suffers from gimbal lock); axis-angle (3 parameters, singularity at zero angle, convenient for interpolation); unit quaternion (4 parameters with 1 constraint, no singularities, Slerp-friendly, double cover $q/-q$).
- Rotations **cannot be linearly interpolated** (SO(3) is a manifold); **Slerp** (along the geodesic) must be used.

## vs.
- Difference from [[Inverse Kinematics]]: rigid body transforms are the forward description (how poses/velocities compose), whereas IK is the inverse problem (finding joint angles/velocities that achieve a desired end-effector pose).

## Related
- [[Inverse Kinematics]]
- [[Manipulator Equations]]
- [[Contact Mechanics]]

## Appears in
- [[RM L03 - Spatial Representations and Pose Transforms]]
- [[RM L04 - Rotation Representations and Spatial Velocity]]
- [[RM L09 - Contact Simulation and Spatial Forces]]
- [[RM L17 - Deep Perception and Pose Estimation]]
