---
type: entity
category: person
aliases:
  - Krieger
  - Axel Krieger
  - IMERSE Lab
domains:
  - Surgery Robotics
tags:
  - person
  - autonomous-surgery
  - imitation-learning
  - JHU
  - LCSR
updated: 2026-09-20
sources: 7
---

Axel Krieger is a professor of mechanical engineering at [[Johns Hopkins University]] and a member of the [[LCSR (Laboratory for Computational Sensing and Robotics)]] (Laboratory for Computational Sensing and Robotics), where he leads the **IMERSE Lab** (imerse.lcsr.jhu.edu). He is the single researcher in this wiki who **spans the most main threads**: he is a core author on all three of autonomous soft-tissue surgery (STAR), surgical imitation learning (SRT / SRT-H), and world-model evaluation (Cosmos-Surg-dVRK). In 2026 a fourth was added: [[Autonomous Tumor Resection|autonomous tumor resection]] (ASTR → [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy|AROPN]]), whose approach is the opposite of SRT-H: **hand-designed FSM autonomy paired with learned perception**.

## Why this deserves its own page

Several seemingly independent threads in the vault actually converge on the same person. Viewed chronologically, they form a coherent research program: **from "hand-designed autonomy" toward "learned autonomy", and then toward "learned evaluation"**.

| Year | Work | What this step solves |
|---|---|---|
| 2022 | [[STAR (Smart Tissue Autonomous Robot)]] (*Science Robotics*) | **Whether** autonomous soft-tissue surgery **can be done**: laparoscopic intestinal anastomosis in live pigs, with NIRF tissue tracking + hierarchical task planning + visual servoing, a hand-designed perception-planning stack |
| 2024 | [[Surgical Robot Transformer (SRT)]] (arXiv 2407.12998) | The prerequisite obstacle to switching to a **learned** approach: inaccurate dVRK forward kinematics make naive imitation learning fail outright → **relative action formulation** |
| 2025 | [[SRT-H]] (*Science Robotics*) | Long-horizon tasks: high-level language-conditioned decomposition + low-level language-conditioned Transformer (hybrid-relative actions), ex vivo cholecystectomy |
| 2025–26 | [[Cosmos-Surg-dVRK]] (in collaboration with [[NVIDIA]]) | The bottleneck shared by the three steps above, **evaluation itself**: world model + [[V-JEPA 2]] classifier for fully automated online policy evaluation |
| 2026 | [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy\|AROPN]] (arXiv 2609.16186, with the group of [[Franziska Mathis-Ullrich]] at FAU) | Another line running **in parallel** with "learned autonomy": an [[Occupancy Network\|occupancy network]] re-infers the complete anatomy at every step, executed by an FSM + human approval, achieving the first complete autonomous tumor resection (negative margins in all 8 cases / 77 cuts). The authors state explicitly that they rejected end-to-end because margin errors are unobservable intraoperatively and irreversible. The same person is betting on two approaches at once, and the dividing line is **whether errors are reversible** |

> 💡 This thread also explains why SRT's "relative action representation" has had influence far beyond its 8 pages: it was first a prerequisite for SRT-H, and was later cited directly by the [[Open-H-Embodiment]] model card as the **source of the definition** of the [[Versius]] kinematic actions. In other words, the action representation of the entire NVIDIA Cosmos surgical world-model line derives from it.

## Key facts

- **Data from the IMERSE Lab is already part of a public foundation**: the two directories `Surgical/jhu/imerse` and `Endoscopy/jhu/imerse` in the [[Open-H-Embodiment]] repository are named after the lab (there is also `Surgical/jhu/lcsr`, corresponding to the broader LCSR). **JHU is the only contributing institution in Open-H that spans both the Surgical and Endoscopy categories.**
- Frequent collaborators (see the individual source cards): Ji Woong (Brian) Kim · Juo-Tung Chen · Swaroop Vedula · [[Tony Zhao]] · [[Chelsea Finn]] (both SRT coauthors) · Sean Huver / Lukas Zbinden (on the [[NVIDIA]] side).
- Tracking entry points in the vault (root `Surgical Robotics Information Sources.md`): JHU LCSR lcsr.jhu.edu · IMERSE Lab imerse.lcsr.jhu.edu.

> ℹ️ To be added: according to public information, the early STAR work (the 2016 intestinal anastomosis in *Science Translational Medicine*) began at Children's National and later moved to JHU. **This appointment history has not been verified within this vault**; please confirm it yourself before citing.

## Related

- [[Johns Hopkins University]] · [[LCSR (Laboratory for Computational Sensing and Robotics)]]
- [[STAR (Smart Tissue Autonomous Robot)]] · [[SRT-H]] · [[Surgical Robot Transformer (SRT)]] · [[Cosmos-Surg-dVRK]] · [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy|AROPN]]
- [[Autonomous Tumor Resection]] · [[Ethan Kilmer]] · [[Franziska Mathis-Ullrich]]: the tumor resection line and its collaborators
- [[dVRK (da Vinci Research Kit)]]: experimental platform for all lines (AROPN is the exception: UR10e + UR5 dual arms)
- [[Open-H-Embodiment]]
- [[Imitation Learning]] · [[Diffusion Policy]] · [[Policy Evaluation]] · [[Levels of Autonomy (LASR)]]
- [[Michael Yip]] · [[Nicolas Padoy]] · [[Milos Zefran]]: heads of neighboring labs in the field

## Appears in

- [[Cosmos-Surg-dVRK]]: coauthor; provided the evaluated [[SRT-H]] policy and the ex-vivo porcine cholecystectomy dataset
- [[Surgical Robot Transformer (SRT)]]: coauthor (relative action formulation)
- [[SRT-H]]: hierarchical language-conditioned system, Science Robotics 2025
- [[STAR (Smart Tissue Autonomous Robot)]]: in vivo autonomous anastomosis, Science Robotics 2022
- [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy|AROPN]]: corresponding author / senior author; the first complete autonomous tumor resection, in collaboration with the Mathis-Ullrich group at FAU (negative margins in all 8 cases)
- [[SurgiPose - Surgical Tool Kinematics from Monocular Video|SurgiPose]]: senior author; recovers instrument kinematics from monocular surgical video to serve as action labels for imitation learning (differentiable rendering with Gaussian splatting); the success rate of ACT policies trained on the estimated kinematics is 70–75 % of that of the ground-truth version
- [[SRT-H (paper)]]: one of the corresponding/senior authors: hierarchical language-conditioned imitation learning, 8/8 on clipping + cutting in ex vivo cholecystectomy
- [[InnerLogic-Surg]]: coauthor: Inner Logic open-source surgical vision encoder
