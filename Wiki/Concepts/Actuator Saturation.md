---
type: concept
aliases: [Input Saturation, Actuator Limits, Motor Saturation, Anti-Windup, Integral Saturation, Integrator Windup]
domains: [Robotics]
tags: [concept, control, saturation, teleoperation]
updated: 2026-10-25
sources: 2
---

**Actuator Saturation**: actuators (motor velocity / torque / current) have physical upper limits; when the command computed by the controller exceeds them, it is clipped, and the input actually applied ≠ the command. This quietly turns a linear closed loop into a nonlinear system, with two typical consequences: **windup** (the integrator or reference trajectory keeps accumulating error during saturation, then chases hard once released → overshoot / torque spikes) and **direction distortion** (with coupled multiple inputs, per-channel clipping changes the resultant direction).

## Why It Matters / Motivation
- **What problem it addresses**: control design ([[PID Control]], impedance, teleoperation mapping) assumes by default that the actuator can deliver whatever it is asked; once saturation occurs, the premise of these derivations no longer holds. Anti-windup and "feasibility projection" were developed to fill this gap.
- **What happens without it (if saturation is not handled)**: the I term, or an integrated reference, keeps growing during saturation, and at the moment of release $K_p\times$error = a jump — precisely the unacceptable "jerk" in surgical or human-robot contact scenarios; on **coupled transmissions** (differential wrists, cable drives), per-motor clipping also makes the end effector move in the wrong direction.

## Prerequisites
- [[PID Control]] → [[Inverse Kinematics]] → (this concept). Only after understanding why the I term of PID winds up can you see that "the reference trajectory integrates only the feasible velocity" is the same trick; only after understanding the linear mapping of the Jacobian / transmission matrix can you see why a box constraint in motor space is deformed in joint space (a diamond on a differential wrist).

## Variants / Lineage
- **Classical anti-windup**: stop integrating during saturation (conditional integration) or back-calculation.
- **Coordinated saturation / task scaling**: all channels are scaled by the same ratio, which preserves direction under a linear mapping; in teleoperation this is implemented as a constrained QP with a progress variable $\alpha$.
- **Strict priority**: Saturation in the Null Space (SNS, Flacco / De Luca / Khatib) — a redundant robot preserves the primary task direction under saturation, with theoretical guarantees (the soft priority of [[Preserving Operator Intent Under Actuation Constraints]] is a weakened version of it).

## vs.
- Compared with [[Torque Transparency]]: the latter is about whether the actuator can faithfully deliver torque **within its limits**, while this concept is about what happens **once the limit is reached**.
- Compared with joint limits: joint limits constrain the state (position), saturation constrains the input (velocity / torque).

## Related
- [[Teleoperation]] — in master-follower mapping, saturation makes the master command ≠ the follower execution, which in turn contaminates the action labels for imitation learning
- [[Force Control]] — admittance / impedance outer loops likewise need acceleration, velocity and displacement limiting, plus integrator pausing

## Appears in
- [[Preserving Operator Intent Under Actuation Constraints]] — independent per-motor limiting on a differential wrist distorts the pitch:roll ratio; the solution is an actuator-space constrained QP (slow down first, change direction second) + a reference that integrates only the feasible velocity (anti-windup)
- [[CW-WAM]] — the leaky integral term of the 20 Hz admittance outer loop pauses integration when the correction would worsen an already saturated offset, and acceleration / velocity / displacement are limited

## Next
- [[Force Control]] — in contact tasks, saturation handling shows up most often in the outer force loop; only after working out "which directions listen to force and which listen to position" do you know in which subspace to scale.
