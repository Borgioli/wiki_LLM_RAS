---
type: concept
aliases: [Forward Kinematics, FK]
domains: [Robotics, Surgery Robotics]
tags: [concept, kinematics, robotics, transform]
updated: 2026-11-30
sources: 10
---
**Forward Kinematics** computes the end-effector pose $X = f(q)$ directly from the joint variables $q$: it composes the relative transform of each joint successively along the kinematic chain.

## Why it matters

It is the **only unconditionally solvable** half of robotics. Given $q$, the pose is determined and unique: it is just a chain of matrix multiplications, with no singularities, no multiple solutions, and no reachability problems.

**Counterfactual**: without FK, [[Inverse Kinematics]] cannot even be defined, since IK solves precisely for $f^{-1}$, and $f$ must first exist and be differentiable. Simulators ([[MuJoCo]] / [[Isaac Sim]] / [[Drake]]) also rely on it to turn joint states back into geometry before rendering each step; the error signal of [[Position-Based Visual Servoing (PBVS)]] is "visually estimated pose − current pose computed by FK", and neither side can be dispensed with.

In surgical robotics it also plays a calibration role: the joint encoder readings of the [[dVRK (da Vinci Research Kit)]] are passed through FK to obtain the theoretical instrument tip pose, and its deviation from the visual observation is the quantity that [[Calibration]] needs to compensate.

## vs.

- **vs. [[Inverse Kinematics]]**: opposite direction and completely different nature. FK is a single-valued mapping, closed-form, and always has a solution; IK may have no solution (outside the workspace), multiple solutions (infinitely many for redundant arms), or be ill-conditioned near singular configurations. **This asymmetry is the root of almost all control difficulties in robotics**: what we want to specify is the pose, but what we can directly control is the joints.
- **vs. [[Differential Inverse Kinematics]]**: the latter solves a local linearization at the velocity level using the Jacobian $J = \partial f/\partial q$, sidestepping the multiple-solution problem of global IK. And $J$ is exactly the derivative of FK: differential IK is built on top of FK.

## Related

- [[Inverse Kinematics]]: the two are inverse problems of each other
- [[Calibration]] · [[Position-Based Visual Servoing (PBVS)]]: take the FK pose as the reference baseline
- [[dVRK (da Vinci Research Kit)]]
- [[Hand-Eye Calibration]]
- [[Remote Center of Motion (RCM)]]

## Appears in

- [[Surgical Robot Transformer (SRT)]]
SurgPose - Articulated Robotic Surgical Tool Pose Estimation: counterexample evidence: with the PSM's 7 DoF / 18 joints / kinematic chain of over two meters, rigid-body forward kinematics is insufficient to localize the instrument
- [[Scale-aware Monocular Reconstruction via Robot Kinematics and Visual Data in Neural Radiance Fields|KV-EndoNeRF]] — relative poses from kinematics fix the scale of monocular reconstruction
