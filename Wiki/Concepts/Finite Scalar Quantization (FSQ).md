---
type: concept
aliases: [Finite Scalar Quantization, FSQ]
domains: [Robotics, LLM & Deep Learning]
tags: [concept, quantization, action-tokenization, codebook, VLA]
updated: 2026-08-03
sources: 1
---
**Finite Scalar Quantization (FSQ)** is a form of vector quantization that maintains no explicit codebook: **each dimension** of the bottleneck vector is independently quantized to a fixed set of levels, and the codebook is given **implicitly** by the product of the number of levels across dimensions. OAT (Ordered Action Tokenization) uses `levels=[8,5,5,5]`, giving an implicit codebook of $|\mathcal V| \approx 1000$, and compresses an action chunk into $H_l=8$ discrete tokens.

## Why It Matters

In [[Action Tokenization]], the three necessary properties proposed by OAT are P1 high compression ratio, **P2 total decodability** (every token sequence corresponds to a valid action), and P3 left-to-right causal ordering. FSQ secures P2 outright: the codebook is the Cartesian product of the per-dimension levels, so **any** combination of indices that falls on the grid decodes back to a legal action, and the token sequence length is also fixed.

**What happens without it**: one can only fall back on the other two classes of approaches, each of which lacks one property. Bin discretization lacks P1/P3 and is absurdly slow (517 ms on LIBERO, versus 11 ms for OAT); FAST compresses with DCT + BPE, and its **variable-length BPE throws reshape errors at decoding time** - a token sequence sampled by an autoregressive model is not guaranteed to be a legal BPE string, so P2 collapses outright. On a robot this is not "slightly worse output" but issuing an invalid action. With FSQ's fixed-length grid, this kind of failure is structurally impossible.

**The cost is also concrete**: codebook capacity has a sweet spot that is hard to tune. The source survey reports empirically that it is **relatively robust between 512 and 1920, while exceeding $2^{12}$ actually harms modelability** - with too large a codebook, the downstream autoregressive model cannot learn the token distribution. When the bottleneck is too tight, OAT's fallback is to switch to a **rectified flow decoder** (Appendix C), that is, to give up discretization and return to continuous generation.

## Variants / Lineage

- **Upstream counterpart**: the [[VQ-VAE]] family (including the latent space of QueST) - explicit codebook + nearest-neighbor lookup.
- **What FSQ is paired with in OAT**: the ordering does not come from FSQ, but from two externally injected mechanisms - **nested dropout** (randomly keeping only the first $K$ register tokens) and **causal attention** among registers. Ablations show that removing nested dropout drops LIBERO performance **from 56 to 35**, which indicates that "ordered" is the real core of OAT, while FSQ is only responsible for "decodable".
- **The combined payoff of ordered + decodable**: prefix-based anytime detokenization - progressively finer action chunks can be decoded from just the first $K$ tokens; this is also the interface through which [[Real-Time Chunking (RTC)]] can be generalized to discrete autoregressive policies.

## vs.

- **vs. [[VQ-VAE]]**: VQ-VAE learns an explicit codebook and performs nearest-neighbor table lookup, and therefore has problems with codebook utilization and index legality; FSQ's codebook is an implicit grid that requires no learning and no lookup, with legality guaranteed by construction. This is exactly where P2 comes from.
- **vs. FAST (DCT + BPE)**: both discretize actions, but FAST's BPE is **variable-length** and depends on learned merge rules, so sampled strings may be illegal; FSQ is **fixed-length on a fixed grid**. BPE may achieve a higher compression ratio, but FSQ wins decisively on robustness.
- **vs. [[Quantization]] (model quantization)**: same name, different things. Model quantization lowers the precision of **weights/activations** to save GPU memory and bandwidth, with efficiency as the goal; FSQ discretizes **representations** into tokens to enable autoregressive modeling, with generatability as the goal. What each saves and what each buys are both different.
- **vs. continuous action heads ([[Flow Matching]] / [[Diffusion Policy]])**: continuous heads need no codebook at all and have a higher ceiling on expressiveness; the only reason to discretize is to let actions enter the token stream of an LLM/VLA. OAT itself also acknowledges that the benefit of the latent bottleneck vanishes when $H_a\le 8$ - **the value of FSQ is realized only on long-horizon action chunks**.

## Related

- [[Action Tokenization]] · [[Action Chunking]] · [[Tokenization]] - the pipeline it serves
- [[VQ-VAE]] · [[Quantization]] - the two most easily confused neighbors
- [[Vision-Language-Action Model (VLA)]] · [[Flow Matching]] · [[Diffusion Policy]] · [[LIBERO]]
- [[Real-Time Chunking (RTC)]] - the other half, spanning the generation side and the execution side

## Appears in

- [[Survey of Action Token Papers]]
