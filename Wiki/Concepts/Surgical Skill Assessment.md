---
type: concept
aliases:
  - Surgical Skill Evaluation
  - Surgical Gesture Assessment
domains:
  - Surgery Robotics
tags: []
updated: 2026-09-01
sources: 4
---

**Surgical Skill Assessment** refers to the task of automatically judging how well a surgical maneuver was executed (e.g., ideal / non-ideal, expert / novice, OSATS scores). It is a key capability for surgical education, credentialing, and closing the safety loop in autonomous surgery. Traditionally it has relied on manual scoring (time-consuming and subjective); in recent years the field has shifted toward automatic scoring with video/kinematic models.

## Why It Matters

Skill assessment serves surgical training and is also part of safety verification for autonomous suturing ([[Suturing Autonomy]]): the system needs to judge whether its own actions, or demonstrated ones, are "good enough". The dataset of [[Towards Suturing World Models]] uniquely provides **ideal/non-ideal skill labels** (covering the four stages Needle Positioning/Targeting/Driving/Withdrawal × 2 quality classes), which a generative model can use to distinguish the two levels of execution quality, opening up the direction of "using world models for skill assessment/feedback". This label signal has not yet been fully exploited and is an open question worth exploring.

## Variants / Lineage

- **Binary quality labels**: ideal / non-ideal suturing sub-actions ([[Towards Suturing World Models]]).
- **Expert vs. novice / OSATS scoring**: the classic paradigm for surgical skill assessment (datasets such as JIGSAWS).
- **Generative assessment**: implicitly encoding quality with a [[Latent Video Diffusion]] world model.

## vs.

- **vs. [[Surgical Phase Recognition]]**: phase recognition determines "which step is being performed now"; skill assessment determines "how well this step is being done".
- **vs. [[Surgical Skill Assessment|Action Recognition]]**: action recognition identifies the action category; skill assessment evaluates the execution quality of the same action.

## Related

- [[Suturing Autonomy]]
- [[Towards Suturing World Models]]
- [[Surgical Phase Recognition]]
- [[Latent Video Diffusion]]
- [[Surgical Foundation Models]]
- [[Imitation Learning]]

## Appears in

- [[Towards Suturing World Models]]
- [[Expanded CRCD]] -- 7 surgeons with experience ranging from 65 to 1500 cases, same task and platform → a natural paired skill-behavior set
MiDAS - Multimodal Data Acquisition for RAMIS -- real training bootcamp data from 40 participants, mostly second-/third-year residents; the 8-class suturing gesture taxonomy was iteratively validated by senior robotic surgeons
