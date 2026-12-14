---
type: entity
category: person
aliases:
  - Leonardo Borgioli
  - Borgioli
domains:
  - Surgery Robotics
tags: [uic, teleoperation, dvrk, dataset]
updated: 2026-10-05
sources: 6
---

Member of the [[University of Illinois Chicago (UIC)|UIC]] ECE Robotics Lab (PI [[Milos Zefran]]) and long-time collaborator of [[Kihwan Oh]]. He is **co-first author** of the [[CRCD Dataset]] paper and **first author** of the [[Sensory Glove-Based Surgical Robot User Interface|Sensory Glove UI]], and he appears on the author lists of both generations of the group's autonomous dissection work. This makes him the person on the UIC line who spans both the **data collection infrastructure** and the **master-side human-machine interface**, a division of labor with Kihwan Oh, whose work leans toward slave-side autonomous control.

## Key facts

- **Affiliation**: ECE Robotics Lab, UIC College of Engineering; the work is carried out in partnership with the Surgical Innovation and Training Lab ([[Pier Cristoforo Giulianotti]]) in the Department of Surgery, College of Medicine.
- **Representative work**
  - **[[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos|CRCD]]** (ISMR 2024, co-first author with Kihwan Oh): the first robotic cholecystectomy dataset with synchronously recorded kinematics + pedals + timestamped endoscopic video; the ROS-side recording/playback code `github.com/Borgioli/crcd_ros` is hosted under his name.
  - **[[Sensory Glove-Based Surgical Robot User Interface]]** (first author): replaces the da Vinci console with Vive Trackers + Manus gloves + smart glasses and introduces **orientation clutching**.
  - Contributed to A Framework for Automated Dissection Along Tissue Boundary (BioRob 2024) and [[Autonomous Dissection in Robotic Cholecystectomy]] (IROS 2025).
- **Focus**: input channel design for [[Teleoperation]] and **discrete event channels** (clutch / pedals / gestures). This thread is consistent within the UIC group: CRCD records the pedals as a stream just as important as kinematics, while Sensory Glove replaces the pedals altogether.

## Related

- [[Kihwan Oh]]: same group, co-first author; in the division of labor, Oh leans toward slave-side autonomous control, Borgioli toward data infrastructure and the master-side interface
- [[Milos Zefran]]: PI of the group
- [[Pier Cristoforo Giulianotti]]: clinical collaborator
- [[University of Illinois Chicago (UIC)]]: affiliated institution
- [[dVRK (da Vinci Research Kit)]] · [[da Vinci]]: experimental platform
- [[CRCD Dataset]]: co-first-authored dataset
- [[Teleoperation]]: main research area

## Appears in

- [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]]: co-first author; maintainer of the ROS recording/playback code
- [[Sensory Glove-Based Surgical Robot User Interface]]: first author; glove-based console alternative and orientation clutching
- [[Autonomous Dissection in Robotic Cholecystectomy]]: collaborator (IROS 2025, bimanual autonomous dissection)
- [[Expanded CRCD]]: co-first author; the extended journal version of CRCD, with shared authorship with Oh
