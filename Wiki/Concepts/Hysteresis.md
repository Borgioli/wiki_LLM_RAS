---
type: concept
aliases:
  - Hysteresis
  - Hysteresis Effect
  - Hysteresis Model
  - Bouc-Wen Model
  - Bouc-Wen Hysteresis
domains:
  - Surgery Robotics
  - Robotics
tags: [hysteresis, cable-driven, bouc-wen, backlash, friction, dvrk, raven-ii, system-identification]
updated: 2026-10-28
sources: 5
---

**Hysteresis**: the output of a system depends not only on the current input but also on the **history of the input** (in particular, the direction from which the last reversal came). A single input value corresponds to multiple output values; loading and unloading follow different paths and enclose an energy-dissipating loop. Classical hysteresis is **rate-independent and has memory**. In this vault it refers almost exclusively to the transmission error of **cable-driven surgical robots**: with the motor turned to the same angle, the joint comes to rest at different positions.

## Why It Matters / Motivation

- **What problem it addresses / where it comes from**: The encoders of [[da Vinci]] / [[dVRK (da Vinci Research Kit)|dVRK]] / [[RAVEN II]] are mounted on the **motor side**, and between motor and joint there is a steel cable that stretches, exhibits hysteresis, and also has to wrap around a series of pulleys. Hysteresis is precisely the main body of the "non-geometric error" branch in [[Kinematic Calibration]]: encoders cannot see it in principle, and static DH identification cannot fit it away either (it is not a function of configuration, but of configuration + history).
- **What would happen if it disappeared** (counterfactual): the error model would only need a static mapping from "current command → actual position", and a single lookup table or one calibration would suffice. Measurements show otherwise: the RMSE of dVRK wrist joints q4–q6 is 10–20°, and all forward models improve once history is added ([[Efficiently Calibrating Cable-Driven Surgical Robots with RGBD Fiducials and RNNs|Hwang 2020]]); without the previous-step information, the validation loss of the control error network does not come down ([[Improving the Realism of Robotic Surgery Simulation via Error Injection|Barragan 2024]]).

## Prerequisites

- [[Kinematic Calibration]] → (this concept)

The order cannot be reversed: one must first understand that "the encoder is on the motor side and the joint angle is inferred" before seeing why hysteresis is an **unobservable** error, rather than just another parameter waiting to be fitted.

## Variants / Lineage

- **Physical model: Bouc-Wen cable-stretch hysteresis** (Miyasaka). Hysteresis is placed in the **force-strain relationship** of the cable: a 9-parameter modified Bouc-Wen (including a slack segment for "a cable can only pull, not push") + linear damping, which can be written as a Duhem operator. The internal variable $z$ is an **unmeasurable hidden state**, so feeding back the true joint angle alone is not enough to make the state Markovian.
- **Physical model: tension-dependent pulley Coulomb friction** (same as above). Strictly speaking this is friction rather than material hysteresis, but in position it manifests as a **direction-dependent dead zone that widens with tension**, superimposed on the cable hysteresis.
- **Simplified operator: play / backlash operator**: a constant-width dead zone, the simplest ablation baseline for Bouc-Wen + friction.
- **Black box: learned forward models with a history window**. An LSTM consumes the commands of the previous H steps ([[Efficiently Calibrating Cable-Driven Surgical Robots with RGBD Fiducials and RNNs|Hwang 2020]]: saturates at H ≈ 2–4; [[Automating Surgical Peg Transfer - Calibration with Deep Learning|Hwang 2022]]: previous 5 steps); or only the previous-step measurement is concatenated ([[Improving the Realism of Robotic Surgery Simulation via Error Injection|Barragan 2024]]). ⚠️ The data in all three papers were collected in a **stop-and-go** manner, so H counts stopping points rather than time. None of them currently provides evidence on how long a memory is needed in continuous motion.

## vs.

- **vs. [[Compliance]]**: compliance is an elastic "force → displacement" relationship, in principle memoryless; hysteresis means loading and unloading follow different paths, with memory. A cable has both (the $f_1$ backbone of Bouc-Wen is compliance, and the $f_2 z$ term is hysteresis).
- **vs. constant offset**: a constant offset can be eliminated by calibrating once per installation; hysteresis cannot. As to which of the two q4 on the dVRK actually is, two papers from the same group give opposite signals (see below).


## Related

- [[Kinematic Calibration]]
- [[Compliance]]
- [[System Identification]]
- [[dVRK (da Vinci Research Kit)]]
- [[RAVEN II]]

## Appears in

- [[Improving the Realism of Robotic Surgery Simulation via Error Injection]] — lists cable hysteresis as one of the sources of $A-M$ (mechanical error); the NN1 ablation shows that previous-step information is indispensable, but all data were sampled after coming to a full stop, covering only static error
- [[Automating Surgical Peg Transfer - Calibration with Deep Learning]] — for dVRK wrist joints q5 and q6, SD and RMSE are of the same order of magnitude, which the authors call "hysteresis + coupling"; q4 is mainly a constant offset (in tension with the LASSO coefficients of Hwang 2020, see the contradiction note above)
- [[Efficiently Calibrating Cable-Driven Surgical Robots with RGBD Fiducials and RNNs]] — history-window ablation: all forward models with H > 0 outperform H = 0, most converge at H ≈ 2, best at H ≈ 4; LASSO coefficients show that q4 also has some hysteresis. ⚠️ H counts stopping points (the authors explicitly assume a full stop between commands) and carries no information on the memory length for continuous motion
- [[Real-time Visual Tool Pose Correction via Differentiable Simulation]] — corroborating evidence: gravity × transmission backlash makes joint error larger when the ECM is close to vertical, and the error distribution resembles a mixture of several Gaussians — hysteresis / backlash varies with configuration and load

## Next

- [[System Identification]] — the identifiability of the hidden state $z$ and the lumped parameters is the real difficulty in transferring physical hysteresis models to sealed instruments.
