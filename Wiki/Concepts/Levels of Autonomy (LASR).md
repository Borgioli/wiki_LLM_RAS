---
type: concept
aliases:
  - LASR
  - Levels of Autonomy in Surgical Robotics (LASR)
  - Levels of Autonomy
domains:
  - Surgery Robotics
tags:
  - concept
  - surgical-robotics
  - autonomy
updated: 2026-09-28
sources: 13
---

A classification framework for surgical autonomy published by Yang et al. in *Science Robotics* in 2017. It divides robot-assisted surgery, from full teleoperation to full autonomy, into 6 levels (0–5), and has since become the standard frame of reference in surgical robotics.

## Why It Matters

- Provides a **unified language of autonomy** across studies and systems, making work on platforms such as [[STAR (Smart Tissue Autonomous Robot)]] and [[dVRK (da Vinci Research Kit)]] directly comparable
- Clarifies the threshold requirements for regulation (FDA) and clinical validation: each step up a level requires new proof of safety
- Frequently cited in the context of work by researchers such as [[Michael Yip]] and [[Nicolas Padoy]]


## Prerequisites

- [[Teleoperation]] → [[Imitation Learning]] → (this concept)

[[Teleoperation]] is Level 0, the foundation of the whole ladder. [[Imitation Learning]] is the current practical means of pushing systems from L0 to L2–3 ([[STAR (Smart Tissue Autonomous Robot)]] and [[SRT-H]] both sit in this band). Only once you know where existing systems stand, and what got them there, does this grading table become more than just a table.

## Variants/Lineage

| Level | Name | Description |
|---|---|---|
| 0 | No Autonomy | Pure teleoperation; the robot entirely follows the surgeon's input |
| 1 | Robot Assistance | Assisted stabilization (tremor filter, motion scaling) |
| 2 | Task Autonomy | Autonomy for a single step (e.g., automatically placing one stitch) |
| 3 | Conditional Autonomy | Autonomous under specific conditions; requires surgeon approval to proceed |
| 4 | High Autonomy | Autonomous over the whole procedure; the surgeon intervenes only on anomalies |
| 5 | Full Autonomy | Complete surgery without human supervision |

The most advanced current systems ([[STAR (Smart Tissue Autonomous Robot)]], [[SRT-H]]) hover around Level 2–3. The item-by-item grading in the [[Autonomous Robotic Surgery, Surgical Video and World Models (Review)|J Robot Surg 2026 review]] (Table 3) is: STAR 2016 = L2, STAR laparoscopic 2022 = L2–3, SRT-H 2025 = L3 (phase level: the clipping + cutting phase of cholecystectomy); **neither L4 nor L5 has been demonstrated in soft-tissue surgery, and no autonomous soft-tissue surgery has been performed on a human**.

**Two qualifications to remember when using the scale** (from the same review):
- **Autonomy is a property of "robot × specified task × specified context", not a property of the robot**: the same robotic arm may be at L1 during dissection and at L2 during suturing.
- **Regulatory classification does not follow autonomy level**: of the 49 surgical robots that received FDA clearance between 2015 and 2023, graded by Lee et al. 2024 under their own five-level scheme, 86% were at L1 and 6% at L3; the EU's MDR and AI Act also classify by intended use and risk. L1 and L3 devices may therefore fall into the same regulatory class, which the authors regard as the core governance gap in this field.

> ⚠️ Contradiction: the grading of STAR is inconsistent within this vault. The [[STAR (Smart Tissue Autonomous Robot)]] entity page says "approaching L3–L4" and "an L3+ milestone"; Table 3 and the body text of the J Robot Surg 2026 review give L2 (2016) / L2–3 (2022); and the review's own Fig. 1 places STAR in the L3 cell (an internal inconsistency). Table 3 of the review takes precedence, because it states the task scope item by item.

## vs. Adjacent Concepts

| | LASR | SAE Driving Levels | General AI Autonomy |
|---|---|---|---|
| Domain | Surgery | Autonomous driving | General-purpose agents |
| Reference | Yang 2017 | SAE J3016 | — |
| Meaning of the highest level | Complete surgery without supervision | Driving with no steering wheel | AGI |

## Related

- [[STAR (Smart Tissue Autonomous Robot)]]
- [[dVRK (da Vinci Research Kit)]]
- [[SurgFUTR]]
- [[Surgical Phase Recognition]]
- [[Surgical Anticipation]]
- [[Michael Yip]]
- [[Nicolas Padoy]]
- [[Full-Stack Robotics]]
- [[Cholecystectomy]]
- [[Pier Cristoforo Giulianotti]]
- [[Uncertainty Quantification]]

## Appears in

- [[Lit Review - Autonomous Surgery Robotics]]
- [[Lit Review - Autonomous Surgery Robotics (Organized)]]
- [[Overthink Ep119 - Driving]]
- [[Autonomous Dissection in Robotic Cholecystectomy]] — the next step for the hybrid scheme is now clear: the clinically safer **hook-and-pull** (hook and pull first, and apply energy only if the tissue does not break) has not yet been implemented; it also **explicitly does not report a task success rate**, because an adaptive boundary has no fixed ground truth
- [[Autonomous Robotic Surgery, Surgical Video and World Models (Review)]] — item-by-item grading table for STAR/SRT-H + level distribution of FDA-cleared devices (86% L1); points out that regulation classifies by risk rather than by autonomy level
- [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy|AROPN]] — one concrete realization of "supervised autonomy": the blade moves only after each CSI / PDD cutting plan has been approved in RViz2, with four layers of safety interlocks and a 2 mm/s cutting speed that gives the supervisor a 3 s reaction window; across 8 procedures the supervisor requested replanning 20 times in total — humans remain the fallback when perception fails
- [[SRT-H (paper)]] — the authors self-assign LoA IV (LoEC IV / LoTC IV) according to Haidegger (2019); this is inconsistent with the L3 assigned by the review

## Next

- [[Uncertainty Quantification]] — **the gate to climbing higher**: without a confidence estimate there is no criterion for "when to hand control back to the surgeon", and L3 "conditional autonomy" does not hold by definition.
- [[Surgical Phase Recognition]] — upstream module: phase awareness is a prerequisite for conditional autonomy.
- [[Discretion]] — a more fundamental challenge: whether the judgments in surgery that cannot be written down as metrics can be accommodated by a grading table at all.
