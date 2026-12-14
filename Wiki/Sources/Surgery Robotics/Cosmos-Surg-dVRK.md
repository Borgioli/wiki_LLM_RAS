---
type: source
domains: [Surgery Robotics]
source_path: "[[Notes_Cosmos-Surg-dVRK]]"
url: https://arxiv.org/abs/2510.16240
authors: Lukas Zbinden, Nigel Nelson, Juo-Tung Chen, Xinhao Chen, Ji Woong Kim, Mahdi Azizian, Axel Krieger, Sean Huver
venue: arXiv 2510.16240 (also available as an IEEE Xplore version)
date: 2025-11-03
tags: [world-model, policy-evaluation, dVRK, V-JEPA, cosmos, nvidia, JHU]
updated: 2026-07-27
aliases: [Cosmos-Surg-dVRK]
---

## TL;DR

[[NVIDIA]] × [[Johns Hopkins University]]: fine-tunes the Cosmos world foundation model on the surgical domain and pairs it with a [[V-JEPA 2]] video classifier to form a **fully automated online policy evaluation platform**. Policies are rolled out in the generated world and the classifier automatically judges success or failure; the resulting success rates correlate strongly with those on the real [[dVRK (da Vinci Research Kit)|dVRK Si]] (automated **r=0.756, p<0.001**, ICC=0.836, MMRV=0.10±0.04). It moves "evaluating surgical policies" from the real robot into a learned simulation, and demonstrates that this proxy metric is trustworthy enough to **rank** policies.

## Key Contributions / Claims

- **World model as evaluator** (as distinct from the "world model as data engine" of [[Cosmos-H-Surgical]]): the base model is Cosmos-Predict2-2B-Video2World, with autoregressive rollout $s_{i+1:i+K}=\mathrm{WFM}(s_i,a_{i:i+K-1})$, K=12; it is fine-tuned on 10 Hz paired video-kinematics data and **implicitly** learns the robot kinematic chain and tissue interaction, eliminating the need for explicit physical parameter calibration.
- **Relative Cartesian action space (Δpos, Δrot, jaw)** aligned with the real robot's controller API → plug-and-play. It shares its origin with the relative action formulation of [[Surgical Robot Transformer (SRT)]]: both aim to work around the inaccurate forward kinematics of the dVRK.
- **Automatic success determination**: a frozen V-JEPA 2 ViT-H + 4-layer attentive probe, trained on only **2,310 manually annotated clips**; labels are Success / Anomaly / Default; long rollouts are split into overlapping 32-frame chunks and then aggregated by logical rules. Automated evaluation correlates with the real robot **slightly better than human annotation does** (0.756 vs 0.718).
- **⭐ Core ablation: failure data cannot be omitted**: MBE=**0.140** when the training data includes failure clips, degrading to **0.325** when they are removed. Negative samples are how the world model learns physical constraints; without them it hallucinates "success where there should have been failure". This is **quantitative evidence** for the same principle stated in [[Cosmos-H-Dreams]].
- **The combination of evaluation metrics is worth borrowing**: Pearson r (correlation strength) + **MMRV (ranking consistency)** + MBE (systematic bias) + ICC (inter-rater reliability). A low MMRV means that simulation and reality **agree on the ranking of policies**, which is closer to the actual use of an evaluator than accuracy in absolute values.
- Data: 3,036 tabletop suture pad episodes (~13h, 4 tasks) + 16,506 ex-vivo porcine cholecystectomy episodes (~18h, 17 subtasks), both including recoveries and failures.
- Preliminary validation on a complex procedure: for the [[SRT-H]] policy, over a total of 9 trials across 3 cholecystectomy subtasks, there were **8 successes in simulation vs 7 successes on the real robot** (small sample; the authors label this preliminary).

## Limitations (Stated by the Authors)

A persistent **positive bias** (policies fare better in simulation) · occasional **hallucinations** (insufficient training data coverage) · only **monocular vision** policies are supported (advanced systems mostly use stereo vision + force feedback) · limited range of tasks and platforms. Directions for extension: multi-view imaging and proprioceptive feedback.

## Related

- Entities: [[NVIDIA]] · [[Johns Hopkins University]] · [[Axel Krieger]] · [[dVRK (da Vinci Research Kit)]] · [[SRT-H]] · [[V-JEPA 2]] · [[Cosmos-Predict2.5]]
- Concepts: [[Surgical World Models]] · [[World Model]] · [[Policy Evaluation]] · [[Autoregressive Video Generation]] (chunked rollout with K=12) · [[Vision-Language-Action (VLA)]] · [[Sim-to-Real Transfer]] · [[Deformable Object Dynamics]] · [[Relative Action Formulation]]
- ⚠️ Comparison on the data side: this work does **not** use [[Open-H-Embodiment]], but rather its own tabletop suture pad (3,036 episodes) and porcine cholecystectomy (16,506 episodes) datasets, unlike the released model of [[Cosmos-H-Surgical]] from the same line of work
- [[Cholecystectomy]]

## Related sources

- [[Cosmos-H-Surgical]] — sister work in the same line: world model as **data engine** (→IDM→VLA flywheel); the present work uses it as an **evaluator**. Together they constitute the two uses of NVIDIA's surgical world model roadmap
- [[Cosmos-H-Dreams]] — real-time follow-up work; the "necessity of failure data" from the present work is restated as a design principle in that post
- [[World Simulation with Video Foundation Models for Physical AI]] — the Cosmos-Predict2.5 technical report, the next generation of this work's base model
- [[Surgical Robot Transformer (SRT)]] — source of the relative action formulation
- [[Notes - Predictive Latent World Models]] · [[Background Roadmap - PLWM Getting-Started Roadmap]] — positioning within the main PLWM line
- [[WorldEval]] — also evaluates robot policies with a learned world model; the present work uses it for comparison and to distinguish its own **policy-agnostic** positioning. Key difference: WorldEval's Policy2Vec needs access to the policy's latent embedding before the action decoder, so it **cannot evaluate black-box policies**; the present work operates at the action interface level (relative Cartesian) and can therefore evaluate any policy. The judging side also forms a contrast: Gemini-2.0 prompting (zero training) vs. this work's V-JEPA 2 + lightweight probe (requires annotation but can be calibrated). ⚠️ The limitations of both point to the same class of systematic risk: learned evaluators are least reliable in the regime where "the policy performs poorly" (positive bias in this work, intensified generation artifacts in WorldEval)

> For details, see the original: Surgery Robotics/Notes/Notes_Cosmos-Surg-dVRK.md
