---
type: source
domains: [Robotics]
source_path: "[[Notes_Preserving Operator Intent Under Actuation Constraints - Teleoperation of Manipulators with Coupled Transmissions]]"
authors: Xuhan Miao*, Zijin Han*, Yutong Shen, Haidong Huang, Shanliushui Gao, Lei Zhang, Xiaocong Li, Chenguang Yang† (Beijing University of Technology · Hong Kong Polytechnic University · SynnoverAI · TUM · Hamburg · Eastern Institute of Technology, Ningbo)
venue: preprint 2610.29565v1 (cs.RO, IEEE conference two-column, 6 pages, 11 refs; no code)
date: 2026-10-21
tags: [teleoperation, leader-follower, differential-wrist, coupled-transmission, actuator-saturation, gravity-compensation, constrained-qp, intent-preservation]
updated: 2026-10-25
aliases: [Preserving Operator Intent Under Actuation Constraints, Intent-Preserving Teleoperation of Manipulators with Coupled Transmissions, Differential-Wrist Teleoperation]
---

## TL;DR

A short, engineering-oriented paper: the follower wrist of the authors' self-built low-cost leader-follower arm is a **differential wrist** (two DM4310 motors jointly drive pitch and roll through timing belts + differential gears, $\theta_w=Bq_w$). The original implementation first converted commands by sum and difference and then **clipped each motor independently** — as soon as one motor saturates while the other does not, the pitch:roll ratio changes and the **direction of motion deviates from the operator's intent**; gravity compensation also consumes torque margin depending on the configuration, and temporarily infeasible commands are integrated into position error, causing a "catch-up" jump once saturation clears. The method writes transmission coupling, gravity and motor limits uniformly in **actuator space**: a constrained QP with execution progress $\alpha\in[0,1]$ projects the command onto the feasible set (**slow down first, change direction second**), the reference **integrates only feasible velocities**, and on communication dropout it is frozen and synchronized with the measured state.

## Key contributions / claims

- ⭐ **Geometric point**: a box constraint in motor space is not a box in joint space — when $\kappa_p=\kappa_r$ the feasible set is a **diamond** $|\dot q_p|+|\dot q_r|\le\bar v/\kappa_p$, so any per-joint limit is already geometrically wrong. Under a linear map, scaling along the ray preserves direction, whereas coordinate-wise truncation does not (hand-worked example from the notes: a 1:2 command is clipped to 1:3, a deviation of ≈8°).
- **Using $\alpha\xi_h$ instead of $\xi_h$ as the QP target** = task scaling; a $P_\parallel/P_\perp$ decomposition then penalizes the orthogonal component — but this is a **soft** priority (determined by weights), not a lexicographic one.
- **Integrating only the QP-feasible solution into the reference + synchronizing with the measured state on dropout** = the teleoperation version of [[Actuator Saturation|anti-windup]]; the price is that the relative leader-follower pose drifts during saturation (isomorphic to realignment after a da Vinci clutch, added in the notes).
- Ablation (changing only the gravity compensation configuration): the six-channel mean velocity std goes from 22.41 without compensation → **5.91 (−73.6%)** with the full method.
- ⚠️ **Counter-evidence and reporting caveats** (the note author's judgment): ==**compensating only Pitch 1 gives a std of 3.99, lower than the 5.91 of the full method**==, which the paper passes over in a single sentence, weakening the conclusion that "joint design is required"; the abstract claims superiority over direct mapping, but **the body contains no numbers at all for direct mapping**; velocity std measures "whether it jitters" rather than "whether the direction is right" — the core claim (direction preservation) has **no direct metric** (no twist angle, pitch:roll ratio error, or $\alpha(t)$); everything is in raw units; the QP solver / frequency / weights / limit values are not reported; the abstract says "leader gravity compensation" while the method section models the **follower**; Eq. (16) as literally written lacks the $\lambda_\alpha(1-\alpha)^2$ term and would degenerate to $\alpha=0$; Eq. (21) may count wrist gravity twice.
- **Implications for imitation learning data** (inference from the notes): when [[ALOHA]]-style pipelines use leader joint angles as action labels, the label ≠ what was actually executed in saturated segments; it is advisable to record the "executable reference" or the measured follower state, and $\alpha<1$ can serve as a data quality flag.

## Involves

- Entities: [[ALOHA]] · [[da Vinci]] · [[dVRK (da Vinci Research Kit)]] (EndoWrist cable coupling is the same kind of mathematical object, added in the notes)
- Concepts: [[Teleoperation]] · [[Actuator Saturation]] · [[Inverse Kinematics]] (Jacobian pseudoinverse) · [[Forward Kinematics]] · [[PID Control]] (gravity feedforward + cascaded position-velocity loop) · [[Torque Transparency]] · [[Imitation Learning]]

## Related sources

- [[Sensory Glove-Based Surgical Robot User Interface]] — the same conclusion carries over to action labels: clutching / saturation makes the master-side command ≠ execution, so demonstration labels should preferably be taken from the slave side
- [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]] — master-slave decoupling during clutching is a hidden pitfall for imitation learning; the freeze-and-synchronize strategy in this paper makes the same point
- [[ACT-ALOHA - Action Chunking with Transformers]] — a representative of low-cost leader-follower setups that use leader joint angles as labels ([2] in this paper)

> For details, see the original: `Robotics/Notes/Notes_Preserving Operator Intent Under Actuation Constraints - Teleoperation of Manipulators with Coupled Transmissions.md`. This card only synthesizes and cross-references; it does not reproduce the full text.
