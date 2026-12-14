---
type: source
aliases:
  - Suturing World Models Source Card
  - Suturing World Models
domains: [Surgery Robotics]
source_path: "[[Notes_Towards Suturing World Models]]"
authors: Mehmet Kerem Turkcan, Mattia Ballo, Filippo Filicori, Zoran Kostic
venue: arXiv preprint (in submission)
date: 2025-03-16
tags: []
updated: 2026-06-04
---
## TL;DR

Two large open-source video diffusion backbones (LTX-Video 2B / HunyuanVideo 13B) are adapted via LoRA fine-tuning to videos from a robotic suturing simulator, generating 768×512×49-frame sequences of sub-stitch needle actions and distinguishing between two levels of execution quality, ideal/non-ideal. HunyuanVideo + LoRA achieves the best L2 reconstruction (0.121), but a single generation takes 182 s; LTX-Video i2v, at 18.7 s + L2 0.245, is the engineering compromise. This is the first demonstration that latent video diffusion can be fine-tuned via LoRA in the surgical domain, and the unique ideal/non-ideal skill labels have not yet been fully exploited.

## Key Contributions / Claims

- Systematically compares three dimensions, t2v vs i2v, Full FT vs LoRA, and 2B vs 13B, providing empirical evidence for engineering choices
- Unique ideal/non-ideal skill labels, opening up the direction of automated surgical skill assessment
- 1,836 sub-stitch clips, covering Needle Positioning/Targeting/Driving/Withdrawal × 2 quality classes

## Involves

- Entities: [[Columbia University]] · [[Northwell Health]]
- Concepts: [[Surgical World Models]] · [[Latent Video Diffusion]] · [[LoRA]] · [[Surgical Skill Assessment]] · [[Suturing Autonomy]]

## Related sources

- [[Cosmos-H-Surgical]] · [[Surgical Vision World Model (SurgWM)]] · [[Notes - Predictive Latent World Models]]

> See the original for details.
