---
type: source
aliases:
  - Efficiently Calibrating Cable-Driven Surgical Robots with RGBD Fiducial Sensing and Recurrent Neural Networks
  - RGBD Fiducial Calibration (RA-L 2020)
  - Hwang 2020
  - RGBD fiducial calibration of cable-driven surgical robots
domains: [Surgery Robotics]
source_path: "[[Notes_Efficiently Calibrating Cable-Driven Surgical Robots with RGBD Fiducial Sensing and Recurrent Neural Networks]]"
authors: Minho Hwang, Brijen Thananjeyan, Samuel Paradis, Daniel Seita, Jeffrey Ichnowski, Danyal Fer, Thomas Low, Ken Goldberg
venue: IEEE RA-L 5(4), 2020 (arXiv:2003.08520v4)
date: 2020-03-19
tags: [dvrk, calibration, cable-driven, hysteresis, lstm, history-window, system-identification, peg-transfer]
updated: 2026-10-28
---
## TL;DR

[[Minho Hwang]] of [[Ken Goldberg]]'s group ([[UC Berkeley]] AUTOLAB) measures the true joint angles of the [[dVRK (da Vinci Research Kit)|dVRK]] using **$20 3D-printed colored spheres + a $1000 Zivid depth camera** (single-sphere RMS 0.32 mm, comparable to NDI Polaris; joint angles < 0.6°). The paper first shows that **the error lies almost entirely in the wrist joints q4–q6 (RMSE 10.7° / 11.0° / 20.6°) and remains essentially unchanged when the arm joints are fixed**, and then compares **13 models** on the wrist subsystem only: Linear / FF / LSTM × input of "command history (Cmd)" or "history of its own predictions (Est, trained with teacher forcing)" × output of "absolute angle (Abs)" or "error relative to the command (Delta)" × history window H. The best one, **RNN-Cmd-Delta, saturates at around H = 4** (most converge by H ≈ 2). Using it as a forward model for iterative inversion, end-effector error on unseen pick-and-place trajectories drops **from 2.96 to 0.65 mm**, and open-loop peg transfer improves from **39.4% to 96.7%**.

## Key contributions / claims

- ⚠️ **Quasi-staticity is an assumption the authors state explicitly, not an inference**: the Zivid runs at only 13 fps, so the paper assumes that "the robot comes to a stop between two commands". H therefore counts **stop points, not time**, and provides **no information whatsoever** about how much memory is needed under continuous motion.
- **History is indispensable**: all forward models with H > 0 outperform H = 0 ("temporal information is needed to compensate for hysteresis, cable stretch, and backlash-like effects"); the LASSO coefficients show that q4 has some [[Hysteresis|hysteresis]], while q5 and q6 have hysteresis + coupling.
- ⭐ **The training distribution has a huge impact**: the same model trained on random trajectories only gets down to 2.05 mm / 69.2%, whereas training on task-like trajectories gets down to 0.65 mm / 96.7%. Distribution shift is the primary risk for learned error models.
- **Quantitative evidence for wrist–arm decoupling**: q1–q3 are solved separately from two spheres on the shaft, decoupling the first three joints from the last three; with the arm joints fixed, the wrist RMSE of 10.0 / 11.9 / 19.9° is almost unchanged, so the wrist can be calibrated on its own (stronger evidence than the qualitative description in T-ASE 2022).
- **Est versus Cmd cannot be decided**: the paper does not say whether Est uses ground truth or its own predictions at validation time. If ground truth, then "feeding back the true state" carries no extra information under quasi-static conditions; if its own predictions, the result may simply reflect error accumulation from teacher forcing.
- **Other caveats for readers**: only the wrist is calibrated and the arm joints use ground truth at evaluation, so 0.65 mm is not the end-to-end error of the whole robot; measurement noise (up to 0.67 mm for a single sphere) is already of the same order as the post-compensation error; the "1.90 mm" in the main text is actually the median (the mean is 2.05).

## Related entities and concepts

- Entities: [[Minho Hwang]] · [[Ken Goldberg]] · [[UC Berkeley]] · [[dVRK (da Vinci Research Kit)]]
- Concepts: [[Kinematic Calibration]] · [[Hysteresis]] · [[System Identification]] · [[Inverse Kinematics]]

## Related sources

- [[Automating Surgical Peg Transfer - Calibration with Deep Learning]] — follow-up work: extends this paper's method to two arms and handover, switching to "random trajectories + fine sampling" to mitigate the distribution shift exposed here; however, the two papers give opposite signals about q4 (constant bias vs. hysteresis)
- [[Improving the Realism of Robotic Surgery Simulation via Error Injection]] — follows this paper's approach of "modeling error as joint offsets", but only compares having vs. not having information from the previous step
- [[Differentiable Rendering-based Pose Estimation for Surgical Instruments]] / [[Real-time Visual Tool Pose Correction via Differentiable Simulation]] — both cite this paper as representative of the "physical apparatus (marker / RGBD)" approach, in contrast to their own markerless vision methods

> For details, see the original: `source_path`. Local PDF [[Efficiently Calibrating Cable-Driven Surgical Robots with RGBD Fiducial Sensing and Recurrent Neural Networks.pdf]]. This card only synthesizes and cross-references; it does not reproduce the full text.
