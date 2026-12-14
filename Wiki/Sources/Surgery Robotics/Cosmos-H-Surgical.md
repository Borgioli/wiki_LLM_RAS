---
type: source
domains: [Surgery Robotics]
source_path: "[[Notes_Cosmos-H-Surgical-Learning Surgical Robot Policies from Videos via World Modeling]]"
authors: Yufan He, Pengfei Guo, Mengya Xu, Zhaoshuo Li, Andriy Myronenko, et al.
venue: arXiv preprint (NVIDIA Medtech tech report)
date: 2026-03-12
tags: [world-model, video-generation, vla, synthetic-data, nvidia]
updated: 2026-11-20
aliases: [Cosmos-H-Surgical, Cosmos-H]
---
## TL;DR

The first work to connect the entire chain from "surgical world model → real-robot VLA policy". A four-step pipeline: curate the SATA dataset (2,447 expert-annotated video clips) → obtain a world model by LoRA fine-tuning on top of Cosmos-Predict2.5 → use an inverse dynamics model (IDM) to infer pseudo-kinematics from synthetic videos → train a GR00T N1.5 VLA policy on real + synthetic data. On the needle pickup & hand-over task, 5 real demonstrations + 560 synthetic trajectories reach a **73.2% success rate** (51.8% with real data only, 0% zero-shot).

## Key contributions / claims

- First complete closed-loop validation of the "world model → IDM → VLA" data flywheel on a real dual-arm surgical robot
- The SATA dataset (8 procedure types × 4 actions) as a reusable community resource
- Shows that synthetic data yields the largest marginal gain in the few-shot setting (5 real demonstrations)
- FVD drops from a baseline of 175.4 to 106.5, roughly an order of magnitude improvement over SurgWM

> ℹ️ **Paper vs. released model (clarified 2026-07-28)**: this card describes the **arXiv paper** (2026-03-12, SATA 2,447 clips + IDM + GR00T N1.5, needle pickup/handover 73.2%). The publicly released **Cosmos-H-Surgical-Simulator** checkpoint (GitHub 3/13, HF 3/15) is much broader in scope: fine-tuned on [[Open-H-Embodiment]] (~26,500+ demonstrations, 32 datasets, **9 embodiments**, ~4.9 million frames), covering [[Versius]] clinical procedures (gallbladder/prostate/inguinal hernia/hysterectomy) + dVRK + MITIC, with a unified **44-dimensional** action space (22 dimensions per arm), taking 1 frame + 12 action steps as input → outputting 12 frames, 512×288.
> ⚠️ **Note on checkpoint versions**: an updated version fixing an action-embedder MLP initialization bug was released in 2026-04, with all three metrics improving across the board (FDS(L1) 0.223→0.184, GATC 0.417→0.472, TCD 83.68→67.03). **When citing pre-release numbers, the version must be stated.**

## Related

- Entities: [[NVIDIA]] · [[Chinese University of Hong Kong]] · [[National University of Singapore]] · [[GR00T N1.5]] · [[dVRK (da Vinci Research Kit)]]
- Concepts: [[Surgical World Models]] · [[Inverse Dynamics Model (IDM)]] · [[Vision-Language-Action (VLA)]] · [[Flow Matching]] · [[Latent Video Diffusion]] · [[Autoregressive Video Generation]] (the released version generates complete procedure trajectories via an autoregressive loop) · [[SATA Dataset]] · [[LoRA]] · [[World Model]] · [[Sim-to-Real Transfer]]
- [[Cholecystectomy]]

## Related sources

- [[Cosmos-Surg-dVRK]] — Sister work: same base model, **complementary uses**. This card is the world model as a **data engine** (→IDM→VLA flywheel), while that work is the world model as an **evaluator** (→automatic scoring→policy ranking)
- [[Cosmos-H-Dreams]] — **Direct follow-up (2026-07)**: distills this work's world model into a causal few-step student + FlashDreams streaming inference, ~10 fps → ~160 fps (single RTX PRO 6000), turning it from an offline rollout engine into a closed-loop evaluation environment that can be controlled in real time
- [[Surgical Vision World Model (SurgWM)]] · [[Towards Suturing World Models]] · [[Notes - Predictive Latent World Models]]
- [[SRT-H]] · [[ORBIT-Surgical]] (same platform / toolchain) · [[DreamGen - Video World Models for Robot Learning]] · [[SurgFUTR]] · [[Background Roadmap - PLWM Getting-Started Roadmap]] (cites this work)
- [[SurgCast]] — SurgCast's teacher **shares its DiT initialization** (+ Wan tokenizer), so the difference between the two can be cleanly attributed to "the structural interface of the predictive skeleton"; SurgCast wins on all seven metrics on SutureBot / SRTH (⚠️ the paper states the sharing explicitly only for SutureBot)
- [[SurgWorld - Surgical Representations Beyond Observation via Latent Prediction|SurgWorld (BUPT)]] — ⚠️ **Same name, different thing**: an early version of this paper was also called SurgWorld; the BUPT one is V-JEPA-style representation pretraining, which generates no video and involves no actions

> See the original text for details.
