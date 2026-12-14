---
type: entity
category: system
aliases:
  - xArm 6
  - xArm
domains: [Robotics, Projects]
tags: []
updated: 2026-06-04
sources: 1
---

A six-degree-of-freedom industrial-grade robotic arm made by ufactory, the real-robot platform selected for the project, priced at about $8K, with mature [[ROS2]] support, suitable for robot learning research prototypes.

## Key facts

- **6 DoF**, rated payload 5 kg, repeatability ±0.1 mm, suitable for tabletop [[Pick and Place]] and [[Robot Manipulation]] tasks.
- Officially provides the **xArm ROS2 driver** (`xarm_ros2`), which encapsulates servo control and state feedback as nodes and integrates seamlessly with [[MoveIt2]] for motion planning.
- Used together with [[Isaac Sim]]: the Isaac Sim xArm 6 URDF is used in simulation and the same ROS2 interface is used on the real robot, reducing the engineering cost of [[Sim-to-Real Transfer]].
- In the project, paired with an [[Intel RealSense D435i]] camera for visual perception of the board and pieces, with [[YOLOv8]] for object detection.
- Compared with surgical platforms such as [[dVRK (da Vinci Research Kit)]], the xArm 6 is highly versatile and affordably priced, making it suitable for rapid validation in course projects.

## Related

- [[ROS2]]
- [[MoveIt2]]
- [[Isaac Sim]]
- [[Intel RealSense D435i]]
- [[YOLOv8]]
- [[Robot Manipulation]]
- [[Pick and Place]]
- [[Sim-to-Real Transfer]]

## Appears in

- [[Boardgame Robot Arm Plan]]
