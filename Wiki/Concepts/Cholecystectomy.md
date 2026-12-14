---
type: concept
aliases: [Cholecystectomy, Laparoscopic Cholecystectomy, Lap Chole]
domains: [Surgery Robotics]
tags: [concept, surgical-procedure, autonomous-surgery, dataset-lineage, benchmark-task]
updated: 2026-09-01
sources: 17
---
**Cholecystectomy** is the standard laparoscopic/robot-assisted procedure in which the gallbladder is dissected off the liver bed, the cystic duct and cystic artery are divided, and the gallbladder is removed. In this vault it rarely appears as "a type of surgery"; instead, it serves as the **de facto model organism for autonomous surgical robotics**: all four layers, namely data, perception, control and world models, are built almost entirely on it.

## Why It Matters

[[Kihwan Oh]]'s defence states the reasons for choosing it most cleanly: **clearly defined anatomy, standardized operative steps and high clinical case volume** (UIC has a standardized 11-step workflow, in which step 10, "separating the gallbladder from the liver bed", is the step targeted for autonomy). Few procedures satisfy all three conditions at once, so the entire data lineage grew on it: the 80 laparoscopic cholecystectomy videos of [[Cholec80]] → the 100-class ⟨instrument, verb, target⟩ triplets of [[CholecT50]] → the stereo video + 100 Hz kinematics + pedal signals + liver/gallbladder/**liver bed** segmentation of [[CRCD Dataset]]. The same holds on the policy side: [[SRT-H]] completing ex-vivo cholecystectomy with 100% success on 8 unseen gallbladders is regarded as a milestone; the world model training data of [[Cosmos-Surg-dVRK]] contains 16,506 porcine cholecystectomy clips (~18 h, 17 subtasks).

**What would happen without it**: the field would lack a common task that is **both clinically meaningful and repeatably collectable**. Evaluation of [[Surgical Phase Recognition]] / [[Surgical Action Triplet]] / surgical world models would have no shared foundation, and numbers could not be aligned across papers; the cross-procedure transfer experiment of [[SurgFUTR]], from cholecystectomy → gastric bypass, would also lose its source domain. The role it plays on the surgical side is roughly that of [[LIBERO]] for general-purpose manipulation.


## Prerequisites

- [[Surgical Phase Recognition]] → [[Levels of Autonomy (LASR)]] → (this concept)

The two prerequisites correspond exactly to the two kinds of research it supports: perception (phase / triplet annotation) and autonomy (the target step for closed-loop control). **The reason for choosing it is that three conditions are met simultaneously**: clearly defined anatomy, standardized operative steps and high clinical case volume. Such procedures are few, so the entire data lineage (Cholec80 → CholecT50 → CRCD) grew on it. Its role on the surgical side is roughly that of [[LIBERO]] for general-purpose manipulation.

## Variants / Lineage

Annotation granularity has become progressively finer over the same batch of recordings: phase + tool (Cholec80, 7+7 classes) → action triplet (CholecT45/T50) → multimodal full procedure (CRCD, 7 surgeons × 3 ex-vivo porcine livers). Autonomy, in turn, has moved from **single-arm [[Position-Based Visual Servoing (PBVS)]] along offline waypoints** (~2 minutes, unable to adapt to color drift after electrocautery) to **bimanual cooperation between forceps and electrocautery hook + online boundary re-extraction** (~30 s, RMSE ~0.5 mm). In Kihwan's own assessment, the key causal factor is "bimanual stabilization" rather than better trajectory planning.

## vs.

- **vs. [[Suturing Autonomy]]**: the vast majority of autonomous surgery research ([[STAR (Smart Tissue Autonomous Robot)]], [[Surgical Robot Transformer (SRT)]]) concentrates on suturing, a repetitive action that can be geometrically parameterized. Cholecystectomy is **energy-based dissection** (electrocautery hook + ESU) compounded with tissue deformation and inter-patient anatomical variation. Kihwan explicitly lists "energy-based autonomous dissection on clinical-grade platforms is still immature" as one of three gaps in the field.
- **vs. [[Surgical Phase Recognition]]**: the latter is a **perception task** run on this video, whereas the former is the **procedure** that hosts it; the same recording can support three kinds of research at once: phase, triplet and closed-loop control.
- **The real difficulty lies not in the motions but in the dissection plane**: [[Pier Cristoforo Giulianotti]] stated bluntly at the defence that identifying the correct dissection plane is a multimodal judgment of color × shape × tension × fluid content; pure [[Imitation Learning]] can reproduce trillions of frames of motion and still not understand what a gallbladder is, and because tissue differs enormously between patients, it will not generalize. This is precisely why the committee turned toward [[World Model|world models]].

## Related

- [[Cholec80]] · [[CholecT50]] · [[CRCD Dataset]] — the three generations of data foundations
- [[SRT-H]] · [[dVRK (da Vinci Research Kit)]] · [[Levels of Autonomy (LASR)]] — where autonomy is put into practice
- [[Surgical Action Triplet]] · [[Surgical Tool Detection]] · [[Surgical Anticipation]]
- [[Kihwan Oh]] · [[Pier Cristoforo Giulianotti]] · [[Milos Zefran]]
- [[University of Illinois Chicago (UIC)]]

## Appears in

- [[Kihwan Defence (Source Card)]]
- [[EndoNet (Cholec80)]]
- [[CholecT50 (Data Splits and Metrics)]]
- [[SurgFUTR]]
- [[Cosmos-Surg-dVRK]]
- [[Cosmos-H-Surgical]]
- [[Surgical Robot Transformer (SRT)]]
- [[Lit Review - Autonomous Surgery Robotics]]
- [[Autonomous Dissection in Robotic Cholecystectomy]] — dual-arm autonomous dissection: the left arm pulls the gallbladder-liver boundary taut, while the right arm applies energy along the real-time boundary
- [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]] — ex vivo **pseudo-cholecystectomy** (omitting three steps: clip application / division / Endobag extraction); the multimodal data foundation for the "model organism"
- [[Sensory Glove-Based Surgical Robot User Interface]] — master-side modification on a platform for the same procedure (the task was changed to single-arm peg transfer; the full operation was not performed)
- [[Expanded CRCD]] — an 11-step procedure performed according to the UIC standardized technique (omitting steps 8/9/11); the autonomy line of work is currently tackling step 10
- [[SRT-H (paper)]] — clipping + cutting steps (17 tasks), 8/8 ex vivo; blunt dissection to CVS performed by a human
- [[Surg-UniWorld]] — a benchmark for controllable generation of cholecystectomy video
- [[Swin-TTE YOLO-Guided Phase Recognition (Cholec80)|Swin-TTE]] (2026-10 arXiv: Swin-T + 12-frame temporal Transformer + causal mode smoothing; acc 92% on Cholec80 61–80, baseline numbers copied over, different test set)

## Next

- [[SRT-H]] — milestone: ex-vivo cholecystectomy completed with 100% success on 8 unseen gallbladders.
- [[Deformable Object Dynamics]] — the key difference from suturing: here it is **energy-based dissection** compounded with tissue deformation and inter-patient anatomical variation, not a geometrically parameterizable repetitive action.
- [[Surgical Data Science]] — back to the overall outline: why a common procedure is a prerequisite for numbers to be comparable across papers.
