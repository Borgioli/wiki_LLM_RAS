---
type: entity
category: system
aliases:
  - da Vinci
  - da Vinci Surgical System
  - da Vinci Classic
domains:
  - Surgery Robotics
tags:
  - surgical-robot
  - teleoperation
updated: 2026-09-01
sources: 21
---

The **da Vinci Surgical System** is [[Intuitive Surgical]]'s flagship master-slave teleoperated laparoscopic surgical robot: the surgeon manipulates the MTMs (master manipulators) at the surgeon console, and the patient-side PSMs (slave manipulators) reproduce the motion inside the body, with a stereo endoscopic view. It is the most widely deployed RA surgery platform worldwide and also the core hardware benchmark for surgical robotics research.

## Key facts

- **Architecture**: master-slave [[Teleoperation]] with 2 MTMs + 2/3 PSMs + an endoscopic camera arm (ECM) + a high-resolution stereo viewer
- **Generations**: Classic → Si → Xi → SP; the retired first-generation Classic is the source of the mechanical hardware for the [[dVRK (da Vinci Research Kit)]]
- **Role in research**: the real-robot acquisition platform for the SurgToolLoc/SurgVU datasets (single-channel view from the surgeon console, see [[SurgToolLoc (SurgVU Challenges)]])

## Related

- [[Intuitive Surgical]]
- [[dVRK (da Vinci Research Kit)]]
- [[Teleoperation]]
- [[SurgToolLoc Dataset]]
- [[Pier Cristoforo Giulianotti]]
- [[Hand-Eye Calibration]]
- [[Remote Center of Motion (RCM)]]

## Appears in

- [[SurgToolLoc (SurgVU Challenges)]]
- [[An Open-Source Research Kit for the da Vinci Surgical System (dVRK)|dVRK paper]]
</content>
- [[Med Machina - Medical Robots Directory]] -- per-generation morphology tags and FDA 510(k) lists (20 entries for the first generation / 29 for the Xi), with the S / Si / first generation marked as Retired
- [[Sensory Glove-Based Surgical Robot User Interface]] -- replaces the S/Si console (166×163×163 cm, 273 kg) with a glove of about $5000 + tracker + smart glasses; points out that the native clutch only resets translation and locks orientation
- [[Autonomous Dissection in Robotic Cholecystectomy]] -- bimanual autonomous dissection on a first-generation da Vinci
- [[Expanded CRCD]] -- first-generation da Vinci + Si endoscope; four foot pedals and the ESU connected via Arduino
SurgPose - Articulated Robotic Surgical Tool Pose Estimation -- 6 classes of da Vinci instruments coated with UV-reactive paint, 7 semantic keypoints per instance
MiDAS - Multimodal Data Acquisition for RAMIS -- real suturing multimodal data collected on the da Vinci Xi (a generation not supported by the dVRK) using external sensing
SurgRIPE Challenge - Surgical Robot Instrument Pose Estimation -- images captured with the da Vinci Si stereo endoscope (only the left view retained), 2,841 annotated frames in total for two EndoWrist instruments, LND / MBF
