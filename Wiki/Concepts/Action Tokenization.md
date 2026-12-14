---
type: concept
aliases:
  - Action Tokenization
domains:
  - Robotics
tags:
  - vla
  - tokenization
  - action-representation
  - robot-learning
updated: 2026-08-03
sources: 9
---

**Action Tokenization** is a core design axis of [[Vision-Language-Action Model (VLA)]]: **how to represent robot actions as "tokens" that a language model can process**. It directly determines a policy's expressiveness, inference speed and generalization.

## Why It Matters

- **The technical bottleneck of VLA**: pretrained language/vision models process discrete tokens, whereas actions are continuous/high-dimensional vectors (e.g. 6-DOF joint angles + end-effector state); how actions are "translated" into token space determines whether a VLA can directly reuse the pretrained weights of an LLM.
- **[[RT-2]]** treats action bins (discretization by bucketing) as language tokens to realize an end-to-end VLA, validating the feasibility of the tokenization route.
- **The design choice affects inference latency**: language tokens are generated one at a time, so autoregressive decoding is slow; a continuous action head (e.g. a [[Diffusion Policy]] head) can output in parallel and is better suited to real-time control.


## Prerequisites

- [[Tokenization]] → [[Vision-Language-Action Model (VLA)]] → (this concept)

[[Tokenization]] is a true prerequisite rather than an analogy: the problem this page sets out to solve is exactly **how to fit continuous actions into a backbone designed for discrete tokens**. Only after understanding what BPE trades off on the language side (vocabulary size vs. sequence length vs. rare words) can one see the extra constraint that appears on the action side: bucketing precision corresponds directly to physical error, a cost that language tokens do not carry.

## Variants / Lineage

| Type | Description | Representative Systems |
|------|------|---------|
| Language tokens (discretization by bucketing) | Action values discretized into vocabulary tokens | [[RT-2]], [[OpenVLA]] |
| Code/program actions | Output Python code that describes the actions | Extensions of SayCan |
| Affordance | Output keypoints/contact points | [[Affordance]]-based methods |
| Trajectory tokens | Predict continuous trajectory sequences | Trajectory diffusion methods |
| Continuous action head | Attach an MLP/diffusion head to the end of the LLM | [[π₀ (pi-0)]], [[GR00T N1]] |
| [[Action Chunking]] | Predict a chunk of a k-step sequence | [[ACT (Action Chunking with Transformers)]] |

## vs.

- vs. **[[Action Chunking]]**: Action Chunking is a mode of execution (predict k steps, execute the first few), while Action Tokenization is a mode of representation (how to encode actions as tokens); the two are orthogonal, and a VLA can use both at once (e.g. predicting the discrete token sequence of a chunk).
- vs. **language tokenization** ([[Byte Pair Encoding]]): language BPE is based on text frequency statistics; action tokenization has to consider the precision, dimensionality and physical meaning of continuous values, and is essentially an action representation learning problem.
- vs. **Diffusion head (continuous actions)**: the discrete token route preserves the emergent capabilities of LLM autoregressive inference; the continuous head route preserves precision and speed. This is the main fork in VLA design.

## Related

- [[Vision-Language-Action Model (VLA)]] — the system framework to which Action Tokenization belongs
- [[RT-2]] — representative of the language token route
- [[OpenVLA]] — open-source discrete-token VLA
- [[π₀ (pi-0)]] — representative of the continuous action head (flow matching) route
- [[GR00T N1]] — NVIDIA's VLA, with a hybrid action head
- [[Action Chunking]] — execution strategy orthogonal to tokenization
- [[Affordance]] — affordance-based tokenization variant
- [[Byte Pair Encoding]] — point of comparison for tokenization on the language side
- [[Embodied Intelligence]] — application goal
- [[Finite Scalar Quantization (FSQ)]]
- [[Real-Time Chunking (RTC)]]
- [[VIMA]]

## Appears in

- [[RT-1 - Robotics Transformer for Real-World Control at Scale]] (the originator: each of the 11 action dimensions discretized into 256 bins) · [[RT-2 - Vision-Language-Action Models Transfer Web Knowledge to Robotic Control]] (welded into the VLM vocabulary) · [[OpenVLA - An Open-Source Vision-Language-Action Model]] (bins cut between the 1st and 99th percentiles + overwriting rarely used tokens)
- [[VLA Model Survey - An Action Tokenization Perspective]]

## Next

- [[Action Chunking]] — the other, orthogonal dimension: tokenization governs **how to encode**, chunking governs **how many steps to output at once**; in VLAs the two are often used together.
- [[Diffusion Policy]] — the other branch of the fork: skip discretization altogether and attach a continuous action head to the end of the backbone. Discrete vs. continuous is the main point of divergence in VLA design.
- [[VQ-VAE]] — the more general idea of "learning a codebook", of which action bucketing is only the most naive form.
