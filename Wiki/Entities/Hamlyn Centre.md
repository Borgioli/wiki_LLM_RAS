---
type: entity
category: lab
aliases:
  - Hamlyn
  - Hamlyn Centre for Robotic Surgery
  - Imperial Hamlyn Centre
  - ICL Hamlyn
domains:
  - Surgery Robotics
tags:
  - lab
  - surgical-robotics
  - soft-robotics
  - imperial-college
  - dataset
updated: 2026-11-30
sources: 8
---

The Hamlyn Centre (part of [[Imperial College London]], full name Hamlyn Centre for Robotic Surgery) is one of Europe's core academic hubs for surgical robotics. Its founding director was Guang-Zhong Yang (who later moved to Shanghai Jiao Tong University to establish the Institute of Medical Robotics). In this vault it had until now been a node that was **tracked but had no page**.

## Key facts

- **Research focus**: existing notes in this vault mark it as a representative institution for **soft surgical robotics**; more broadly, it covers continuum/micro-robots, image-guided intervention and surgical vision.
- Part of [[Imperial College London]]. **Hosts the [[Hamlyn Symposium]]** (Hamlyn Symposium on Medical Robotics, London, annual) — alongside MICCAI / IPCAI / ISMR, one of the key surgical robotics conferences tracked by this vault. The 2026 edition was held on 6/23–26, on the theme of the translational pathway of medical robotics from concept to value creation, and for the first time co-organized a translational surgical robotics workshop with the [[Chinese University of Hong Kong|Chinese University of Hong Kong]].
- One of the co-authoring institutions of the [[Surgical Data Science - Enabling Next-Generation Surgery|Surgical Data Science]] paper, which was jointly signed by 21 institutions.
- Tracking entry points (see `Surgical Robotics Information Sources.md` in the vault root): homepage imperial.ac.uk/hamlyn-centre · X `@ICLHamlynRobots`.

## ⭐ Contributions to [[Open-H-Embodiment]] (7 datasets)

Repository path `Surgical/hamlyn/`; it is the institution with the **third-largest number of contributed datasets** in Open-H (behind obuda with 11 and ubc with 8):

| Dataset | Task type |
|---|---|
| `suturing_1` · `suturing_2` | Suturing (two independent subsets) |
| `knot_tying` | Knot tying |
| `needle_grasp_and_handover` | Needle grasping and inter-instrument handover |
| `peg_transfer` | Peg transfer (standard FLS training task) |
| `tissue_lifting` | Tissue lifting |
| `tissue_retraction` | Tissue retraction |

**Two points worth noting**:

1. **The task vocabulary overlaps heavily with the tabletop benchmarks of this research line**. The four tabletop suture pad tasks of [[Cosmos-Surg-dVRK]] are needle pickup / handover / throw / knot tying; the [[Cosmos-H-Surgical]] paper evaluates precisely needle pickup & hand-over. Hamlyn's `needle_grasp_and_handover` + `knot_tying` + `suturing` correspond directly to these — **this batch of data can serve as a same-task, cross-institution out-of-distribution (OOD) test set**, to check whether a surgical world model trained on one institution's data can generalize across acquisition environments. Such cross-institution same-task pairings are scarce in the surgical domain.
2. **`tissue_lifting` / `tissue_retraction` involve soft-tissue interaction**, rather than dry-lab skill tasks. This is consistent with the centre's soft robotics orientation, and also connects directly to [[Deformable Object Dynamics]] and the retraction research thread of [[Michael Yip]]'s group (UCSD also contributes retraction data to [[Open-H-Embodiment]], including an explicit set of failure cases) — **having data from two institutions for the same task likewise constitutes a rare cross-institution pairing**.

> ℹ️ Attribution note: the above is the result of enumerating the institution directory (`Surgical/hamlyn/`) of the [[Open-H-Embodiment]] repository; the metadata inside each dataset has not been downloaded and checked individually.

## Related

- [[Imperial College London]]
- [[Open-H-Embodiment]]
- [[Soft Robotics]]
- [[Deformable Object Dynamics]]
- [[dVRK (da Vinci Research Kit)]]
- [[Johns Hopkins University]] · [[UC San Diego]] · [[Milos Zefran]] — other contributors to Open-H, see the corresponding table in [[Open-H-Embodiment]]
- [[Surgical World Models]]
- [[Zejian Cui]]
- [[Hand-Eye Calibration]]

## Appears in

- [[Open-H-Embodiment]] — contributes 7 surgical task datasets, including needle handover / knot tying / suturing, which share names with the tabletop benchmarks of this research line
- [[Surgical Data Science - Enabling Next-Generation Surgery]] — jointly signed by 21 institutions, Imperial (Hamlyn) being one of them
- [[Overcoming Imperfect Kinematics via Sim-to-Real Visuomotor Learning]] — ICRA 2026 work from [[Daniel Elson]]'s group: uses a teacher-student sim-to-real visuomotor controller to bypass dVRK kinematic calibration
SurgRIPE Challenge - Surgical Robot Instrument Pose Estimation — organizer; MICCAI 2023 EndoVis sub-challenge, the first 6DoF instrument pose benchmark in the surgical domain
- [[Ada-Tracker - Soft Tissue Tracking via Inter-Frame and Adaptive-Template Matching|Ada-Tracker]] — part of the SurgT benchmark is taken from Hamlyn data
- [[UC-NeRF - Uncertainty-aware Conditional Neural Radiance Fields from Endoscopic Sparse Views|UC-NeRF]] — evaluated on the Hamlyn dataset
- [[SurgCUT3R - Surgical Scene-Aware Continuous Understanding of Temporal 3D Representation|SurgCUT3R]] — Xu / Elson / Huang: uses SCARED / StereoMIS stereo pairs + FoundationStereo to generate metric pseudo-depth for fine-tuning CUT3R; the CRCD camera motion baseline for this project
