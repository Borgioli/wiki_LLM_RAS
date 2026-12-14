---
type: source
domains: [Robotics]
source_path: "[[Robotics/Papers/Inference Efficiency/_SURVEY]]"
authors: 
venue: 
date: 
tags: [survey, inference-efficiency, speculative-decoding, VLA, layer-skipping]
updated: 2026-08-03
---

## TL;DR

A vault-authored comparative survey of four papers (DySL-VLA / KERV / Spec-VLA / ReSpec). The main argument is: **the bottleneck for VLA deployment is control frequency** -- VLM backbones such as OpenVLA / RoboFlamingo infer at only 1–5 Hz, whereas real robots need 20–50 Hz, and the LLM backbone accounts for 75%–84% of the time. The survey groups acceleration methods into two complementary routes -- **[[Speculative Decoding]]** (draft-and-verify parallel decoding, three papers) and **layer skipping** (skipping redundant Transformer layers, one paper) -- and points out that the two can be stacked. Their shared cost is giving up SD's original "theoretically lossless" guarantee in exchange for longer acceptance lengths.

## Key contributions / claims

- **Strict matching is the root cause of SD failing on VLAs**: applying EAGLE-2 directly to OpenVLA gives only a 1.08×–1.15× speedup, because greedy decoding requires draft and verification tokens to be **exactly equal**, while action tokens come from discretizing continuous actions into 256 bins, and adjacent bins differ very little physically.
- **Spec-VLA's relaxed acceptance**: widens the acceptance region from strict `b` to `[b−r, b+r]`, at zero extra compute. On the four LIBERO suites, acceptance length rises from 1.59–2.04 to 2.10–2.94 (+25%–44%) and speedup rises to 1.22–1.42×; only LIBERO-Long shows a slight drop in SR. A side finding: int8/int4 [[Quantization]] actually makes OpenVLA slower (0.21×–0.61×).
- **KERV replaces re-inference with kinematics**: when a draft is rejected, the verification model is not rerun; instead, a Kalman filter predicts the 7 DoF from slices of the action history. The acceptance threshold is adjusted dynamically by the kinematic variation `K_var` rather than using Spec-VLA's fixed r. It is 1.48×–1.57× relative to Naïve VLA+SD and a further 27%–37% faster than Spec-VLA, with SR dropping only 0.4%–1.5%. It also offloads the KF and threshold logic to the CPU (0.0475 s vs GPU+memcpy 0.1268 s), saving another 7%–13% of end-to-end latency.
- **DySL-VLA's dynamic/static layer skipping**: the key observations are that "grasping/placing is precision-sensitive while transit motion is error-tolerant" and that "information contribution is uneven across layers". Static layers are always kept, while a lightweight controller decides whether to skip dynamic layers; the continuity `C_t` of action differences over the previous k steps is used to anticipate critical actions and shift the skipping-allow point earlier or later. On RoboFlamingo, 51 ms → 13.6 ms (**3.75×**), reaching 23.2 Hz on Jetson Orin; compared with FlexiDepth, average SR on LIBERO is +41.3% with **85.7×** fewer training parameters (only the ~14M adapter+controller is trained; the backbone is untouched).
- **ReSpec revisits three rigidities in retrieval-augmented SD**: entropy-guided adaptive triggering (suffix mean entropy + length penalty, retrieving only when `H_min ≤ 1.5`), EMA-feedback candidate selection (`S_{t+1}=(1−α)S_t+α·L_accepted/L_draft`, with the top-3 verified in parallel), and source-aware relaxed verification (strict for model drafts, look-ahead tolerance for retrieval drafts). On Spec-Bench + Vicuna-7B it reaches **3.05×, 133 tok/s**, surpassing EAGLE-2 (2.30×) and SAM-Decoding (2.45×).
- **Common gaps identified by the survey**: all three VLA works are validated only in LIBERO/CALVIN simulation (the KERV authors state that "no real-robot adaptation was done because VLA generalization is limited"); all revolve around autoregressive Transformer backbones, leaving diffusion / flow-matching VLAs ([[π₀ (pi-0)]], [[GR00T N1]]) and [[Mamba]] backbones uncovered; hyperparameters such as the relaxation threshold r, PL/AC/n, k/δl, and τ/m are all tuned empirically.
- **Proposed directions for convergence**: `K_var` could serve both as the acceptance threshold and as the continuity signal for layer skipping; [[Action Chunking]], which outputs multiple action steps at once, can amplify SD's gains but requires a chunk-level rollback protocol; multiplicative stacking of int4 weights × dynamic layer skipping × relaxed SD; and a call to build a unified benchmark for embodied inference efficiency (covering latency, SR, acceptance length, and energy consumption).

## Related items

- Entities: [[OpenVLA]] · [[LIBERO]] · [[π₀ (pi-0)]] · [[GR00T N1]]
- Concepts: [[Speculative Decoding]] · [[Vision-Language-Action Model (VLA)]] · [[Quantization]] · [[Model Distillation]] · [[Action Chunking]] · [[Mixture of Experts (MoE)]] · [[Mamba]] · [[Flow Matching]]
- [[CALVIN]]
- [[Kalman Filter]]
- [[Layer Skipping]]

## Related sources

- [[Survey of Action Token Papers]] -- also a vault-authored comparative survey, covering the "generation and execution of action tokens" side
- [[CS336 L10 - Inference Optimization and KV Cache]] -- systematic background on LLM-side inference optimization
- [[OpenVLA - An Open-Source Vision-Language-Action Model]] -- the common acceleration target of the three VLA works
- [[Topic-by-Topic Survey Suite]] -- external survey perspective from the `07_Efficiency` volume
- [[Cosmos 3 Edge]] -- embodied inference deployment at the edge

> For details, see the original: `source_path`.
