---
type: concept
aliases:
  - MPC
  - Model Predictive Control
  - Receding Horizon Control
domains: [Robotics]
tags:
  - concept
  - control
  - planning
updated: 2026-10-08
sources: 20
---

**Model Predictive Control (MPC)** is a receding-horizon optimal control framework based on a dynamics model: at each control step, it uses the system model to predict several steps into the future, solves a finite-horizon optimization problem, executes only the first action of the optimal sequence, and then re-optimizes at the next time step.

## Why It Matters

- **Closed-loop robustness**: Receding-horizon replanning allows MPC to handle model errors and external disturbances online, making it far more reliable than open-loop trajectory planning.
- **Constraint handling**: MPC natively supports encoding physical constraints such as joint limits, collision constraints, and torque limits in the optimization problem.
- **Integration with learning methods**: Replacing analytical dynamics equations with neural networks (such as [[Latent Dynamics]] models) yields Learning-based MPC, an important route for robotic [[Sim-to-Real Transfer]].
- **Surgical robotics**: Tissue deformation and instrument-tissue interaction are highly nonlinear, and MPC combined with data-driven models is a key control strategy for precise manipulation.


## Prerequisites

- [[Trajectory Optimization]] → [[Linear Quadratic Regulator (LQR)]] → (this concept)

MPC **does not pose a new optimization problem** — it simply solves trajectory optimization repeatedly, executes only the first step, and starts over. That is why trajectory optimization must be among the prerequisites. [[Linear Quadratic Regulator (LQR)]] provides the other half of the intuition: where the terminal cost comes from, and why truncating to a finite horizon does not destroy stability.

## Variants/Taxonomy

| Type | Description |
|------|------|
| Linear MPC (LMPC) | Uses a linearized model, solved as a QP, strong real-time performance |
| Nonlinear MPC (NMPC) | Nonlinear dynamics, solved as an NLP, more accurate |
| Learning-based MPC | Neural network dynamics model + MPC optimizer |
| Stochastic MPC | Handles random disturbances, maintains probabilistic constraints |
| Neural MPC / Dreamer-style | Performs MPC planning in [[Latent Dynamics]] space |

## vs. Adjacent Concepts

- **vs. [[Reinforcement Learning]]**: RL learns a policy end to end (no explicit dynamics model required), whereas MPC relies on a dynamics model for online optimization; Learning-based MPC is where the two merge.
- **vs. [[World Model]]**: A World Model provides the predictive model that MPC needs; MPC is one inference method for using a World Model for control.
- **vs. [[Latent Dynamics]]**: Latent Dynamics is one implementation form of the MPC dynamics model (predicting in latent space).

## Related

- [[Reinforcement Learning]] — a learning-based control paradigm complementary to MPC
- [[World Model]] — provides the predictive model for MPC
- [[Latent Dynamics]] — a latent-space implementation of the MPC dynamics model
- [[Sim-to-Real Transfer]] — an important application scenario for Learning-based MPC
- [[Robot Manipulation]] — one of the main application areas of MPC
- [[Dreamer]] — a representative algorithm for model-based planning in latent space
- [[Trajectory Optimization]] — MPC is its receding-horizon, online-replanning version
- [[JEPA (Joint Embedding Predictive Architecture)]]
- [[Object-Centric Representation]]
- [[Contact-Implicit Trajectory Optimization (CITO)]]
- [[Cross-Entropy Method (CEM)]]
- [[DINO-WM]]
- [[Dual-System Architecture (System 1 - System 2)]]
- [[Exploration vs Exploitation]]
- [[Real-Time Chunking (RTC)]]
- [[Residual Reinforcement Learning]]
- [[Value Function]]
- [[Whole-Body Control (WBC)]]

## Appears in

- [[G-DOOM - Learning Latent Graph Dynamics]]
- [[RopeDreamer]]
- [[H-JEPA (Hierarchical JEPA)]] — Hierarchical MPC: in closed loop, each level executes only a prefix before replanning ($K_{\ell+1}=1$, tracking only the first subgoal from the level above). ⚠️ Unlike [[LeWorldModel (LeWM)|LeWM]], **the action sequence at each level is optimized by gradient descent rather than [[Cross-Entropy Method (CEM)|CEM]]**, so its planner FLOPs include both forward and backward passes.
- [[HWM (Hierarchical Planning with Latent World Models)]] — ⭐ **The entry most worth recording on this page: hierarchical MPC has moved from "structured states + known dynamics" to "raw pixels + learned dynamics + zero-shot"**. Its Table 7 lays out this family of methods along four axes (zero-shot / representation / training / hierarchical interface), and ==HWM is the only entry that simultaneously satisfies "zero-shot", "pixels → latent", "trained with next-latent prediction only", and "hierarchical interface = latent subgoal matching"==; classical hierarchical MPC (CAVIN / LAT / Safe HMPC) is limited to low-dimensional states, hand-crafted features, or known dynamics, while Director / Puppeteer / THICK, although pixels → latent, are MB-RL + reward and not zero-shot. Both levels perform receding-horizon replanning.
- [[PLDM (Planning with a Latent Dynamics Model)]] — Uses **MPPI** to perform MPC in a learned latent space, with cost $C_{\text{goal}}+\beta C_{\text{unc}}$. Two pieces of practical information: ==replanning at every step by default makes it **about 4× slower** than model-free baselines, while increasing the replanning interval can bring its speed to par with model-free methods with only a small performance loss==; and ==switching tasks **does not require retraining** the encoder or dynamics, only changing the cost in Eq.(5)== (for the avoidance task, one simply flips the sign).
- [[HILP (Foundation Policies with Hilbert Representations)]] — A point of comparison showing that **long horizons are possible without MPC**: its "test-time midpoint planning" only takes an argmin over **precomputed representations** to find an equidistant midpoint as a subgoal (and can be applied recursively), ==requiring "no additional neural network queries"== — nearly free compared with planning that rolls out a model at every step, as MPPI/CEM do. ⚠️ The price, however, is that it is effective only on **spatial navigation** tasks: recursive refinement yields steady improvement on AntMaze, whereas **all four rows for Kitchen get worse** (the paper's planning ablation figure plots only AntMaze).

## Next

- [[Latent Dynamics]] — replacing analytical dynamics with a learned model gives learning-based MPC; this is where the control thread and the world model thread of this vault intersect.
- [[Value Function]] — the terminal cost of MPC is functionally a truncated value function; two communities use different names for the same thing.
- [[Whole-Body Control (WBC)]] — the real-time form on high-degree-of-freedom systems, where constraint hierarchy is key.
