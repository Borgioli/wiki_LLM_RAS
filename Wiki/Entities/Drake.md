---
type: entity
category: system
aliases:
  - Drake
  - pydrake
  - Drake simulation framework
domains:
  - Robotics
tags:
  - system
  - robotics
  - simulation
  - control
updated: 2026-06-08
sources: 38
---

**Drake** is an open-source framework for robot dynamics, simulation, and optimal control (C++ core + `pydrake` Python bindings), developed under the leadership of [[Russ Tedrake]] and his team ([[MIT]] / [[Toyota Research Institute]]). It is the common toolchain for two MIT courses, [[6.4210 Robotic Manipulation (course)|6.4210]] / [[6.8210 Underactuated Robotics (course)|6.8210]].

## Key facts

- **Systems-theoretic core**: each component declares its state and dynamics as difference/differential equations $x[n{+}1]=f(x[n],u[n])$, $y=g(x,u)$, and components are wired into a `Diagram` through `DiagramBuilder`, like a circuit (in contrast, [[ROS2]] only specifies message types, not mathematical structure).
- **MultibodyPlant + SceneGraph**: a multibody rigid-body/contact dynamics engine + geometry/rendering, supporting deterministic replay and large-batch Monte Carlo testing.
- **HardwareStation**: a unified simulation/hardware interface that switches between simulation and a real robot (e.g., Kuka iiwa + WSG gripper) in one step; in simulation, there are ground-truth "cheat ports".
- **MathematicalProgram**: built-in interface for solving convex/nonconvex optimization, [[Semidefinite Programming (SDP)]], and [[Sums-of-Squares Optimization]] problems; it is the backend the courses use for [[Inverse Kinematics]], [[Trajectory Optimization]], and [[Lyapunov Stability]] certificates.
- Supports automatic differentiation, used throughout the whole workflow, including [[Linear Quadratic Regulator (LQR)]], [[Region of Attraction]] estimation, and [[Manipulator Equations]] computation.

## Related

- [[Russ Tedrake]] — principal creator
- [[MIT]] · [[Toyota Research Institute]] — developing institutions
- [[ROS2]] — complementary middleware (Drake emphasizes mathematical structure, ROS emphasizes interoperability between modules)
- [[Manipulator Equations]] · [[Trajectory Optimization]] · [[Sums-of-Squares Optimization]]
- [[Contact-Implicit Trajectory Optimization (CITO)]]
- [[Kalman Filter]]
- [[ManiSkill]]
- [[Forward Kinematics]]

## Appears in

- [[6.4210 Robotic Manipulation (course)]]
- [[6.8210 Underactuated Robotics (course)]]
- [[RM L01 - Intro to Manipulation]]
- [[UR L01 - Underactuation and Manipulator Equations]]
