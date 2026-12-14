---
type: concept
aliases:
  - World Model
  - World Models
  - Surgical World Models
  - Latent World Model
domains:
  - Surgery Robotics
  - Robotics
  - Projects
tags: []
updated: 2026-11-30
sources: 71
---

A **World Model** is an internal model that learns the forward dynamics of an environment: given the current state and action, it predicts the next state (or its latent representation). Its core value is that it lets an agent roll out the future "in imagination" without interacting with the real environment.

## Why It Matters

In surgical robotics, the World Model is a core enabling technology for safe autonomy: trial and error in real surgery is extremely costly (irreversible tissue damage), and a World Model allows a policy to plan and validate action sequences in an internal simulation. Its main application scenarios are:
- **Model Predictive Control (MPC)**: receding-horizon planning, evaluating candidate actions in imagination before executing each step.
- **Model-Based RL**: updating the policy on imagined trajectories, greatly improving data efficiency (the [[Dreamer]] family).
- **Data augmentation**: generating synthetic trajectories to expand scarce demonstration data.
- **Policy distillation**: compressing complex planning into a fast reactive policy.

## Prerequisites

[[Reinforcement Learning]] → [[Representation Learning]] → (World Model)

— First you need RL's "state / action / `s→s'`" framework and the motivation to "plan within imagined rollouts to improve data efficiency", then the ability to represent state in a compact latent space ([[Recurrent State Space Model (RSSM)]] is a typical implementation); only then can a World Model stand on solid ground.

## Variants / Lineage

- **[[Dreamer]] / DreamerV2 / DreamerV3**: MBRL frameworks built around the [[Recurrent State Space Model (RSSM)]], training an actor-critic within imagined rollouts.
- **[[SurgWM (Surgical Vision World Model)]]**: a visual World Model for surgical video that uses an [[Inverse Dynamics Model (IDM)]] to build a data flywheel from unlabeled video.
- **[[Cosmos-H-Surgical]]**: a video prediction model from NVIDIA's Cosmos series, adapted to surgical scenes.
- **[[RopeDreamer]]**: extends RSSM to kinematic priors for [[Deformable Linear Objects (DLO)]].
- **[[Latent Video Diffusion]]**: a variant that uses diffusion models as the visual dynamics predictor.
- **[[V-JEPA 2]]** (Meta): based on the JEPA paradigm, predicts in latent space rather than pixel space, and is more efficient.
- **[[Geometric Action Model (GAM)]]**: a "geometric world-action model" that jointly predicts future geometry + actions in the 3D geometric latent space of a [[Geometric Foundation Model (GFM)]]; single-step feed-forward and robust to camera perturbations.
- **[[Qwen-RobotWorld]]** ([[Qwen Team]]): a language-conditioned video world model that uses natural language as a unified action interface across four domains (manipulation / driving / navigation / H2R); can serve as a synthetic data engine / policy evaluator / action planning signal.

## vs.

- **vs. [[World Action Model (WAM)]]**: WAM is the subclass that ties "predicting the future" into "producing actions" — it counts as a WAM only when the predicted future is actually used to generate / score / train actions. A World Model that serves only as an RL environment or data engine is not a WAM; a pure video generation model must be given action coupling and a deployment mechanism by a wrapper before it is promoted to one.
- **vs. generative video models**: the [[Autonomous Robotic Surgery, Surgical Video and World Models (Review)|J Robot Surg 2026 review]] gives a testable criterion: it counts as a World Model only if **the conditioning variable corresponds to an executable action** (so that counterfactual rollouts can be used to compare candidate actions); models conditioned on text, reference frames or scene structure are merely generative video models ([[Endora]], [[SurgSora]]), usable only for data augmentation and rehearsal, not for action selection. [[SurgVeo (How Far Are Surgeons from Surgical World Models)|SurgVeo]] is evidence from the other side of this line: in surgery, Veo-3 scored 3.25–3.88 on visual appearance, while the three levels of instruments, tissue feedback and intent all fell below 2 by 8 s. **Photorealistic ≠ understanding dynamics.** Note, however, that SurgVeo provided no actions, so what it measured was the combination of "WM + surgical policy".
- **vs. [[Vision-Language-Action Model (VLA)]]**: a VLA is a reactive observation→action policy; a World Model models s→s' dynamics in the service of planning; the two are converging (model-based VLA / WAM).
- **vs. [[Sim-to-Real Transfer]]**: Sim-to-Real relies on an external physics engine (e.g., [[Isaac Sim]]); a World Model learns dynamics from data and can implicitly capture real physical details, but its range of generalization is limited by the training distribution.
- **vs. [[4D Gaussian Splatting]]**: 4DGS is an explicit geometric representation suited to accurate scene reconstruction; a World Model emphasizes forward prediction and is suited to online planning; 4DGS can serve as the observation space of a World Model.

## Related

- [[Violation of Expectation (VoE)]] — the evaluation side: tests whether a world model is surprised by physics-violating events, sidestepping the appearance bias of PSNR/FVD
- [[Dreamer]]
- [[World Action Model (WAM)]]
- [[Recurrent State Space Model (RSSM)]]
- [[Representation Learning]]
- [[SurgWM (Surgical Vision World Model)]]
- [[Cosmos-H-Surgical]]
- [[RopeDreamer]]
- [[V-JEPA 2]]
- [[Geometric Action Model (GAM)]]
- [[Geometric Foundation Model (GFM)]]
- [[Inverse Dynamics Model (IDM)]]
- [[Latent Video Diffusion]]
- [[4D Gaussian Splatting]]
- [[Sim-to-Real Transfer]]
- [[Vision-Language-Action Model (VLA)]]
- [[Imitation Learning]]
- [[Deformable Object Dynamics]]
- [[Levels of Autonomy (LASR)]]
- [[Full-Stack Robotics]]
- [[Predictive Processing]]
- [[Hallucination]]
- [[JEPA (Joint Embedding Predictive Architecture)]]
- [[Object-Centric Representation]]
- [[Representation Collapse]]
- [[CALVIN]]
- [[Cholecystectomy]]
- [[Cross-Entropy Method (CEM)]]
- [[DINO-WM]]
- [[DreamDojo]]
- [[Dual-System Architecture (System 1 - System 2)]]
- [[Executability Gap]]
- [[LeJEPA]]
- [[Pier Cristoforo Giulianotti]]
- [[Richard S. Sutton]]
- [[RoboTwin]]
- [[Self-Supervised Learning]]
- [[Temporal-Difference Learning]]
- [[Token Pruning]]
- [[Uncertainty Quantification]]
- [[Vision-Language Model (VLM)]]
- [[WorldArena]]
- [[Yann LeCun]]

## Appears in

- [[LeWorldModel (LeWM)]] — an extremely economical data point for "you can build a world model without generating pixels" (~15M parameters, a few hours on a single GPU, 0.98 s planning); it also contributes three evaluation yardsticks that depend on neither reconstruction nor annotation (probing / temporal straightening / [[Violation of Expectation (VoE)|VoE]])
- [[World Models (Ha & Schmidhuber)]] (origin of the name / V-M-C prototype)
- [[PlaNet - Learning Latent Dynamics for Planning from Pixels]] (RSSM + CEM planning in latent space)
- [[DreamerV3 - Mastering Diverse Domains through World Models]] (RSSM + imagination actor-critic, a single set of hyperparameters across domains)
- [[Genie - Generative Interactive Environments]] (video-only foundation world model, controllable frame by frame)
- [[DreamGen - Video World Models for Robot Learning]] (WM as a synthetic data engine)
- [[Qwen-RobotWorld (paper)]] (language-conditioned video world model)
- [[Background Roadmap - PLWM Getting-Started Roadmap]]
- [[Boardgame Robot Arm Plan]]
- [[Cosmos-H-Surgical]]
- [[Geometric Action Model (GAM)]]
- [[GAIL - Generative Adversarial Imitation Learning]]
- [[Notes - Predictive Latent World Models]]
- [[Surgical Vision World Model (SurgWM)]]
- [[Topic-by-Topic Survey Suite]]
- [[Towards Suturing World Models]]
- [[World Action Models - A Survey]]
- [[LaST-HD - Latent Physical Reasoning from Human Data]]
- [[Comprehensive Survey of World Models for Embodied AI]]
- [[Autonomous Robotic Surgery, Surgical Video and World Models (Review)]] — a narrative review aimed at surgeons: divides models into three classes (action-conditioned / generative video / coupled to a policy) and argues that the current value of WMs is as a **data engine** rather than a decision engine
- [[SurgVeo (How Far Are Surgeons from Surgical World Models)]] — expert scoring of zero-shot Veo-3 in surgery: right visuals, wrong causality (plausibility gap); also proposes SPP, a four-level evaluation framework
- [[H-JEPA (Hierarchical JEPA)]] — hierarchical world model: the predicted state at the top level **becomes the subgoal for the lower-level planner**, so planning proceeds top-down. It gives a measurable correlate of "when hierarchy is ineffective" (selective abstraction barely emerges in environments with entity frequency ratios of 1.2–1.6×), as well as a warning that applies to **all** reward-free predictive world models: once the scene varies from episode to episode, a pure prediction objective pushes the encoder toward encoding scene identity and dropping the agent.
- [[RoboJEPA (Scaling Robotic Latent World Models)]] — turns "how world model quality grows with compute" from an empirical trend into an **extrapolable law**, and gives a compute ladder for the emergence of capabilities (end-effector 3D control ~$10^{20}$ → moving while holding an object ~$3\times10^{20}$ → static scene geometry ~$10^{21}$ → object dynamics ~$10^{22}$). ⭐ The resulting practical advice: **first build a downstream evaluation that reflects the required capability, then estimate the minimum training compute needed**.
- [[HWM (Hierarchical Planning with Latent World Models)]] — ⭐ **splits the failure of flat world model planning into two regimes with different mechanisms**, and this split is itself worth recording: **non-greedy tasks** (the optimal trajectory must temporarily move away from the goal ⟹ the goal-matching cost is **non-monotonic** ⟹ local optimizers get trapped in greedy shortcuts, **which happens even when the horizon is not long**) and **long-horizon tasks** (error accumulation + exponential growth of the search space). The former had barely ever been named on its own, yet it happens to explain why a task like pick-&-place, which "doesn't look hard", leaves SOTA world model planners at 0%. It also gives a piece of mechanistic evidence: predicting 2 seconds ahead takes up to 16 autoregressive steps at the low level but only one step at the high level, ==**the low level is more accurate at ≤1 s, and the high level has lower error at ≥1.5 s**==.
- [[PLDM (Planning with a Latent Dynamics Model)]] — ⭐ a **systematic comparative study** rather than a model paper: 6 methods × 3 navigation environments × 6 generalization properties, producing a decision table for "which class of method to use under which data conditions". The two conclusions most useful to this page: ① ==**model-based planning is more robust than model-free to OOD environment geometry** — trained on only 5 maze layouts, it generalizes to held-out layouts, whereas all model-free methods degrade as layouts become more OOD==; ② ==**by learning dynamics rather than a policy, switching tasks only requires changing the cost** — for the avoidance task, only the sign of the planning objective is flipped, without retraining a single line of the encoder or dynamics==. ⚠️ Its weakness is equally worth recording: **when trajectories need to be "stitched" together, model-based planning is actually weaker** (see below).
- [[SurgCast]] — ⭐ surgical side: uses a **predicted instrument skeleton** as an explicit control interface between actions and video; Oracle ≈ Predicted ⟹ the gain comes from the interface rather than from structural accuracy
- [[VPP2]] — general side: argues that the leverage lies in "how well video prediction itself generalizes + whether that is preserved when actions are attached", not in the action architecture
- [[SuperMimic]] — a deterministic MLP dynamics surrogate (conditioned on sim context), frozen and then used for BPTT; one model amortizes 130,000 motions
- [[PhysCoRe - Physics-Corrected Residual World Models|PhysCoRe]] — a physics-based world model: with MPM as the backbone and explicit material inference, it argues that pure pixel / point-tracking world models are underdetermined for deformable objects
- [[Rollback - Experience Backtracking in World Models|Rollback]] — the world model as a counterfactual engine: branches from intermediate decision points and compares subtrees to obtain per-action advantages; real-robot data continually corrects the world model via LoRA
- [[UniAction - Unified Action Conditioning for World Models|UniAction]] — unified action conditioning: action = semantic ID + spatiotemporal coordinates, with the coordinates fed into the backbone's 3D RoPE; force / camera / hand / robot share one model
- [[La-JEPA - Compact Robot Policies with Latent World Modeling|La-JEPA]] — future feature prediction serves only as a training signal and the whole branch is discarded at inference, yet it still significantly affects policy quality
- [[Surg-UniWorld]] — surgical video generation with multimodal control; all controls are taken from GT video, making it closer to structure-guided re-rendering than to an action-conditioned world model
- [[AW-0 - Agentic World Action Models|AW-0]] (Berkeley + NVIDIA 2026-10: joint denoising with a three-expert code / video / action MoT; RoboTwin clean 80.8 %, real robot 71.1 vs 46.0)
- [[CLAW - Continuous Latent Action World Models|CLAW]] (UChicago + TTIC 2026-06: continuous 32-dimensional latent actions + a gradient-reversal adversarial pathway in place of a VQ bottleneck; Crafter planning 68.33 %, 26.67 % with the adversarial term removed)
- [[SurgWorld - Surgical Representations Beyond Observation via Latent Prediction|SurgWorld (BUPT)]] (a boundary case: self-described as world-model-inspired, its "action" is the displacement of a crop window and it only learns representations, so it does not meet the criterion for an action-conditioned forward model)
- [[SurgTransfer - Multi-Step Latent Action Modeling for Action Transfer|SurgTransfer]] (action transfer for surgical world models without action labels: multi-step LAM + SVD; transfer CD-FVD reduced by 58% / 69% relative to AdaWorld)
- [[SurgSigma - A Spectrum of Large-Scale Multimodal Data and Foundation Models for Surgical Intelligence|SurgΣ]] — positions Cosmos-H-Surgical as a text-conditioned data engine (this paper only describes it qualitatively)

## Next

- [[World Action Model (WAM)]] — upgrading a World Model that "can predict the future" into a policy in which "the prediction actually drives / scores / trains actions" is the most natural next step along this line (and is also where [[World Model]] and [[Vision-Language-Action Model (VLA)]] converge).
