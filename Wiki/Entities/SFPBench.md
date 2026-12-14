---
type: entity
category: benchmark
aliases:
  - SFP-Bench
  - Surgical Future Prediction Benchmark
  - SFPBench Benchmark
domains:
  - Surgery Robotics
tags:
  - benchmark
updated: 2026-06-08
sources: 2
---

**SFPBench (Surgical Future Prediction Benchmark)** is a benchmark for surgical future prediction proposed alongside [[SurgFUTR]]. It uniformly covers **5 tasks × 4 datasets × 3 procedure types**, providing the community with an evaluation standard for surgical prediction across time scales and procedure types.

## Key facts

- **Scale**: 5 tasks × 4 datasets × 3 procedure types (including cholecystectomy, gastric bypass, etc.)
- **Task types**: short-term and long-term surgical future prediction (phase/triplet/event prediction, etc.), unified under the [[State-Change Learning]] formulation
- **Accompanying method**: SurgFUTR-TS consistently outperforms baselines such as VideoMAEv2, EndoViT, and SurgeNetXL on all tasks
- **Validation**: cross-procedure transfer from cholecystectomy → gastric bypass
- **Authors**: Saurav Sharma, Chinedu Nwoye, Didier Mutter, [[Nicolas Padoy]] ([[University of Strasbourg]] / [[IHU Strasbourg]])

## Related

- [[SurgFUTR]]
- [[State-Change Learning]]
- [[Surgical Anticipation]]
- [[Surgical Foundation Models]]
- [[Nicolas Padoy]]
- [[University of Strasbourg]]

## Appears in

- [[SurgFUTR]]
