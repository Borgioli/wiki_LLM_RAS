---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.4210-Robotic Manipulation/lecture_04_pick_place2_claude]]"
authors: Russ Tedrake
venue: MIT 6.4210 Robotic Manipulation (Fall 2023)
date: 2023
tags: [course, robotics, manipulation, kinematics]
updated: 2026-06-08
---

## TL;DR

[[Pick and Place]], Part 2: laying the mathematical foundations for differential inverse kinematics. It systematically compares the various representations of 3D rotation (Euler angles / axis-angle / quaternions), introduces spatial velocity (twist) as the canonical representation of differential rotation, builds the geometric Jacobian $V^G=J^G(q)v$, and solves for joint velocities using the pseudoinverse, while also revealing singularities and redundancy.

## Key Contributions / Claims

- **Why use [[Differential Inverse Kinematics]]**: the global forward kinematics $f^G_{kin}(q)$ is highly nonlinear, and its inverse solution is non-unique or does not exist; however, given the current $q$, end-effector velocity and joint velocity have an **instantaneously linear** relationship that can be solved with linear algebra. Pipeline: ${}^WX^G(t)\to V^G\to v\to q$.
- **Spectrum of rotation representations**: rotation matrix (9 numbers, over-parameterized, GPU-friendly); Roll-Pitch-Yaw (3 numbers, gimbal-lock singularity); axis-angle (3 numbers, singularity at zero angle, interpolation-friendly); unit quaternion (4 numbers + 1 constraint, no singularities, SLERP). It has been proven that 3 numbers cannot represent SO(3) without singularities; at least 4 numbers are required.
- **$\dot q\neq v$**: for a floating base, $q$ is stored with a quaternion (7-dimensional), while $v$ uses angular velocity (6-dimensional), which requires `MapQDotToVelocity`/`MapVelocityToQDot`.
- **Spatial velocity/twist** ${}^AV^B_C=[\omega;v]\in\mathbb{R}^6$: angular velocities expressed in the same frame can be added directly, whereas composition of linear velocities includes a cross-product term ${}^Av^C={}^Av^B+{}^Bv^C+{}^A\omega^B\times{}^Bp^C$; differentiating a pose trajectory directly yields the twist.
- **Singularity = a mathematical problem of the controller, not a physical fault of the robot**: the two-link example proves that the robot can pass smoothly through a singular configuration (end-effector velocity is zero but acceleration is nonzero); the metric to monitor is the **minimum singular value** $\sigma_{\min}$ (not the rank), and as $\sigma_{\min}\to0$ the pseudoinverse gives $\|v\|\to\infty$. The manipulability ellipsoid = a geometric visualization of the singular values of $J$.
- **Redundancy and null space**: the 7 joints of the iiwa control a 6-dimensional end effector → 1-dimensional null space; the pseudoinverse gives the minimum-norm solution; the null-space projection $P=I-J^+J$ accomplishes secondary tasks such as joint centering without disturbing the primary task. Damped pseudoinverse (DLS) is included to prevent blow-up.

## Involves

- Entities: [[Russ Tedrake]] · [[Drake]] · [[iiwa]]
- Concepts: [[Rigid Body Transforms]] · [[Inverse Kinematics]] · [[Differential Inverse Kinematics]] · [[Pick and Place]]

## Related sources

- Previous lecture: [[RM L03 - Spatial Representations and Pose Transforms]] · Next lecture: [[RM L05 - Inverse Kinematics as Optimization]]

> For details, see the original text: `source_path`.
