---
type: entity
category: system
aliases:
  - dVRK
  - da Vinci Research Kit
domains:
  - Surgery Robotics
tags:
  - surgical-robot
  - open-source-hardware
  - research-platform
updated: 2026-11-13
sources: 40
---

dVRK (da Vinci Research Kit) is the de facto standard open-source hardware/software platform for autonomous surgical robotics research. Its development was led by Peter Kazanzides ([[Johns Hopkins University]]) and others, and it was formally published at ICRA 2014. It converts retired da Vinci surgical systems into programmable research platforms and exposes kinematics, force control, and bimanual coordination capabilities through [[ROS2]]-compatible interfaces, greatly lowering the hardware barrier for research teams.

## Key facts

- **Publication**: Kazanzides et al., ICRA 2014
- **Institutions**: [[Johns Hopkins University]] (lead), jointly maintained by 30+ research institutions worldwide
- **Interfaces**: open-source CISST/SAW libraries + [[ROS2]] wrappers, supporting kinematic calibration, gravity compensation, and Clutch/Pedal signal reading
- **Hardware versions**: dVRK Classic (PSM × 2 + MTM × 2), Si upgrade (dVRK-Si)
- **Data format**: stereo endoscopic video + 6DOF kinematics + pedal signals, compatible with public datasets such as [[CRCD Dataset]]
- **Simulation bridge**: GPU-parallel simulation is implemented in [[ORBIT-Surgical]] with [[Isaac Sim]] as the backend, supporting [[Sim-to-Real Transfer]] research

## Related

- [[ORBIT-Surgical]] — a GPU-parallel benchmark built around dVRK tasks
- [[SRT-H]] — a hierarchical [[Imitation Learning]] system running on the dVRK
- [[Cosmos-H-Surgical]] — validates [[World Model]] generative augmentation strategies on the dVRK
- [[STAR (Smart Tissue Autonomous Robot)]] — an autonomous soft-tissue surgical robot that appears alongside the dVRK in multiple benchmarks
- [[CRCD Dataset]] — a multimodal cholecystectomy dataset recorded with the dVRK
- [[Michael Yip]] — a researcher active in the dVRK community
- [[da Vinci]] — the clinical system that is converted (retired Classic)
- [[Intuitive Surgical]] — manufacturer of da Vinci / supplier of the Research Kit
- [[Teleoperation]] — the leader-follower teleoperation paradigm of the dVRK
- [[Full-Stack Robotics]]
- [[Robot Manipulation]]
- [[Cholecystectomy]]
- [[Pier Cristoforo Giulianotti]]
- [[Position-Based Visual Servoing (PBVS)]]
- [[Segment Anything (SAM)]]
- [[Forward Kinematics]]
- [[Hand-Eye Calibration]]
- [[Remote Center of Motion (RCM)]]
- [[Zejian Cui]]
- [[University of Illinois Chicago (UIC)]]

## Appears in

- [[An Open-Source Research Kit for the da Vinci Surgical System (dVRK)|dVRK paper]] (Kazanzides et al., ICRA 2014, the foundational platform paper)
- [[Lit Review - Autonomous Surgery Robotics]]
- [[Lit Review - Autonomous Surgery Robotics (Organized)]]
- [[Real-to-Sim Deformable Object Manipulation]]
- [[Cosmos-H-Surgical]]
- [[Med Machina - Medical Robots Directory]] — listed separately as a research platform among 72 devices in service (tags: Research system / Open source / Open architecture), with `regulatory` and `usages` structurally left blank
- [[Autonomous Dissection in Robotic Cholecystectomy]] — first-generation da Vinci + Si endoscope + Arduino taking over the ESU; platform upgraded to ROS2
- [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]] — fully records the Cartesian and joint quantities of ECM/MTML/MTMR/PSM1/PSM2 (~100 Hz), with PSM poses recorded relative to the ECM tip
- [[Sensory Glove-Based Surgical Robot User Interface]] — the ±5 cm / 5~10° SUJ error is the direct reason this paper uses fiducial markers to bypass the entire SUJ chain
- [[Expanded CRCD]] — data collection platform; kinematics come from a custom UIC ArUco calibration rather than the native SUJ output
SurgPose - Articulated Robotic Surgical Tool Pose Estimation — uses the dVRK to have PSM 1/3 run the same closed trajectory twice (white light + ultraviolet) to automatically generate keypoint ground truth
MiDAS - Multimodal Data Acquisition for RAMIS — a contrasting reference: the dVRK requires dedicated hardware access, whereas MiDAS advocates not touching the robot itself at all
- [[Overcoming Imperfect Kinematics via Sim-to-Real Visuomotor Learning]] — a teacher-student sim-to-real controller that performs no calibration and compensates for kinematic error through an external visual closed loop (Hamlyn, ICRA 2026); trajectory translation experiments pin down the dVRK error as a configuration-dependent deterministic bias (IK replay: 0 cm 20/20, ±4 cm 0/20)
SurgRIPE Challenge - Surgical Robot Instrument Pose Estimation — provides purely vision-based figures directly comparable with the dVRK calibration ceiling (Atlas 1.86 mm): 2.56 mm / 5.18° without occlusion
- [[Preserving Operator Intent Under Actuation Constraints]] — a non-surgical paper, but its differential wrist with "multiple motors coupled to drive multiple wrist joints" is of the same kind as the EndoWrist cable coupling (note added; the form of the PSM coupling matrix is yet to be verified)
- [[Improving the Realism of Robotic Surgery Simulation via Error Injection]] — the reverse use: instead of compensating for real-robot error, it injects the error into the simulator (Barragan 2024); on teleoperation test trajectories the sim–real discrepancy drops from 5.0 ± 2.0 → 1.3 ± 0.6 mm, but the test trajectories are also replayed with a full stop at each point, so only static error is covered
- [[Automating Surgical Peg Transfer - Calibration with Deep Learning]] — ⭐ measured per-joint wrist errors (Table I): arm q1–q3 RMSE 0.001–0.004 rad, wrist q4–q6 0.15–0.26 rad; q4 is mainly a constant offset, q5/q6 show hysteresis + residual coupling. Peg transfer is 17.7–54.4% without calibration and 100% after calibration
- [[Efficiently Calibrating Cable-Driven Surgical Robots with RGBD Fiducials and RNNs]] — wrist q4/q5/q6 RMSE 10.7° / 11.0° / 20.6°, almost unchanged after fixing the arm; after compensation with an LSTM forward model (H ≈ 4), end-effector error goes from 2.96 → 0.65 mm. ⚠️ The authors explicitly assume the robot comes to a stop between commands (camera at 13 fps)
- [[Differentiable Rendering-based Pose Estimation for Surgical Instruments]] — markerless single-frame calibration of the camera-to-PSM transform + three wrist joints; only consistency and open-loop grasping were evaluated, wrist joint angle accuracy was not, and q4 is lumped into the camera transform
- [[Efficient Surgical Instrument Pose Reconstruction via Unified Feature Detection]] — monocular PSM instrument pose reconstruction, 72 ms; the shaft axis is solved in closed form from the two shaft edges + known radius, while the rotation angle about the shaft still requires the encoder; only consistency (RCM convergence) is evaluated, with no external ground truth
- [[SurgiPose - Surgical Tool Kinematics from Monocular Video]] — estimates PSM end-effector 6-DoF + 3 wrist/jaw joints from monocular endoscopic video on the dVRK Si without using kinematics; only end-effector position error is reported (ADE 9.7 / 12.0 mm), and rotation and joint angle accuracy are not evaluated
- [[Real-time Visual Tool Pose Correction via Differentiable Simulation]] — differentiable dVRK kinematics + rendering used to train a ViT that corrects instrument pose in a single forward pass (21 Hz); ⭐ also comes with the only end-effector ground-truth dataset with continuous teleoperation + optical tracking (50 Hz). Translation error is corrected by half, while orientation is still 9–16° per axis
- [[Surgical Robot Transformer (SRT)]] — absolute kinematic error caused by the SUJ potentiometers → bypassed with relative actions; after moving the SUJ, absolute replay RMSE goes from 0.6→2.8 mm, while the relative representation stays stable at 0.7–0.9 mm
- [[SRT-H (paper)]] — long-horizon autonomy on the first dVRK Si: the authors report 1 instance of scissor damage and 3 restarts during manual instrument changes, attributed to early hardware issues
