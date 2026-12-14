---
type: entity
category: system
aliases: [Track Anything, Track-Anything, TA, TAM]
domains: [Surgery Robotics, Robotics]
tags: [entity, video-segmentation, data-annotation, mask-propagation]
updated: 2026-09-01
sources: 1
---
**Track Anything** (Yang, Gao, Li, Gao, Wang, Zheng, 2023) is an **interactive tracking / mask propagation** tool that extends the promptable segmentation of [[Segment Anything (SAM)|SAM]] to video. In this line of work within the vault it has only one role, but a crucial one: **the production engine behind the 35-fold annotation volume of [[Expanded CRCD]]**.

## Key facts

- **It solves a cost problem, not an accuracy problem**. The causal chain of the ailment in the predecessor work BioRob 2024 was: **high manual annotation cost → video frames had to be downsampled → insufficient diversity → failure as soon as tissue changes color**. Breaking this cycle requires changing the **cost per unit of annotation**, not annotating harder.
- ⭐ **Engineering recipe (directly transferable)**: TA's known weakness is that **computational efficiency drops as the number of frames grows**. The countermeasure is to cut the video into short clips of **2 seconds / 120 frames**, **annotate only the first frame**, and let TA propagate automatically to the remaining frames; if the user moves the instruments quickly and causes large changes within a clip, simply **re-annotating the frame where the change begins** lets TA update the rest. This yields about **55,000** annotated images ≈ **35 times** that of the predecessor work.
- ⚠️ **"35 times" should be taken with a discount**. The paper itself states that **intra-clip variation is very small** — which shows precisely that those 120 frames are **highly redundant**: what has grown is mainly the number of frames, not necessarily the amount of information. **What actually brings diversity is the decision to "select two surgeons with sharply different styles" (one close to ideal, one operating in a difficult surgical environment), not the slicing itself.**
- **It sits in the middle of this line's genealogy of annotation engines**: [[Segment Anything (SAM)|SAM]] (BioRob 2024, per-frame point prompts) → **Track Anything** (Expanded CRCD, short-clip propagation) → **SAM2** ([[Autonomous Dissection in Robotic Cholecystectomy|IROS 2025]], native video propagation). **Three papers, three annotation engines; this falling cost curve is itself a readable clue.**
- **It shares the same risk as the SAM family**: automatically propagated masks have **no lower bound on quality**; when the downstream task is sensitive to boundaries (tissue boundaries feed directly into the control loop), noise eats up the gains from data volume. See the negative evidence that "quantity cannot beat quality" recorded on the [[Segment Anything (SAM)]] page.

## Related

- [[Segment Anything (SAM)]] (upstream foundation model and its successor SAM2) · [[Detectron2]] · [[MaskDINO]]
- [[Instance Segmentation]] · [[Surgical Tool Detection]]
- [[CRCD Dataset]] · [[Kihwan Oh]] · [[Leonardo Borgioli]] · [[University of Illinois Chicago (UIC)]]

## Appears in

- [[Expanded CRCD]] —— the production engine of this dataset's segmentation annotation layer (2-second slicing + first-frame annotation + automatic propagation)
