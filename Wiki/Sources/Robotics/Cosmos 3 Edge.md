---
type: source
domains: [Robotics]
source_path: "(No raw note: this is a release post, and its key points are captured in this card)"
url: https://huggingface.co/blog/nvidia/cosmos3edge
authors: Pranjali Joshi, Saeed Babamohamadi (NVIDIA)
venue: Hugging Face Blog (NVIDIA release post)
date: 2026-07-20
tags: [world-model, world-action-model, edge, VLM, cosmos, nvidia, jetson]
updated: 2026-07-27
aliases: [Cosmos3-Edge, Cosmos 3 Edge]
---

## TL;DR

**A 4B-parameter open world model that runs on edge devices**. It is positioned as a single model serving as both a small VLM and a **[[World Action Model (WAM)|world-action model]]**: as a post-trained WAM it operates at **robot control resolution (640×360 observations)**, producing **32 actions** per inference pass on Jetson Thor and achieving **15 Hz real-time control**. It ranks first on VANTAGE-Bench visual analytics among models of the same size (4B), and claims SOTA in robot policy learning.

## Key Contributions / Claims

- **Dual transformer towers + shared representation** (the architectural point most worth remembering):
  - **Autoregressive tower**: processes visual and text tokens and is responsible for understanding and reasoning (causal attention for language).
  - **Diffusion tower**: processes visual, audio and **action** tokens and is responsible for prediction, generation and neural simulation (diffusion tokens attend to context more broadly).
  - The two towers have their own independent normalization layers and MLPs but **share multimodal attention layers**, which align language/video/audio/action. The model can therefore reason first and then generate, outputting either reasoning tokens or denoised video/action tokens depending on the task.
- **Unified action representation across embodiments**: ego pose for vehicles, camera motion for cameras, end-effector pose for robot arms, plus grasp state for hands/grippers. All are mapped into a **compact geometric vector** encoding three elements: **translation / rotation / manipulation state**. This establishes a direct link between control and the visual structure of the world, so the generated video is not merely a visual prediction but "how the world will change because of this action".
- **Policy mode**: predicts actions **together with their expected visual consequences**: "current state in, actions + visual consequences out". Actions can **flow in both directions** within the model: it can both predict the effects of actions and infer actions from effects (i.e., it has built-in inverse dynamics capability).
- Also released is **Cosmos 3 Edge Policy (DROID)**: a pick-and-place manipulation policy post-trained on the DROID dataset, with post-training scripts included.
- Deployment targets: RTX PRO / DGX / GeForce RTX / Jetson (including the newly released Jetson T2000 and T3000 modules).
- Accompanying release of **step-distilled Cosmos3-Super** (Image2Video-4Step / Text2Image-4Step): sampling is reduced from 50 steps to **4 steps** and classifier-free guidance is removed, giving **up to 25× speedup** with almost no loss in quality; as of 2026-07-23 it ranks first among open-weight models on the Artificial Analysis I2V leaderboard.

## Related

- Entities: [[NVIDIA]] · [[Jetson]] · [[DROID]] · [[Cosmos-Predict2.5]]
- Concepts: [[World Model]] · [[World Action Model (WAM)]] · [[Vision-Language-Action Model (VLA)]] · [[Inverse Dynamics Model (IDM)]] · [[Model Distillation]] · [[Cross-Embodiment Generalization]] · [[Action Tokenization]]
- [[DROID]]

## Related sources

- [[World Simulation with Video Foundation Models for Physical AI]]: technical report for the previous generation (Cosmos-Predict2.5)
- [[World Action Models - A Survey]] · [[WAM Evolution — A Walkthrough of 109 WAMs]]: this model falls squarely into the WAM category; its design of "bidirectional action flow + joint output of actions and visual consequences" can be compared directly within that survey's four-axis framework
- [[Cosmos-H-Dreams]]: also pushes world models toward real-time/edge, but takes the route of distillation + streaming inference
