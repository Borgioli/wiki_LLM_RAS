---
type: entity
category: system
aliases:
  - ROS2
  - ROS 2
domains: [Robotics, Projects, Surgery Robotics]
tags: []
updated: 2026-09-20
sources: 4
---

Robot Operating System 2, the standard middleware framework for robot software development. It abstracts cross-task reuse through nodes/topics/services/actions and is the engineering foundation for real-robot deployment.

## Key facts

- Compared with ROS 1, ROS2 adopts **DDS** (Data Distribution Service) as its communication middleware, supporting real-time operation, secure communication, and distributed multi-machine deployment.
- Core abstractions: **Node** encapsulates a functional unit, **Topic** provides publish-subscribe communication, **Service** provides request-response, and **Action** provides feedback for long-running tasks.
- Deeply integrated with [[MoveIt2]]: motion planning and collision detection are exposed to higher-level policies through ROS2 topic/action interfaces.
- [[Isaac Sim]] has a built-in **ROS2 Bridge**; simulated joint states use the same topic names as the real [[xArm 6]], reducing transfer cost.
- Used in simulation benchmarks such as [[ORBIT-Surgical]] to expose robot state to learning algorithms.
- Project vision pipeline: [[Intel RealSense D435i]] → ROS2 image topic → [[YOLOv8]] node → end-effector control node.

## Related

- [[MoveIt2]]
- [[Isaac Sim]]
- [[xArm 6]]
- [[Intel RealSense D435i]]
- [[YOLOv8]]
- [[ORBIT-Surgical]]
- [[Robot Manipulation]]

## Appears in

- [[Boardgame Robot Arm Plan]]
- [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy|AROPN]] -- 15-state FSM planner on ROS 2 Humble (multi-threaded executor, 10 Hz); Orocos RTT real-time execution, Reflexxes interpolation, Coal collision detection, UR10e 500 Hz / UR5 125 Hz
