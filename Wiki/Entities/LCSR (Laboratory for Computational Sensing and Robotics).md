---
type: entity
category: lab
aliases:
  - LCSR
  - JHU LCSR
  - Laboratory for Computational Sensing and Robotics
  - Johns Hopkins LCSR
domains:
  - Surgery Robotics
tags:
  - lab
  - JHU
  - medical-robotics
  - infrastructure
  - dVRK
updated: 2026-10-28
sources: 4
---

LCSR (Laboratory for Computational Sensing and Robotics) is the cross-departmental robotics research platform of [[Johns Hopkins University]], spanning computer science, mechanical engineering, biomedical engineering and electrical engineering. It is one of the longest-standing and most structurally influential academic institutions in medical robotics. In the surgical robotics domain of this vault, many seemingly independent threads eventually pass through it.

## ⭐ Why it is "structural" to this field

LCSR's greatest contribution to this vault is **not any single paper, but a platform**:

**[[dVRK (da Vinci Research Kit)]]** originated at LCSR (Kazanzides et al., ICRA 2014, see [[An Open-Source Research Kit for the da Vinci Surgical System (dVRK)|the dVRK paper]]). It turns retired da Vinci systems into an open research platform and distributes it to labs around the world. The consequence is:

> **The vast majority of work in this vault's surgical domain runs on the same hardware** —— [[SRT-H]] · [[Surgical Robot Transformer (SRT)]] · [[Cosmos-Surg-dVRK]] · [[ORBIT-Surgical]] · [[CRCD Dataset]] (UIC) · the datasets from UCSD / UC Berkeley / Turin and others within [[Open-H-Embodiment]]...
>
> This is precisely why **results from different institutions and different years are comparable with one another**, and it is also the precondition that **makes it possible** for cross-institution, multi-embodiment datasets such as [[Open-H-Embodiment]] to exist in the surgical field. Seen from another angle: dVRK is to surgical robotics something close to a de facto standard hardware abstraction layer. Without it, neither [[Policy Evaluation|cross-institution policy evaluation]] nor OOD experiments across acquisition environments would be possible.

## Key facts

- **[[Axel Krieger]]'s IMERSE Lab is part of LCSR** (imerse.lcsr.jhu.edu), and the line [[STAR (Smart Tissue Autonomous Robot)]] → [[Surgical Robot Transformer (SRT)]] → [[SRT-H]] → [[Cosmos-Surg-dVRK]] comes from there; the parallel [[Autonomous Tumor Resection|autonomous tumor resection]] line (ASTR → [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy|AROPN]], 2026) likewise carries the LCSR affiliation.
- **Contributions to [[Open-H-Embodiment]]**: `Surgical/jhu/lcsr` (LCSR as a whole) and `Surgical/jhu/imerse` + `Endoscopy/jhu/imerse` (the Krieger group). **JHU is the only contributing institution in Open-H that spans both the Surgical and Endoscopy categories**, and this rests on the sheer size of this lab.
- **One of the birthplaces of Surgical Data Science**: in [[Surgical Data Science - Enabling Next-Generation Surgery|this jointly authored paper]], both [[Russell Taylor]] and [[Gregory Hager]] (shared senior author) are from JHU; so are [[Peter Kazanzides]] (first author) and [[Russell Taylor]] of [[An Open-Source Research Kit for the da Vinci Surgical System (dVRK)|the dVRK paper]]. In other words, **the field's platform, methodological agenda and flagship system all share the same origin**. The evidence at the people level is that [[Russell Taylor]] **appears on both founding documents, the platform one and the agenda one**.
- Tracking entry points (`Surgical Robotics Information Sources.md` in the vault root): lcsr.jhu.edu · imerse.lcsr.jhu.edu.

> ℹ️ Not verified within the vault; please confirm yourself before citing: the founding year of LCSR, the complete list of labs and personnel currently under it, and the current appointment status of Taylor / Hager / Kazanzides. This page only records facts already supported by sources in this vault.

## Related

- [[Johns Hopkins University]] — parent institution
- [[Axel Krieger]] — PI of the affiliated IMERSE Lab, the central figure in this vault's surgical thread
- [[dVRK (da Vinci Research Kit)]] — platform originating from this lab, the de facto standard of the field
- [[Open-H-Embodiment]] — contributes `jhu/lcsr` and `jhu/imerse`
- [[STAR (Smart Tissue Autonomous Robot)]] · [[SRT-H]] · [[Surgical Robot Transformer (SRT)]] · [[Cosmos-Surg-dVRK]]
- [[Hamlyn Centre]] · [[Michael Yip]] · [[Nicolas Padoy]] · [[Milos Zefran]] — other centers in the field
- [[Surgical Data Science]]

## Appears in

- [[An Open-Source Research Kit for the da Vinci Surgical System (dVRK)|dVRK paper]] — the source of the platform itself (Kazanzides et al., ICRA 2014)
- [[Surgical Data Science - Enabling Next-Generation Surgery]] — Taylor / Hager are co-authors and shared senior author
- [[Open-H-Embodiment]] — appears directly as the `jhu/lcsr` directory
- [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy|AROPN]] —— the Krieger group's 2026 autonomous tumor resection system (Kilmer / Ge / Scheikl / Connolly / Chen / Opfermann / Kumar all list LCSR)
- [[Improving the Realism of Robotic Surgery Simulation via Error Injection]] —— the Kazanzides group performs error injection with dVRK + AMBF (the dVRK model used in the Surgical Robotics Challenge)
