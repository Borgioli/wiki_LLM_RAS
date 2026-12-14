---
type: concept
aliases: [Sliding Window Attention, SWA, Local Attention]
domains: [LLM & Deep Learning]
tags: [concept, attention, long-context, sparse-attention, architecture]
updated: 2026-08-03
sources: 2
---
**SWA (Sliding Window Attention)** is the simplest sparse attention pattern: each position attends only to the most recent W tokens, which reduces attention complexity from $O(n^2)$ to $O(n\cdot W)$ and also stops the [[KV Cache]] from growing with sequence length S.

## Why It Matters

The $O(n^2)$ cost of full attention gets completely out of hand as context grows from 4k to 128k or 1M. SWA's bet rests on an empirical judgment: **the vast majority of token dependencies are local**, so it is enough to let most layers look only locally, with just a few layers doing global aggregation.

**What happens without SWA (or a similar form of sparsification)**: long context simply pays the full $O(S^2)$ / $O(S)$ cost in compute and GPU memory. By the CS336 L10 estimate, Llama-2 13B at S=2048, bs=64 needs about 107 GB for the KV cache alone, which does not fit on a single H100. Long context would degenerate into a capability that "only very large clusters can afford".

The history of SWA also shows that "architectural changes cannot be judged by asymptotic complexity alone": GPT-3 (2020) already alternated between global and banded attention, after which this line of work went quiet for a while, because **full attention with [[Flash Attention]] was already fast enough** and there was no need to sacrifice expressiveness. Mistral 7B (2023) is a transitional case: every layer used SWA (window = 4096), but the hybrid idea of "periodically inserting a full attention layer" was not there yet. Only in 2024–25, when 128k+ became a standard product feature, was SWA picked up again and evolved into hybrids.


## Prerequisites

- [[KV Cache]] → [[Grouped-Query Attention (GQA)]] → (this concept)

It is placed after GQA because the two cut **different dimensions of the KV cache**: GQA cuts the number of heads (the cache shrinks with the head count), while SWA cuts time (the cache no longer depends on sequence length $S$). Only after seeing the former cut can one appreciate that the latter is more aggressive and its cost more clear-cut: long-range information is lost outright.

## Variants / Lineage

Cohere Command A was the first open-source model to clearly demonstrate the hybrid pattern: in every 4 layers, 3 are SWA (window 4k) + 1 is full attention, so 75% of the layers look only locally and 25% do global aggregation.

| Model | Local part | Global part |
|---|---|---|
| Cohere Command A | SWA + [[RoPE (Rotary Position Embedding)]] | Full + NoPE |
| LLaMA 4 | SWA + RoPE | Full + RoPE |
| Gemma 3 / 4 · OLMo 3 | SWA (with RoPE in OLMo 3) | Full |
| Qwen 3.5 / Qwen 3 Next | Gated DeltaNet (SSM) | Full attention |

The NoPE detail in Command A deserves a separate note: the full layers use **no positional encoding at all** and rely purely on content for long-range retrieval, because the high-frequency dimensions of RoPE "wrap around" over long distances and end up less stable than bag-of-tokens. Qwen in the last row goes a step further and replaces the "local" layers outright with a [[State Space Model (SSM)]], which shows that long context has become an arena where attention is mixed with alternative architectures.

## vs.

- **vs. [[Grouped-Query Attention (GQA)]] / [[Multi-head Latent Attention (MLA)]]**: all of them reduce the KV cache, but along different dimensions: GQA cuts heads, MLA compresses into a low-rank latent, and SWA cuts the **time window**. Only SWA makes the cache size **independent of S**, at the cost of an immediate quality drop on long-range dependencies, so the mainstream choice is interleaved SWA + full rather than all SWA.
- **vs. [[Linear Attention]] / [[Mamba]]**: those replace the cache with a **fixed-size state**, giving a larger advantage in long context but a more noticeable quality drop on needle-in-haystack-style exact retrieval; SWA is still exact attention within the window. The conclusion of CS336 L10 is that long context has **no single winner, and layer-level hybrids are the practical solution**.
- **vs. [[PagedAttention]]**: SWA is an architectural choice baked in at training time (it changes what the model can see), whereas PagedAttention is runtime memory management (no change to the model, no quality loss).

## Related

- [[KV Cache]] · [[Inference Efficiency]] · [[Transformer]]
- [[RoPE (Rotary Position Embedding)]]: paired layer by layer with SWA/NoPE in hybrids
- [[Flash Attention]]: at one point it made SWA unnecessary

## Appears in

- [[CS336 L03 - Modern Transformer Architecture Consensus]]
- [[QE Neural Networks - Week 7]]: ECE/CS 559 Fall 2026 Week 7: Transformers and Foundation Models

## Next

- [[RoPE (Rotary Position Embedding)]]: the partner in long-context hybrids; Command A has the SWA layers use RoPE and the full layers use NoPE.
- [[Linear Attention]]: takes "truncation" to the extreme: the state size is completely independent of $S$, at the cost of a collapse in exact recall.
- [[Multi-head Latent Attention (MLA)]]: another, orthogonal cut that can be stacked on top.
