---
type: concept
aliases:
  - Latent State Dynamics
  - Latent Transition Model
domains: [Robotics, LLM & Deep Learning]
tags:
  - concept
  - ml
  - world-model
updated: 2026-10-08
sources: 18
---

**Latent Dynamics** refers to modeling the forward evolution of a system's state in a low-dimensional latent space, rather than predicting directly in raw pixel space or physical state space. This is the core design idea of modern [[World Model]] and [[Recurrent State Space Model (RSSM)]] approaches.

## Why It Matters

- **Computational efficiency**: Planning and predicting in latent space rather than pixel space greatly reduces computational cost while still capturing the high-level semantics of the scene.
- **Generalization**: Latent representations often filter out task-irrelevant visual noise, making policies more robust to visual changes.
- **Integration with RL**: Model-Based RL methods such as [[Dreamer]] unroll imagined trajectories (imagined rollouts) entirely in latent space and then train the policy with RL, without needing frequent interaction with the real environment.
- **Surgical/medical applications**: Surgical world models such as [[SurgWM (Surgical Vision World Model)]] and [[RopeDreamer]] all use latent dynamics to model the future state of the surgical scene.


## Prerequisites

- [[World Model]] → [[Embedding]] → (this concept)

[[World Model]] comes first because this page is only its **internal mechanism** (how the state transitions), not a parallel concept. [[Embedding]] coming first explains the entire legitimacy of the word "latent": only when the geometry of the representation space is meaningful is transition prediction and planning within it not just computation on noise.

## Variants/Lineage

- **RSSM** (Recurrent State Space Model): [[Recurrent State Space Model (RSSM)]], the backbone of [[Dreamer]], combining a deterministic RNN with stochastic latent variables.
- **Latent Video Diffusion**: [[Latent Video Diffusion]], which uses a diffusion process to generate video frame sequences in latent space.
- **4D Gaussian Latent Dynamics**: The extension of [[4D Gaussian Splatting]] along the time dimension, implicitly encoding dynamic scenes.

## vs. Adjacent Concepts

- **vs. [[World Model]]**: World Model is the broader concept (a complete predictive representation of the environment); Latent Dynamics is its internal state-transition mechanism.
- **vs. [[Model Predictive Control (MPC)]]**: MPC needs a dynamics model for receding-horizon prediction. That dynamics model can take the form of latent dynamics or of physical equations; the relationship between the two is one of use and implementation.
- **vs. [[Recurrent State Space Model (RSSM)]]**: RSSM is one concrete implementation architecture of latent dynamics.

## Related

- [[World Model]] — The macro-level framework that Latent Dynamics serves
- [[Recurrent State Space Model (RSSM)]] — The most representative latent dynamics architecture
- [[Dreamer]] — MBRL algorithm based on RSSM latent dynamics
- [[Latent Video Diffusion]] — Latent dynamics method in video generation
- [[4D Gaussian Splatting]] — Implicit latent representation of dynamic scenes
- [[SurgWM (Surgical Vision World Model)]] — Latent dynamics world model for surgical scenes
- [[RopeDreamer]] — Latent dynamics planning for soft-body manipulation
- [[Reinforcement Learning]] — The context in which Latent Dynamics is applied in MBRL
- [[JEPA (Joint Embedding Predictive Architecture)]]
- [[Object-Centric Representation]]
- [[Representation Collapse]]
- [[Cross-Entropy Method (CEM)]]
- [[DINO-WM]]
- [[LeJEPA]]
- [[Self-Supervised Learning]]
- [[Yann LeCun]]
- [[Variational Autoencoder (VAE)]]

## Appears in

- [[World Models (Ha & Schmidhuber)]] (the prototype of V+M learning dynamics on latents)
- [[PlaNet - Learning Latent Dynamics for Planning from Pixels]] (planning in latent space without decoding pixels is the paper's title and selling point)
- [[DreamerV3 - Mastering Diverse Domains through World Models]] (RSSM latent dynamics + imagination rollout)
- [[G-DOOM - Learning Latent Graph Dynamics]]
- [[Notes - Predictive Latent World Models]]
- [[RopeDreamer]]
- [[H-JEPA (Hierarchical JEPA)]] — A stack of action-conditioned latent dynamics models, with the stride multiplying at each level and each rolling out in its own latent space; the lower level **lifts its own prediction into the upper-level space** before comparing it with the subgoal.
- [[RoboJEPA (Scaling Robotic Latent World Models)]] — Scales latent dynamics to 8B parameters / 12 embodiments, and shows that its rollout error (imagination error) decreases predictably with training compute.
- [[HWM (Hierarchical Planning with Latent World Models)]] — Latent dynamics models at two timescales **share a single latent space**, so the latent predicted at the high level can be used directly as the matching target for the low level — no translation mechanism, goal-conditioned controller, or skill library is needed. The maze branch is even more direct: ==the high level **reuses the frozen low-level encoder**, and the "shared latent" is implemented literally through weight sharing + freezing==.
- [[PLDM (Planning with a Latent Dynamics Model)]] — The "small-model end" data point on this page: the Two-Rooms configuration has **2,218,672** parameters in total (Impala Small Encoder + 2-layer GRU predictor), and Diverse PointMaze switches to pure convolutions. ==It uses the prediction variance of a **predictor ensemble** for uncertainty regularization $C_{\text{unc}}$, which the authors explicitly liken to the model-free practice of using expectile regression to stay in-distribution — **model-based methods also need their own conservatism mechanism**==.
- [[HILP (Foundation Policies with Hilbert Representations)]] — ⚠️ **A reference point from the opposite direction: it does not learn dynamics.** This is the bet opposed to the [[PLDM (Planning with a Latent Dynamics Model)|PLDM]] line of work — instead of learning a transition model or planning at test time, it learns a representation that **preserves temporal distance** + a policy that **moves along directions**, and adapts by picking a latent vector $z$. ==The strengths and weaknesses of the two are almost complementary: HILP is strong at **trajectory stitching** and on **random-policy data**, and weak at **transfer to unseen layouts**==.
- [[HIQL (Offline Goal-Conditioned RL with Latent States as Actions)]] — ⚠️ **Another "no dynamics learning" point of comparison**, and one that comes from the same group and the same foundation as [[HILP (Foundation Policies with Hilbert Representations)|HILP]] yet takes the opposite path: ==this paper relies on a **hierarchical policy**, while HILP relies on **a temporal-distance-preserving metric + movement along directions**==. Its subgoal representation is a "free by-product" — the value function is parameterized as $V(s,\phi(g))$, and ==an internal layer is used directly as the goal representation, **with no separate representation learning objective whatsoever**== (Prop 5.1 guarantees that in deterministic MDPs this representation is sufficient for action selection; ⚠️ but in practice $\phi([g,s])$ is needed for better results, which shows that the proposition gives **sufficiency of expressiveness** rather than **ease of optimization**).

## Next

- [[Recurrent State Space Model (RSSM)]] — The most influential concrete implementation, and also the backbone of [[Dreamer]].
- [[Model Predictive Control (MPC)]] — The most direct use of latent dynamics: replacing analytical dynamics with a learned model for receding-horizon planning, which is where the control line and the world model line meet.
- [[JEPA (Joint Embedding Predictive Architecture)]] — A more radical position: it drops even the reconstruction loss and computes prediction error only in latent space.
