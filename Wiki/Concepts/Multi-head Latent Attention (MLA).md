---
type: concept
aliases: [MLA, Multi-head Latent Attention]
domains: [LLM & Deep Learning]
tags: [concept, attention, kv-cache, inference, deepseek]
updated: 2026-08-03
sources: 3
---
**Multi-head Latent Attention (MLA)** is an attention variant introduced in [[DeepSeek]]-V2: instead of caching K and V head by head, it expresses them as a function of a **low-dimensional latent** $c_{KV}$ ($K = W_{UK}c_{KV}$, $V = W_{UV}c_{KV}$), stores only $c_{KV}$ in the [[KV Cache]], and expands it on the fly when needed. DeepSeek-V2 compresses roughly 16K dimensions per token down to **512 dimensions, about 30×**.

## Why It Matters

- **It attacks the hardest constraint on the inference side**: in the decode stage, the arithmetic intensity of attention is ≈ 1, far below the H100's critical value of ~295, and **increasing the batch size does not help either**: MLP weights are shared by all sequences along the batch dimension, whereas the KV cache is per-sequence, so it grows in proportion as the batch gets larger. So inference optimization has only one route: reducing the bytes that have to be moved.
- **Counterfactual**: without this kind of compression, the KV cache would outweigh the parameters themselves. From the napkin math in the lecture notes: Llama-2 13B with S=1024 and bs=64 already needs about **53.7 GB**, twice the 26 GB of parameters; with S=2048 it is about 107 GB, which does not fit on a single H100. The fallbacks are only [[Grouped-Query Attention (GQA)]] (saves a factor of N/K, but DeepSeek reports a real accuracy hit on some tasks) or [[Sliding Window Attention (SWA)]] (performance drops directly at long range). MLA's selling point is precisely "~30× compression with close to 0 accuracy loss", at the cost of the parameters of two extra up-projection matrices $W_{UK}$ and $W_{UV}$ and significantly higher engineering complexity.
- **The conflict with [[RoPE (Rotary Position Embedding)]] is its structural wound**: without RoPE, $QK^\top = h(W_QW_{UK}^\top)c_{KV}$, and $W_{UK}$ can be pre-merged into $W_Q$, which is why "caching only the latent" works at all; once the positional rotation $R_qR_k$ is inserted, this merge is broken. DeepSeek's compromise is to **keep a small number of non-latent key dimensions dedicated to rotation**, with the remaining dimensions taking the latent path. It is slightly ugly but usable.


## Prerequisites

- [[Grouped-Query Attention (GQA)]] → [[RoPE (Rotary Position Embedding)]] → (this concept)

[[RoPE (Rotary Position Embedding)]] is a **mandatory prerequisite**, because the ugliest and also most important implementation detail of MLA is its conflict with it: without positional encoding, $W_{UK}$ can be pre-merged into $W_Q$, which is why "caching only the latent" works at all; after rotation is inserted, the merge is broken, and the only option is to keep a small number of non-latent key dimensions dedicated to rotation. Without understanding RoPE, one would just see this part as unmotivated complexity.

## Variants / Lineage

The family of KV cache reduction methods, arranged by "which dimension is cut":

| Method | Dimension cut | Compression factor | Accuracy impact |
|---|---|---|---|
| MQA | heads fully merged (relative to the MHA baseline) | N× | significant |
| [[Grouped-Query Attention (GQA)]] | heads partially merged | N/K× | slight |
| **MLA** | all heads used + low-rank latent compression | ~30× | close to 0 (reported by DeepSeek) |
| CLA | K/V shared across layers | layer_share× | slight |
| [[Sliding Window Attention (SWA)]] | truncated time window | independent of S | significant at long range |
| [[Linear Attention]] / [[Mamba]] | replaced with a fixed-length state | completely independent of S | performance drops on retrieval tasks |

## vs.

- **vs. [[Grouped-Query Attention (GQA)]]**: GQA reduces the **number** of heads, while MLA keeps all heads and compresses the **rank**. This also explains the apparent contradiction between the two reports: the GQA paper says GQA ≈ MHA, while the DeepSeek paper says MLA > GQA > MHA; the lecture notes leave it as an open question (differences in experimental setup).
- **vs. [[Sliding Window Attention (SWA)]]**: MLA does not change "how far one can see", only "how many bytes are stored per token"; SWA is the reverse. The two can therefore be stacked, and the realistic solution for long context is a layer-level hybrid.
- **vs. [[State Space Model (SSM)]] / [[Linear Attention]]**: MLA still saves within the attention framework, with retrieval accuracy essentially unchanged; SSM replaces the cache with a fixed-length state, giving a more thorough memory advantage for long context but losing performance on needle-in-a-haystack. The judgment in the lecture notes is that **MLA + hybrid linear is the 2025–2026 frontier**, not an either-or choice.
- **It is not an inference-time switch**: like MQA/GQA, MLA is a training architecture baked in from day 0 and cannot be turned on after the fact in an already trained dense model (in this respect it is the exact opposite of DeepSeek Sparse Attention, which can be bolted on post hoc).

## Related

- [[KV Cache]] · [[Inference Efficiency]] · [[Grouped-Query Attention (GQA)]] · [[Sliding Window Attention (SWA)]]
- [[RoPE (Rotary Position Embedding)]] · [[DeepSeek-V3]] · [[DeepSeek]] · [[Transformer]]
- [[Token Pruning]]

## Appears in

- [[CS336 L10 - Inference Optimization and KV Cache]]
- [[CS336 L04 - Attention Alternatives and MoE]]
- [[QE Neural Networks - Week 7]] —— ECE/CS 559 Fall 2026 Week 7: Transformers and foundation models

## Next

- [[DeepSeek-V3]] —— The complete real-world implementation, and also the source of the "MLA > GQA > MHA" report.
- [[Linear Attention]] —— A more radical branch: MLA still saves bytes within the attention framework, while SSM replaces the cache with a fixed-length state. The current judgment is a hybrid of the two rather than an either-or choice.
- [[Sliding Window Attention (SWA)]] —— Stackable: MLA changes "how much is stored per token", SWA changes "how far back is stored".
