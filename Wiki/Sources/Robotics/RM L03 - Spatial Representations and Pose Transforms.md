---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.4210-Robotic Manipulation/lecture_03_pick_place1_claude]]"
authors: Russ Tedrake
venue: MIT 6.4210 Robotic Manipulation (Fall 2023)
date: 2023
tags: [course, robotics, manipulation, kinematics]
updated: 2026-06-08
---

## TL;DR

The first lecture of the [[Pick and Place]] trilogy, and the one most worth mastering in the whole semester: it establishes a rigorous mathematical language for describing rigid-body poses (Monogram notation + spatial algebra), uses it to derive the keyframe poses for grasping/placing, and gives a first look at forward kinematics and the Jacobian. Tedrake stresses that kinematics bugs almost always come from notational confusion (frames swapped, transforms composed in the wrong order).

## Key Contributions / Claims

- **Monogram notation**: position ${}^Ap^C_F$ (measured from A to C, expressed in F), rotation ${}^BR^A$, pose ${}^BX^A$; the "point of measurement origin" and the "expressed-in frame" are two independent concepts; in code, write `p_BA_C` / `X_BA`.
- **Spatial algebra (endpoint-matching rules)**: position addition ${}^Ap^B_F+{}^Bp^C_F={}^Ap^C_F$; changing the expressed-in frame needs only a rotation matrix ${}^Ap^B_G={}^GR^F\,{}^Ap^B_F$; rotation/transform composition ${}^AX^B{}^BX^C={}^AX^C$, inverse $[{}^AX^B]^{-1}={}^BX^A$ (rotation inverse = transpose, transform inverse ≠ transpose).
- **Camera → world coordinates**: $p^{P_i}=X^C\cdot{}^Cp^{P_i}$; its inverse ${}^CX^W$ is the camera **extrinsics**, which recur throughout the course.
- **Deriving keyframe poses**: spatial-algebra chains such as ${}^WX^{G_{grasp}}={}^WX^O\cdot[{}^{G_{grasp}}X^O]^{-1}$ yield the pregrasp/grasp/place poses; clearance frames (pregrasp/preplace) are not optional but a physical necessity (a lesson Tedrake learned when omitting them caused the gripper to crash and break).
- **Forward kinematics and the kinematic tree**: $X^G=f^G_{kin}(q)$, multiplied in a chain along the tree; adding a rigid body = adding 6 degrees of freedom, adding a joint = removing degrees of freedom (a weld = removing all 6). A floating-base object has $q\in\mathbb{R}^7$ (position 3 + quaternion 4) but $v\in\mathbb{R}^6$, hence $\dot q\neq v$.
- Geometric Jacobian $V^G=J^G(q)v$ (for the iiwa it is $6\times7$, a fat matrix → redundancy), leading to the pseudoinverse controller and singularities (see L04/L05 for details).

## Involves

- Entities: [[Russ Tedrake]] · [[Drake]] · [[iiwa]]
- Concepts: [[Rigid Body Transforms]] · [[Inverse Kinematics]] · [[Pick and Place]] · [[Robot Manipulation]]

## Related sources

- Previous lecture: [[RM L02 - Robot Hardware and Motor Control]] · Next lecture: [[RM L04 - Rotation Representations and Spatial Velocity]]
- Same topic: [[RM L05 - Inverse Kinematics as Optimization]] (conclusion of the pick-place trilogy)

> For details, see the original: `source_path`.
