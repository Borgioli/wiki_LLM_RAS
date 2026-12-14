---
type: concept
aliases: [Compliance]
domains: [Robotics, Surgery Robotics]
tags: [concept, control, contact, hardware, impedance]
updated: 2026-10-28
sources: 3
---
**Compliance** is a robot's ability to "give way" when subjected to an external force: displacement and external force are related by a finite stiffness, rather than the robot rigidly holding its position command.

## Why it matters

The implicit assumption of position control is that the environment is completely known: specify a trajectory, track it with servos, and drive the error to zero. Once the robot touches a real object, this assumption collapses: a few millimeters of model error turns into enormous contact forces, because a stiff servo will "push" its way in.

**Counterfactual**: without compliance, no contact-rich task is feasible. Assembly, wiping, deformable object manipulation, and human-robot coexistence ([[Human-Robot Collaboration (HRC)]]) all depend on it; soft-tissue retraction in surgery even more so, since rigid execution amounts to tearing.

## Variants / lineage: where compliance comes from

| Source | Mechanism | Cost |
|---|---|---|
| **Passive mechanical compliance** | Series elastic actuators (SEA), soft materials in the robot body itself | Limited bandwidth; stiffness cannot be tuned online |
| **Backdrivable transmission** | [[Quasi-Direct Drive]]: low gear ratio + high torque density, mechanically transparent by nature | Requires large motors and high current; **does not by itself produce compliant behavior, it only gives the controller something to work with** |
| **Active impedance/admittance control** | Uses force feedback to synthesize a target stiffness-damping in the control law | Depends on the bandwidth and sensing quality of [[Force Control]] |

⚠️ The most common confusion: **backdrivable ≠ compliant**. [[Quasi-Direct Drive]] provides mechanical transparency (external forces can move the motor, and torque can be estimated from current); the actual compliant behavior is still produced by the controller.

## vs.

- **vs. [[Force Control]]**: force control specifies the **force**, whereas compliance specifies the **relationship between force and displacement** (stiffness). Pure force control accelerates out of control in free space, and pure position control pushes hard on contact; compliance is the continuum between the two.
- **vs. [[Contact Mechanics]]**: the latter describes **how** contact **occurs** (normal/tangential forces, friction cones, rigid-body collisions) and is a modeling problem; compliance is about **how to respond** to it and is a design and control problem.

## Related

- [[Force Control]] · [[Contact Mechanics]] · [[Quasi-Direct Drive]]
- [[Human-Robot Collaboration (HRC)]]: a safety prerequisite for physical human-robot interaction
- [[Deformable Object Manipulation]]: contact scenarios involving soft tissue and flexible objects

## Appears in

- [[RM L02 - Robot Hardware and Motor Control]]
- [[Improving the Realism of Robotic Surgery Simulation via Error Injection]]: pose error caused by external forces acting through mechanical compliance is listed as future work (citing Chrysilla 2019's dVRK compliance model); this paper covers only unloaded static error
