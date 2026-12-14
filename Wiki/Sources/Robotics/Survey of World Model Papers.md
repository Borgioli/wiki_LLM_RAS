---
type: source
domains: [Robotics]
source_path: "[[Robotics/Papers/World Model/_SURVEY]]"
authors: 
venue: 
date: 
tags: [survey, world-model, JEPA, VLA, benchmark]
updated: 2026-10-16
---

## TL;DR

An in-vault, self-built survey of 26 papers, covering all the PDFs under `Robotics/Papers/World Model/`. The main thesis: world model research is shifting **from a "video generation quality race" toward "functional utility, executability, and theoretical foundations"**. The survey splits the 26 papers into five branches — (a) [[JEPA (Joint Embedding Predictive Architecture)]] latent predictive representations, (b) [[Dreamer]] RL in imagination, (c) video world models as the action backbone for robots, (d) world models for VLA post-training/RL, (e) benchmarks and theory — and argues that these five branches share the same technology stack (large-scale video pretraining + post-training on small-scale robot data, diffusion/flow matching backbones, [[Latent Action Model|latent actions]] as a cross-embodiment proxy, MoT with separate experts) and also share the same set of ailments (representation collapse, the executability gap, closed-loop hallucination, latency, miscalibrated evaluation).

## Key contributions / claims

- **Theoretical grounding of the JEPA branch**: I-JEPA (predicts target blocks in abstract space, ViT-H/14 needs only 16×A100×72h) → V-JEPA (2 million videos, K400 81.9%) → [[V-JEPA 2]] (1 million hours + 1 billion parameters, action-conditioned post-training on 62 hours of Droid data, zero-shot deployment on a [[Franka Panda]] with a single RGB camera) → V-JEPA 2.1 (dense prediction loss + deep self-supervision, real-robot grasping +20% over V-JEPA 2 AC). **LeJEPA** proves that an isotropic Gaussian is the optimal embedding distribution; using SIGReg (random projections + characteristic function matching, linear complexity), it cuts the hyperparameters from several down to **1** and removes stop-gradient / teacher-student / EMA, with ~50 lines of core code. **LeWorldModel** pushes this to end-to-end pixel input: 15M parameters, trainable on a single GPU in a few hours, with planning **48×** faster than DINO-WM.
- **The Dreamer line scales up to video**: DreamerV3 used fixed hyperparameters to beat specially tuned baselines on 150+ tasks and was the first to mine Minecraft diamonds from scratch; Dreamer 4 switches to shortcut forcing (shortcut diffusion + diffusion forcing) + an efficient Transformer, becoming the **first agent to mine diamonds from purely offline data** (100× less data than OpenAI VPT).
- **The video diffusion backbone becomes the policy itself**: [[Cosmos-Policy]] encodes actions, future images, and future values all as latent frames and models them jointly in the same video diffusion process, reaching SOTA with LIBERO 98.5% / RoboCasa 67.1%, plus another +12.5 pt with best-of-N planning; VPP, conversely, takes only the **internal representations** of Stable Video Diffusion rather than its output frames, for +41.5% on Calvin ABC-D; DreamZero (Wan 14B) proposes the [[World Action Model (WAM)]], which generates video and actions simultaneously, and achieves 38× inference speedup and 7 Hz closed-loop control through engineering optimization.
- **Whether "test-time imagination is necessary" is still disputed**: Fast-WAM's ablations show that **keeping video co-training at training time while skipping video generation at inference** remains competitive, whereas removing video co-training causes a significant drop in scores — this repositions video prediction as a "training-time representation shaper", with 190 ms latency (4× faster than existing WAMs). However, DreamZero / Cosmos-Policy still argue for keeping imagination to support best-of-N and model-based planning.
- **Using a world model as an RL simulator requires curing [[Hallucination|hallucination]] first**: WoVR uses a rollout-stable video WM + Keyframe-Initialized Rollouts (initializing imagined trajectories near key states to compress the effective prediction depth) + PACE policy-model co-evolution, raising LIBERO from 39.95% → 69.2% and real-robot performance from 61.7% → 91.7%. FLARE takes a lightweight route: it merely adds a few future tokens, cosine-aligned to a frozen VLM's embeddings of future observations, doing implicit world modeling without pixel reconstruction, with up to +26% on benchmarks and 95% with 100 GR1 trajectories.
- **The executability gap**: EVA repurposes an [[Inverse Dynamics Model (IDM)]] trained on real-robot data into a reward model (penalizing out-of-bounds commands and excessive velocity/acceleration/jerk), then uses RL post-training to align the video model, significantly reducing kinematic artifacts in rollouts.
- **Evaluation and theory**: WorldArena uses EWMScore to evaluate 14 world models in a unified way, clearly revealing that **high visual quality ≠ strong downstream task performance**; WorldTest/AutumnBench (43 interactive grid environments + 129 tasks) scores behavior in two stages, "reward-free interaction + derived challenges", and 517 humans significantly outperformed three frontier models; DeepMind's *General Agents Contain World Models* proves that any general goal-conditioned policy satisfying a regret bound **necessarily** contains an extractable, accurate transition model — the model-free school cannot get around world models.
- **DriveVLA-W0 makes the "supervision deficit" clear**: VLA capacity is wasted on sparse action labels; using world modeling as a dense self-supervised auxiliary objective not only raises scores but also **amplifies the data scaling law** (the more data, the faster the improvement); a lightweight MoE action expert brings latency down to 63.1% of the baseline.

## Involves

- Entities: [[Danijar Hafner]] · [[Google DeepMind]] · [[NVIDIA]] · [[Meta AI]] · [[Tsinghua University]] · [[Peking University]] · [[V-JEPA 2]] · [[Dreamer]] · [[Cosmos-Policy]] · [[GR00T N1]] · [[LIBERO]] · [[Franka Panda]]
- Concepts: [[World Model]] · [[World Action Model (WAM)]] · [[JEPA (Joint Embedding Predictive Architecture)]] · [[Recurrent State Space Model (RSSM)]] · [[Latent Action Model]] · [[Inverse Dynamics Model (IDM)]] · [[Flow Matching]] · [[Diffusion Transformer (DiT)]] · [[Mixture-of-Transformers (MoT)]] · [[Latent Video Diffusion]] · [[Cross-Embodiment Generalization]] · [[Self-Forcing Distillation]] · [[Vision-Language-Action Model (VLA)]] · [[Hallucination]] · [[GRPO]]
- [[DINO-WM]]
- [[Executability Gap]]
- [[LeJEPA]]
- [[Self-Supervised Learning]]
- [[WorldArena]]

## Related sources

- [[LeWorldModel (LeWM)]] — a single-paper deep-reading card on an end-to-end small latent world model (two loss terms / 15M parameters / single GPU / CEM+MPC planning)
- [[H-JEPA (Hierarchical JEPA)]] — pushes the previous entry toward **depth**: a hierarchical latent world model where each level has its own latent space and the top level's prediction serves as the subgoal for the level below. It is strong evidence for this card's main thesis of a "shift from a video generation quality race toward functional utility and theoretical foundations": ⭐ its Appendix L gives the impossibility result that **no regularizer looking only at marginal distributions can stop slow-feature collapse**, and it takes the offline metric (Fréchet fidelity) to two environments with observable outcomes for calibration
- [[HWM (Hierarchical Planning with Latent World Models)]] — the **predecessor** of the previous entry, and also the most direct data point for this card's main thesis ("a shift from a video generation quality race toward functional utility, executability, and theoretical foundations"): ==it generates no pixels at all, yet on a **real robot** it solves non-greedy pick-&-place, where a single-level planner scores 0%==, and along the way it offers a transferable methodology — hand-supplying intermediate subgoals as an oracle to separate "the representation is inadequate" from "the planning is inadequate" (a single level given hand-crafted subgoals immediately reaches 80%)
- [[PLDM (Planning with a Latent Dynamics Model)]] — the **starting point** of this line, and also the most direct body of evidence for this card's main thesis: ==it systematically compares "model-based planning vs model-free RL" on **reward-free offline** data, and provides controlled-variable evidence that "reconstruction-style objectives fail outright in this setting"== (same architecture with only the objective swapped, 97.4% → 26.2%; TD-MPC2 collapses to 0.0% once rewards are removed)
- [[RoboJEPA (Scaling Robotic Latent World Models)]] — pushes the previous entry toward **scale**: frozen [[V-JEPA 2|V-JEPA 2.1]] + an 8B predictor + 12 embodiments, ==the first extrapolatable scaling law for robot world models in this vault==. It also directly serves the "theoretical foundations" side of this card's main thesis: it distinguishes a "scaling trend" from a "scaling law" and gives a compute ladder for capability emergence
- [[World Action Models - A Survey]] · [[WAM Evolution — A Walkthrough of 109 WAMs]] — dedicated surveys of the WAM branch
- [[Comprehensive Survey of World Models for Embodied AI]] — the taxonomy perspective of a large external survey
- [[DreamerV3 - Mastering Diverse Domains through World Models]] · [[World Models (Ha & Schmidhuber)]] · [[PlaNet - Learning Latent Dynamics for Planning from Pixels]] — single-paper cards for branch (b)
- [[Geometric Action Model (GAM)]] — a paper in this directory that already has its own card
- [[WorldEval]] · [[World Simulation with Video Foundation Models for Physical AI]] — the evaluation and video foundation model side
- [[CS25 L02 - JEPA and World Models]] — course lecture on branch (a)
- [[VPP2]] — this survey already includes VPP v1; VPP2 is its sequel, and the load-bearing change lies in the **shape of the pretraining objective** (complete events + detailed captions) rather than the architecture

> For details, see the original: `source_path`.
