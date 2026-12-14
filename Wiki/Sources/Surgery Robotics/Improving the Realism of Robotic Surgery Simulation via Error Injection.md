---
type: source
aliases:
  - Improving the Realism of Robotic Surgery Simulation Through Injection of Learning-Based Estimated Errors
  - Error Injection (ISMR 2024)
  - Barragan 2024
  - Learning-Based Error Injection
  - Error-Injection Simulator
domains: [Surgery Robotics]
source_path: "[[Notes_Improving the Realism of Robotic Surgery Simulation Through Injection of Learning-Based Estimated Errors]]"
authors: Juan Antonio Barragan, Hisashi Ishida, Adnan Munawar, Peter Kazanzides
venue: ISMR 2024 (arXiv:2406.07375v1; conference venue per the paper's repository README)
date: 2024-06-11
tags: [dvrk, kinematic-inaccuracy, real2sim, error-injection, simulation-realism, ambf, optical-tracking, hand-eye-calibration]
updated: 2026-10-28
---
## TL;DR

The [[Peter Kazanzides]] group ([[Johns Hopkins University|JHU]] / [[LCSR (Laboratory for Computational Sensing and Robotics)|LCSR]]) does not compensate for the inaccuracy of the real [[dVRK (da Vinci Research Kit)|dVRK]]; instead, it does the **reverse and injects the real robot's errors into an ideal simulator** (AMBF). Distinguishing the setpoint pose $S$, the encoder-measured pose $M$, and the actual pose $A$ measured by optical tracking, they use two small MLPs to separately learn the **control error** $M-S$ and the **kinematic + non-kinematic error** $A-M$. Both are output as joint offsets, and the simulator command is changed to $S+\alpha_1+\alpha_2$. On teleoperated test trajectories, the sim-real difference in actual pose dropped from **5.0 ± 2.0 mm / 3.6°** to **1.3 ± 0.6 mm / 1.7°**. The cost: all data (including the test trajectories) were measured **point by point after the robot had come to a full stop**, so only static errors are covered.

## Key Contributions / Claims

- **"Breaking an accurate robot is easier than fixing an inaccurate one"**: compensation requires the error estimate to be accurate at every instant, whereas injection only requires the error **distribution** to be similar. This finds a more error-tolerant use for learned error models, and also offers a "distribution matching" style of acceptance criterion for simulator fidelity.
- **The $S/M/A$ three-way decomposition**: it splits the controller failing to keep up ($M-S$, which varies with the controller version, e.g. whether a disturbance observer has been added) and mechanical structural inaccuracy ($A-M$, DH deviations + cable [[Hysteresis|hysteresis]] + deformation under external forces) into two separately measurable quantities.
- **Actual pose relies on optical tracking + [[Hand-Eye Calibration|AX=YB-style hand-eye calibration]]** (Atracsys fusionTrack, marker rigidly attached to the end effector), with IK yielding "ground-truth" values for all 6 joints, including the wrist. To avoid time synchronization between the tracker and the robot, **samples are taken only after the robot has stopped**.
- **Previous-step information is indispensable**: in the feature ablation for NN1, the validation loss would not come down without adding the previous measurement (direction encoding also speeds up convergence) -- direct evidence that the error depends on history. However, NN2 was not ablated separately.
- ⚠️ **Code audit by the note author (2026-10-27, not from the paper)**: the training data are not public (internal JHU SharePoint); the replay script also applies `wait()` + `sleep(0.2)` point by point to the test trajectories, meaning that the "teleoperation test" still measures static error; during injection evaluation, the "previous-step" inputs of both networks are taken from **real-robot** recordings, so performance may be overestimated when running standalone without the real robot; the injection code is hard-coded for the Classic LND.
- **No downstream validation**: no policy was trained in the error-injected simulator and then deployed on the real robot -- this is the gap in this line of work that most needs to be filled.

## Related Entries

- Entities: [[Peter Kazanzides]] · [[Johns Hopkins University]] · [[LCSR (Laboratory for Computational Sensing and Robotics)]] · [[dVRK (da Vinci Research Kit)]]
- Concepts: [[Kinematic Calibration]] · [[Hand-Eye Calibration]] · [[Hysteresis]] · [[Sim-to-Real Transfer]] · [[Compliance]] · [[Inverse Kinematics]]

## Related sources

- [[Efficiently Calibrating Cable-Driven Surgical Robots with RGBD Fiducials and RNNs]] -- this paper's "modeling error with joint offsets" directly follows it; that work uses an LSTM to consume history, while this paper falls back to small MLPs because it only handles the static case
- [[Automating Surgical Peg Transfer - Calibration with Deep Learning]] -- the same "command → actual" forward model, used to **correct** the real robot rather than to break the simulator
- [[Real-time Visual Tool Pose Correction via Differentiable Simulation]] -- uses this paper's noise injection model for synthetic-data pretraining (validation loss about 15% better); it is the only downstream use of this paper read so far
- [[Overcoming Imperfect Kinematics via Sim-to-Real Visuomotor Learning]] -- what the counterfactual looks like: with only constant joint biases randomized in simulation, open-loop IK replay scores 0/20 at ±4 cm

> For details, see the original: `source_path`. Local PDF [[Improving the Realism of Robotic Surgery Simulation Through Injection of Learning-Based Estimated Errors.pdf]]. This card only synthesizes and cross-references; it does not reproduce the full text.
