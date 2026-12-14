---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.4210-Robotic Manipulation/lecture_02_robot_claude]]"
authors: Russ Tedrake
venue: MIT 6.4210 Robotic Manipulation (Fall 2023)
date: 2023
tags: [course, robotics, manipulation, hardware]
updated: 2026-06-08
---

## TL;DR

A manipulation software course deliberately turns to hardware for one lecture: understanding the low-level control stack fundamentally changes how you write control code. It covers industrial arms vs. collaborative arms, the sensor hierarchy, and motors/transmissions/PID, and explains a counterintuitive fact: **why most robots are position-controlled rather than torque-controlled**.

## Key Contributions / Claims

- **Industrial arms vs. collaborative arms (cobots)**: the former pursue ±0.02mm accuracy but fault and stop on unexpected contact; the latter ([[iiwa]], Franka Panda, UR) can sense and respond to contact, enabling safe human-robot collaboration. End effectors are "bring your own hand" (BYOH).
- **Sensor hierarchy**: joint position/velocity (encoders) → six-axis wrist force/torque → **per-joint torque sensing** (strain gauges on iiwa/Panda) → tactile skin (frontier, resolves multi-point contact ambiguity).
- **Root cause of the dominance of position control**: high-reduction transmissions (100–200:1) introduce backlash/deformation/friction, which breaks the "current → joint torque" relationship; position encoders are cheap and robust, while torque sensing is expensive.
- **PID and reflected inertia**: $\tau=k_p(q^d{-}q)+k_d(\dot q^d{-}\dot q)+k_i\!\int$; fixed gains work because the gear ratio $n$ shrinks the arm inertia by $n^2$ and amplifies the motor rotor inertia by $n^2$, so the effective inertia is approximately diagonal and only weakly configuration-dependent (about 85% of the effective inertia of the iiwa comes from the rotors).
- **Approaches to torque sensing**: iiwa strain gauges (stiffness ~5000 Nm/rad); [[Series Elastic Actuator (SEA)]] (Pratt 1995, an explicit low-stiffness spring of ~100 Nm/rad, with torque estimated from the position difference between its two ends); [[Quasi-Direct Drive|quasi-direct drive]] (MIT Cheetah); hydraulics.
- **Hardware modeling in Drake**: URDF/SDF/MJCF/YAML description files; MultibodyPlant (dynamics) + SceneGraph (geometry/collision); simulating the iiwa requires also simulating the Kuka low-level controller (inverse dynamics controller). HardwareStation switches between simulation and the real robot via LCM with a single line.

## Involves

- Entities: [[Russ Tedrake]] · [[Drake]] · [[iiwa]] · [[Toyota Research Institute]]
- Concepts: [[Force Control]] · [[Series Elastic Actuator (SEA)]] · [[Tactile Sensing]] · [[Dexterous Manipulation]] · [[Robot Manipulation]]
- [[Human-Robot Collaboration (HRC)]]
- [[Compliance]]

## Related sources

- Previous lecture: [[RM L01 - Intro to Manipulation]] · Next lecture: [[RM L03 - Spatial Representations and Pose Transforms]]
- Cross-course: [[RM L14 - Force Control]] · [[RM L15 - Arm Control and Inverse Dynamics]] (in-depth torque-level control)

> For details, see the original text: `source_path`.
