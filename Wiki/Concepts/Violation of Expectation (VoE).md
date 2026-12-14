---
type: concept
aliases: [Violation of Expectation, VoE, Violation-of-Expectation Paradigm, Surprise, Surprisal]
domains: [Robotics, Surgery Robotics]
tags: [concept, evaluation, world-model, physical-reasoning, uncertainty]
updated: 2026-09-22
sources: 2
---
**Violation of Expectation (VoE)** is an **evaluation** paradigm: rather than asking whether a model can generate good-looking futures, it asks **whether the model is surprised by events that violate physical laws**. The method is to apply perturbations to the same trajectory and measure the model's surprise (usually just the difference between prediction and reality), checking whether it assigns significantly higher surprise to "physically impossible" perturbations. The prototype comes from **developmental psychology**, where infants' looking time is used to judge whether they have internalized a given physical law.

## Why It Matters / Motivation

- **What problem it solves / where it comes from**: The evaluation of [[World Model|world models]] has long been dominated by **pixel metrics** such as PSNR / FVD / reconstruction error, and these metrics measure "does it look right", not "does it understand physics". A model that has only learned appearance statistics can perfectly well score nicely on FVD. VoE recasts the question into a form that a model **cannot bluff its way through on appearance**: to distinguish "an object teleported" from "an object changed color", it must have some grasp of the dynamics.
- **What would happen if it disappeared** (counterfactual): only two kinds of evaluation would remain: pixel fidelity (which can be inflated by appearance statistics) and downstream task success rate (expensive, requires an environment or a real robot, and conflates the quality of the world model with that of the planner). ==VoE sits right between the two: it needs no reconstruction, no annotation and no control loop, yet it gives a signal about "whether what was learned is dynamics or appearance"==.
- **Particularly well suited to surgical world models**: the open question in [[_PLWM (subtopic)]] has long pointed out that "existing work mostly stops at offline metrics (PSNR/FVD)", and the [[Uncertainty Quantification]] entry further notes that nobody knows when a rollout goes out of distribution. VoE gets its teeth into both: what it measures is precisely how the model's prediction error behaves on anomalous events.

## Prerequisites
- [[World Model]] → **definition of prediction error / surprise** → (this concept)

Why the order cannot be reversed: all of VoE's signal comes from a single quantity, "the model's prediction error". Without first making clear what the world model is predicting (pixels? latents? distributions?), "surprise" has no definition: in [[JEPA (Joint Embedding Predictive Architecture)|JEPA]]-style models it is a distance in latent space, whereas in generative world models it may be a pixel likelihood, and the two are not directly comparable.

## Variants / Lineage
- **Two classes of perturbation** (the approach of [[LeWorldModel (LeWM)]], based on its v3): **visual perturbations** (an abrupt change in object color: appearance changes, physics does not) and **physical perturbations** (object teleportation: breaks physical continuity). ==The paired design is the key: only by placing the two side by side can one separate "sensitivity to change" from "sensitivity to physically implausible change".==
- **Statistical criterion**: LeWM reports significance using a paired t-test (the teleportation perturbation gives $p<0.01$ on all environments). This is more falsifiable than merely plotting a surprise curve.
- **Developmental psychology prototype**: infant looking-time experiments (object permanence, support relations, continuity). The machine learning side has only in recent years borrowed it as a benchmark.

## vs.
- **Difference from [[Uncertainty Quantification]]**: **the easiest to confuse**. UQ asks "does the model know that it is uncertain", which is a question of **calibration**; VoE asks "is the model surprised by impossible events", which is a question of **knowledge**. A model can have very sensitive surprise yet be completely uncalibrated, and vice versa. But the two are neighbors in engineering terms: ==VoE's surprise signal is a natural candidate for OOD / anomaly detection==.
- **Difference from pixel-level prediction metrics (PSNR / FVD)**: the latter measure fidelity and can be inflated by appearance statistics; VoE measures the **differential pattern** of the error and is insensitive to absolute prediction quality.
- **Difference from downstream success rate**: success rate couples the quality of the world model with that of the planner (Two-Room in [[LeWorldModel (LeWM)]] is exactly an example of this coupling biting: planning is poor, but probing shows the representation is not bad); VoE measures only the model itself.

## Related
- [[World Model]] · [[Uncertainty Quantification]] · [[JEPA (Joint Embedding Predictive Architecture)]] · [[Latent Dynamics]]
- [[Representation Collapse]] · [[LeJEPA]]

## Appears in
- [[LeWorldModel (LeWM)]] -- applies paired visual (abrupt color change) and physical (teleportation) perturbations in three environments, TwoRoom / PushT / OGBench-Cube; teleportation significantly raises surprise in **all environments** (paired t-test $p<0.01$), while the rise from color changes is weaker and not significant. 📌 The paper's v2 limits "not significant" to the *cube color* item, whereas **v3 generalizes it to *color changes***: mind the version when citing

## Next
- [[Uncertainty Quantification]] -- adjacent and complementary: VoE provides the signal of "when one should be surprised", while UQ requires this signal to be **calibrated** into a value usable for downstream decisions (refusing to execute / handing back control).
