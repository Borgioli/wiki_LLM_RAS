---
type: source
domains: [Surgery Robotics]
source_path: "[[Surgery Robotics/Notes/Notes_Reading List]]"
authors:
venue:
date: 2026-05-13
tags: [reading-list, study-plan, curriculum, world-model, VLA]
updated: 2026-08-03
---

## TL;DR

A **timeline-driven to-read queue** (⬜ to read · 🟨 reading · ✅ read) that the user built for the surgery robotics / world model / VLA directions. It and the structured [[Background Roadmap - PLWM Getting-Started Roadmap]] are two sides of the same coin: the roadmap gives the path, and this file gives the schedule and priorities. Its knowledge content lies not in the papers themselves, but in **the priority judgment for each item and the one-sentence reason for "why read it now"**.

## Key contributions / claims

- **The only item currently being read is Sutton & Barto** (★★★ must-read, first 9 chapters, ~6 weeks): it is judged to be "the foundational language of world models / VLA". The learning chain is MDP → DP → MC → TD → Sarsa/Q-Learning → n-step → Planning → Approximation; benchmarked against UCB CS285 / Stanford CS234.
- **The paper queue is divided into four themes**: World Models (Ha & Schmidhuber → PlaNet → DreamerV3 → [[Genie]] → Cosmos WFM → DreamGen), VLA Family ([[RT-1]] → [[RT-2]] → [[OpenVLA]] → [[π₀ (pi-0)]] → π₀.₅ → [[GR00T N1]]), Diffusion/Flow (DDPM → Flow Matching → DiT → Diffusion Policy), and Imitation Learning (DAgger → GAIL → ACT/ALOHA).
- **The note on each item is the reason for selecting it**, and is the real information in this file: Genie = "SurgWM template", Cosmos = "Cosmos-H base", DiT = "Cosmos-H IDM backbone", DreamGen = "WM+IDM→policy", ACT/ALOHA = "direct predecessor of π₀", OpenVLA = "open-source baseline". **The queue is selected by working backward from the PLWM main line; it is not a general-purpose reading list.**
- **All 7 papers already read have in-depth surgery PLWM notes**: SurgWM, Cosmos-H-Surgical, Towards Suturing World Models, G-DOOM, RopeDreamer, Real-to-Sim DOM, SurgFUTR.
- **4 surgical-specific items are explicitly still owed**: SRT / SRT-H (JHU), Surgical Embodied Intelligence (Science Robotics 2025, in vivo experiments), Surgical Data Science (MIA), Autonomy in Surgical Robotics (Annual Review 2021).
- **Course queue**: CS285 (the "gold standard"), CS231n, MIT 6.4210, CS336, CS294-158.
- **Built-in process rules**: after finishing an item, change it to ✅ and link it to the corresponding `Notes_*.md`; each week, pick 1–2 items from the ★★★ to-read list and move them to 🟨; **anything still 🟨 after more than 2 weeks must be either finished or downgraded/removed** — an explicit mechanism to keep the queue from rotting.

## Involves

- Entities: [[Dreamer]] · [[Genie]] · [[RT-1]] · [[RT-2]] · [[OpenVLA]] · [[π₀ (pi-0)]] · [[GR00T N1]] · [[SRT-H]] · [[Sergey Levine]] · [[Russ Tedrake]]
- Concepts: [[World Model]] · [[Vision-Language-Action Model (VLA)]] · [[Diffusion Policy]] · [[Flow Matching]] · [[Imitation Learning]] · [[Reinforcement Learning]] · [[Recurrent State Space Model (RSSM)]] · [[Surgical Data Science]]
- [[Richard S. Sutton]]

## Related sources

- Companion roadmap: [[Background Roadmap - PLWM Getting-Started Roadmap]] · [[Notes - Predictive Latent World Models]]
- The 7 papers already read: [[Surgical Vision World Model (SurgWM)]] · [[Cosmos-H-Surgical]] · [[Towards Suturing World Models]] · [[G-DOOM - Learning Latent Graph Dynamics]] · [[RopeDreamer]] · [[Real-to-Sim Deformable Object Manipulation]] · [[SurgFUTR]]
- Items in the queue that already have cards: [[World Models (Ha & Schmidhuber)]] · [[DreamerV3 - Mastering Diverse Domains through World Models]] · [[DreamGen - Video World Models for Robot Learning]] · [[π0 - A Vision-Language-Action Flow Model for General Robot Control]] · [[ACT-ALOHA - Action Chunking with Transformers]] · [[DAgger - Imitation Learning via Dataset Aggregation]] · [[GAIL - Generative Adversarial Imitation Learning]] · [[Surgical Robot Transformer (SRT)]] · [[6.4210 Robotic Manipulation (course)]]

> For details, see the original: `source_path`.
