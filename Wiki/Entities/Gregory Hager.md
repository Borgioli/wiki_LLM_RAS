---
type: entity
category: person
aliases:
  - Gregory D. Hager
  - Greg Hager
  - Hager
domains:
  - Surgery Robotics
tags:
  - person
  - JHU
  - LCSR
  - surgical-data-science
  - computer-vision
updated: 2026-07-28
sources: 1
---

Gregory D. Hager is a professor of computer science at [[Johns Hopkins University]] and a core figure at [[LCSR (Laboratory for Computational Sensing and Robotics)|LCSR]], with research spanning computer vision, robotics, and medical data science. In this vault, he is the **co-senior author (shared senior author, together with Pierre Jannin)** of [[Surgical Data Science - Enabling Next-Generation Surgery]] — that is, one of those responsible for bringing to completion the paper that named this discipline and set out its agenda.

> ⚠️ **Note when reading the source card**: in the raw notes, the † mark after the names of Hager and Jannin denotes **shared senior authors**, not anything else.

## Why this page matters

The contribution of the [[Surgical Data Science]] paper is that "**naming is the contribution**" — giving an interdisciplinary direction a name, drawing its boundaries, and writing its roadmap, thereby framing the problem space for the following twenty years. Several branches within the surgery domain of this vault ([[Surgical Phase Recognition]] · [[Surgical Anticipation]] · surgical world models · surgical VLA) are all limbs growing from that blueprint.

The paper's core proposition is a paradigm shift: surgery moving **from "a craft based on individual experience" to "objective decision-making based on large-scale data"** (implicit→explicit, subjective→objective, qualitative→quantitative). It also identified in advance the three hardest problems that remain the most painful today — expensive data acquisition and annotation, privacy and regulation, and difficult clinical translation — and these three are precisely why surgical synthetic data and [[Surgical World Models|surgical world models]] later came to exist.

> 💡 Read together with [[Russell Taylor]] / [[Peter Kazanzides]]: the same laboratory produced both a **shared platform** for the field (dVRK) and a **methodological agenda** for the field (SDS). This is the other half of the people-based evidence for the thesis on the [[LCSR (Laboratory for Computational Sensing and Robotics)|LCSR]] page that "the platform, the agenda, and the flagship systems share a common origin."

## Key facts

- Research orientation: applying computer vision and machine learning to **the modeling of surgical processes and skill assessment** — that is, the middle segment of the perception → **modeling** → decision problem chain in the SDS paper, and PLWM / world models fall in exactly the same segment.

> ℹ️ Not verified within the vault; confirm yourself before citing: faculty titles and current appointment status, the history of the centers he has led, and the list of specific representative datasets and systems.
> ✅ **Filled in (2026-07-28)**: this gap has been filled by the [[JIGSAWS]] page — a standard dataset for surgical gesture/skill assessment created in collaboration between JHU and [[Intuitive Surgical]] (8 surgeons × 3 tasks × 5 trials; 30 Hz 76-dimensional kinematics + endoscopic video; a 15-element gesture vocabulary + global rating scores; **LOSO / LOUO** cross-validation protocols). It is an early concrete artifact of the modeling segment of the SDS agenda, and it also established the task vocabulary that has been used ever since.

## Related

- [[Johns Hopkins University]] · [[LCSR (Laboratory for Computational Sensing and Robotics)]]
- [[Surgical Data Science]] — the agenda of which he is co-senior author
- [[Russell Taylor]] · [[Peter Kazanzides]] — LCSR peers
- [[Surgical Phase Recognition]] · [[Surgical Anticipation]] · [[Surgical World Models]]
- [[Nicolas Padoy]] — SDS co-signatory, workflow recognition direction

## Appears in

- [[Surgical Data Science - Enabling Next-Generation Surgery]] — co-senior author (together with Pierre Jannin)
