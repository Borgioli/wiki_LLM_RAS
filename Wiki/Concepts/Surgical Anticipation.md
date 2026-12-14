---
type: concept
aliases:
  - Surgical Anticipation
domains:
  - Surgery Robotics
tags:
  - temporal-prediction
  - surgical-workflow
  - safety
updated: 2026-08-03
sources: 5
---

**Surgical Anticipation** is the set of tasks that predict surgical events that have **not yet occurred** from surgical video/sensor streams, including: predicting the next phase (Phase), surgical tools about to appear, the time remaining until the current phase ends (Remaining Time Estimation), and multi-step action sequence prediction. Unlike [[Surgical Phase Recognition]], which only performs classification, Anticipation requires issuing a warning **before the event happens**.

## Why It Matters

- **Intraoperative safety warnings**: If dangerous maneuvers (such as dissection steps next to major vessels) can be predicted in advance, the operating room system can alert the surgeon or automatically slow down.
- **Resource scheduling**: Knowing in advance which instruments the next phase requires lets nurses hand them over on time, shortening the operation.
- **[[Levels of Autonomy (LASR)]]**: In autonomous surgical robotics, Anticipation is a prerequisite for high autonomy (L3/L4) — the robot needs to plan rather than merely react.
- **[[SurgFUTR]]** unifies all prediction tasks (Anticipation, recognition, remaining time, tool prediction) as "state-change classification": (current state → next state) × {starts/continues/ends/does not occur}, so that a single pretraining covers all downstream tasks.


## Prerequisites

- [[Surgical Phase Recognition]] → (this concept)

A single prerequisite with a clear relationship: recognition is a posteriori (which phase the current frame is in), while anticipation is forward-looking (which phase will be entered in the future). The two **share the feature backbone and only swap the prediction head** — so the order cannot be reversed, nor should they be treated as two independent tasks.

## Variants / Lineage

| Subtask | Output | Typical time horizon |
|--------|------|-------------|
| Next Phase Anticipation | Next phase ID | Several minutes |
| Remaining Duration Estimation | Continuous time value | Entire operation |
| Tool Appearance Prediction | Tool category | Seconds to minutes |
| Action Anticipation | Action sequence | Seconds |

- **Deterministic prediction vs. probability distribution prediction**: Some methods output deterministic labels, while others (such as LLM generation paths) output multimodal distributions.
- **Single-frame vs. temporal input**: [[Transformer]]-based methods (such as [[SurgFUTR]]) use video frame sequences; early methods used a single-frame CNN + HMM.

## vs.

- Difference from **[[Surgical Phase Recognition]]**: Recognition labels the *current* state (online classification); Anticipation forecasts *future* events, which is more difficult and has a higher annotation cost.
- Difference from **[[World Model]]**: A World Model builds complete transition dynamics for planning, whereas Anticipation usually predicts only discrete events at the surgical workflow level and does not construct pixel-level future frames.

## Related

- [[SurgFUTR]] — representative framework that unifies Anticipation as a pretraining objective
- [[Surgical Phase Recognition]] — complementary task, sharing datasets (Cholec80, etc.)
- [[Transformer]] — mainstream backbone architecture
- [[SurgWM (Surgical Vision World Model)]] — provides deeper prediction of future visual states
- [[Nicolas Padoy]] — core researcher in this subfield
- [[Levels of Autonomy (LASR)]] — application motivation
- [[Cholecystectomy]]

## Appears in

- [[SurgFUTR]]
- [[Surgical Data Science]] (context-aware assistance: remaining duration prediction / anticipate needs)

## Next

- [[Levels of Autonomy (LASR)]] — the demand side: L3/L4 require the robot to plan rather than merely react, and anticipation is a prerequisite.
- [[World Model]] — a more thorough shift: instead of predicting discrete labels, predict the future scene itself.
- [[Uncertainty Quantification]] — the further ahead the prediction, the more uncertain it is; when to issue a warning is a calibration problem.
