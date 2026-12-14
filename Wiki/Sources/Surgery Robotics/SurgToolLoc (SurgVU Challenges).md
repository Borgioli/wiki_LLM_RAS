---
type: source
domains: [Surgery Robotics]
source_path: "[[Notes_Intuitive Surgical SurgToolLoc and SurgVU Challenges Results 2022-2025]]"
authors: Aneeq Zia, Max Berniker, Kiran Bhattacharyya, Xi Liu, Ziheng Wang, et al. (Intuitive Surgical as organizer + authors from participating teams across editions)
venue: MICCAI EndoVis Challenge series (2022–2025) summary report (first version arXiv:2305.07152; dataset arXiv:2501.09209)
date: 2023-05-11
tags: [surgical-dataset, surgtoolloc, surgvu, tool-localization, challenge, da-vinci, weakly-supervised, surgical-vqa, plwm-background]
updated: 2026-07-23
aliases: [SurgToolLoc, SurgVU, SurgToolLoc/SurgVU Challenges]
---
## TL;DR

A summary report of results (not a methods paper) for the surgical video challenge **SurgToolLoc → SurgVU**, hosted by Intuitive Surgical under MICCAI EndoVis for four consecutive years (2022–2025). It compiles each edition's setup / dataset / metrics / team methods / rankings / cross-year trends. The core asset is a large-scale dataset collected from the endoscope of real [[da Vinci]] systems (single-channel view from the surgeon console, standardized training exercises on porcine tissue), which by the 2024 edition had grown to 280 long videos / 840h / 18 million frames / covering 12 instrument types (the original 2022 dataset had 14). The main task is **weakly-supervised tool detection**: training provides only noisy instrument presence labels automatically extracted from system data, with no bboxes, and ranking is by COCO mAP. The winning mAP over the four years was 0.4077→0.4669→0.4244→**0.5188** (first time above 0.50 in 2025; the report gives two inconsistent figures for the 2022 winner, 0.4077 and 0.4452, to be verified). The task scope expanded from pure perception (detection/localization) to understanding (fully-supervised task recognition added in 2024, surgical VQA added in 2025). The loudest conclusion: progress came almost entirely from **data curation** (HITL annotation / tracking or teacher pseudo-labels / self-supervised pretraining) rather than architecture, and still lags behind the fully-supervised SOTA in general CV (CO-DETR≈0.66).

## Key Contributions / Claims

- Established a **cross-year comparable benchmark** for surgical instrument perception (same hidden test set + yearly leaderboard), which forced out the hard conclusion that "weakly-supervised detection has long been capped at mAP≈0.5"
- Documents a paradigm shift as it happened: SurgToolLoc (detection/localization) → SurgVU (task recognition + VQA), i.e., surgical intelligence moving from "seeing" to "understanding"
- An honest list of "what works / what doesn't": pseudo-labels + HITL worked; SAM2's high-volume, low-quality output did not; CAM / VLMs without bboxes did not; zero-shot large VLMs + structured prompts outperformed fine-tuning
- Fully-supervised recognition ≫ weakly-supervised detection (the 2024 task recognition winner reached a weighted F1 of 0.8977, and all six teams scored >0.69)

## Related Topics

- Entities: [[Intuitive Surgical]] · [[da Vinci]] · [[SurgToolLoc Dataset]]
- Concepts: [[Surgical Tool Detection]] · [[Surgical Phase Recognition]] · [[Convolutional Neural Network]] · [[Vision-Language-Action Model (VLA)]] (the VLM side of VQA) · [[Representation Learning]] (self-supervised pretraining) · [[Surgical Data Science]]
- [[Segment Anything (SAM)]]
- [[Self-Supervised Learning]]

## Related sources

- [[EndoNet (Cholec80)]] · [[CholecT50 (Data Splits and Metrics)]] -- the lineage of surgical perception datasets/benchmarks ingested in the same batch (two data lines: laparoscopy vs. real da Vinci systems)
- [[Surgical Data Science - Enabling Next-Generation Surgery|Surgical Data Science paper]] -- the source of this challenge's field-level motivation and framework
- [[SurgFUTR]] · [[Cosmos-H-Surgical]] -- the evaluation foundation and data source for later work on surgical perception / world models
- [[Predictive Latent Models for Deformable Surgical Scene Dynamics (Source Card)]] · [[Background Roadmap - PLWM Getting-Started Roadmap]] (surgery-specific datasets / foundation layer)

> See the original for details.
> Frozen (codex review + PDF verification, 2026-07-23).
</content>
</invoke>
