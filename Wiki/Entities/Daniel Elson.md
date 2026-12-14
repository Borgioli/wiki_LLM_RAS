---
type: entity
category: person
aliases:
  - Daniel S. Elson
  - Dan Elson
domains:
  - Surgery Robotics
tags: [researcher, hamlyn, imperial, dvrk, surgical-imaging, sim-to-real]
updated: 2026-11-30
sources: 2
---

Professor in the [[Imperial College London]] Department of Surgery and Cancer and member of the [[Hamlyn Centre]]; appears in this vault as corresponding author of [[Overcoming Imperfect Kinematics via Sim-to-Real Visuomotor Learning]] (ICRA 2026). The approach of this group (Yan / Deng / Hu / Mylonas / Elson) is to **use learned visuomotor control to get around the kinematic inaccuracy of the [[dVRK (da Vinci Research Kit)|dVRK]]**.

## Key facts

- **Contrasts with another dVRK approach at the same university**: Ferdinando Rodriguez y Baena's group ([[Zejian Cui]]) takes the route of "explain the error clearly, then calibrate it away online" (Caveats on the First-Generation dVRK → On-the-fly Hand-Eye Calibration for the dVRK); Elson's group takes the route of "do not calibrate, and let the low-level controller watch the keypoints and correct itself" ([[Teacher-Student Distillation|teacher-student distillation]] + DAgger + [[Domain Randomization]], with [[Sim-to-Real Transfer|sim-to-real]] after simulation training in [[ORBIT-Surgical]]). The two approaches target the same problem at the 1.86 mm level (see dVRK Calibration Atlas).
- Future directions stated in the paper itself: a perception system that autonomously selects task-relevant keypoints, characterizing the dVRK's nonlinear errors and injecting them into simulation, and extending to tasks beyond peg transfer.
- Prior work from the same group cited in the paper includes Hybrid DRL for radio tracer localisation (Zhang, Deng, Hu, Huang, Elson, ICRA 2025), which indicates that the group already has a track record in surgical RL (not expanded in the notes, to be verified).

## Related

- [[Hamlyn Centre]] · [[Imperial College London]]
- [[dVRK (da Vinci Research Kit)]] · [[Kinematic Calibration]]
- [[Zejian Cui]] — representative of the contrasting approach at the same university

## Appears in

- [[Overcoming Imperfect Kinematics via Sim-to-Real Visuomotor Learning]] — corresponding author
- [[SurgCUT3R - Surgical Scene-Aware Continuous Understanding of Temporal 3D Representation|SurgCUT3R]] — co-author (third author): online 3D reconstruction and pose from surgical endoscopy, a transfer of CUT3R to the surgical domain
