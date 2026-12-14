---
type: entity
category: lab
aliases:
  - JHU
domains:
  - Surgery Robotics
tags: []
updated: 2026-11-30
sources: 17
---

The most important academic base for autonomous surgical robotics. The Krieger Lab, led by Axel Krieger, spearheaded the [[STAR (Smart Tissue Autonomous Robot)]] and [[SRT-H]] series, and is a major user of the [[dVRK (da Vinci Research Kit)]].

## Key facts

- **Krieger Lab**: Axel Krieger PI, the birthplace of [[STAR (Smart Tissue Autonomous Robot)]] — the world's first autonomous soft-tissue suturing in a real OR to surpass surgeon-level performance (2022 Science Robotics).
- **[[SRT-H]]**: Surgical Robot Transformer-H, JHU-led follow-up work that applies [[Transformer]] policies to complex surgical manipulation sequences, carrying on the spirit of STAR.
- **[[dVRK (da Vinci Research Kit)]]**: JHU is one of the foremost dVRK users worldwide, with a large number of experiments conducted on this platform.
- **Academic ecosystem**: together with [[Michael Yip]] (UCSD ARCLab) and [[Nicolas Padoy]] (Strasbourg), it forms a landscape of three major global academic centers for surgical robotics; [[LCSR (Laboratory for Computational Sensing and Robotics)|LCSR]] is the broader cross-departmental robotics research platform, and [[Axel Krieger]]'s IMERSE Lab belongs to it.
- **⭐ Structural contribution**: the [[dVRK (da Vinci Research Kit)]] itself originated from LCSR (Kazanzides et al., ICRA 2014). The vast majority of work in this vault's surgical domain runs on this hardware, which is precisely what makes results from different institutions and different years comparable with one another, and what makes cross-institution datasets such as [[Open-H-Embodiment]] possible.

## Related

- [[STAR (Smart Tissue Autonomous Robot)]] — landmark autonomous surgical system
- [[SRT-H]] — follow-up Transformer policy work
- [[dVRK (da Vinci Research Kit)]] — main experimental platform
- [[NVIDIA]] — organization in the same field (embodied / surgical AI)
- [[Michael Yip]] — collaborator/competitor in the field
- [[Nicolas Padoy]] — collaborator/competitor in the field
- [[Levels of Autonomy (LASR)]] — autonomy framework reference
- [[Imitation Learning]] — core learning method

## Appears in

- [[Lit Review - Autonomous Surgery Robotics (Organized)]]
- [[Notes - Predictive Latent World Models]]
- [[Surgical Data Science - Enabling Next-Generation Surgery|Surgical Data Science paper]] (co-authored by Kazanzides/Vedula/Hager/Taylor and others)
- [[An Open-Source Research Kit for the da Vinci Surgical System (dVRK)|dVRK paper]] (ICRA 2014 platform paper led by Kazanzides et al.)
- [[Open-H-Embodiment]] — JHU contributes `Surgical/jhu/imerse` · `Surgical/jhu/lcsr` (LCSR = Laboratory for Computational Sensing and Robotics) and `Endoscopy/jhu/imerse` to it, and is the only contributing institution spanning both major categories
- [[Cosmos-Surg-dVRK]] — world-model policy evaluation platform developed in collaboration with [[NVIDIA]] ([[Axel Krieger]], Juo-Tung Chen, Ji Woong Kim and others are on the author list)
- [[Overthink Ep162 - Addiction with Hanna Pickard]]
SurgPose - Articulated Robotic Surgical Tool Pose Estimation -- partner institution (Kazanzides)
- [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy|AROPN]] -- the Krieger group (LCSR) jointly with the Brady Urological Institute (Lokeshwar / Shepard / Ghazi / Singla provided clinical criteria and patient CT), plus FAU and Children's National; the first complete autonomous tumor resection
- [[Improving the Realism of Robotic Surgery Simulation via Error Injection]] -- error-injection work from the Kazanzides group (LCSR): a three-way $S/M/A$ decomposition + two small MLPs, with Atracsys optical tracking providing ground-truth poses; the training data is held only internally at JHU
- [[SRT-H (paper)]] — the Krieger group's hierarchical autonomous cholecystectomy (Science Robotics 2025)
- [[Ada-Tracker - Soft Tissue Tracking via Inter-Frame and Adaptive-Template Matching|Ada-Tracker]] — collaborator Zhaoshuo Li
