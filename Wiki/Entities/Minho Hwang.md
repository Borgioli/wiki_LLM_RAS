---
type: entity
category: person
aliases:
  - Minho Hwang
  - M. Hwang
domains:
  - Surgery Robotics
tags: [person, uc-berkeley, autolab, dvrk, calibration, cable-driven]
updated: 2026-10-28
sources: 2
---

Minho Hwang is the first author of the [[dVRK (da Vinci Research Kit)|dVRK]] calibration series from AUTOLAB ([[Ken Goldberg]]'s group) at [[UC Berkeley]] (his affiliation when the papers were published; the T-ASE version lists his current institution as DGIST): he used 3D-printed fiducials plus a depth camera to measure the **true joint angles** of cable-driven surgical arms, learned a history-dependent forward model, and then compensated by iteratively inverting it. He is the main source in this vault of **measured per-joint error data for the dVRK wrist**.

## Key facts

- **Three papers in the series**: ISMR 2020 *Applying Depth-Sensing to Automated Surgical Manipulation* (the first system to autonomously complete the six-block FLS peg transfer, with manual checkerboard calibration; no card in the vault) → [[Efficiently Calibrating Cable-Driven Surgical Robots with RGBD Fiducials and RNNs|RA-L 2020]] (ablation over 13 models × history window, 2.96 → 0.65 mm) → [[Automating Surgical Peg Transfer - Calibration with Deep Learning|T-ASE 2022]] (bimanual with handover, 120/120 after calibration, compared against a surgical resident).
- **Two measured findings repeatedly cited by later work**: the error is almost entirely in the instrument wrist joints q4–q6 (essentially unchanged after fixing the arm joints); q5 and q6 are strongly coupled and exhibit [[Hysteresis|hysteresis]].
- Cited by [[Improving the Realism of Robotic Surgery Simulation via Error Injection|Barragan 2024]] (the direct source of "modeling error with joint offsets"), [[Differentiable Rendering-based Pose Estimation for Surgical Instruments|Liang 2025]] and [[Real-time Visual Tool Pose Correction via Differentiable Simulation|Yang & Chua 2025]] (as representative of the marker / RGBD physical-setup approach).
- Collaborators who also appear elsewhere in the vault: Daniel Seita (two-stage calibration, Seita 2018, PDF in `Surgery Robotics/06_UC Berkeley_AUTOLAB/`, no note), Danyal Fer (surgeon comparison group).

## Related

- [[Ken Goldberg]] · [[UC Berkeley]]
- [[dVRK (da Vinci Research Kit)]]
- [[Kinematic Calibration]] · [[Hysteresis]] · [[System Identification]]

## Appears in

- [[Automating Surgical Peg Transfer - Calibration with Deep Learning]] — first author (T-ASE 2022): Table I per-joint wrist error statistics + human-robot comparison over 3,384 peg transfers
- [[Efficiently Calibrating Cable-Driven Surgical Robots with RGBD Fiducials and RNNs]] — first author (RA-L 2020): ablation over 13 error models × history window, best LSTM forward model saturates at H ≈ 4; end-effector error 2.96 → 0.65 mm
