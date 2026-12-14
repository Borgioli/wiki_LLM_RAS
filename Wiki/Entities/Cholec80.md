---
type: entity
category: dataset
aliases: [Cholec80, Cholec80 dataset]
domains: [Surgery Robotics]
tags: [dataset, surgical-video, phase-recognition]
updated: 2026-11-20
sources: 11
---

**Cholec80** is the most cited cornerstone dataset in surgical scene understanding, released by [[Nicolas Padoy]]'s group (CAMMA, [[University of Strasbourg]] / [[IHU Strasbourg]]) together with [[EndoNet (Cholec80)|EndoNet]] (IEEE TMI 2017). It comprises 80 videos of laparoscopic cholecystectomy, annotated frame by frame with surgical phases and tools. It is the standard benchmark for phase recognition / tool presence detection, and also the source video pool for triplet datasets such as CholecT45/T50 and for a number of surgical video world model works.

## Key facts

- **Scale**: 80 laparoscopic cholecystectomy videos, performed by 13 surgeons
- **Acquisition**: recorded at 25 fps and downsampled to 1 fps for processing
- **Annotations**: **7 surgical phases** (single-label) + **7 surgical tools** (frame-wise binary presence; a tool counts as present only if "at least half of the tool tip is visible")
- **Split**: 40 cases for fine-tuning (about 86K annotated frames) + 40 cases for evaluation
- **Lineage**: its superset is Cholec120; [[CholecT50|CholecT45/T50]] add ⟨instrument, verb, target⟩ triplet annotations on the same videos

## Related

- [[EndoNet (Cholec80)]] — the original paper that released Cholec80
- [[CholecT50]] — action triplet dataset with finer-grained annotations on Cholec80 videos
- [[Nicolas Padoy]] · [[University of Strasbourg]] · [[IHU Strasbourg]]
- [[Surgical Phase Recognition]]
- [[Cholecystectomy]]

## Appears in

- [[EndoNet (Cholec80)]]
- [[CholecT50 (Data Splits and Metrics)]]
- [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]] — used to define the gap at the "video and annotations only" tier: without kinematics, one cannot estimate the 3D position of an instrument or its distance to tissue
- [[Expanded CRCD]] — a reference point in the cross-dataset comparison: the Cholec80 family is far larger in data volume but **has no action channel** (no kinematics, no foot pedals)
- [[InnerLogic-Surg]] — one of the 20 linear probing benchmarks
- [[Surg-UniWorld]] — builds the Cholec80-SurgWAM benchmark for controllable surgical video generation (test on video71–80, 897 clips)
- [[Swin-TTE YOLO-Guided Phase Recognition (Cholec80)|Swin-TTE]] (2026-10 arXiv: Swin-T + 12-frame temporal Transformer + causal mode smoothing; acc 92 % on Cholec80 61–80, with baseline numbers copied over despite different test sets)
- [[SurgWorld - Surgical Representations Beyond Observation via Latent Prediction|SurgWorld (BUPT)]] (one of the pretraining corpora; frozen-probe phase Acc 89.42 / F1 81.64, reaching 0.85 Acc with just 10% of the labels)
