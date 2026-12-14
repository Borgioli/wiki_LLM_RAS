---
type: entity
category: person
aliases:
  - Kihwan Oh
domains:
  - Surgery Robotics
tags: []
updated: 2026-09-01
sources: 6
---

PhD in ECE from the University of Illinois Chicago (UIC), member of Miloš Žefran's group, primary author of the [[CRCD Dataset]] and the autonomous gallbladder dissection framework, focusing on autonomous surgical policies on the [[dVRK (da Vinci Research Kit)]] platform.

## Key facts

- **Academic background**: PhD student in ECE at UIC, advised by Miloš Žefran (control and robotics).
- **Representative work**:
  - **[[CRCD Dataset]]**: Cholecystectomy Robot Control Dataset, containing real da Vinci surgical operation data, used to learn gallbladder dissection control policies.
  - **Autonomous cholecystectomy framework**: Implements staged autonomous dissection on the [[dVRK (da Vinci Research Kit)]], integrating [[Surgical Phase Recognition]] and motion planning.
- **Technical approach**: Centered on [[Imitation Learning]], combined with surgical phase recognition to segment subtasks; explores partial-autonomy implementations of [[Levels of Autonomy (LASR)]] in real OR scenarios.
- **Positioning**: In the direction of autonomous execution by surgical robots, complements the work of the Krieger lab at [[Johns Hopkins University]] ([[STAR (Smart Tissue Autonomous Robot)]]) and the perception work of [[Nicolas Padoy]] — the UIC group emphasizes closing the control loop.

## Related

- [[CRCD Dataset]] — Main data contribution
- [[dVRK (da Vinci Research Kit)]] — Experimental platform
- [[STAR (Smart Tissue Autonomous Robot)]] — Benchmark system in the field
- [[Surgical Phase Recognition]] — Supporting technology
- [[Imitation Learning]] — Core learning paradigm
- [[Levels of Autonomy (LASR)]] — High-level autonomy framework
- [[Nicolas Padoy]] — Complementary perception researcher
- [[Johns Hopkins University]] — Main competitor/collaborator in the field
- [[Cholecystectomy]]
- [[Pier Cristoforo Giulianotti]]
- [[Position-Based Visual Servoing (PBVS)]]
- [[Segment Anything (SAM)]]
- [[University of Illinois Chicago (UIC)]]
- [[Hand-Eye Calibration]]

## Appears in
- [[Autonomous Dissection in Robotic Cholecystectomy]] -- IROS 2025, dual-arm closed loop (left arm straightens the boundary, right arm performs online dissection), single round 100.8 s → 30.6 s (V2)
- [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]] -- ISMR 2024, co-first author; cholecystectomy dataset with three synchronized channels: kinematics + foot pedals + timestamped video
- [[Sensory Glove-Based Surgical Robot User Interface]] -- Collaborator; a glove-based alternative to the console, two sides of the same coin with CRCD's pedal channel
- [[Expanded CRCD]] -- Co-first author; expanded journal version of CRCD (JMRR 2024), adding an annotation layer + a surgeon profile layer
