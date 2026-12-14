---
type: source
domains: [Robotics]
source_path: "[[Robotics/Papers/Action Token/_SURVEY]]"
authors: 
venue: 
date: 
tags: [survey, action-chunking, tokenization, VLA, real-time-control]
updated: 2026-08-03
---

## TL;DR

A self-written survey in the vault that reads two papers side by side: **OAT (Ordered Action Tokenization)** and **RTC (Real-Time Execution of Action Chunking Flow Policies)**. The main argument is that the bottleneck in deploying action chunking policies splits into two complementary ends: OAT handles the **generation side** (how to discretize continuous action chunks into tokens that an autoregressive model can learn), while RTC handles the **execution side** (how to seamlessly stitch adjacent chunks into a continuous signal when inference latency is far longer than the control period). The survey's core judgment is that the two can be directly combined: OAT's ordered prefix tokens can serve precisely as discrete anchors for RTC inpainting.

## Key Contributions / Claims

- **Three necessary properties of action tokenization (the evaluation framework proposed by OAT)**: P1 high compression ratio, P2 total decodability (every token sequence corresponds to a valid action), P3 left-to-right causal ordering. The survey points out that each existing method lacks one of them: Bin discretization lacks P1/P3; FAST (DCT+BPE) lacks P2 because variable-length BPE can raise reshape errors; QueST lacks P3 because its latent space is unordered.
- **OAT's mechanism**: a Transformer encoder + learnable register tokens, quantized via **FSQ** (levels=[8,5,5,5], implicit codebook ≈1000) into $H_l=8$ ordered tokens. Ordering is injected by two things: **nested dropout** (randomly keeping only the first $K$ registers) and **causal attention** among registers.
- **Ordering is the core**: ablations show that the variant without nested dropout drops from 56 to 35 on LIBERO. Orderedness brings **prefix-based anytime detokenization**: using only the first $K$ tokens, one can decode progressively finer action chunks.
- **OAT numbers**: on LIBERO/RoboMimic/MetaWorld/RoboCasa, OAT₈ achieves success rates of 56.3/73.1/24.4/54.6, surpassing [[Diffusion Policy]], Bin, FAST, and QueST; 16/20 on real-robot ARX-5 pick-and-place/cup stacking. The latency comparison is extreme: on LIBERO, Bin takes 517 ms vs 11 ms for OAT.
- **RTC models real-time execution as inpainting**: the first $d$ steps of the new chunk (the latency period) are frozen to the actions already committed by the old chunk, the middle segment decays with the soft mask $c_i=(H-s-i)/(H-s-d+1)$, and the last $s$ steps are generated entirely anew; based on IIGDM, the guidance gradient is added to the flow velocity field, and guidance weight clipping $\beta$ is used to stabilize few-step denoising. **No retraining required**; applicable to any diffusion/flow VLA.
- **RTC numbers**: across 12 dynamic Kinetix tasks under latencies of $d=0\dots4$, it outperforms naive async / BID / Temporal Ensembling across the board; on 6 tasks with a real bimanual [[π₀ (pi-0)|π₀.₅]] setup, with +100/+200 ms of extra latency injected, synchronous execution throughput declines linearly, TE directly triggers protective stops, and RTC barely degrades and is about 20% faster than synchronous execution. BID's compute cost is about 2.3 times that of RTC.
- **Shared diagnosis**: chunk-boundary jumps and invalid token sequences are essentially the same thing: states outside the training distribution are produced at inference time. Both papers choose to "leave the architecture unchanged and only inject a structured prior" (ordering / continuity).
- **Combination direction proposed by the survey**: generalizing RTC's "freeze the first $d$ steps" to "freeze the first $K$ tokens" would extend real-time execution to autoregressive discrete policies (the [[RT-2]] / [[OpenVLA]] family), to which RTC currently does not apply.

## Involves

- Entities: [[Physical Intelligence]] · [[Sergey Levine]] · [[UC Berkeley]] · [[Stanford University]] · [[LIBERO]] · [[π₀ (pi-0)]] · [[OpenVLA]] · [[RT-2]]
- Concepts: [[Action Chunking]] · [[Action Tokenization]] · [[Flow Matching]] · [[Vision-Language-Action Model (VLA)]] · [[Diffusion Policy]] · [[VQ-VAE]] · [[ACT (Action Chunking with Transformers)]] · [[Model Predictive Control (MPC)]] · [[Transformer]]
- [[Finite Scalar Quantization (FSQ)]]
- [[Real-Time Chunking (RTC)]]

## Related sources

- [[VLA Model Survey - An Action Tokenization Perspective]] - a large external survey from the same "action token" perspective
- [[ACT-ALOHA - Action Chunking with Transformers]] - the origin of action chunking
- [[π0 - A Vision-Language-Action Flow Model for General Robot Control]] - the base policy family for RTC
- [[Diffusion Policy - Visuomotor Policy via Action Diffusion]]

> For details, see the original: `source_path`.
