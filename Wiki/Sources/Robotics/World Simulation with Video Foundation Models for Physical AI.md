---
type: source
domains: [Robotics, Surgery Robotics]
source_path: "(No raw note -- read only to abstract level; see provenance below)"
url: https://arxiv.org/abs/2511.00062
authors: "NVIDIA (88 authors, including Ming-Yu Liu, Sanja Fidler, Jan Kautz, Yuke Zhu, Shuran Song, Linxi Fan, Joel Jang, et al.)"
venue: arXiv 2511.00062 (v1 2025-10-28 / v2 2026-02-24)
date: 2025-10-28
tags: [world-model, video-generation, flow-matching, physical-ai, cosmos, nvidia, sim2real]
updated: 2026-07-27
aliases: [Cosmos-Predict2.5, Cosmos-Transfer2.5, World Simulation with Video Foundation Models for Physical AI]
---

> ℹ️ **Provenance**: This card is **based on the arXiv abstract and metadata**; the full text has not been read (a large technical report with 88 authors). The key points are reliable but lack experimental details and ablations. For an in-depth read, use `paper-notes-builder`.

## TL;DR

**Generation 2.5** of the Cosmos world foundation models, and also the **common backbone** of the whole NVIDIA line of surgical world models in the vault ([[Cosmos-H-Surgical]] / [[Cosmos-Surg-dVRK]] / [[Cosmos-H-Dreams]]). Built on a flow-based architecture, it **unifies** Text2World / Image2World / Video2World **into a single model**, and uses the Physical AI vision-language model **Cosmos-Reason1** to provide stronger text grounding and finer-grained control of world simulation.

## Key Contributions / Claims

- **Unification of three generation modes**: Text2World / Image2World / Video2World are folded into one model rather than three separate pipelines.
- Training scale: **200 million curated video clips**, further refined with **reinforcement-learning-based post-training**; significant improvements in video quality and instruction alignment over Cosmos-Predict1.
- Released in two sizes, **2B and 14B**. (Note: [[Cosmos-Surg-dVRK]] uses the previous generation, Cosmos-Predict2-2B-Video2World; [[Cosmos-H-Surgical]] and [[Cosmos-H-Dreams]] are based on Cosmos-Predict2.5-2B.)
- Three explicit downstream uses, corresponding exactly to the three works already ingested into the vault: **synthetic data generation** (→[[Cosmos-H-Surgical]]) · **policy evaluation** (→[[Cosmos-Surg-dVRK]]) · **closed-loop simulation** (→[[Cosmos-H-Dreams]]).
- **Cosmos-Transfer2.5**: a ControlNet-style Sim2Real / Real2Real world translation framework; **3.5× smaller** than Cosmos-Transfer1, yet with higher fidelity and more robust long-horizon video generation.
- Open source code, pretrained weights, and curated benchmarks, released under the NVIDIA Open Model License.

## Involved

- Entities: [[NVIDIA]] · [[Cosmos-Reason1]] · [[Cosmos-Transfer2.5]]
- Concepts: [[World Model]] · [[Flow Matching]] · [[Latent Video Diffusion]] · [[Sim-to-Real Transfer]] · [[Policy Evaluation]] · [[Embodied Intelligence]]

## Related sources

- [[Cosmos-H-Surgical]] · [[Cosmos-Surg-dVRK]] · [[Cosmos-H-Dreams]] — three derivative works in the surgical domain, all using Cosmos-Predict2/2.5 as the backbone
- [[Cosmos 3 Edge]] — the edge-side 4B world-action model of the newer generation (Cosmos 3)
- [[The State of Simulation for Physical AI]] — a panorama of the simulation stack from the same company; can be read alongside this work's "learned simulation" route
- [[DreamGen - Video World Models for Robot Learning]] · [[Notes - Predictive Latent World Models]]
