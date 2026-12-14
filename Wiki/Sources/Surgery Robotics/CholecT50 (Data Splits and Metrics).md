---
type: source
domains: [Surgery Robotics]
source_path: "[[Notes_Data Splits and Metrics for Method Benchmarking on Surgical Action Triplet Datasets (CholecT50)]]"
authors: Chinedu Innocent Nwoye, Nicolas Padoy
venue: arXiv preprint (Benchmark Study; arXiv:2204.05235, 2022–2023)
date: 2022-04-12
tags: [surgical-dataset, cholect50, action-triplet, benchmark, plwm-background]
updated: 2026-07-23
aliases: [ivtmetrics]
---
## TL;DR

A standards-setting paper (not a new model) that "lays down the rules" for the **surgical action triplet** research direction. It does three things: (1) defines official **data splits** for **CholecT50** (50 laparoscopic cholecystectomy videos, 100 ⟨instrument, verb, target⟩ triplet classes) and its first public subset **CholecT45** (45 videos) — the RDV split (reproducing earlier work), the CholecTriplet challenge split (hidden test set, 6 null classes excluded → 94 classes), and the **5-fold cross-validation split recommended for research** (covers all 100 classes, with std); (2) standardizes the evaluation **metrics** — component AP (AP_I/AP_V/AP_T), triplet AP (AP_IV/AP_IT/**AP_IVT as the primary metric**), and detection AP + Triplet Association Scores; (3) packages these into the open-source library **ivtmetrics** (`pip install ivtmetrics`), and reruns the three baselines Tripnet / Attention Tripnet / Rendezvous on all three splits to provide comparable benchmarks. Core finding: AP_I(~89%) ≫ AP_V(~60%) ≫ AP_T(~40%) ≫ AP_IVT(~29%), which quantifies that "recognizing the tool is easy, recognizing the complete interaction triplet is extremely hard".

## Key contributions / claims

- Defines official splits + metrics + a toolkit for CholecT45/T50, so that surgical triplet research can be compared fairly side by side and its progress tracked
- Recommends **5-fold cross-validation** to counter the long-tail class imbalance of a single test set (every class of rare but critical triplets gets evaluated)
- **AP_IVT (the complete triplet) is the primary metric** — the most stringent and the most clinically meaningful; the cliff-like drop in performance quantifies that the task's difficulty lies in the verb / tiny targets / binding the three components together
- The public **ivtmetrics** library pins down the evaluation protocol as reusable code, eliminating systematic misreadings across splits / filtered-vs-direct
- Makes the lineage explicit: the CholecT45 videos belong to [[Cholec80]], and the remaining CholecT50 videos belong to Cholec120 — surgical recordings from the same source, with annotations refined from phase/tool to triplet

## Involves

- Entities: [[CholecT50]] · [[Cholec80]] (parent video set) · [[University of Strasbourg]] · [[IHU Strasbourg]] · [[Nicolas Padoy]]
- Concepts: [[Surgical Action Triplet]] · [[Surgical Phase Recognition]]
- [[Cholecystectomy]]

## Related sources

- [[EndoNet (Cholec80)]] — the origin of Cholec80, the parent video set of CholecT45/T50; the present paper is its "same-source, finer annotation granularity" extension
- [[SurgFUTR]] — its cystic triplet / future-event prediction is built directly on the CV split and AP_IVT protocol defined here
- [[Cosmos-H-Surgical]] · [[Predictive Latent Models for Deformable Surgical Scene Dynamics (Source Card)]] · [[Background Roadmap - PLWM Getting-Started Roadmap]] (surgery-specific datasets / foundation layer)

> See the original text for details.
> Frozen (codex review + PDF verification, 2026-07-23).
