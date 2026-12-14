---
type: concept
aliases:
  - Surgical Data Science
  - SDS
domains:
  - Surgery Robotics
tags:
  - surgical-ai
  - field-definition
updated: 2026-09-01
sources: 12
---

**Surgical Data Science (SDS)** is an emerging science that aims to improve the quality and value of interventional healthcare (surgery / interventional radiology / radiotherapy / gastroenterology) by means of capturing, organization, analysis, and **modeling** of procedural data. It was formally named by the 2017 consensus paper of Maier-Hein et al. (see the source card [[Surgical Data Science - Enabling Next-Generation Surgery|Surgical Data Science paper]], Sources/).

## Why it matters

It is **the overarching framework/root node of the surgical AI field** — surgical world models, surgical VLA, [[Surgical Phase Recognition]], and [[Surgical Anticipation]] are all branches within the SDS problem space. Counterfactual: if surgery were not framed as a "data science problem", the field would fragment into engineering hacks that are hand-tuned per procedure type and not comparable with one another, lacking a unified definition, shared data standards, and a common language for evaluation.


## Prerequisites

- [[Surgical Phase Recognition]] → (this concept)

From the specific to the overarching: only after having done a concrete surgical video understanding task does the programmatic claim "treat surgery as a data science problem" carry any content. **Reading it the other way round feels very empty** — the SDS framework of four data types / three major applications / two major challenges is mere taxonomy when detached from concrete tasks.

## Scope

- **Four types of data**: patient / effectors (including robots) / sensors (images, vital signs, motion data) / domain knowledge
- **Three major applications** (along one timeline): preoperative decision support, intraoperative **context-aware assistance** (the direct consumer of world models), and surgical training throughout
- **Two major challenges**: data availability (privacy, regulation, lack of an activities ontology) and the analysis of heterogeneous multimodal data — which is precisely the reason surgical synthetic data/world models exist

## vs.

- **vs. [[Levels of Autonomy (LASR)]]**: the two orthogonal coordinate axes of the field. SDS looks from the perspective of **data** (what data exist, and how to organize and analyze them), whereas LASR looks from the perspective of **autonomy** (how much the robot does in place of the human). Positioning a piece of work requires giving both coordinates — merely saying "I work on surgical AI" is as good as saying nothing.
- **vs. [[Surgical Foundation Models]]**: SDS is the definition of the problem space, while the latter is **one technical route** currently used to scale up this space. Equating the two would miss the parts of SDS that are equally important but not model-driven (data standards, ontologies, privacy, and regulation).
- **vs. Medical Image Analysis**: the latter deals with **static diagnostic images** (CT / MRI / pathology slides), while the former deals with **procedural data** — temporal, multimodal, and including robot kinematics and instrument motions. They share many algorithms, but the problem structure differs: diagnosis seeks a label, whereas surgery seeks a state trajectory evolving over time.

## Related

- [[Surgical Phase Recognition]]
- [[Surgical Anticipation]]
- [[World Model]]
- [[Levels of Autonomy (LASR)]]
- [[Nicolas Padoy]]
- [[Johns Hopkins University]]

## Appears in

- [[Surgical Data Science - Enabling Next-Generation Surgery|Surgical Data Science paper]] (source card)
- [[SurgToolLoc (SurgVU Challenges)]]
</content>
- [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]] — fills in two channels missing from existing datasets (complete kinematics + all pedals), and uses ROS timestamps burned into the frames so that synchronization information remains usable outside the ROS environment
- [[Expanded CRCD]] — the only public robotic surgery dataset that simultaneously contains full-arm kinematics + all pedals + frame-by-frame annotations + operator profiles
SurgPose - Articulated Robotic Surgical Tool Pose Estimation — a general acquisition recipe of "using a different spectral channel to carry the ground truth" (of the same origin as STIR's ICG infrared tissue point marking)
MiDAS - Multimodal Data Acquisition for RAMIS — ⭐ a "bypass the platform" acquisition paradigm: the whole setup costs about $8,000, and EmHT ties with native kinematics on gesture recognition (0.87/0.86 vs PSM 0.88/0.87)
SurgRIPE Challenge - Surgical Robot Instrument Pose Estimation — ⭐ an exemplar of "standard metrics fail by default in a new domain": BOP's ADD 10% threshold amounts to a 4 cm tolerance on slender instruments, so a custom Avg Acc (0–5 mm) was defined

## Next

- [[Levels of Autonomy (LASR)]] — the other coordinate axis of the field: SDS gives the data perspective and LASR gives the autonomy perspective; only by crossing the two can a piece of work be positioned.
- [[Surgical Foundation Models]] — the form in which this program is currently being scaled up.
- [[Uncertainty Quantification]] — the item, beyond "data availability", that is really holding back clinical deployment.
