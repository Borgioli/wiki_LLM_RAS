---
type: concept
aliases:
  - Imitation Learning
  - Behavior Cloning
  - Behavioral Cloning
  - BC
  - Hierarchical Imitation Learning
domains:
  - Surgery Robotics
  - Robotics
  - Podcasts
tags: []
updated: 2026-11-02
sources: 49
---

**Imitation Learning (IL)** is a machine learning paradigm for learning policies from expert demonstrations. Its core idea is to have an agent imitate the behavior of humans or other experts rather than explore from scratch using reward signals. In surgical robotics, IL is currently the mainstream route to policy learning, because rewards are hard to define for surgical scenes and data collection requires surgeons to operate the system hands-on.

## Why It Matters

In surgical robotics, reinforcement learning faces sparse or hard-to-define rewards as well as the risks of real-robot exploration. IL sidesteps both problems: recording video/kinematic data of surgeons operating is enough to train a policy. IL is the core training paradigm of systems such as [[STAR (Smart Tissue Autonomous Robot)]] and [[SRT-H]]. However, the **[[Covariate Shift]]** problem inherent to IL (training distribution ≠ the distribution induced by the policy at test time) causes errors to accumulate and compound (compounding error), and is one of the main challenges today.


## Prerequisites

- [[Teleoperation]] → (this concept)

**This is the root of this cluster, and its prerequisites are very shallow** — it is enough to accept that "humans can demonstrate, and demonstrations can be recorded", and recording relies precisely on teleoperation. IL's low barrier to entry is itself its selling point: no reward function, no exploration, and no simulator required.

⚠️ But **read [[Covariate Shift]] immediately after this page**, or you will think IL is just supervised learning. It is not — the training distribution is determined by the expert, while the test distribution is determined by the learned policy. This closed loop is the source of all of IL's difficulties.

## Variants / Lineage

- **Behavior Cloning (BC)**: the simplest form of IL, which treats demonstrations directly as supervised learning data and minimizes the gap between predicted and expert actions. Fast, but suffers from severe covariate shift.
- **DAgger (Dataset Aggregation)**: dynamically queries expert labels on trajectories executed by the policy, mitigating covariate shift; requires online expert feedback, which is costly.
- **GAIL (Generative Adversarial Imitation Learning)**: uses a GAN framework to match the policy to the expert at the level of the [[Occupancy Measure]]; in theory it eliminates covariate shift entirely, but training is unstable.
- **[[ACT (Action Chunking with Transformers)]]**: action chunking reduces the accumulation of compounding error; proposed by [[Tony Zhao]] et al., it is currently a strong baseline for surgical/manipulation IL.
- **[[Diffusion Policy]]**: models action generation as a diffusion process, handling multimodal distributions better.
- **[[Vision-Language-Action Model (VLA)]]**: large-scale pretraining + IL fine-tuning, with cross-task generalization.
- **In-context imitation learning (ICIL)**: the task is not fixed by the training set but specified by **a single demonstration** given at test time, and the policy follows it without any parameter update (the imitation learning version of [[In-Context Learning]]). One line of work from Edward Johns's group (DINOBot → KAT → Instant Policy → [[Instant-Fold - In-Context Imitation Learning for Deformable Object Manipulation|Instant-Fold]]), the last of which applied it to deformable objects for the first time.

## vs.

- **vs. Reinforcement Learning**: IL needs no reward function and is data-efficient, but is limited by demonstration quality and cannot surpass the expert; RL can surpass the expert, but exploration is costly and reward design is hard.
- **vs. [[World Model]] (MBRL)**: pure IL is model-free, whereas MBRL improves data efficiency and enables planning by learning a dynamics model; the two can be combined (e.g., DreamerV3 + BC initialization).
- **vs. [[Sim-to-Real Transfer]]**: IL trains directly on real data, with no sim-to-real gap; but data collection is costly and hard to scale.

## Related

- [[Covariate Shift]]
- [[ACT (Action Chunking with Transformers)]]
- [[Diffusion Policy]]
- [[Vision-Language-Action Model (VLA)]]
- [[Action Chunking]]
- [[Occupancy Measure]]
- [[Apprenticeship Learning]]
- [[Privileged Learning]]
- [[Human Data]]
- [[STAR (Smart Tissue Autonomous Robot)]]
- [[SRT-H]]
- [[dVRK (da Vinci Research Kit)]]
- [[Tony Zhao]]
- [[Sergey Levine]]
- [[MimicGen]]
- [[Robot Manipulation]]
- [[Levels of Autonomy (LASR)]]
- [[Behavior Foundation Model (BFM)]]
- [[Cholecystectomy]]
- [[DexMimicGen]]
- [[EgoVerse]]
- [[Embodiment Gap]]
- [[Exploration vs Exploitation]]
- [[Human-Robot Collaboration (HRC)]]
- [[Pier Cristoforo Giulianotti]]
- [[Position-Based Visual Servoing (PBVS)]]
- [[RL Post-Training (for VLA)]]
- [[VIMA]]

- [[Demonstration Data Curation]] —— deletion / trimming / relabeling before demonstrations enter the training set

## Appears in

- [[ACT-ALOHA - Action Chunking with Transformers]]
- [[AI for Robotics 7 Companies Research]]
- [[Background Roadmap - PLWM Getting-Started Roadmap]]
- [[DAgger - Imitation Learning via Dataset Aggregation]]
- [[Diffusion Policy - Visuomotor Policy via Action Diffusion]]
- [[GAIL - Generative Adversarial Imitation Learning]]
- [[Lit Review - Autonomous Surgery Robotics]]
- [[Lit Review - Autonomous Surgery Robotics (Organized)]]
- [[Topic-by-Topic Survey Suite]]
- [[VLA Model Survey - An Action Tokenization Perspective]]
- [[WhynotTV 5 - Danfei Xu on Robot Learning and Human Data]]
- [[Comprehensive Survey on a Unified Understanding of Robot Manipulation]]
- [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]] —— ⭐ **pedals are the latent action most easily thrown away**: without the clutch channel, taking the MTM as the action fits spurious causality, while taking the PSM as the action makes "hand repositioning" disappear entirely
- [[Sensory Glove-Based Surgical Robot User Interface]] —— orientation clutching makes the master↔slave orientation mapping **piecewise**, so action labels must be defined on the PSM side
- [[Expanded CRCD]] —— shows that the clutch/camera pedals can be predicted from kinematics (F1 0.95–0.99) → in demonstration data lacking pedal channels, the contamination from "instrument stays still while the hand moves" segments may be inferred and removed
MiDAS - Multimodal Data Acquisition for RAMIS —— if EmHT can substitute for proprietary kinematics, data collection stations expand from "labs with a dVRK" to "any clinical da Vinci in service"
- [[POR (Policy-guided Offline RL)]] —— turns "imitation-style offline RL is too conservative" into an actionable fix: **keep the training stability of the imitation style while allowing logically sound OOD generalization**. ⚠️ The authors state their own limits clearly: the "pick any action that leads to the highest-value state" in the toy example is achievable only with **discrete states and actions + high action coverage**; ==in continuous spaces the same state is almost never observed twice, which leads to erroneous generalization== —— **this is exactly why the guide-policy (the "prophet") exists**, and Theorem 1 quantifies it as a trade-off, tuned by $\alpha$, between $l_1$ (generalization) and $l_2$ (suboptimality constant).
- [[RvS (Offline RL via Supervised Learning)]] —— turns "conditional imitation learning" into a unified framework named **RvS**, then systematically asks **which ingredients are necessary**. ⭐ The most valuable point for this page is **subtrajectory stitching**: ==Kitchen's mixed and all of AntMaze consist of suboptimal trajectories, and "stitching is usually regarded as a key advantage of **dynamic programming**, so it is surprising that RvS-G performs as well as TD3+BC / CQL"== —— the authors speculate that **the spatial information encoded in the goal helps generalization**, and leave a beautiful question: ==**"whether conditioning on goals can provide **spatial** compositionality, just as the Bellman backup provides **temporal** compositionality"**==.
- [[DT (Decision Transformer)]] —— ==recasts "maximizing return" as "imitating conditioned on a desired return"==: hindsight turns each suboptimal trajectory into **an optimal demonstration for the return it actually achieved**, so the training objective reduces to supervised learning and therefore **needs no** conservatism or behavior regularization.
- [[SurgiPose - Surgical Tool Kinematics from Monocular Video]] —— recovers kinematics from monocular surgical video to serve as action labels: trajectory ADE ≈ 1 cm (depth is systematically biased far), and policy success rate drops to 70–75 % of the ground-truth version. "Scaling surgical IL with web videos" is currently bottlenecked by depth and occlusion
- [[Instant-Fold - In-Context Imitation Learning for Deformable Object Manipulation]] —— **demonstration-conditioned** IL: 3–4 human demonstration keyframes serve as context, and the same garment folding method is executed without parameter updates; on held-out folding methods, C-SR@95 is 58.3% vs. 28.7% for language conditioning, with the gap lying in execution quality rather than task recognition
- [[Surgical Robot Transformer (SRT)]] — surgical domain: under approximate kinematics, relative action representations make BC feasible on the dVRK
- [[SRT-H (paper)]] — hierarchical language-conditioned imitation learning: high-level planning + low-level execution; ablations show the hierarchy is key

## Next

- [[Covariate Shift]] —— **the must-read next page**. The later [[Action Chunking]] / [[Diffusion Policy]] / DAgger are all different responses to it; without understanding it, these methods look like merely parallel tricks, and you cannot see that they are answering the same question.
- [[Behavior Cloning]] —— the most naive implementation, which exposes IL's two intrinsic difficulties (multimodality, distribution drift) most cleanly.
- [[Vision-Language-Action Model (VLA)]] —— the contemporary scaled-up form of IL: use massive cross-embodiment data to push deployment situations as far inside the "convex hull of demonstrations" as possible.
