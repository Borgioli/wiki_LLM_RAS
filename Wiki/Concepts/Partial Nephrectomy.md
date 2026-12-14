---
type: concept
aliases: [Partial Nephrectomy, Nephron-Sparing Surgery, PN, Open Partial Nephrectomy, OPN, Robot-Assisted Partial Nephrectomy, RAPN, Laparoscopic Partial Nephrectomy, LPN]
domains: [Surgery Robotics]
tags: [concept, surgical-procedure, oncology, kidney, autonomous-surgery]
updated: 2026-09-20
sources: 1
---
**Partial Nephrectomy (PN)** is a procedure that removes only the renal tumor and a rim of surrounding tissue while preserving the rest of the kidney. It is the standard treatment for early-stage renal cell carcinoma (stage 1, typically < 70 mm): compared with radical total removal, it achieves comparable oncological control but better preserves renal function. In this vault, it appears as the target procedure of [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy|AROPN]]. The reason it was chosen is not that it is "the most clinically realistic", but that it **can cleanly isolate the single variable of "subsurface guidance"**.

## Why it matters

- **What problem it solves / where it comes from**: Kidney cancer is the 14th most common cancer worldwide (an estimated 434,419 new cases and 155,702 deaths in 2022), and renal cell carcinoma accounts for more than 90 % of it. The three approaches, open (OPN), laparoscopic (LPN), and robot-assisted (RAPN), have similar negative margin rates, but the reported positive margin rate is still 5.5 % and the overall complication rate 18.7 %; a negative [[Surgical Margin|margin]] is a strong predictor of prognosis. A complete PN includes preoperative imaging, access, fat mobilization, vascular clamping, **tumor resection**, specimen retrieval, renorrhaphy, restoration of blood flow, and closure. Automation work currently touches only the "tumor resection" step among these.
- **Its special value for autonomous surgery**: The tumor is usually partially exophytic. During resection, one first makes a circumferential incision on the surface and then dissects layer by layer beneath the tumor, while the tumor gets retracted and hidden by surrounding tissue. This is precisely the hardest "blind zone" of [[Autonomous Tumor Resection|autonomous tumor resection]]. Moreover, the **patient-CT-derived PVA hydrogel kidney model** of Melnyk et al. (2020) (conductive and therefore amenable to electrocautery, contrast-enhanced for pre- and postoperative CT, with tunable mechanical properties) turns this procedure into a repeatable, quantifiable testbed: margins are measured directly on postoperative CT.
- **What would happen if it disappeared** (counterfactual): All of AROPN's numbers rest on the fact that "margins can be measured on postoperative CT". Switching to a procedure without patient-specific hydrogel models (ex vivo porcine kidneys collapse, and the tumor mimics are too small) would leave neither controllable patient geometry nor objective margin assessment, leaving only binary conclusions such as "it was cut out, or the cut went into the tumor".

## Prerequisites

- [[Surgical Margin]] → (this concept)

Why the order cannot be reversed: what makes PN a "nephron-sparing" operation is that how much to cut is determined by the margin. Without first understanding the trade-off between negative / positive margins and margin thickness, one cannot understand how it differs from radical total removal, nor where the "6 mm target" in AROPN comes from.

## Variants / lineage

- **Open (OPN)**: shorter operative time and warm ischemia time; the kidney is mobilized and surrounding organs are retracted. AROPN chose it to rule out the workspace and surrounding-organ management issues of minimally invasive surgery.
- **Laparoscopic (LPN) / robot-assisted (RAPN)**: shorter hospital stay and fewer complications, with RAPN causing less bleeding than LPN. Automating along this route requires laparoscopic depth estimation, wristed instruments + [[Remote Center of Motion (RCM)|RCM]] control, robust vision under occlusion by smoke / fat / instruments, and a planning layer that treats surrounding structures as hard obstacles (the four items to be redone, listed in AROPN §IX-D).
- **Intraoperative imaging**: ultrasound and near-infrared fluorescence are usually used for only one scan before resection to mark the surface. Rescanning under warm ischemia requires an instrument change, and the air gap at the incision blocks ultrasound. This is why the deep dissection stage also "relies on experience" clinically.

## vs.

- **vs. Radical Nephrectomy**: the latter removes the whole kidney together with surrounding tissue and is used for stages 2–4; PN gains preserved renal function at the cost of margin risk.
- **vs. [[Cholecystectomy]]**: the model-organism procedure of this vault consists of energy dissection along an anatomical plane, with no concept of an oncological margin; the failure mode of PN (cutting into the tumor) is irreversible.

## Related

- [[Autonomous Tumor Resection]] · [[Surgical Margin]] · [[Occupancy Network]]
- [[Cholecystectomy]] · [[Suturing Autonomy]] — the other two procedure lines in this domain
- [[Axel Krieger]] · [[Ethan Kilmer]] — authors of this JHU line of work

## Appears in

- [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy]] — the first precise autonomous robotic PN, set up as OPN: 4 patient-CT-derived models, negative margins in all 8 procedures, compared against a urologist

## Next

- [[Autonomous Tumor Resection]] — PN is only the vehicle; what this line of work is really tackling is "continuously knowing where the tumor is under retraction, cutting, and occlusion". The lineage and failure modes are both on that page.
