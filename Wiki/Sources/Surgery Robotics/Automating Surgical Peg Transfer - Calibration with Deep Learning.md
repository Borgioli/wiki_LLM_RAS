---
type: source
aliases:
  - "Automating Surgical Peg Transfer: Calibration with Deep Learning Can Exceed Speed, Accuracy, and Consistency of Humans"
  - Peg Transfer (T-ASE 2022)
  - Hwang 2022
  - Automated peg transfer calibration
domains: [Surgery Robotics]
source_path: "[[Notes_Automating Surgical Peg Transfer - Calibration with Deep Learning Can Exceed Speed, Accuracy, and Consistency of Humans]]"
authors: Minho Hwang, Jeff Ichnowski, Brijen Thananjeyan, Daniel Seita, Samuel Paradis, Danyal Fer, Thomas Low, Ken Goldberg
venue: IEEE T-ASE 2022 (arXiv:2012.12844v3)
date: 2020-12-23
tags: [dvrk, calibration, cable-driven, hysteresis, lstm, peg-transfer, fls, trajectory-optimization, user-study]
updated: 2026-10-28
---
## TL;DR

[[Minho Hwang]] of [[Ken Goldberg]]'s group (AUTOLAB at [[UC Berkeley]]) carried the calibration method of the earlier work [[Efficiently Calibrating Cable-Driven Surgical Robots with RGBD Fiducials and RNNs|RA-L 2020]] over to the full FLS peg transfer task: 3D-printed colored spheres, 2 on the instrument shaft + 4 on the gripper, from which a Zivid depth camera recovers the true angles of the 6 joints (sphere center 0.32 mm, joint angle < 0.01 rad); an LSTM forward model takes the current command + **the previous 5 commands**, and at execution time the command is corrected by iterative inversion (< 10 ms). The data takes only 18 minutes to collect (1,355 points, changed to **random trajectories + fine sampling** to avoid collecting task-specific data). Without calibration, success rates on the three peg transfer variants are 17.7–54.4%; after calibration all reach 120/120. Compared with surgical residents, accuracy is on par, the bimanual task is faster, there are zero collisions, and variance is the smallest.

## Key contributions / claims

- ⭐ **Table I: dVRK error is almost entirely in the instrument wrist**. Arm joints q1–q3 have RMSE 0.001–0.004 rad / 0.15–0.51 mm; wrist joints q4–q6 have 0.15–0.26 rad, with a maximum of about 0.45 rad (converted to the tip, about 2–4 mm versus ≈ 0.5 mm for the arm). Wrist error is repeatable and unaffected by the arm (qualitative).
- **Wrist error falls into two types**: q4 has an RMSE much larger than its SD → **mainly a constant bias** (the authors call it a "small offset"; the note author infers from the statistics that it should be recalibrated at every instrument mounting); q5 and q6 have SD of the same order as RMSE → [[Hysteresis|hysteresis]] plus coupling.
- **q5 and q6 are strongly coupled**: commanding only one also moves the other (the authors attribute this to the two joints additionally having two cables routed together along the shaft). The dVRK instrument configuration already includes a nominal coupling matrix, so this is the **residual coupling after subtracting the constant matrix**, and it may vary with tension.
- **Task success rate demonstrates the value of the error model**: with the same perception, ICP registration and SQP time-optimal trajectories, differing only in calibration, the success rate goes from 17.7% → 100%.
- ⚠️ **This paper does not report post-calibration joint error** (the millimeter-level 2.96 → 0.65 mm comes from the earlier work); the sampling procedure is not described, but three clues — 1,355 points / 18 minutes ≈ 0.8 s per point, Zivid structured light requiring a static scene, and $q_c$ being defined as "equal to the encoder reading when at rest" — all point to **stopping at each point** — Table I very likely reflects only quasi-static error. Single instrument, light load in free space, Classic dVRK (inferred).

## Related

- Entities: [[Minho Hwang]] · [[Ken Goldberg]] · [[UC Berkeley]] · [[dVRK (da Vinci Research Kit)]]
- Concepts: [[Kinematic Calibration]] · [[Hysteresis]] · [[Inverse Kinematics]] · [[System Identification]]

## Related sources

- [[Efficiently Calibrating Cable-Driven Surgical Robots with RGBD Fiducials and RNNs]] — the earlier work and source of the method: the ablation over 13 models × history windows and the millimeter-level accuracy after compensation are all in that paper
- [[Improving the Realism of Robotic Surgery Simulation via Error Injection]] — an isomorphic "command → actual" forward model, used to degrade a simulator rather than to correct a real robot
- [[Overcoming Imperfect Kinematics via Sim-to-Real Visuomotor Learning]] — also peg transfer on the dVRK, but takes the route of "no calibration, visual closed-loop correction"
- [[Real-time Visual Tool Pose Correction via Differentiable Simulation]] — uses the magnitude of wrist error in this paper's Table I (0.15–0.26 rad) as the yardstick for "ground-truth accuracy must be at least one order of magnitude better"

> For details see the original: `source_path`. Local PDF [[Automating Surgical Peg Transfer - Calibration with Deep Learning Can Exceed Speed, Accuracy, and Consistency of Humans.pdf]]. This card only synthesizes and cross-references; it does not reproduce the full text.
