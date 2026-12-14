---
type: concept
aliases:
  - DiT
  - Diffusion Transformer
domains:
  - Surgery Robotics
  - LLM & Deep Learning
tags: [diffusion, transformer, architecture, scaling-law, adaln-zero]
updated: 2026-10-16
sources: 17
---

An architecture that **replaces the U-Net denoising backbone of diffusion models with a pure [[Transformer]]** (Peebles & Xie, ICCV 2023). Patchify on the latent → $N$ DiT blocks → decode back to noise. It demonstrates that convolutional inductive bias is not a necessary condition for the success of diffusion, and thereby gains the Transformer's [[Scaling Laws|predictable scaling]].

## Why it matters
DiT is the key to decoupling the "**architecture layer**" from the "**objective layer**": the training objective is still [[Denoising Diffusion Probabilistic Models (DDPM)|DDPM]] (or [[Flow Matching]]), while the backbone is swapped for a scalable Transformer. This made large-scale generative world models possible: the video world model / [[Inverse Dynamics Model (IDM)|IDM]] of [[Cosmos-H-Surgical|Cosmos]] and Stable Diffusion 3 both use a DiT backbone. Gflops and FID show a strong negative correlation of −0.93, which gives a basis for deciding "where to spend compute".


## Prerequisites

- [[Transformer]] → [[Denoising Diffusion Probabilistic Models (DDPM)]] → (this concept)

Each of the two prerequisites occupies one layer, **and the whole point of this page is precisely that these two layers can be decoupled**: the training objective is still DDPM (or [[Flow Matching]]), and the backbone is swapped for a Transformer. Only once you understand that "the architecture layer and the objective layer are two separate things" will you see conditioning-injection methods such as adaLN-Zero as design choices on the backbone side, rather than as part of the diffusion algorithm.

## Variants / Lineage
- **adaLN-Zero**: the core conditioning injection: timestep/class are regressed into LayerNorm scale/shift + zero-initialized residual scaling, so that every block starts as the identity (inheriting the "default = identity" principle of [[ResNet - Deep Residual Learning|ResNet]]). It outperforms in-context / cross-attention.
- **patch size $p$** (DiT-XL/2 means $p{=}2$): the smaller it is, the more tokens and the higher the Gflops.
- Downstream: the MM-DiT of SD3, video DiTs (Cosmos / Sora style).

## vs.
- vs. U-Net diffusion (ADM): DiT drops the convolutional bias in favor of a Transformer, with more predictable scaling and lower Gflops on the latent.
- vs. [[Transformer]] (NLP): DiT uses a ViT-style Transformer as the diffusion denoiser, with conditioning injected via adaLN-Zero rather than pure attention.

## Related
- [[Denoising Diffusion Probabilistic Models (DDPM)]]
- [[Transformer]]
- [[Scaling Laws]]
- [[Latent Video Diffusion]]
- [[Cosmos-H-Surgical]]
- [[Dual-System Architecture (System 1 - System 2)]]

## Appears in

- [[Background Roadmap - PLWM Getting-Started Roadmap]] (required reading for the Diffusion layer; backbone of the Cosmos IDM)
- [[Qwen-RobotManip (paper)]] (DiT flow-matching action expert) · [[Qwen-RobotWorld (paper)]] (60-layer double-stream MMDiT)
- [[DDPM - Denoising Diffusion Probabilistic Models]]
- [[DiT - Scalable Diffusion Models with Transformers]]
- [[World Action Models - A Survey]] (mainstream choice on axis B, the WAM backbone: video DiT, such as Cosmos-Predict2 / Wan)
- [[GR00T N1 - An Open Foundation Model for Generalist Humanoid Robots]] (System-1 action module = DiT + adaLN injection of the denoising step)
- [[SurgCast]]: geometry residuals are injected before blocks 1/8/15/22/28 of the 28-block backbone; kinematics goes through **AdaLN** modulation (zero-initialized projection, output 2048 / 3×2048)
- [[VPP2]]: the action expert is a 0.9B DiT, attached alongside the 14B video DiT using [[Mixture-of-Transformers (MoT)|MoT]]
- [[UniAction - Unified Action Conditioning for World Models|UniAction]]: action tokens are concatenated into DiT self-attention, together with the cardinality calibration bias log(N_ref/N)
- [[La-JEPA - Compact Robot Policies with Latent World Modeling|La-JEPA]]: World DiT + Action DiT, with an attention mask that keeps actions from seeing future tokens
- [[Surg-UniWorld]]: control prompts are injected into 8 of the 30 DiT blocks

## Next

- [[Latent Video Diffusion]]: the main battleground for DiT: the video backbones of Sora / HunyuanVideo / Cosmos and the like are all DiTs.
- [[Scaling Laws]]: the −0.93 correlation between Gflops and FID on this page is direct evidence that "generative models benefit from scaling too"; it is even more interesting when read against the power laws on the language side.
