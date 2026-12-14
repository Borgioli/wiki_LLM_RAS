---
type: entity
category: system
aliases:
  - MoveIt2
  - MoveIt 2
domains: [Robotics, Projects]
tags: []
updated: 2026-06-04
sources: 1
---

An open-source motion planning framework in the [[ROS2]] ecosystem, responsible for collision detection, kinematics solving and trajectory planning for robot arms. It is the core of the planning layer for real-hardware deployment of the [[xArm 6]].

## Key facts

- Evolved from MoveIt (the ROS 1 version) and completely rebuilt with a native [[ROS2]] architecture, supporting ROS2 action interfaces and composable nodes.
- Core capabilities: **OMPL motion planning** (sampling-based planners such as RRT/PRM), **collision detection** (FCL library), **kinematics plugins** (KDL/TracIK).
- Accepts a target end-effector pose through the `MoveGroupInterface` or `MoveItCpp` API and outputs a joint trajectory.
- Paired with the xArm 6 simulation scene in [[Isaac Sim]]: tune parameters in simulation first, then deploy to the real [[xArm 6]] to achieve [[Sim-to-Real Transfer]].
- In the board game robot project: receives the 3D positions of the game pieces computed by [[YOLOv8]] + [[Intel RealSense D435i]] and plans the grasping trajectory.
- Supports adding scene objects (`PlanningScene`), dynamically updating environment collision bodies during [[Pick and Place]] tasks.

## Related

- [[ROS2]]
- [[xArm 6]]
- [[Isaac Sim]]
- [[Intel RealSense D435i]]
- [[YOLOv8]]
- [[Robot Manipulation]]
- [[Pick and Place]]
- [[Sim-to-Real Transfer]]

## Appears in

- [[Boardgame Robot Arm Plan]]
