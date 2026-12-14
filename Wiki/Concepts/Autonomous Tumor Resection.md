---
type: concept
aliases: [Autonomous Tumor Resection, Tumor Resection, Autonomous Robotic Tumor Resection, Robotic Tumor Resection, Autonomous Resection]
domains: [Surgery Robotics]
tags: [concept, surgical-autonomy, oncology, soft-tissue, electrosurgery]
updated: 2026-09-20
sources: 1
---
**Autonomous Tumor Resection** refers to a robot completely excising a tumor, together with a surrounding rim of [[Surgical Margin|safety margin]], from soft tissue without relying on step-by-step teleoperation. Along with [[Suturing Autonomy|suturing autonomy]] and [[Cholecystectomy|cholecystectomy]] dissection, it is one of the three mainstream task lines in autonomous soft-tissue surgery, but its difficulty is structured differently: **errors are often invisible intraoperatively and oncologically irreversible**.

## Why it matters

- **What problem it solves / where it comes from**: Surgical resection remains the primary curative treatment for most solid tumors, and the outcome depends on the margin -- too thin leaves a positive surgical margin (PSM), too thick needlessly sacrifices organ function. Human surgeons rely on preoperative CT / MRI plus intraoperative ultrasound and fluorescence to perform "mental registration", but once the tissue deforms or is cut open, and especially **during the deep dissection phase, when the tumor is completely hidden by surrounding tissue**, this mental mapping breaks down. What an autonomous system must do is not "guide the blade accurately", but **continuously know where the tumor is throughout the entire resection**.
- **What if it disappeared** (counterfactual): Without this task line, the "high-risk, irreversible" end of autonomous surgery would have no testbed -- errors in suturing and dissection are both visible and repairable; only tumor resection forces a system to answer "how to make decisions when trial and error is not allowed". This is also the direct reason why [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy|AROPN]] rejected end-to-end imitation learning (the [[SRT-H]]-style paradigm of making a mistake first and then correcting it) in favor of an FSM + human approval.

## Prerequisites

- [[Surgical Margin]] → [[Deformable Object Dynamics]] → (this concept)

Why the order cannot be reversed: one must first know that "success" is defined by the margin (negative + target thickness) before one can understand why the deformation of the tissue layer containing the margin, as it is retracted and cut, is the core challenge -- the task's success criterion comes before the task's difficulty.

## Variants / lineage

Splitting the work into two tiers by "how deep the cut goes" is a more informative dividing line than classifying by platform or imaging modality:

- **Surface incision only** (an initial incision circling along the tumor contour): [[STAR (Smart Tissue Autonomous Robot)|STAR]] + NIRF on porcine tongue (Saeidi / Ge et al. 2019), dVRK + ultrasound on porcine liver (Marahrens et al. 2024), ASTR + NIRF on a kidney hydrogel model ([[Ethan Kilmer|Kilmer]] et al. 2025), and KUKA + RGB-D + CoTracker on porcine tongue (Kam et al. 2025).
- **Actually removing a three-dimensional tumor mass**: before 2026 there were only three such works, each sidestepping something: McKinley et al. (2016) used the [[dVRK (da Vinci Research Kit)|dVRK]] to **peel** a rubber "tumor" off a silicone pad (a tumor but no margin); Ge et al. (2024, ASTR, dual-arm midline partial glossectomy) treated the tumor as a **zero-thickness** shape and cut out a column of uniform depth (a margin but no tumor); Smith et al. (2025) performed palliative resection for central airway obstruction (without pursuing negative margins). None of the three updated intraoperative imaging under deformation, cutting, and occlusion.
- **AROPN (2026)**: the first system to continuously track the tumor throughout the entire resection (including deep dissection with the tumor hidden from view) and achieve 100 % negative margins -- an [[Occupancy Network|occupancy network]] re-infers the complete 3D geometry at every step + vacuum retraction + piecewise cutting with an electrosurgical knife.
- Earlier roots: PROBOT (1991, transurethral resection of the prostate) is often counted as the starting point of autonomous surgery, but that was structured resection of rigid tissue.

## vs.

- **vs. [[Suturing Autonomy]]**: Suturing is a repetitive, geometrically parameterizable motion whose errors are visible and repairable; tumor resection is **one-shot, irreversible** energy-based cutting, and evaluation has to wait for postoperative pathology or CT.
- **vs. autonomous dissection in [[Cholecystectomy]]**: Both are energy-based dissection with an electrosurgical knife along a boundary, but the target of that dissection is an anatomical plane rather than a margin with a target thickness; cholecystectomy has no irreversible failure mode like "cutting into the tumor".
- **vs. "autonomous tumor localization / marking"**: Drawing the tumor boundary on the surface with intraoperative ultrasound or fluorescence (Marahrens 2024) only solves the moment before resection begins; the resection itself cuts away or occludes the marks along with the tissue.

## Related

- [[Occupancy Network]] · [[Surgical Margin]] · [[Partial Nephrectomy]]
- [[Deformable Object Dynamics]] · [[Deformable Object Manipulation]]
- [[Levels of Autonomy (LASR)]] -- supervised autonomy (human approval of every cutting plan) is not optional on this line
- [[STAR (Smart Tissue Autonomous Robot)]] · [[Axel Krieger]] · [[LCSR (Laboratory for Computational Sensing and Robotics)]] -- the carriers of this line at JHU
- [[Uncertainty Quantification]] -- when to stop and re-image / hand control back to a human is the criterion most lacking on this line

## Appears in

- [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy]] -- the first complete autonomous resection that includes deep dissection: negative margins in all 8 procedures / 77 cuts, with a margin error of 1.61 ± 0.48 mm; it also provides the "surface incision vs. complete removal" lineage above

## Next

- [[Occupancy Network]] -- what took this line from "making one cut" to "taking it out" was a change of perception representation, not a better cutting path; first understand why it can complete the tumor under occlusion, then go back and judge what exactly the surface-incision works such as ASTR / STAR were missing.
