---
type: entity
category: dataset
aliases: [CholecT50, CholecT45, CholecT50 dataset, surgical action triplet dataset]
domains: [Surgery Robotics]
tags: [dataset, surgical-video, action-triplet, benchmark]
updated: 2026-11-20
sources: 7
---

**CholecT50 / CholecT45** are surgical action triplet datasets released by the team of [[Nicolas Padoy]] ([[University of Strasbourg]] / [[IHU Strasbourg]] CAMMA). Built on top of the [[Cholec80]] videos, they refine the annotation from phase/tool to ⟨instrument, verb, target⟩ triplets and are the standard benchmark for fine-grained surgical scene understanding (triplet recognition / detection / prediction). The official data splits and evaluation metrics are specified by [[CholecT50 (Data Splits and Metrics)]].

## Key facts

- **CholecT50**: 50 laparoscopic cholecystectomy videos, **100 triplet classes** (the combinations of 6 instrument × 10 verb × 15 target that actually occur), >151K triplet instances, including 13.0K instrument bboxes
- **CholecT45**: the first public subset (45 videos, belonging to [[Cholec80]]); the remaining CholecT50 videos belong to Cholec120
- **Primary metric**: AP_IVT (complete triplet); cliff-like drop-off curve AP_I ≫ AP_V ≫ AP_T ≫ AP_IVT
- **Official splits**: RDV / CholecTriplet Challenge (excluding 6 null classes) / the recommended 5-fold cross-validation
- **Toolkit**: ivtmetrics (`pip install ivtmetrics`)

## Related

- [[CholecT50 (Data Splits and Metrics)]] — the reference paper defining the official splits / metrics / ivtmetrics
- [[Cholec80]] — the parent video set
- [[SurgFUTR]] — performs future-event / cystic triplet prediction on CholecT45/T50
- [[Nicolas Padoy]] · [[University of Strasbourg]] · [[IHU Strasbourg]]
- [[Surgical Action Triplet]] · [[Surgical Phase Recognition]]
- [[Cholecystectomy]]

## Appears in

- [[CholecT50 (Data Splits and Metrics)]]
- [[EndoNet (Cholec80)]]
- [[SurgWorld - Surgical Representations Beyond Observation via Latent Prediction|SurgWorld (BUPT)]] (frozen attentive probe: $AP_{ivt}$ 44.32, versus 35.07 for DINOv3 ViT-H, the strongest baseline in the table)
