---
type: concept
aliases: [Force Control, Impedance Control, Admittance Control, Hybrid Force-Position, Hybrid Motion-Force Control]
domains: [Robotics]
tags: [concept, manipulation, control, contact]
updated: 2026-10-25
sources: 8
---
**Force Control** is a design philosophy fundamentally different from position control: instead of tracking position, it **deliberately regulates contact forces**. It is naturally robust to uncertainty in environment geometry (edge following, peg-in-hole insertion, box flipping), and it is a key step from "robot kinematics" to "robot manipulation".

## Why It Matters
- **Limitations of position control**: when a high-gain stiff robot makes contact, small deviations between the trajectory and the true contact geometry produce very large forces that damage the object or the robot, so extremely precise fixturing is required.
- Under quasi-static conditions, the contact force is determined directly by the control input, $f^{F_c}=-\tau_g-u$; when not in contact, the robot automatically approaches along the desired force direction and establishes contact, which makes it robust to uncertainty in the contact point location.
- Friction cone constraints plus PID feedback form a **constrained QP** that uses the contact force as the control variable to accomplish contact tasks such as box flipping, with robustness to errors in geometry/mass estimates.
- **Passivity guarantee**: the robot behaves as a passive spring-damper system that injects no energy when interacting with a passive environment → provably stable. This is the basis of safety certification for collaborative robots (cobots) (hence the integral term is disabled in stiffness control).


## Prerequisites

- [[Manipulator Equations]] → [[Contact Mechanics]] → (this concept)

[[Contact Mechanics]] is a hard prerequisite: the core constraint in force control is the friction cone, and the friction cone comes from the contact model, not from controller design. Skipping it leads one to treat the constraints in the "constrained QP" as arbitrary engineering heuristics and to miss that they are physics.

## Variants / Lineage
- **Direct force control**: explicitly specify the desired contact force and solve for the actuator commands.
- **Indirect (impedance/stiffness) control**: program the interaction dynamics (virtual spring-damper $m\ddot{\tilde q}+K_d\dot{\tilde q}+K_p\tilde q=f^c$) and let the contact force emerge naturally; impedance control also reshapes the effective inertia (in practice it is mostly approximated as stiffness control).
- **Admittance control**: the dual of impedance control. A force sensor drives position corrections; used for position-controlled robots + F/T sensors.
- **Hybrid force-position control**: different degrees of freedom are force-controlled or position-controlled separately (e.g., polishing/assembly with force control in the normal direction and position control in the tangential directions).
- **Operational space control**: full dynamics control in end-effector space (Cartesian mass matrix $M_E=(JM^{-1}J^T)^{-1}$ + null-space projection).

## vs.

- **vs. position control**: **a fundamental divergence in design philosophy, not a difference in parameters.** Position control implicitly assumes that the environment geometry is known, so a model error of a few millimeters at contact gets amplified by the high-gain servo into an enormous contact force; force control treats the contact force directly as the controlled variable and is therefore naturally robust to uncertainty in the contact point location. Switching between the two across free space and contact states is the problem that hybrid force-position control sets out to solve.
- **vs. [[Compliance]]**: force control specifies **force**, whereas compliance specifies **the relationship between force and displacement** (stiffness). Pure force control accelerates out of control in free space (nothing pushes back), and pure position control pushes rigidly on contact. Compliance is the continuous spectrum between the two, and it is what contact-rich tasks actually need.
- **vs. impedance control vs. admittance control**: the three are often confused. Impedance control **takes in displacement and puts out force** (suited to backdrivable force-controlled robots); admittance control **takes in force and puts out displacement** (suited to position-controlled robots + a wrist F/T sensor). The choice is dictated by hardware, not preference: industrial arms with high reduction ratios can only use admittance control.
- **vs. [[Contact Mechanics]]**: the latter describes **how contact happens** (friction cones, complementarity constraints) and is a modeling problem; this page is about **how to apply force** and is a control problem. The friction cone appears here as a constraint of the QP and is not a product of this page.

## Related
- [[Contact Mechanics]]
- [[Manipulator Equations]]
- [[Dexterous Manipulation]]
- [[Inverse Kinematics]]
- [[Human-Robot Collaboration (HRC)]]
- [[Compliance]]

## Appears in
- [[RM L14 - Force Control]]
- [[RM L15 - Arm Control and Inverse Dynamics]]
- [[RM L02 - Robot Hardware and Motor Control]]
- [[RM L06 - Grasp Selection and Force Closure]]
- [[RM L23 - Soft Robotics and Tactile Sensing]]
- [[CW-WAM]] — the learned WAM outputs only the **force reference**, and a classical 20 Hz admittance controller handles feedback (the hand-tuned diagonal $S$ is the hybrid force-position selection matrix): square-peg force reference RMSE 4.84 → 2.75 N, with success rate unchanged. The reference is indexed by **spatial progress** rather than time. ⚠️ The compliant directions and gains are all hand-tuned: what the model learns is the force magnitude and its time profile, not the control law

## Next

- [[Compliance]] — force control specifies **force**, while compliance specifies **the relationship between force and displacement**; the latter is what contact-rich tasks actually need.
- [[Human-Robot Collaboration (HRC)]] — where the passivity argument is put into practice: safety certification of collaborative robots is built precisely on "injecting no energy into the environment" (which is also why the integral term is disabled in stiffness control).
- [[Quasi-Direct Drive]] — the hardware-side counterpart: however good the control law, the transmission chain must still be able to deliver force outward and transmit external forces back.
