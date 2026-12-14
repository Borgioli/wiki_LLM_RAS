---
type: source
domains: [Surgery Robotics, Robotics]
source_path: "[[Notes_RT-2 - Vision-Language-Action Models Transfer Web Knowledge to Robotic Control]]"
authors: Anthony Brohan, Noah Brown, Yevgen Chebotar, Xi Chen, Danny Driess, Chelsea Finn, Karol Hausman, Brian Ichter, Sergey Levine, Fei Xia, Ted Xiao, et al. (Google DeepMind, about 50 authors)
venue: arXiv 2307.15818 (later accepted at CoRL 2023)
date: 2023-07-28
tags: [vla, vla-foundations, plwm-background, action-tokenization, co-fine-tuning, emergent-capability, milestone-paper]
updated: 2026-07-23
aliases: [RT-2 paper, Robotics Transformer 2]
---
## TL;DR

**The landmark work that turns an internet-scale VLM directly into a low-level robot controller**; the name "VLA" (vision-language-action) was also introduced by this paper. The core trick is simple: discretize 6-DoF end-effector pose deltas + gripper + termination signal into integer tokens and put them into the VLM vocabulary, so that "predicting the next action" is the same as "predicting the next word". It performs **co-fine-tuning** on PaLI-X (5B/55B) and PaLM-E (12B) (mixing robot trajectories and web VQA/caption data in the same batch to prevent forgetting world knowledge); performance on seen tasks matches RT-1, but generalization to unseen objects/backgrounds/environments is about ~2x that of RT-1/MOO and ~6x that of the other baselines, and semantic reasoning never present in the robot data emerges ("move the Coke can to Taylor Swift"), along with chain-of-thought planning.

## Key Contributions / Claims

- Defines the "ancestral form" of the VLA lineage: using an internet-pretrained multimodal large model as the robot brain = the "VLM backbone + action head" architecture, inherited all the way through OpenVLA / π₀ / GR00T / Cosmos-H.
- **co-fine-tuning** = a general recipe against "forgetting world knowledge while learning control" (ablations show it is significantly better than naïve finetuning); surgical data is even scarcer, so the demand for "not forgetting priors" will only be stronger (the LoRA adaptation in Cosmos-H shares the same origin).
- Redefines the robot generalization bottleneck as "the source of semantic knowledge": web semantics can be transferred into control from VLM pretraining for **free** -- for surgery, where samples are extremely expensive, this is the pivot of the "a little real-robot data + large-model priors" route.
- Clear-eyed about limitations: requires cloud inference (55B runs at only 1–3 Hz), the action space is only pose + gripper with no force control, and only semantics are transferred, not new motor skills -- exactly what the later continuous action heads / on-device inference aim to solve.

## Involves

- Entities: [[RT-2]] · [[Google DeepMind]] · [[Open X-Embodiment]] · [[Sergey Levine]] · [[Chelsea Finn]]
- Concepts: [[Vision-Language-Action Model (VLA)]] · [[Action Tokenization]] · [[Imitation Learning]] · [[Chain-of-Thought]] · [[Transformer]]

## Related sources

- VLA lineage: predecessor [[RT-1 - Robotics Transformer for Real-World Control at Scale]] → **RT-2** → [[OpenVLA - An Open-Source Vision-Language-Action Model]] → [[π0 - A Vision-Language-Action Flow Model for General Robot Control]] → [[GR00T N1 - An Open Foundation Model for Generalist Humanoid Robots]]
- Surgical deployment: [[Cosmos-H-Surgical]] (GR00T N1.5 head)
- Roadmaps / surveys: [[Background Roadmap - PLWM Getting-Started Roadmap]] · [[Notes - Predictive Latent World Models]]

> See the original text for details. Frozen (codex review + PDF verification, 2026-07-23).
