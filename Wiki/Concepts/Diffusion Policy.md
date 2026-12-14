---
type: concept
aliases:
  - Diffusion Policy
  - Visuomotor Policy
  - Multimodal Action Distribution
domains:
  - Surgery Robotics
  - Robotics
  - Interview Prep
tags: []
updated: 2026-08-03
sources: 25
---

**Diffusion Policy** is a behavior cloning method that models robot action generation as a conditional denoising diffusion process (DDPM), proposed by Chi et al. (RSS 2023 / ICRA 2024 Best Paper). Conditioned on observations, it starts from Gaussian noise and obtains an action sequence through K steps of iterative denoising, thereby accurately modeling multimodal action distributions.

## Why It Matters

Classical behavior cloning (BC) faces three major pain points: (1) multimodal action distributions are hard to model with MSE or a unimodal Gaussian; (2) the outputs are high-dimensional, temporally correlated continuous actions; (3) training is sensitive to hyperparameters and prone to collapse. Diffusion Policy solves all three at once: diffusion models naturally model multimodal distributions, autoregressive output of action chunks captures temporal correlation, and the training objective (denoising score matching) is stable compared with GAN/NF. It is the conceptual prototype for action head design in modern [[Vision-Language-Action Model (VLA)]] systems; [[π₀ (pi-0)]], [[GR00T N1]] and others all use a variant of it ([[Flow Matching]]) as their action head.


## Prerequisites

- [[Behavior Cloning]] → [[Covariate Shift]] → [[Action Chunking]] → [[Denoising Diffusion Probabilistic Models (DDPM)]] → (this concept)

Two threads converge here: the **robotics side** explains why it is needed (BC's multimodal collapse + compounding error), and the **generative modeling side** provides the tool (the DDPM denoising objective). Without the former you will not know what problem it is solving; without the latter you will not understand how it does it.

## Variants / Lineage

- **DDPM-based Diffusion Policy**: the original version, built on a UNet or Transformer denoising network, conditioned on input image features.
- **Consistency Policy**: single-step distillation to accelerate inference, alleviating the real-time control latency of multi-step sampling.
- **[[Flow Matching]] action head**: a continuous normalizing flow replaces the discrete diffusion steps for faster inference; [[π₀ (pi-0)]] adopts this approach.
- **[[ACT (Action Chunking with Transformers)]]**: a non-diffusion route that also does action chunking; it and Diffusion Policy serve as baselines for each other.
- **3D Diffusion Policy**: takes 3D point clouds as conditioning input to improve spatial perception accuracy.

## vs.

- **vs. [[ACT (Action Chunking with Transformers)]]**: ACT models the action distribution with a CVAE and has fast inference with a single forward pass; Diffusion Policy is slower due to multi-step sampling but represents distributions more flexibly; both do action chunking.
- **vs. [[Imitation Learning]] (pure BC)**: traditional BC uses L2/MSE, which blurs the output when facing multimodality; Diffusion Policy can accurately capture multiple modes, reducing the compounding error caused by [[Covariate Shift]].
- **vs. [[Flow Matching]]**: Flow Matching can be viewed as a deterministic/straightened version of Diffusion Policy, with faster convergence and fewer inference steps (as few as 10 or less).

## Related

- [[Flow Matching]]
- [[ACT (Action Chunking with Transformers)]]
- [[Imitation Learning]]
- [[Action Chunking]]
- [[Vision-Language-Action Model (VLA)]]
- [[π₀ (pi-0)]]
- [[GR00T N1]]
- [[Covariate Shift]]
- [[Robot Manipulation]]
- [[Tony Zhao]]
- [[Sergey Levine]]
- [[Pick and Place]]
- [[DROID]]
- [[Finite Scalar Quantization (FSQ)]]
- [[Kalman Filter]]
- [[Real-Time Chunking (RTC)]]

## Origin and Impact

- **Proposed by**: Chi et al. ([[Columbia University]] / [[Toyota Research Institute]] / MIT), RSS 2023 + extended IJRR version.
- **Architecture**: two kinds of denoising network, CNN-based (low latency) and Transformer-based (high capacity).
- **Results**: average success rate across 12 RoboMimic / Push-T tasks **+46.9%** vs. the strongest BC baseline.
- **Impact**: surgical IL work such as [[Cosmos-H-Surgical]] inherits its action head (⚠️ [[SRT-H]] was originally listed here; corrected on 2026-11-08 against the original paper: the low level of SRT-H is a Transformer with L1 regression, not a diffusion model); [[π₀ (pi-0)]] uses [[Flow Matching]] as a faster alternative.
- For details of the paper itself, see the source card [[Diffusion Policy - Visuomotor Policy via Action Diffusion]].

## Appears in

- [[AI for Robotics 7 Companies Research]]
- [[Background Roadmap - PLWM Getting-Started Roadmap]]
- [[DDPM - Denoising Diffusion Probabilistic Models]]
- [[DreamGen - Video World Models for Robot Learning]] (one of the visuomotor heads compatible with dream data)
- [[Diffusion Policy - Visuomotor Policy via Action Diffusion]]
- [[Flow Matching for Generative Modeling]]
- [[GAIL - Generative Adversarial Imitation Learning]]
- [[Topic-by-Topic Survey Suite]]
- [[Comprehensive Survey of World Models for Embodied AI]]
- [[Comprehensive Survey on a Unified Understanding of Robot Manipulation]]
- [[Surgical Robot Transformer (SRT)]] — comparison architecture on the dVRK: under hybrid-relative, overall knot tying 4/20 vs ACT 18/20 (hyperparameters not matched)

## Next

- [[Flow Matching]] -- the direct successor: it swaps the multi-step SDE for a few-step ODE, pushing control frequency from ~5 Hz to 50 Hz; [[π₀ (pi-0)]] takes exactly this route.
- [[Vision-Language-Action Model (VLA)]] -- the form Diffusion Policy takes after being absorbed as an action head into a large model backbone; [[GR00T N1]] / [[π₀ (pi-0)]] both have this structure.
- [[ACT (Action Chunking with Transformers)]] -- the baseline that must be read side by side: a CVAE single forward pass vs. multi-step diffusion sampling is a direct trade-off of "inference latency vs. distributional expressiveness".
