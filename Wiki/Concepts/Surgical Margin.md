---
type: concept
aliases: [Surgical Margin, Resection Margin, Safety Margin, Negative Surgical Margin, NSM, Positive Surgical Margin, PSM, Margin Tissue]
domains: [Surgery Robotics]
tags: [concept, oncology, evaluation-metric, tumor-resection]
updated: 2026-09-20
sources: 1
---
The **Surgical Margin** is the layer of tissue on a resected specimen between the tumor and the outer surface of the specimen. If the pathologist finds no cancer cells on the outer surface under the microscope, it is a **negative surgical margin (NSM)**; if there are any, it is a **positive surgical margin (PSM)** — which implies residual disease, a higher risk of recurrence, and complex salvage strategies. It is both the **success criterion** of tumor resection and the **planning target** of [[Autonomous Tumor Resection|autonomous tumor resection]]: what the robot tracks is not the tumor itself but the outer surface of the shell surrounding the tumor that is to be cut out.

## Why it matters

- **What problem it solves / where it comes from**: The margin defines a trade-off constrained at both ends — too thin and the tumor is not removed cleanly; too thick and healthy tissue and organ function (for the kidney, renal function) are sacrificed for nothing. The appropriate thickness given by clinical guidelines is on the order of a few millimeters, and [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy|AROPN]] uses **6 mm**. The key asymmetry is this: a suturing or clipping error is visible to the naked eye, whereas **a PSM caused by cutting into the tumor is not known until the pathology results come back hours to days later**, by which time microscopic residue, spillage and dissemination may already have occurred and be irreversible — so it must be done right the first time, and in a resection of dozens of cuts, an error in any single one ruins the whole operation.
- **What if it disappeared** (counterfactual): Without the margin as a quantity, autonomous resection would only have the binary verdict of "cut out / not cut out", with no way to compare systems with surgeons, and no way to explain the most critical comparison in AROPN — a signed error of −2.22 mm for the Single-shot baseline (systematically **underestimating** the stretched margin → each cut too shallow → cutting into the tumor) versus +0.41 mm for Multi-shot. It is also AROPN's argument for rejecting end-to-end learning: PSM is unobservable intraoperatively and irreversible, so the "make mistakes first, then correct them" paradigm does not hold here.

## Prerequisites

- **(No prerequisites — this concept is the root of the chain)**: It is a clinicopathological definition that does not depend on any robotics concept; conversely, the goals of both [[Autonomous Tumor Resection]] and [[Partial Nephrectomy]] are defined by it.

## Variants / lineage

Three things that are easily confused:

- **Margin tissue ($M$)**: a geometric structure — the shell AROPN obtains by expanding the tumor 6 mm outward along the normals and intersecting it with the kidney. The occupancy network directly outputs "this patch is $M$", and the planner moves the blade along its outer surface.
- **Margin size**: a metric — the distance from the tumor surface to the outer surface on the specimen. AROPN segments the specimen with postoperative CT, extracts the resection surface, uniformly samples 100 points per mm², takes the nearest distance to the tumor surface, and reports the mean, standard deviation, **minimum** (the cut closest to the tumor) and **COV = std / mean** (consistency).
- **Margin error**: the absolute error and **signed error** relative to the target thickness — the sign of the latter tells you whether the system is overestimating or underestimating the remaining margin, and diagnoses failure modes better than absolute error does.

## vs.

- **vs. tumor localization error (centroid / Hausdorff / IoU)**: Those measure "where the tumor is", whereas margin error measures "how far the blade is from the tumor"; AROPN's occupancy network is significantly better than the rigid baseline on the former, but not significantly so on signed margin error — the authors therefore treat it only as an indicator of overestimation / underestimation.
- **vs. intraoperative imaging markers**: Ultrasound / fluorescence draw the margin on the surface before resection, but the resection itself cuts away or occludes the markers; as a **three-dimensional volumetric quantity**, the margin can only be measured by postoperative CT or pathology.

## Related

- [[Autonomous Tumor Resection]] · [[Partial Nephrectomy]] · [[Occupancy Network]]
- [[Levels of Autonomy (LASR)]] —— irreversible errors are the reason "supervised autonomy" becomes mandatory along this line of work
- [[Uncertainty Quantification]] —— without a confidence estimate, there is no criterion for "whether this cut should be stopped"

## Appears in

- [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy]] —— 6 mm target; Multi-shot margin 6.41 ± 1.04 mm, absolute error 1.61 ± 0.48 mm, COV 28 %; surgeon minimum margin 0.57 mm, COV 59 %

## Next

- [[Autonomous Tumor Resection]] —— the margin is the criterion; that page covers how hard it is to hold it under retraction, cutting and occlusion, and who has gotten how far.
