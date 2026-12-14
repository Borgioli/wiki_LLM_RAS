---
type: entity
category: dataset
aliases: [PitVis, PitVis-2023, PitVis Challenge, Pituitary Surgery Video Dataset, Endoscopic Endonasal Pituitary Surgery Dataset]
domains: [Surgery Robotics]
tags: [dataset, endoscopic-pituitary-surgery, surgical-workflow]
updated: 2026-11-20
sources: 3
---

**PitVis-2023** is an **endoscopic endonasal pituitary surgery** video dataset released with the MICCAI 2023 PitVis Challenge (Das et al., Medical Image Analysis 2025), originally used for workflow recognition of surgical steps and instruments.

## Key facts

- **Content**: 25 endoscopic pituitary surgery videos, with an average duration of more than one hour (as stated by [[SurgTransfer - Multi-Step Latent Action Modeling for Action Transfer|SurgTransfer]]).
- **Annotations**: surgical steps (e.g., establishing the nasal access corridor, tumor resection, debris clearance) and instruments.
- ⚠️ This is **endoscopic endonasal** surgery, not microscopic craniotomy; the appendix of [[SurgVeo (How Far Are Surgeons from Surgical World Models)|SurgVeo]] and a subsequent J Robot Surg review both mistakenly describe it as cranial microsurgery.
- Three uses in world models and representation learning: the neurosurgery evaluation track for zero-shot generation (SurgVeo), cross-video same-step pairing for latent action transfer (SurgTransfer), and an SSL pretraining corpus ([[SurgWorld - Surgical Representations Beyond Observation via Latent Prediction|SurgWorld (BUPT)]], 120,018 frames in the training portion).

## Related

- [[SurgToolLoc Dataset]] · [[Cholec80]] · [[Surgical Phase Recognition]] · [[World Model]]

## Appears in

- [[SurgVeo (How Far Are Surgeons from Surgical World Models)]] -- data source for the neurosurgery track
- [[SurgTransfer - Multi-Step Latent Action Modeling for Action Transfer]] -- one of the two evaluation datasets; source and target are taken from the same surgical step in different videos, and transfer CD-FVD is reduced by 69% relative to AdaWorld
- [[SurgWorld - Surgical Representations Beyond Observation via Latent Prediction]] -- one of the 9 SSL pretraining datasets
