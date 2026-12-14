---
type: source
aliases:
  - What the Surgeon Needs to Know about World Models
  - Blanco Velázquez 2026
  - Autonomous Surgery, Surgical Video and World Models (Review)
domains: [Surgery Robotics]
source_path: "[[Notes_Autonomous Robotic Surgery, Surgical Video and World Models - What the Surgeon Needs to Know]]"
source_path_pdf: "[[Autonomous Robotic Surgery, Surgical Video and World Models - What the Surgeon Needs to Know.pdf]]"
authors: Carlos Blanco Velázquez, Diego Gonzalez Oviaño, Isabel Santos Ramos, Laura Llorente Sanz, Julio Mayol (Hospital Clínico San Carlos / IdISSC / Universidad Complutense de Madrid)
venue: Journal of Robotic Surgery 20:1032 (2026), Review. doi:10.1007/s11701-026-04000-5
date: 2026-09-27
tags: [review, world-model, autonomy, surgical-video, regulation, evaluation, narrative-review]
updated: 2026-09-28
---

> Raw source: close-reading note `Notes_…What the Surgeon Needs to Know.md` (`Surgery Robotics/01_Surveys and Reviews/`, frozen after three rounds of codex review against the original figures). The PDF is stitched together from 14 pages of screenshots and has **no text layer**, so full-text search has to rely on the note.

## TL;DR

A **narrative review** written for surgeons (not a systematic review; the authors state that no screening record was kept). It discusses three threads together: **autonomy / surgical video / world model**. There are two core judgments: the value of a world model for surgery lies in alleviating **data scarcity**, as a data engine, a policy training ground and an intraoperative predictor, not as a route to "surgery without a surgeon"; clinical translation depends on conditions on the surgical side, namely prospective evaluation, explicit stopping rules and who is accountable when something goes wrong, not on compute. Its central piece of evidence is a **preprint that has not been peer reviewed**: [[SurgVeo (How Far Are Surgeons from Surgical World Models)|SurgVeo]].

## Key Contributions / Claims

- ⭐ **Three classes of models must be read separately** (Table 2); this is the most reusable thing in this review:
  1. **Action-conditioned predictive WM**: takes executable actions (recorded or inferred) as input and can run counterfactual rollouts from the same state to compare candidate actions. Examples: [[Surgical Vision World Model (SurgWM)|SurgWM]], surgical grasping WM.
  2. **Generative surgical video model**: conditioned on text, reference frames or scene structure, outputs only video, and **does not support action selection**. Examples: [[Endora]], [[SurgSora]], HieraSurg, SG2VID, SimGen.
  3. **Coupled to a control policy**: the output is consumed by a controller. Examples: SurRoL, Surgical Gym, [[SRT-H]], [[DreamGen - Video World Models for Robot Learning|DreamGen]].
  The criteria are machine-checkable: whether the conditioning variable can correspond to an executable action determines whether a model belongs to class 1; whether the output is consumed by a controller determines whether it belongs to class 3. A system can belong to several classes at once (the trajectory conditioning of SurgSora is marked as a class 1/2 boundary case).
- **Reading SurgVeo as "class 2 being asked to do a class 1 task"**: the images are realistic but wrong at the causal and strategic levels, so doing well as class 2 does not mean having class 1 capability. The missing capability is in "causality and strategy", not in "perception".
- **State of autonomy** (Table 3, all in pigs, all in the lab): [[STAR (Smart Tissue Autonomous Robot)|STAR]] 2016 (L2), laparoscopic STAR 2022 (L2–3), [[SRT-H]] 2025 (L3, only the **clipping + cutting phase of cholecystectomy**, 8/8). To date there is no autonomous surgery completed in a human.
- **Weak points of perception**: ROBUST-MIS analysis shows that failures concentrate in underexposure, motion, occlusion and smoke, which are exactly the common conditions in difficult surgery. The authors therefore argue for **stratified reporting** of performance by these conditions, not just a single pooled mean. A multicenter hysterectomy study shows the same pattern: 93.1% overall, but only 70.3% for adhesiolysis.
- **Regulation**: of the 49 surgical robots that received FDA clearance in 2015–2023, 86% were at L1 and 6% at L3 (Lee 2024); the EU's MDR plus the AI Act creates a dual conformity assessment. Both sides **classify by intended use and risk, not by level of autonomy**, so L1 and L3 devices may be placed in the same class.
- **The supervision illusion**: automation-bias evidence from other fields (Parasuraman, Endsley) extrapolated to surgery: the more reliable the system, the lower the supervisor's situational awareness. The authors also admit that **there is no evidence of this from surgery itself**.
- **Three-question test for readers**: Has the result been peer reviewed? Has a group with no stake in the result reproduced it? Did the evaluation use surgical standards or distributional metrics? For surgical world models, the current answer to all three is usually "no".
- Five items on the research agenda: surgical causality rather than appearance → evaluation designed by surgeons → **build the data engine first, then the decision engine** → prospective evaluation of the assistive layer → frameworks for autonomy and accountability.

> ⚠️ Contradiction (**within** this source): Fig. 1 places STAR in the example box for Level 3, but Table 3 labels STAR 2016 = L2 and STAR 2022 = L2–3, and the main text also says that the two are "Both are level-2 achievements". Table 3 and the main text take precedence.
>
> ⚠️ Contradiction (with the [[STAR (Smart Tissue Autonomous Robot)]] entity page): that page positions STAR as "close to L3–L4" and an "L3+ milestone", whereas this review gives L2 / L2–3.
>
> ⚠️ Secondhand reporting error: this review describes SurgVeo's neurosurgery data as *cranial microsurgical clips*. It is actually **endoscopic endonasal** pituitary surgery from PitVis; the erroneous wording comes from Appendix A of SurgVeo itself.

> My reading: the three-class division points in the right direction, but SurgVeo is in fact **harder** than "class 2 doing a class 1 task". A class 1 model is told the action; Veo-3 even has to guess for itself what the next action is, so its low scores also include failures of policy prediction (see the SurgVeo card, §Limitations).

## Related

- Entities: [[STAR (Smart Tissue Autonomous Robot)]] · [[SRT-H]] · [[Axel Krieger]] · [[Endora]] · [[SurgSora]] · [[Genie]]
- Concepts: [[World Model]] · [[Levels of Autonomy (LASR)]] · [[Cholecystectomy]] · [[Imitation Learning]] · [[Vision-Language-Action Model (VLA)]] · [[Sim-to-Real Transfer]] · [[Surgical Phase Recognition]] · [[Policy Evaluation]]

## Related sources

- [[SurgVeo (How Far Are Surgeons from Surgical World Models)]]: the central evidence of this review
- [[Surgical Vision World Model (SurgWM)]] · [[Towards Suturing World Models]]: representatives of class 1 and of "suturing-specific predictive models", respectively
- [[Cosmos-Surg-dVRK]] · [[Cosmos-H-Surgical]]: **not cited** by this review, but they are precisely counterexamples of "action-conditioned + surgical fine-tuning + data engine/evaluator", going further than the state of the field depicted in the review
- [[Lit Review - Autonomous Surgery Robotics]]: a review on the same topic built in this vault
- [[Surgical Data Science - Enabling Next-Generation Surgery]]: the Maier-Hein 2017 vision paper. This review cites the 2022 roadmap by the same group of authors (ref 56), using it to argue for data infrastructure as a prerequisite (see [[Surgical Data Science]])
- [[EndoNet (Cholec80)]]: the "starting point of surgical CV" in the review

> For details see the original: `source_path`. This card only synthesizes and cross-references; it does not reproduce the full text.
