---
type: source
domains: [Robotics]
source_path: "[[Robotics/Papers/Nvidia/_SURVEY]]"
authors: 
venue: 
date: 
tags: [survey, NVIDIA, humanoid, sim2real, foundation-model]
updated: 2026-08-03
---

## TL;DR

A survey of NVIDIA robotics papers (including collaborations with CMU / Berkeley / Stanford / UT Austin / Caltech), built in-house within the vault and covering **21** representative works. Its main argument is that the research line centered on [[NVIDIA GEAR]] is not a set of isolated efforts but a top-down stack: **Cosmos world models supply data → [[GR00T N1]]-class VLAs supply semantics and actions → HOVER/SONIC-class whole-body controllers supply the low-level API**, all running on Isaac-family simulation. Its core bet: stack compute and data high enough, and robots will have their own ChatGPT moment too.

## Key contributions / claims

- **Six parallel main lines**: ① humanoid whole-body control and Sim2Real (ASAP, CHIP, HOVER, SONIC, VIRAL, DoorMan); ② dexterous manipulation and data generation (DexMimicGen, DexUMI, EgoScale); ③ robot foundation models (GR00T N1, VIMA, FLARE); ④ world models and video generation (DreamDojo, DreamGen, Cosmos-Predict2.5 / Transfer2.5); ⑤ LLM-driven pipelines (Eureka, DrEureka, Voyager, NitroGen); ⑥ self-improvement (PLD).
- **ASAP's delta-action idea**: first train a phase-conditioned tracking policy in IsaacGym on retargeted human videos, then use real-robot rollouts to train a residual "delta action" model that compensates for the dynamics gap, and finally freeze it and return to simulation for fine-tuning. This produces agile motions on the [[Unitree G1]] such as the Cristiano Ronaldo celebration and Kobe's jump shot.
- **CHIP's hindsight perturbation**: apply random perturbation forces to the end-effector during online RL and relabel the post-perturbation observations as new tracking targets, thereby injecting compliance **without changing the reference trajectory or adding reward terms**, so that a general motion tracker can wipe boards, push carts and open doors.
- **SONIC treats humanoid control the way GPT treats language**: it trains a 42M-parameter policy on 128 GPUs / 9k GPU·hr, covering 100 million frames (700 hours) of MoCap, demonstrates empirically that scaling laws exist in humanoid control, and designs a universal token space for interfacing with VLAs.
- **Three alternative routes for data generation**: DexMimicGen automatically synthesizes 21K demonstrations from 60 human ones (real-robot sorting goes from 0% → 90%); DexUMI uses a wearable exoskeleton + video inpainting to smooth over the hardware and software embodiment gap (86% success rate, 3.2x the collection efficiency of teleoperation); EgoScale trains a flow-matching VLA on **20,854 hours** of egocentric video, demonstrating a log-linear scaling law of "human data scale → validation loss → real-robot success rate".
- **GR00T N1's dual-system architecture**: System 2 is the Eagle-2 VLM (10 Hz) for semantics, and System 1 is a DiT flow-matching action module (120 Hz), tightly coupled via cross-attention; the training corpus is a "data pyramid" of web videos / simulation / real robot, with a [[Latent Action Model]] and an [[Inverse Dynamics Model (IDM)]] used to bring action-free videos into a unified format.
- **DreamDojo / DreamGen treat video models as data sources**: DreamDojo trains a world model on 44k hours of egocentric video and, after Self-Forcing distillation, runs real-time autoregression at 640×480 and 10.81 FPS with support for >1 minute of context; DreamGen uses a pipeline of "LoRA fine-tune a video model → generate rollouts → recover pseudo-actions with an IDM → feed them to a VLA", enabling GR1 to learn 22 new behaviors from teleoperation data of a single pick-and-place task.
- **Structural weaknesses pointed out by the survey**: the real-robot platforms are almost exclusively the Unitree G1 + Fourier GR-1 (strong hardware bias); the compute barrier of SONIC's 9k GPU·hr and Cosmos's 200M videos means most "scaling law" claims are backed only by internal compute; there is no guarantee of the physical consistency of DreamGen/DreamDojo's pseudo-action labels and generated videos, which may inject "hallucinated physics" into downstream policies; and the inherent tension between compliance and agility that CHIP identified remains unresolved.

## Related

- Entities: [[NVIDIA]] · [[NVIDIA GEAR]] · [[GR00T N1]] · [[Isaac Sim]] · [[Unitree G1]] · [[Unitree]] · [[MimicGen]] · [[Carnegie Mellon University]] · [[Sharpa Robotics]] · [[Jensen Huang]]
- Concepts: [[Sim-to-Real Transfer]] · [[Domain Randomization]] · [[Teacher-Student Distillation]] · [[Privileged Learning]] · [[Humanoid Robotics]] · [[Dexterous Manipulation]] · [[Flow Matching]] · [[Diffusion Transformer (DiT)]] · [[World Model]] · [[Latent Action Model]] · [[Inverse Dynamics Model (IDM)]] · [[Cross-Embodiment Generalization]] · [[Neural Trajectories]] · [[Synthetic Data]] · [[System Identification]] · [[Proximal Policy Optimization (PPO)]] · [[GRPO]] · [[Scaling Laws]] · [[Self-Forcing Distillation]] · [[Vision-Language-Action Model (VLA)]]
- [[Behavior Foundation Model (BFM)]]
- [[DexMimicGen]]
- [[DreamDojo]]
- [[Dual-System Architecture (System 1 - System 2)]]
- [[Egocentric Video]]
- [[Embodiment Gap]]
- [[Eureka]]
- [[Motion Retargeting]]
- [[RL Post-Training (for VLA)]]
- [[Residual Reinforcement Learning]]
- [[VIMA]]
- [[Voyager]]
- [[Whole-Body Control (WBC)]]

## Related sources

- [[GR00T N1 - An Open Foundation Model for Generalist Humanoid Robots]] -- flagship of category (c) in this survey
- [[DreamGen - Video World Models for Robot Learning]] · [[World Simulation with Video Foundation Models for Physical AI]] -- original paper cards for category (d)
- [[The State of Simulation for Physical AI]] · [[Cosmos 3 Edge]] -- the Isaac / Cosmos ecosystem
- [[Lex Fridman 494 - Jensen Huang NVIDIA]] -- the company's perspective on the same roadmap
- [[The Humanoid 100 (Morgan Stanley)]] -- comparison from the humanoid industry side

> For details, see the original: `source_path`.
