---
type: entity
category: system
aliases:
  - iiwa
  - Kuka iiwa
  - KUKA LBR iiwa
  - LBR iiwa
  - Kuka LBR iiwa 14
domains: [Robotics]
tags: [system, robotics, hardware, manipulator]
updated: 2026-06-08
sources: 5
---

**Kuka LBR iiwa** is a 7-degree-of-freedom collaborative robot arm from the German company KUKA ("LBR" = Leichtbauroboter, lightweight robot; "iiwa" = intelligent industrial work assistant), with a built-in **torque sensor** in every joint. It is the standard platform for MIT's [[6.4210 Robotic Manipulation (course)|6.4210]] course and for [[Drake]] simulation and real hardware.

## Key facts

- **7-DoF redundant arm**: it has one more degree of freedom than the 6 DoF required for end-effector tasks, so it can optimize secondary objectives (singularity avoidance/obstacle avoidance/joint centering) while achieving the desired pose. It is the textbook teaching example for [[Inverse Kinematics|differential IK]] and null-space projection.
- **Joint torque sensing**: each joint has a torque sensor, supporting [[Force Control|force/impedance control]] and compliant contact, which distinguishes it from traditional purely position-controlled industrial arms (see [[RM L02 - Robot Hardware and Motor Control]]).
- **Drake HardwareStation**: in [[Drake]], the iiwa7/iiwa14 models plus a Schunk WSG gripper make up the standard `HardwareStation`, with one-click switching between simulation and real hardware.
- In the course, it is the robot body used for almost all hands-on tasks, including grasping, [[Pick and Place|pick-and-place]], motion planning, and [[Manipulator Equations|inverse dynamics]] control.

## Related

- [[Drake]] · [[6.4210 Robotic Manipulation (course)]]
- [[Inverse Kinematics]] · [[Force Control]] · [[Manipulator Equations]]
- [[Series Elastic Actuator (SEA)]] -- a contrasting alternative actuation approach for force control

## Appears in

- [[RM L02 - Robot Hardware and Motor Control]]
- [[Semantic-Coupled Perception for Autonomous Laparoscope Control|Semantically coupled autonomous laparoscope holding]] -- a KUKA iiwa holds the laparoscope for FLS phantom experiments
