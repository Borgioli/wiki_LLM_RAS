---
type: entity
category: system
aliases:
  - Isaac Sim
  - Isaac Lab
domains:
  - Projects
  - Surgery Robotics
  - Robotics
tags: []
updated: 2026-11-13
sources: 11
---

[[NVIDIA]]'s flagship robot simulation platform, supporting the PhysX physics engine, RTX ray-traced rendering and the ROS2 Bridge. It is the simulation environment chosen by [[ORBIT-Surgical]] and by the projects in this vault.

## Key facts

- Built on the NVIDIA Omniverse platform, it provides high-fidelity **RTX rendering** (allowing domain randomization of materials/lighting), which benefits [[Sim-to-Real Transfer]].
- **PhysX physics**: supports rigid bodies, articulated bodies and preliminary soft-body simulation; [[ORBIT-Surgical]] extends this with surgical instruments and soft-tissue interaction.
- Built-in **ROS2 Bridge**: topics/services map directly to [[ROS2]] nodes, so simulation and the real robot ([[xArm 6]]) can share the same control stack.
- [[ORBIT-Surgical]] uses Isaac Sim as its benchmark simulation environment for surgical robots and provides a curriculum of laparoscopic tasks.
- Supports a Python API (`omni.isaac.*`) for directly scripting scene setup and policy training loops (interfacing with Isaac Lab / Isaac Gym).
- [[Domain Randomization]] improves the robustness of policy transfer by randomizing parameters such as materials, cameras and joint friction.
- Used together with [[MoveIt2]]: Isaac Sim performs collision-aware simulation, MoveIt2 performs trajectory planning, and the two communicate through the ROS2 Bridge.

## Related

- [[NVIDIA]]
- [[ORBIT-Surgical]]
- [[ROS2]]
- [[MoveIt2]]
- [[xArm 6]]
- [[Sim-to-Real Transfer]]
- [[Domain Randomization]]
- [[dVRK (da Vinci Research Kit)]]
- [[ARIO Dataset]]
- [[DexMimicGen]]
- [[Eureka]]
- [[ManiSkill]]
- [[Forward Kinematics]]

## Appears in

- [[Boardgame Robot Arm Plan]]
- [[Overcoming Imperfect Kinematics via Sim-to-Real Visuomotor Learning]] — used indirectly via [[ORBIT-Surgical]]: the simulation base for teacher-student training on the dVRK PSM
- [[SimRetract - Zero-Shot Sim-to-Real Retractor Take-Over]] — directly uses Isaac Sim 5.1 / Isaac Lab 2.3 to replicate WidowX AI + D405 + retractor and generate all 1500 demonstrations; open surgical field, general-purpose arm, not via ORBIT-Surgical
- [[Instant-Fold - In-Context Imitation Learning for Deformable Object Manipulation]] — sim-to-sim evaluation with two Franka arms in Isaac Lab (training in FleX): mode 1 success rate 92.5% vs baselines ≤86.7%
- [[Efficient Surgical Instrument Pose Reconstruction via Unified Feature Detection]] -- 20,000 frames of randomized synthetic dVRK instrument images (camera rotation about the optical axis, depth, jaw opening angle, lighting and background), with ground truth for keypoints and shaft edges computed geometrically in closed form and zero manual annotation
