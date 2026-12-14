---
type: source
aliases:
  - "SurgΣ: A Spectrum of Large-Scale Multimodal Data and Foundation Models for Surgical Intelligence"
  - SurgΣ
  - SurgSigma
  - SurgΣ-DB
  - SurgSigma-DB
  - Zeng 2026
  - A Spectrum of Surgical Multimodal Big Data and Foundation Models
domains: [Surgery Robotics]
source_path: "[[Notes_SurgSigma - A Spectrum of Large-Scale Multimodal Data and Foundation Models for Surgical Intelligence]]"
authors: Zhitao Zeng*, Mengya Xu*, Jian Jiang*, Pengfei Guo* ... Jiaxin Guo ... Yutong Ban†, Daguang Xu†, Qi Dou†, Yueming Jin† (16 authors; * co-first authors, † corresponding authors)
venue: arXiv preprint (arXiv:2603.16822v1, cs.AI)
date: 2026-03-17
tags: [surgical-ai, dataset, multimodal-llm, vision-language-model, chain-of-thought, world-model, vla, inverse-dynamics, nvidia]
updated: 2026-11-30
---
## TL;DR

A **survey-style report on a dataset + model family**, jointly from [[National University of Singapore|NUS]] (Jin) / [[Chinese University of Hong Kong|CUHK]] (Dou) / SJTU (Ban) / [[NVIDIA]] (Daguang Xu). The core is **SurgΣ-DB**: 23 public datasets + web videos + in-house hospital data, all unified into one COCO-style schema (`gt label` and `answer` stored separately) and a **10-class basic action ontology**, covering 6 specialties / 16 procedures, about 5.98M conversations and 18 tasks (13 understanding and reasoning + 5 planning and generation), with three-level CoT synthesized by GPT-5.1. Four downstream models (BSA, SurgVLM, Surg-R1, [[Cosmos-H-Surgical]]) serve as supporting evidence; for details and numbers, the report points back to their respective original papers.

## Key contributions / claims

- **Unified label space**: heterogeneous action labels are merged into 10 classes of basic actions, to prevent joint training from learning "dataset identity" (semantic drift); this ontology is the semantic source for [[SATA Dataset]] and for the text conditioning of the world model.
- **Semi-automatic annotation**: Qwen3-VL-235B supplements the descriptions; SAM 2 / Depth Anything V2 / dark channel supplement the segmentation, depth and smoke masks; GPT-5.1 synthesizes three-level [[Chain-of-Thought|CoT]] (perception → relation → context) under a "forward reasoning constraint".
- **Surg-R1** (Qwen2.5-VL-7B, SFT → cold start → [[GRPO]] → rejection sampling / distillation): CholecT50 triplet 51.69% vs GPT-5.1 6.77%, one of the few hard numbers in the whole paper.
- ⚠️ **Conversation counts are inconsistent**: 4.49M image + 1.48M video (≈5.98M) differs by about 0.3M from the 4.21M + 1.45M (5.66M) in the same section, with no explanation.
- ⚠️ **The Cosmos-H-Surgical section is about one page and contains no numbers at all**, only qualitative conclusions (IDM pseudo-kinematics are "imperfect but good enough", a real + synthetic mix is best, forward physical consistency is needed); for numbers, one must go back to the original paper. The world model in the paper version is a data engine conditioned on **first frame + text**, with actions inferred afterwards by the IDM.
- ⚠️ **No ablation of the dataset itself**; BSA / SurgVLM have only qualitative examples; "arena score" is undefined; the proportions of manual annotation and of CoT spot-checking are not given.
- ⚠️ Dense labels such as depth are **pseudo-labels** and cannot be used as geometric ground truth; the scale comes mainly from dense frame extraction from 1.59K videos × multiple tasks × multiple templates; thoracic surgery is 0.1% and gynecology 3.3%; **there is no kinematics / force-sensing modality**.
- ⚠️ There is tension in how the SATA source is described: this paper says it is "curated from BSA", while the supp of the original paper lists AutoLaparo / GraSP / SAR-RARP50 and others (this may refer to the label system vs. the data source; to be verified).

## Involves

- Entities: [[SATA Dataset]] · [[CholecT50]] · [[Cholec80]] · [[Qwen-VL]] · [[NVIDIA]] · [[Chinese University of Hong Kong]] · [[National University of Singapore]] · [[Jiaxin Guo]] (12th author)
- Concepts: [[Surgical Foundation Models]] · [[Vision-Language Model (VLM)]] · [[Chain-of-Thought]] · [[GRPO]] · [[World Model]] · [[Inverse Dynamics Model (IDM)]] · [[Vision-Language-Action Model (VLA)]] · [[Surgical Action Triplet]] · [[Surgical Phase Recognition]] · [[Surgical Anticipation]] · [[Synthetic Data]]

## Related sources

- [[Cosmos-H-Surgical]] - source card for the original paper of the fourth model (SATA, IDM, 51.8% → 73.2% and other numbers are there); follow-ups [[Cosmos-H-Dreams]] · [[Cosmos-Surg-dVRK]] (action-conditioned route)
- [[SurgVeo (How Far Are Surgeons from Surgical World Models)]] - expert evaluation of surgical video generation ([19] in this paper)
- [[Endo3R - Unified Online Reconstruction from Dynamic Monocular Endoscopic Video]] - a Jiaxin Guo paper from the same batch; do not use SurgΣ-DB depth pseudo-labels as its geometric ground truth
- [[Free-SurGS - SfM-Free 3D Gaussian Splatting for Surgical Scene Reconstruction]] · [[UC-NeRF - Uncertainty-aware Conditional Neural Radiance Fields from Endoscopic Sparse Views]] · [[Ada-Tracker - Soft Tissue Tracking via Inter-Frame and Adaptive-Template Matching]] · [[EndoWave - Rational-Wavelet 4D Gaussian Splatting for Endoscopic Reconstruction]] - the "geometry" side of the same batch; this paper is on the "semantics + generation" side

> For details see the original: `source_path`. Local PDF [[SurgSigma - A Spectrum of Large-Scale Multimodal Data and Foundation Models for Surgical Intelligence.pdf]]. This card only synthesizes and cross-references; it does not copy over the full text.
