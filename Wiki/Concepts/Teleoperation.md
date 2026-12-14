---
type: concept
aliases:
  - Remote manipulation
  - Teleop
domains: [Surgery Robotics, Robotics]
tags: ["data-collection", "imitation-learning", "human-robot-interaction"]
updated: 2026-10-25
sources: 20
---

# Teleoperation

**Teleoperation**: an operator, physically isolated from the workspace, controls a robot in real time through a leader-follower mapping to carry out tasks. In robot learning, Teleoperation is currently the mainstream way to collect high-quality, diverse **demonstration data**.

Typical system: the operator holds a handheld controller or wears a data glove, and the system maps hand motion in real time to robot end-effector commands; force-feedback versions can also relay the forces sensed by the robot back to the operator.

## Why it matters

- Demonstration data quality directly determines the performance of the downstream [[Imitation Learning]] policy
- Compared with scripted data collection, Teleoperation can cover long-tail scenarios and complex contact-rich motions
- It is a core data source in both surgical robotics ([[dVRK (da Vinci Research Kit)]]) and general manipulation ([[ACT (Action Chunking with Transformers)]])


## Prerequisites

- [[Robot Manipulation]] → (this concept)

There is only one prerequisite, but its direction is worth noting: teleoperation is **not a control method**; in this vault it appears mainly as a **means of data collection**. So the prerequisite is "what motions are to be collected" rather than any control theory: it serves the data side of [[Imitation Learning]].

## Variants / lineage

| System | Characteristics |
|------|------|
| ALOHA / ALOHA 2 | Low-cost bimanual Leader-Follower, developed by [[Tony Zhao]] et al. |
| UMI (Universal Manipulation Interface) | Handheld gripper that collects demonstrations directly, no robot hardware needed |
| SpaceMouse | 6-DoF mouse, a lightweight Teleop solution |
| Exoskeleton / VR glove | High-DoF whole-hand data collection |
| [[dVRK (da Vinci Research Kit)]] | Surgical Teleoperation research platform |

## vs. adjacent concepts

- **vs. behavior cloning data recording**: Teleoperation is a means of data **collection**, behavior cloning is a way of **using** data; the two often appear together
- **vs. [[Domain Randomization]] / simulation data**: Teleoperation collects real-domain data and avoids the Sim-to-Real gap; however, it is costly and limited in scale
- **vs. [[Human Data]]**: Human Data is a broader concept (including video and text), whereas Teleoperation refers specifically to collection through real-time leader-follower control

## Related

- [[Imitation Learning]]
- [[Human Data]]
- [[Robot Learning]]
- [[Robot Manipulation]]
- [[ACT (Action Chunking with Transformers)]]
- [[dVRK (da Vinci Research Kit)]]
- [[Tony Zhao]]
- [[Body Schema]] — the phenomenological criterion for transparency: the instrument is incorporated into the operator's body schema, and the perceptual boundary moves to the instrument tip
- [[DROID]]
- [[DexMimicGen]]
- [[EgoVerse]]
- [[Demonstration Data Curation]] — the step after collection: which frames really belong in the training set
- [[LeRobot]] — the de facto interchange format for teleoperated demonstrations
- [[Egocentric Video]]
- [[Embodiment Gap]]
- [[Human-Robot Collaboration (HRC)]]
- [[Motion Retargeting]]
- [[Position-Based Visual Servoing (PBVS)]]
- [[Hand-Eye Calibration]]

## Appears in

- [[WhynotTV 5 - Danfei Xu on Robot Learning and Human Data]]
- [[dVRK (da Vinci Research Kit)]] (da Vinci leader-follower teleoperation research platform, ICRA 2014)
- [[Overthink Ep063 - Touch]]
- [[Overthink Ep119 - Driving]]
- [[Sensory Glove-Based Surgical Robot User Interface]] — ⭐ replaces the entire console with Vive Tracker + Manus gloves + smart glasses; introduces **orientation clutching** (the native clutch only resets translation), so the action labels of a demonstration must be taken from the PSM side rather than the master side
- [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]] — treats the three pedal channels (clutch / camera / monopolar) as recording channels as important as kinematics; the decoupling of MTM and PSM during clutching is a hidden pitfall for imitation learning
MiDAS - Multimodal Data Acquisition for RAMIS — external sensing of the surgeon's hands and foot pedals outside the console (EmHT 270 Hz + RGB-D + FSR)
- [[Preserving Operator Intent Under Actuation Constraints]] — differential wrist + independent per-motor limiting ⟹ saturation of a single motor changes the pitch:roll ratio and makes the **motion direction deviate from operator intent**; the solution is an actuator-space constrained QP (slow down first, then change direction) + a reference that integrates only feasible velocities. Corollary: when leader-side commands are used as action labels, label ≠ execution in saturated segments. ⚠️ No direct "direction preservation" metric, no baseline numbers for direct mapping

## Next

- [[Imitation Learning]] — where the data goes; demonstration quality directly determines the ceiling of the policy.
- [[Human Data]] — the other end of the comparison: trading fidelity for scale. The trade-off between the two is the main axis of the embodied data problem.
- [[Levels of Autonomy (LASR)]] — its special status on the surgical side: teleoperation is exactly Level 0 of the autonomy levels, the starting point of the whole road to autonomy.
