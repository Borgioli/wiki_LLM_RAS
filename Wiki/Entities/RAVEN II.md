---
type: entity
category: system
aliases:
  - RAVEN II
  - Raven-II
  - RAVEN-II
  - Raven II
  - RAVEN surgical robot
domains:
  - Surgery Robotics
tags: [surgical-robot, open-platform, cable-driven, research-platform]
updated: 2026-10-28
sources: 1
---

RAVEN II is an **open surgical robot research platform** that stands alongside the [[dVRK (da Vinci Research Kit)|dVRK]], and comes from the line of work at the University of Washington BioRobotics Lab (Blake Hannaford's group). Its value in this vault is twofold: first, it is the main testbed for **physics-based modeling of cable-driven transmissions**; second, it is one of the few open platforms where **internal ground truth** can be obtained.

## Key facts

- **Fully cable-driven**: all 7 degrees of freedom (3 positioning joints + 4 instrument degrees of freedom) are driven by steel cables, each of which passes over multiple guide pulleys of different diameters; the controller uses only motor-side optical encoders + a kinematic model (according to Miyasaka).
- **The test bench can be fitted with joint-side encoders** (rotary encoders for J1/J2, a linear optical scale for J3), so it supports the open-loop evaluation of "input motor trajectory → predict joints → compare with joint-side ground truth" -- exactly what the dVRK cannot do (the dVRK can only obtain joint ground truth through external fiducials / optical tracking).
- **The other half of the error-modeling literature**: Haghighipanah (UKF estimation of cable stretch and friction), Mahler 2014 (GPR + LED motion capture), and Peng 2020 (data-driven accuracy estimation with 3 spheres + 4 RGB cameras) were all done on RAVEN II, and are repeatedly cited by Hwang / Barragan on the dVRK side.
- The core claim of MiDAS - Multimodal Data Acquisition for RAMIS can also be verified against ground truth only on Raven-II (internal telemetry is not obtainable from the da Vinci Xi).

> ℹ️ Not verified within the vault: the history of development and commercialization (UCSC collaborators, Applied Dexterity, etc.), and the number of institutions currently operating it.

## Related

- [[dVRK (da Vinci Research Kit)]] — the parallel open research platform
- [[da Vinci]] — the clinical counterpart with cable-driven mechanisms
- [[Hysteresis]] · [[System Identification]] · [[Kinematic Calibration]]

## Appears in

