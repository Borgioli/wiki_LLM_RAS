---
type: concept
aliases: [ZMP, Support Polygon, Zero-Moment Point]
domains: [Robotics]
tags: [concept, control, legged, humanoid, planning]
updated: 2026-06-08
sources: 2
---
The **Zero-Moment Point (ZMP)** is the point on the foot contact surface at which **the ground reaction force produces no horizontal tipping moment**. On flat ground it is equivalent to the Center of Pressure (CoP).

## Why It Matters
- **Dynamic balance criterion**: as long as the ZMP stays within the **support polygon**, the foot will not rotate about an edge, and the gait is considered dynamically stable; this reduces the question of "will the robot fall" to a geometric constraint.
- It underpins the classic **three-step planning pipeline** of humanoid robots (ASIMO, the DRC-era Atlas): footstep planning → ZMP/CoM trajectory planning → inverse kinematics to solve for joint angles.
- The ZMP equation $\ddot{x} = g\,(x - x_{zmp})/(z - z_{zmp})$ (linear inverted pendulum model) is **non-minimum phase**; **preview control** is commonly used to look ahead at the future ZMP reference when planning the center of mass (CoM) trajectory.

## vs.
- Relation to centroidal dynamics / whole-body control: ZMP is a low-dimensional abstraction (approximating the torso as a point-mass inverted pendulum), whereas centroidal dynamics / whole-body QP give a more accurate but heavier description.
- Relation to RL gaits: ZMP is representative of model-based methods and is complementary to learning-driven quadruped/humanoid control.

## Related
- [[Hybrid Dynamical Systems]]
- [[Model Predictive Control (MPC)]]
- [[Trajectory Optimization]]
- [[Manipulator Equations]]
- [[Whole-Body Control (WBC)]]

## Appears in
- [[UR L16 - Humanoid Robots and ZMP]]
- [[UR L17 - Mixed-Integer Programming and Obstacle Avoidance]]
