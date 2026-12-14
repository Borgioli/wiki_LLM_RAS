---
type: concept
aliases:
  - Flow Matching
  - Diffusion / Flow Matching
domains:
  - Robotics
tags:
  - generative-model
  - ode
  - control
  - diffusion
updated: 2026-11-02
sources: 35
---

**Flow Matching** is a training objective for generative models based on a **continuous ODE (ordinary differential equation)**: learn a vector field `v_θ(x, t)` such that, starting from noise `x_0 ~ p_0` and integrating along the ODE `dx/dt = v_θ(x, t)`, one arrives at the target data distribution `p_1`. Compared with diffusion methods such as DDPM, Flow Matching defines a more direct "conditional flow" (Conditional Flow Matching, CFM) and achieves high-quality generation in **fewer sampling steps**.

Core idea: choose a simple interpolation path from `x_0` (noise) to `x_1` (data) (e.g., a straight line: `x_t = (1-t)x_0 + tx_1`) and regress the vector field with MSE on each path; in expectation this is equivalent to learning the marginal flow.

## Why It Matters

- **High-frequency robot control**: [[π₀ (pi-0)]] (Physical Intelligence) uses Flow Matching for action generation, reaching a control frequency of **50 Hz**, far higher than DDPM (which typically needs 20–100 steps, about 5–10 Hz).
- **Surgical video generation**: [[Cosmos-H-Surgical]] uses flow matching in latent space ([[Latent Video Diffusion]]) to generate future surgical frames; the small number of sampling steps suits real-time applications.
- **Unified framework**: Flow Matching can be viewed as a generalization of DDPM: DDPM uses specific SDE paths, whereas Flow Matching allows arbitrary ODE paths and uses CFM so that training does not require simulating full trajectories (simulation-free).


## Prerequisites

- [[Denoising Diffusion Probabilistic Models (DDPM)]] → [[Denoising Diffusion Implicit Models (DDIM)]] → [[Continuous Normalizing Flow (CNF)]] → (this concept)

None of the three steps in this lineage can be skipped: DDPM provides the denoising paradigm, DDIM provides the first evidence that "deterministic sampling can use few steps", and CNF provides the continuous-time language of ODEs. The contribution of Flow Matching is that CNF training **no longer requires simulating full trajectories** (simulation-free), and that statement only makes sense if one understands the original training cost of CNF.

## Variants / Lineage

- **Rectified Flow**: uses straight-line paths and minimizes transport cost, Liu et al. 2022; adopted by Stable Diffusion 3 / FLUX.
- **Conditional Flow Matching (CFM)**: Lipman et al. 2022 ([[Meta AI]]); MSE regression on conditional paths avoids simulating full [[Continuous Normalizing Flow (CNF)|CNF]] trajectories, giving stable training (simulation-free).
- **Optimal Transport CFM (OT-CFM)**: uses an optimal transport coupling to select (x_0, x_1) pairs, further shortening paths and reducing the number of steps.
- **Stochastic Interpolants**: a variant by Albergo et al. that allows stochastic intermediate paths.

## vs.

- Versus **DDPM (diffusion models)**: DDPM uses an SDE (stochastic path) and typically needs 20–1000 sampling steps; Flow Matching uses an ODE (deterministic path), usually needs only 5–20 steps, and is faster. The two are equivalent in the limit (the unified framework of Karras et al.).
- Versus **[[Diffusion Policy]]**: Diffusion Policy is an action generation policy based on DDPM/DDIM; Flow Matching is a faster alternative training objective that can be applied directly to the same class of tasks, and [[π₀ (pi-0)]] chose Flow Matching precisely for high-frequency control.
- Versus **Normalizing Flows**: traditional NFs require invertible networks (which limits architectural freedom); Flow Matching parameterizes the vector field with an arbitrary network and needs no inverse operation.

## Related

- [[Diffusion Policy]] — diffusion policy; Flow Matching is its faster alternative training objective
- [[π₀ (pi-0)]] — the representative system using Flow Matching to achieve 50 Hz robot control
- [[Cosmos-H-Surgical]] — application of Flow Matching in surgical video generation
- [[Latent Video Diffusion]] — Flow Matching is commonly used for latent video generation
- [[Robot Manipulation]] — application scenario
- [[DreamDojo]]
- [[Dual-System Architecture (System 1 - System 2)]]
- [[Finite Scalar Quantization (FSQ)]]
- [[Real-Time Chunking (RTC)]]

## Appears in

- [[Background Roadmap - PLWM Getting-Started Roadmap]] (required reading for the Diffusion layer; prerequisite for the π₀ action head)
- [[Qwen-RobotManip (paper)]] (flow-matching objective of the DiT action expert) · [[Qwen-RobotWorld (paper)]] (flow-matching objective for video generation)
- [[LaST-HD - Latent Physical Reasoning from Human Data]] (flow-matching action generation in the action expert)
- [[Cosmos-H-Surgical]]
- [[DDPM - Denoising Diffusion Probabilistic Models]]
- [[Flow Matching for Generative Modeling]]
- [[π0 - A Vision-Language-Action Flow Model for General Robot Control]] (CFM + OT linear path of the action expert) · [[GR00T N1 - An Open Foundation Model for Generalist Humanoid Robots]] (System-1 DiT uses flow matching, K=4 steps)
- [[VLA Model Survey - An Action Tokenization Perspective]]
- [[SurgCast]] — the teacher is trained with the backbone's native rectified-flow objective ($z_\sigma=(1-\sigma)z+\sigma\epsilon$)
- [[VPP2]] — Stage 1 / Stage 2 both use a flow matching objective; $x_s=(1-s)\epsilon+s x_1$, where $s$ = 0 is noise and $s$ = 1 is data
- [[Instant-Fold - In-Context Imitation Learning for Deformable Object Manipulation]] — the bimanual action decoder is based on 3D FlowMatch Actor: position uses rectified flow ($z_t=(1-t)x+t\epsilon$), gripper open/close uses BCE, 10 denoising steps; plus an auxiliary keypose branch
- [[Rollback - Experience Backtracking in World Models|Rollback]] —— flow-matching policy update with advantage conditioning + classifier-free guidance (RECAP-style)
- [[La-JEPA - Compact Robot Policies with Latent World Modeling|La-JEPA]] —— joint flow matching over features and action chunks
- [[AW-0 - Agentic World Action Models|AW-0]] (Berkeley + NVIDIA 2026-10: joint denoising with a three-expert MoT for code / video / action; RoboTwin clean 80.8 %, real robot 71.1 vs 46.0)

## Next

- [[π₀ (pi-0)]] —— the most convincing deployment: a 50 Hz control frequency, direct proof that the number of sampling steps is a hard constraint on the robot side rather than a detail.
- [[Latent Video Diffusion]] —— another use of the same tool: generating future surgical frames in latent space ([[Cosmos-H-Surgical]]), where few-step sampling is likewise a prerequisite for real-time operation.
- [[Real-Time Chunking (RTC)]] —— the timing problem that remains after sampling has been accelerated: however fast inference is, the transition at chunk boundaries still needs to be designed separately.
