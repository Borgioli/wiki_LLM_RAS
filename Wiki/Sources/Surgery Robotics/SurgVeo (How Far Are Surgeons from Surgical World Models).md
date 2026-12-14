---
type: source
aliases:
  - SurgVeo
  - Surgical Plausibility Pyramid
  - SPP
  - How Far Are Surgeons from Surgical World Models
domains: [Surgery Robotics]
source_path: "[[Notes_How Far Are Surgeons from Surgical World Models (SurgVeo)]]"
url: https://arxiv.org/abs/2511.01775
authors: Zhen Chen, Qing Xu, Jinlin Wu, Biao Yang, Yuhao Zhai, Geng Guo, Jing Zhang, Yinlu Ding, Nassir Navab, Jiebo Luo (Yale / CASIA / Department of Neurosurgery, First Hospital of Shanxi Medical University / Qilu Hospital of Shandong University / TUM / Rochester)
venue: arXiv 2511.01775 (preprint, only v1 as of 2026-09); data and annotations are open-sourced at github.com/franciszchen/SurgVeo
date: 2025-11-03
tags: [world-model, video-generation, benchmark, expert-evaluation, veo-3, zero-shot, evaluation]
updated: 2026-11-20
---

## TL;DR

An **evaluation** paper that proposes no model. The authors use Google **Veo-3** for zero-shot surgical video continuation: the input is one frame plus a text prompt, and the output is 8 s of video. **4 practicing surgeons** score it from 1 to 5 at three time points, 1 / 3 / 8 s, using the authors' own four-layer **Surgical Plausibility Pyramid (SPP)**; the four layers are, in order, appearance, instrument handling, tissue feedback, and surgical intent. The data comprise 50 clips: 18 of laparoscopic hysterectomy and 32 of endoscopic pituitary surgery. The conclusion is a ==plausibility gap==: the visual appearance score stays at 3.25–3.88 (baseline 3.41–3.88), while the other three layers all fall below 2 by 8 s. It is the central piece of evidence in the [[Autonomous Robotic Surgery, Surgical Video and World Models (Review)|J Robot Surg 2026 review]].

## Key Contributions / Claims

- **The four SPP layers + the 5-level rubric in Appendix G**: appearance → action → consequence → strategy. Each layer has concrete criteria for scores 1–5, e.g., "a large vessel is severed with no bleeding = feedback score of 1". It is the first **evaluation skeleton for surgical world models** defined by clinical experts in this knowledge base, and can be used side by side with the closed-loop checklist of [[Cosmos-H-Dreams]] and the automatic classifier of [[Cosmos-Surg-dVRK]].
- **The three higher-level dimensions drop the most from 1 → 3 s**: on the laparoscopic baseline, the instrument score goes 3.36 → 2.33 → 1.78 and the feedback score 3.06 → 2.06 → 1.64, while the visual score barely moves (3.72 → 3.56). The neurosurgical intent score is only 2.03 from the very first second, and 1.13 at 8 s.
- **Error composition**: among the errors flagged by the experts, image-quality errors account for only 6.2% (laparoscopy) / 2.8% (neurosurgery); the four categories of intent, tissue feedback, instrument, and operation together account for 72% / 83%. This indicates that generic video evaluation centered on image quality barely detects the real errors in surgery (the paper names VBench).
- **Writing the phase name into the prompt has no effect**: the differences between stage-aware and baseline are within ±0.2, and their direction is inconsistent.
- The high-scoring samples shown in the paper are clips with simple actions or that are nearly static (e.g., a neurosurgical "pause"), so the 1 s scores **may** owe something to a static prior (my speculation).

> ⚠️ **Discounts to apply when reading** (see §5 of the notes for details; some are acknowledged by the paper itself, others are my judgment): only 1 model was tested; each track has only 2 raters, with **no κ / ICC** and no statistical tests at all (yet the text uses *significant* and *irrefutably*); the "±" in the tables is very likely the SD computed from the two experts' separate aggregate means (my interpretation); scoring was not blinded; there is only a single ground-truth reference, which **may** penalize futures that are "different but reasonable".
>
> ⚠️ **The most critical point**: the input contains **no action**, and the prompt literally says *depicting the next step*, so the model has to guess for itself what the surgeon will do next. Layer 4 (intent) therefore measures **surgical policy prediction**, and layer 3 (tissue feedback) is also contaminated by wrong actions. This paper can show that a zero-shot general-purpose video model does not understand surgery, but it **cannot** directly show that an [[World Model|action-conditioned world model]] is unable to learn tissue dynamics. The review reads it as "a Category 2 model being asked to do a Category 1 task", but in fact this task is **harder than Category 1**.
>
> ⚠️ Internal inconsistency: Appendix A describes the neurosurgery track as *microscopic cranial procedures*, but the data are **endoscopic endonasal** pituitary surgeries from PitVis. The J Robot Surg review carried over this erroneous description (*cranial microsurgical*).

## Involves

- Entities: [[Nassir Navab]] · [[Endora]] · [[SurgSora]] · [[Genie]] · [[PitVis]]
- Concepts: [[World Model]] · [[Autoregressive Video Generation]] · [[Violation of Expectation (VoE)]] · [[Policy Evaluation]] · [[Surgical Phase Recognition]]

## Related sources

- [[Autonomous Robotic Surgery, Surgical Video and World Models (Review)]]: the review that uses this paper as its central piece of evidence
- [[Cosmos-Surg-dVRK]] · [[Cosmos-H-Dreams]] · [[Cosmos-H-Surgical]]: **action conditioning, surgical-domain fine-tuning, closed-loop or automatic evaluation**, the opposite of this paper on all four dimensions; worth reading together
- [[Surgical Vision World Model (SurgWM)]] · [[Towards Suturing World Models]]: prediction models trained specifically for the surgical domain, and also the **missing control group** of this paper
- [[World Models (Ha & Schmidhuber)]]: the original definition of World Model (predicting the next state given an action); comparing against it shows that Veo-3 lacks the action input
- [[Genie - Generative Interactive Environments]]: infers latent actions from unlabeled video, which is one route to filling the missing "action" gap
- [[SurgCast]] — a companion read on the evaluation side: the two instrument consistency metrics newly proposed by SurgCast, **GATC / TCD**, can be viewed alongside the four-layer SPP skeleton of this paper (the former are machine-computable, the latter requires scoring by surgeons)
- [[SurgTransfer - Multi-Step Latent Action Modeling for Action Transfer|SurgTransfer]] — adopts this paper's four-layer clinical plausibility framework and adds an "action transfer plausibility" item (five surgeons, 40 video clips)

> For details, see the original: `source_path`. This card only synthesizes and cross-references; it does not reproduce the full text.
