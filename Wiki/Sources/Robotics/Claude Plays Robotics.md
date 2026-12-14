---
type: source
domains: [Robotics]
source_path: "https://www.anthropic.com/research/claude-plays-robotics"
authors: [Shmuel Berman, Michael Ilie, Jia Deng, Daniel Freeman]
venue: Anthropic Research (Frontier Red Team, Project Fetch)
date: 2026-07-09
tags: [robotics, embodied-AI, LLM-as-controller, locomotion, manipulation, VLA, evaluation]
updated: 2026-07-14
---

## TL;DR
An empirical report from the Anthropic Frontier Red Team: it uses frontier language models (the Claude series + GPT-5.4 / Gemini 3.1 / Kimi / Qwen / Grok) as robot controllers and evaluates them across classical control, quadruped/humanoid [[Locomotion]], [[Robot Manipulation]] and navigation systems. The core conclusion: **how strong or weak the same model is depends almost entirely on the control interface it is given** (setting torques directly vs. writing Python controllers vs. supervising pretrained policies vs. training its own policies): low-level direct control generally fails, whereas supervising pretrained policies / high-level abstractions yields meaningful performance. Newer models are improving, but **unevenly**: the gains come mainly from getting better at "iterative learning from failure", not from more accurate first attempts. The bottleneck is not visual perception, but **spatial reasoning, memory and long-horizon planning**.

## Key contributions / claims
- **Control interface > the model itself**: direct control (motor torques/forces) gives poor results; only giving the model a pretrained policy to supervise (policy control) unlocks real task capability. System design (which interfaces/tools are provided) matters as much as model capability, with a direct safety implication: a model's impact is amplified with the level of access.
- **Uneven generational progress**: sustained improvement on high-level interfaces; improvement in low-level direct control is unstable. Generational gains stem mainly from **stronger in-context iterative error correction**, not from better first attempts.
- **Locomotion**: newer models achieve "limited but meaningful whole-body control" on a quadruped ([[Unitree Go2]], 12-DoF); humanoids ([[Unitree G1]], 29-DoF) remain extremely hard. Any task requiring stable spatial memory / self-localization / long open-loop planning fails reliably.
- **Manipulation**: direct manipulation success rates are still very low (0–5.5% for the best models, [[LIBERO]] kitchen grasping), but reaching/contact/grasping are improving; after adding [[Vision-Language-Action Model (VLA)]] supervision (using MolmoAct), success rates rise substantially, and newer models better understand when to accept/veto the policy's suggestions.
- **Vision is not the main bottleneck**: adding depth maps/segmentation yields very little benefit; giving explicit orientation information (compass/cursor tools) is more useful than improving vision. Newer models can extract more spatial information from raw images than older models.
- **Limited returns from reasoning**: lengthening the thinking budget is of almost no benefit to most Claude models and occasionally harmful; only GPT-5.4 benefits significantly from extra test-time compute on locomotion tasks. See [[Test-Time Compute]].
- **Short-horizon in-context learning**: models can learn effectively from failures in the last few steps, but rarely build long-term strategies; context truncation experiments show that they "rely more on recent than on broadly accumulated understanding".
- **Real-hardware validation**: physical Go2 trials reproduce the simulation conclusions; typical failures are poor distance judgment, failing to recognize turning points, and getting spatially lost, even after successfully traversing the corridor.

## Involves
- Entities: [[Anthropic]] · [[Project Fetch]] · [[Unitree Go2]] · [[Unitree G1]] · [[Franka Panda]] · [[MuJoCo]] · [[MolmoAct]] · [[LIBERO]] · [[OpenAI]] · [[Google DeepMind]] · [[Qwen Team]] · [[Unitree]]
- Concepts: [[Locomotion]] · [[Robot Manipulation]] · [[Vision-Language-Action Model (VLA)]] · [[Embodied Intelligence]] · [[Robot Learning]] · [[Reinforcement Learning]] · [[Sim-to-Real Transfer]] · [[Test-Time Compute]] · [[Humanoid Robotics]] · [[In-Context Policy Adaptation]] · [[Tool Use]]
- [[Whole-Body Control (WBC)]]
- [[Claude (Anthropic)|Claude]]

## Related sources
- [[Survey of Real-World DRL Robotics Successes]]: a real-hardware deployment maturity perspective, which can be compared with the layering in which "the control interface determines maturity"
- [[VLA Model Survey - An Action Tokenization Perspective]]: this article uses a VLA (MolmoAct) as the high-level manipulation interface
- [[AI for Robotics 7 Companies Research]]: industry background for Anthropic's embodied/robotics perspective

> For details, see the original: `source_path` (an Anthropic Research blog post, not arXiv). This card only provides synthesis and cross-references.
