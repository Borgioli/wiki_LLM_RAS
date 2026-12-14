---
type: source
domains: [Surgery Robotics]
source_path: "[[Notes_Background Roadmap]]"
authors: (vault synthesis note)
venue: Internal study roadmap
date: 2026-05-13
tags: [roadmap, study-plan, plwm-background, vla, world-model, diffusion, surgical-robotics]
updated: 2026-08-23
---
## TL;DR

A **6-level introductory roadmap** (at a 4–6 month pace) that takes you from zero to being able to read surgical world model papers in the Cosmos-H / π₀ / Dreamer families: Math/DL → RL → Imitation Learning → Diffusion/Flow Matching → World Models → VLA → Surgery-specific. The core claim is that **these six levels have a strict dependency order**; if you skip levels while reading, you will get stuck elsewhere. In addition to the week-by-week required reading list, it also gives **four reading paths tailored to different goals**, so that the same set of papers can be drawn on according to "how fast you can get started" rather than "how comprehensive you can be".

## Key contributions / claims

- **The dependency order is itself the conclusion**. Diffusion must come before VLA (the action head of π₀ is flow matching); World Models must come before surgical WMs ([[Genie - Generative Interactive Environments|Genie]] is the direct template for [[Surgical Vision World Model (SurgWM)|SurgWM]], and [[DreamGen - Video World Models for Robot Learning|DreamGen]] is the direct predecessor of [[Cosmos-H-Surgical]]).
- **Each level gives "completion criteria" rather than a "reading checklist"** — for example, the criterion for the world model level is "can clearly explain the difference between RSSM and latent diffusion world models, and can explain why DreamerV3 uses symlog+twohot", paired with a milestone (get DreamerV3 running on DM-Control and plot a ground-truth/prediction comparison of imagination rollouts).
- **Four reading paths** (§9), tailored by goal rather than by coverage:

| Path | No. of papers | Duration | Suited for |
|---|---|---|---|
| 🏃 Crash | 10 | 2–3 weeks | Only want to understand the algorithmic skeleton of Cosmos-H / π₀, skipping the historical thread |
| 📚 Standard | 30 | 4–6 months | The complete chain, in one-to-one correspondence with the weekly schedule in §0 |
| 🏥 Surgical Add-on | 10 | — | Already know VLA/WM, focusing on surgery |
| 🌐🤖🎨 Three deep-reading branches | Optional | — | Non-Dreamer schools (IRIS/STORM/V-JEPA/Dynalang) · the ecosystem around π₀ (Octo/RDT-1B/HPT) · the generative design space (Score-SDE/LDM/Consistency/Rectified Flow) |

- **Current progress (2026-08-23)**: Of the six levels, Weeks 1–3 (DL foundations) and Weeks 7–9 (IL + Diffusion) have been checked off; four levels remain to be done: RL basics, the classic world model chain, VLA, and surgery-specific.
- Required reading chain, level by level:
  - **DL foundations** [[ResNet - Deep Residual Learning|ResNet]] · [[Transformer - Attention Is All You Need|Attention]]
  - **IL** [[DAgger - Imitation Learning via Dataset Aggregation|DAgger]] · [[GAIL - Generative Adversarial Imitation Learning|GAIL]] · [[ACT-ALOHA - Action Chunking with Transformers|ACT]] · [[Diffusion Policy - Visuomotor Policy via Action Diffusion|Diffusion Policy]]
  - **Diffusion** [[DDPM - Denoising Diffusion Probabilistic Models|DDPM]] · [[Flow Matching for Generative Modeling|Flow Matching]] · [[DiT - Scalable Diffusion Models with Transformers|DiT]]
  - **World Models** [[World Models (Ha & Schmidhuber)|Ha 2018]] → [[PlaNet - Learning Latent Dynamics for Planning from Pixels|PlaNet]] → [[DreamerV3 - Mastering Diverse Domains through World Models|DreamerV3]] → [[Genie - Generative Interactive Environments|Genie]] → [[DreamGen - Video World Models for Robot Learning|DreamGen]]
  - **VLA** [[RT-1 - Robotics Transformer for Real-World Control at Scale|RT-1]] → [[RT-2 - Vision-Language-Action Models Transfer Web Knowledge to Robotic Control|RT-2]] → [[OpenVLA - An Open-Source Vision-Language-Action Model|OpenVLA]] → [[π0 - A Vision-Language-Action Flow Model for General Robot Control|π₀]] → [[GR00T N1 - An Open Foundation Model for Generalist Humanoid Robots|GR00T N1]] → [[Cosmos-H-Surgical]]
  - **Surgery-specific** [[EndoNet (Cholec80)|Cholec80]] · [[CholecT50 (Data Splits and Metrics)|CholecT50]] · [[SurgToolLoc (SurgVU Challenges)|SurgToolLoc]] · [[An Open-Source Research Kit for the da Vinci Surgical System (dVRK)|dVRK]] · [[Surgical Data Science - Enabling Next-Generation Surgery|Surgical Data Science]] · [[SurgFUTR]]
- **There is no corresponding course for the world model level** — the field is too new. The roadmap handles this by filling the gap with UCB CS285 Lectures 11–13 (model-based RL) plus papers.

## Topics covered

- Concepts: [[Reinforcement Learning]] · [[Imitation Learning]] · [[Denoising Diffusion Probabilistic Models (DDPM)]] · [[Flow Matching]] · [[Diffusion Transformer (DiT)]] · [[Diffusion Policy]] · [[World Model]] · [[Recurrent State Space Model (RSSM)]] · [[Vision-Language-Action Model (VLA)]]
- Pointers to course/textbook level material (no separate cards created): [[Sutton & Barto Ch1 - Intro to Reinforcement Learning]] · UCB CS285 · MIT 6.4210 · Stanford CS336 / CS25 · Karpathy `nn-zero-to-hero`

## Related sources

- Classic world model chain (Weeks 10–12, all ingested): [[World Models (Ha & Schmidhuber)]] · [[PlaNet - Learning Latent Dynamics for Planning from Pixels]] · [[DreamerV3 - Mastering Diverse Domains through World Models]] · [[Genie - Generative Interactive Environments]] · [[DreamGen - Video World Models for Robot Learning]]
- VLA lineage chain (Weeks 13–16, all ingested): [[RT-1 - Robotics Transformer for Real-World Control at Scale]] · [[RT-2 - Vision-Language-Action Models Transfer Web Knowledge to Robotic Control]] · [[OpenVLA - An Open-Source Vision-Language-Action Model]] · [[π0 - A Vision-Language-Action Flow Model for General Robot Control]] · [[GR00T N1 - An Open Foundation Model for Generalist Humanoid Robots]] · [[Cosmos-H-Surgical]]
- Diffusion level (Weeks 7–9, all ingested): [[DDPM - Denoising Diffusion Probabilistic Models]] · [[Flow Matching for Generative Modeling]] · [[DiT - Scalable Diffusion Models with Transformers]]
- Surgery-specific: [[Notes - Predictive Latent World Models]] · [[Cosmos-H-Surgical]] · [[SurgFUTR]] · [[Surgical Vision World Model (SurgWM)]] · [[Towards Suturing World Models]] · [[RopeDreamer]]
- Progress tracking: [[Reading List - Reading Progress Queue]]

> The papers listed in the three deep-reading branches (IRIS · STORM · V-JEPA · Dynalang · GAIA-1 · Octo · RDT-1B · HPT · Seer · Score-SDE · LDM · Consistency Models · Rectified Flow) have **not yet been ingested**; the PDFs are in `Background Papers/` in the raw layer. They are optional branches, with cards to be created as needed.

> For details, see the original: [[Notes_Background Roadmap]] in the vault
