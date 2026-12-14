---
type: entity
category: institution
aliases:
  - UIC
  - University of Illinois Chicago
domains:
  - Surgery Robotics
tags: [university, lab, autonomous-surgery, dvrk]
updated: 2026-09-01
sources: 6
---

What makes **University of Illinois Chicago (UIC)** distinctive in this vault is that **its engineering and surgery sides are genuinely paired**: the Robotics Lab of ECE in the College of Engineering ([[Milos Zefran]], [[Kihwan Oh]]) handles control and perception, while the Surgical Innovation and Training Lab in the Department of Surgery of the College of Medicine ([[Pier Cristoforo Giulianotti]], Liaohai Chen) provides surgical criteria and specimens. This pairing is the precondition that enabled them to carry out **ex vivo cholecystectomy** as an end-to-end autonomy experiment.

## Key facts

- **Research line**: automating the dissection subtask of [[Cholecystectomy|cholecystectomy]], running on the [[dVRK (da Vinci Research Kit)]].
- **Representative outputs**:
  - [[CRCD Dataset]] (ISMR 2024) — an ex vivo cholecystectomy dataset integrating kinematics, pedal signals and endoscopic video.
- **Engineering features**: **in-house dVRK calibration** using ArUco fiducial markers + an external camera + product of exponentials (PoE) modeling; an Arduino connects the dVRK to the energy generator power supply, making it possible to use the **Permanent Cautery Hook (PCH)**, which is common in clinical practice but rarely used in research.
- **Clinical criteria come from the surgeon himself**: what Giulianotti provides is not methods but criteria — the real challenge is the dissection plane rather than trajectory accuracy.

## Related

- [[Kihwan Oh]] · [[Milos Zefran]] · [[Pier Cristoforo Giulianotti]]
- [[dVRK (da Vinci Research Kit)]] · [[Cholecystectomy]]
- [[CRCD Dataset]] · [[Position-Based Visual Servoing (PBVS)]]
- [[Johns Hopkins University]] — the main benchmark institution in autonomous surgery
- [[Imperial College London]] — home of the other calibration approach (online estimation without calibration objects)

## Appears in

- [[Kihwan Defence (Source Card)]]
- [[Autonomous Dissection in Robotic Cholecystectomy]] — second-generation autonomous dissection from the pairing of the College of Engineering's ECE Robotics Lab × the College of Medicine's Surgical Innovation and Training Lab
- [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]] — multimodal dataset produced by the same pairing (7 surgeons × 3 ex vivo trials)
- [[Sensory Glove-Based Surgical Robot User Interface]] — the same pairing's prototype replacement for the console on the master side (about $5000)
- [[Expanded CRCD]] — expanded journal version of the dataset produced by the pairing of UIC's College of Engineering + College of Medicine
