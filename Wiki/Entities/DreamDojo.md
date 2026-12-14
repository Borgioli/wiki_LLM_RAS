---
type: entity
category: system
aliases: [DreamDojo, DreamDojo-HV]
domains: [Robotics]
tags: [entity, world-model, video-generation, nvidia, egocentric]
updated: 2026-08-03
sources: 1
---
**DreamDojo** is a general-purpose robot **video world model** led by [[NVIDIA]]: built on Cosmos-Predict2.5 and trained on 44k hours of first-person human video (DreamDojo-HV), it treats a video generation model as an interactive "robot dojo" for teleoperation, policy evaluation, and model-based planning.

## Key Facts

- **Data**: 44k hours of [[Egocentric Video|egocentric human video]] (the self-built DreamDojo-HV corpus). It follows the "humans are the most scalable data source" route, sharing this lineage with EgoScale, DreamGen, and DexUMI.
- **Technique for getting around the scarcity of action labels**: it introduces **continuous latent actions** ([[Latent Action Model]]) as a unified proxy action across videos, learning physics and controllability simultaneously under self-supervision. No real-robot action annotations are needed to make the video model "action-conditioned".
- **Real-time performance is its most concrete number**: after [[Self-Forcing Distillation|Self-Forcing distillation]], it achieves **10.81 FPS autoregressive prediction** at 640×480 resolution and supports **>1 minute** of long context. Self-Forcing is precisely what keeps long-video drift in check.
- **Three classes of application**: real-time teleoperation, policy evaluation (used as an evaluator), and model-based planning.
- **Position in the NVIDIA stack**: it belongs to the "world models and video generation" branch (alongside DreamGen and Cosmos-Predict2.5 / Transfer2.5), supplying data and physical priors upward to VLAs such as [[GR00T N1]]. It shares the DiT + [[Flow Matching|flow matching]] backbone with GR00T N1, as well as the data pyramid of "web video / synthetic / real robot".
- **Two risks named by the survey**: ① the physical consistency of pseudo-action labels (latent action / [[Inverse Dynamics Model (IDM)|IDM]] back-inference) and generated video has **no strict guarantee**, so "hallucinated physics" may be injected into downstream policies (see [[Hallucination]], [[Executability Gap]]); ② like Cosmos and Dreamer 4, it is on the order of hundreds to thousands of GPU·hr, and its scaling claims are supported only by internal compute.
- **Capability boundaries**: it has demonstrated strong video generation ability, but remains limited on **counterfactual** queries such as "what if the robot does **not** do X". This is exactly the distance separating it from "a true simulator usable for safety verification and offline RL".

## Related

- [[NVIDIA]] · [[NVIDIA GEAR]] · [[GR00T N1]] · [[Cosmos-Policy]]
- [[World Model]] · [[World Action Model (WAM)]] · [[Autoregressive Video Generation]] · [[Latent Video Diffusion]]
- [[Latent Action Model]] · [[Inverse Dynamics Model (IDM)]] · [[Self-Forcing Distillation]] · [[Synthetic Data]]
- [[Egocentric Video]] · [[Executability Gap]] · [[Hallucination]]

## Appears in

- [[Survey of NVIDIA Papers]]
