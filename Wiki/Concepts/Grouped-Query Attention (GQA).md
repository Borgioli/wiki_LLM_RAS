---
type: concept
aliases: [Grouped-Query Attention, GQA]
domains: [LLM & Deep Learning]
tags: [concept, attention, inference, kv-cache, architecture]
updated: 2026-08-03
sources: 4
---
**Grouped-Query Attention (GQA, Ainslie 2023)** inserts an intermediate state between MHA and MQA: it introduces the `n_kv_heads` knob, letting each group of query heads share one set of K/V. `n_kv_heads = n_heads` degenerates into MHA, `= 1` degenerates into MQA, and 4~8 is today's sweet spot -- the [[KV Cache]] shrinks by a factor of `n_heads / n_kv_heads`, while perplexity is almost on par with MHA.

## Why It Matters

The motivation comes entirely from the arithmetic intensity of the decode phase. During training / prefill, attention is compute-bound (tokens are naturally parallel along the sequence dimension and computed in one go by a single large matmul); **during decode, the autoregressive dependency reduces it to matrix × vector, every step has to re-read the entire KV cache and all the weights, and intensity ≈ 1**, far below the H100's critical value of ~295, leaving it firmly memory-bound. GQA raises this to ~N/K (typically 4–8×) -- still memory-bound, but the number of bytes to move drops by a notch.

**What happens without it**: the KV cache is billed at the full MHA price. The worked example from CS336 L10: for Llama-2 13B, S=1024, bs=64, the KV cache is ~53.7GB, **twice as large as the 26GB of parameters themselves**; double S to 2048 and it is ~107GB, which simply does not fit on a single H100. Either you cut batch (throughput collapses) or you cut context. GQA is the cheapest cut under this constraint.

⚠️ A repeatedly misunderstood point: **GQA / MQA is not an inference-time switch; it is a training architecture baked in from day 0**. The K and V projections have fewer heads from the very first step; you cannot finish training MHA and then "switch to GQA".


## Prerequisites

- [[KV Cache]] → [[Arithmetic Intensity]] → (this concept)

Only the two prerequisites together make up the motivation for this page: the **size** of the KV cache (for Llama-2 13B / S=1024 / bs=64 it is ~53.7 GB, twice as large as the 26 GB of parameters) and the **intensity ≈ 1** of decode. Without either one, GQA gets misread as a pure accuracy trade-off.

⚠️ A repeatedly misunderstood point: **GQA / MQA is a training architecture baked in from day 0, not an inference-time switch** -- the K/V projections have fewer heads from the very first step, so it is impossible to finish training MHA and then switch over.

## Variants / Lineage

MHA → **MQA** (Shazeer 2019, all heads share one set of KV, shrinks by a factor of n_heads but PPL rises slightly; today seen only in small models pursuing the lowest inference cost) → **GQA** (partial merging, 4~8 groups) → **[[Multi-head Latent Attention (MLA)]]** (DeepSeek-V2, compresses K/V into a low-rank latent, ~30×, at the cost of conflicting with RoPE, requiring a few dimensions reserved for rotation) → CLA (KV shared across layers) → **[[Sliding Window Attention (SWA)]]** (cuts the time window) → **[[Linear Attention]] / Mamba** (replaces the cache with a fixed-size state). The ordering principle of this lineage is "**which dimension of the KV cache gets cut**".

## vs.

- **vs. MQA**: MQA is the extreme special case of GQA at `n_kv_heads=1`. The difference lies not in the mechanism but in the value chosen -- the loss of expressiveness drops from "significant" to "slight", and it is exactly this notch that made it a production-grade default.
- **vs. MLA**: DeepSeek reports MLA > GQA > MHA, while the original GQA paper reports GQA ≈ MHA -- the coexistence of these two conclusions itself shows that this kind of loss is an **empirical observation rather than a theoretical guarantee**. The intuition for why GQA can be cheap is that the attention patterns learned by most heads are highly similar (many are just "looking at the previous token" or "looking at BOS"), so merging their K/V loses very little; this premise does not hold for tasks that require very different patterns across heads.
- **vs. [[Flash Attention]]**: Flash Attention optimizes the **computation process** of attention (it does not materialize the n×n matrix) and does not change how much KV must be stored; GQA changes **how much must be stored**. The two are orthogonal and usually used together.
- **vs. [[Sliding Window Attention (SWA)]]**: GQA makes the cache shrink with the head count, while SWA makes the cache no longer depend on the sequence length S -- the latter is more aggressive but loses performance at long range, so the mainstream choice is interleaved SWA + full.

## Related

- [[KV Cache]] -- the sole reason GQA exists
- [[Inference Efficiency]] · [[Arithmetic Intensity]] -- the ledger for why decode is memory-bound
- [[Multi-head Latent Attention (MLA)]] · [[Sliding Window Attention (SWA)]] · [[Linear Attention]] -- the other branches of the same family tree
- [[LLaMA]] -- LLaMA 2 34B/70B and the entire LLaMA 3 series use GQA (2 7B/13B are still MHA); the `d_ff/d_model = 3.5` of 70B is precisely the budget saved by GQA being reinvested into the MLP
- [[RoPE (Rotary Position Embedding)]] · [[RMSNorm]] -- together with GQA, among the "five major consensus points of modern dense architectures" summarized in CS336 L03
- [[Token Pruning]]

## Appears in

- [[CS336 L03 - Modern Transformer Architecture Consensus]]
- [[CS336 L10 - Inference Optimization and KV Cache]]
- [[QE Neural Networks - Week 7]] -- ECE/CS 559 Fall 2026 Week 7: Transformers and foundation models

## Next

- [[Multi-head Latent Attention (MLA)]] -- the next generation toward the same goal: keeps all heads and compresses the **rank**, ~30× compression.
- [[Sliding Window Attention (SWA)]] -- cuts another dimension (the time window), more aggressive but loses performance at long range.
- [[Flash Attention]] -- the orthogonal item: it changes **how to compute**, GQA changes **how much to store**; usually used together.
