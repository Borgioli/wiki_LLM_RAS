---
type: concept
aliases:
  - VLA
  - Vision-Language-Action (VLA)
  - Vision-Language-Action Model
domains:
  - Surgery Robotics
  - Robotics
  - Interview Prep
tags: []
updated: 2026-10-16
sources: 54
---

A **Vision-Language-Action Model (VLA)** is a class of end-to-end foundation policy model that unifies visual observations (image/video streams), language conditioning (task instructions/natural language descriptions), and robot action outputs in a single neural network, going directly from perception to control without manual decomposition into subtasks.

## Why It Matters

VLA is the core paradigm through which [[Embodied Intelligence]] moves toward general-purpose robot policies. Traditional methods rely on a three-stage perception → planning → control pipeline whose modules are siloed; VLAs leverage large-scale pretrained vision-language foundation models (such as ViT and LLM backbones) to generalize across tasks and scenes, and acquire broad manipulation priors by fine-tuning on large-scale robot datasets such as [[Open X-Embodiment]]. For surgical robotics, VLA is a key path toward generality in surgical manipulation.

## Prerequisites

[[Foundation Model]] → [[Imitation Learning]] → [[Action Tokenization]] → (VLA)

— VLA = a pretrained vision-language [[Foundation Model]] grounded to an action channel: first obtain the cross-task generalization prior of a foundation model, then use [[Imitation Learning]] to learn the action mapping from demonstrations, and finally rely on [[Action Tokenization]] to turn continuous actions into tokens that the backbone can output.

## Variants / Lineage

- **[[RT-2]]** (Google DeepMind, 2023): the earliest representative of using a VLM directly as a policy, tokenizing actions into text tokens for output.
- **[[OpenVLA]]**: an open-source VLA based on the LLaVA architecture, supporting community fine-tuning and reproduction.
- **[[GR00T N1]]** ([[NVIDIA]]): a dual-system architecture (slow-thinking VLM + fast diffusion action head), designed specifically for humanoid robots.
- **[[π₀ (pi-0)]]** ([[Physical Intelligence]]): the action head uses [[Flow Matching]] to address the problem of multimodal action distributions.
- **Skild Brain** ([[Skild AI]]): a hierarchical policy structure that decouples high-level semantic planning from low-level motion control.
- **Figure Helix** ([[Figure AI]]): an end-to-end VLA deployment solution for humanoid robots.
- **[[Qwen-RobotManip]]** ([[Qwen Team]]): champions "alignment before scale", a cross-embodiment VLA with [[Camera-Frame Action Representation|camera-frame delta pose]] + [[In-Context Policy Adaptation]], ranked first in the [[RoboChallenge]] generalist track.

## vs.

- **vs. [[Diffusion Policy]]**: Diffusion Policy is a standalone component focused on action generation, whereas a VLA is a complete end-to-end policy that includes perception and language understanding; modern VLAs (such as π₀) typically use Diffusion Policy or [[Flow Matching]] as the action head.
- **vs. [[ACT (Action Chunking with Transformers)]]**: ACT is also an end-to-end IL policy, but it has no language conditioning and is smaller in scale, making it better suited to single-task fine manipulation; VLA leans toward general-purpose multi-task use.
- **vs. [[Imitation Learning]]**: VLA is one implementation form of IL, but it emphasizes large-scale pretraining and multimodal inputs rather than purely fitting expert demonstrations.
- **vs. [[World Model]]**: a VLA is a reactive policy (observation → action), while a World Model models environment dynamics for planning; the two can be combined (model-based VLA, e.g., [[Geometric Action Model (GAM)]] jointly predicts the future + actions within a geometric backbone).
- **vs. geometry-aware VLA**: one class of VLAs treats a [[Geometric Foundation Model (GFM)]] as a static feature source (distillation/alignment, e.g., Spatial Forcing, ROCKET) to supplement 3D perception; [[Geometric Action Model (GAM)]] goes further and uses the GFM as the complete backbone, representing the extreme of this line of work.

## Related

- [[World Model]]
- [[World Action Model (WAM)]]
- [[Diffusion Policy]]
- [[Flow Matching]]
- [[Imitation Learning]]
- [[Action Chunking]]
- [[Action Tokenization]]
- [[Cross-Embodiment Generalization]]
- [[Transformer]]
- [[Open X-Embodiment]]
- [[RT-2]]
- [[OpenVLA]]
- [[GR00T N1]]
- [[π₀ (pi-0)]]
- [[Physical Intelligence]]
- [[NVIDIA]]
- [[Figure AI]]
- [[Skild AI]]
- [[Sergey Levine]]
- [[Embodied Intelligence]]
- [[Robot Manipulation]]
- [[Full-Stack Robotics]]
- [[JEPA (Joint Embedding Predictive Architecture)]]
- [[Mixture-of-Transformers (MoT)]]
- [[Object-Centric Representation]]
- [[Behavior Foundation Model (BFM)]]
- [[CALVIN]]
- [[Dual-System Architecture (System 1 - System 2)]]
- [[Egocentric Video]]
- [[Executability Gap]]
- [[Finite Scalar Quantization (FSQ)]]
- [[Human-Robot Collaboration (HRC)]]
- [[Kalman Filter]]
- [[Layer Skipping]]
- [[ManiSkill]]
- [[Position-Based Visual Servoing (PBVS)]]
- [[RL Post-Training (for VLA)]]
- [[Real-Time Chunking (RTC)]]
- [[Residual Reinforcement Learning]]
- [[RoboTwin]]
- [[SimplerEnv]]
- [[Token Pruning]]
- [[Uncertainty Quantification]]
- [[VIMA]]
- [[Vision-Language Model (VLM)]]

## Appears in

- [[Qwen-RobotManip (paper)]] · [[Qwen-RobotNav (paper)]] · [[Qwen-RobotWorld (paper)]] (Qwen-Robot Suite)
- [[AI for Robotics 7 Companies Research]]
- [[Background Roadmap - PLWM Getting-Started Roadmap]]
- [[Cosmos-H-Surgical]]
- [[DreamGen - Video World Models for Robot Learning]] (training visuomotor policies / VLAs on dream data)
- [[Geometric Action Model (GAM)]]
- [[LaST-HD - Latent Physical Reasoning from Human Data]] (reasoning-before-acting VLA + latent alignment with human hands)
- [[World Action Models - A Survey]] (defines the boundary of WAM relative to VLA)
- [[Topic-by-Topic Survey Suite]]
- [[VLA Model Survey - An Action Tokenization Perspective]]
- [[Claude Plays Robotics]] (uses [[MolmoAct]] as a high-level manipulation interface that an LLM can supervise)
- 5 papers on the VLA lineage: [[RT-1 - Robotics Transformer for Real-World Control at Scale]] (starting point) · [[RT-2 - Vision-Language-Action Models Transfer Web Knowledge to Robotic Control]] (named VLA) · [[OpenVLA - An Open-Source Vision-Language-Action Model]] (open-source turning point) · [[π0 - A Vision-Language-Action Flow Model for General Robot Control]] (flow-matching head) · [[GR00T N1 - An Open Foundation Model for Generalist Humanoid Robots]] (dual-system humanoid)
- [[VPP2]] — VLAs such as π₀ / π₀.₅ are its main baselines; ⭐ provides the most compelling table of generalization collapse: "VLAs score >94% on LIBERO-ID but ≤11% on LIBERO-Pro"
- [[Rollback - Experience Backtracking in World Models|Rollback]] — searches for improvements to π0.5 inside a video world model; after 8 h of real-robot training, it exceeds the human average in ball throwing and curling
- [[La-JEPA - Compact Robot Policies with Latent World Modeling|La-JEPA]] — a compact policy with no embodied pretraining, whose real-robot mean is on par with π0.5
- [[AW-0 - Agentic World Action Models|AW-0]] (Berkeley + NVIDIA 2026-10: joint denoising with a three-expert MoT for code / video / action; 80.8 % on RoboTwin clean, 71.1 vs 46.0 on real robots)

## Next

- [[World Action Model (WAM)]] — a VLA is a reactive policy `p(a|o,l)` that does not explicitly model "how the environment changes under its own intervention"; adding "imagine the future before acting" takes it into WAM.
