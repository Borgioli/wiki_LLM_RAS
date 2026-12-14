---
type: concept
aliases: ["KV Cache", "Key-Value Cache"]
domains: [LLM & Deep Learning]
tags: ["inference", "efficiency", "attention", "llm"]
updated: 2026-08-03
sources: 13
---

# KV Cache

**Key-Value Cache**: during autoregressive decoding, the attention Key and Value matrices of already-generated tokens are cached, so that the K/V of past tokens do not have to be recomputed every time a new token is generated. This is one of the most central techniques for accelerating [[Large Language Model]] inference.

Without a KV Cache, generating the n-th token requires redoing full self-attention over the previous n-1 tokens, with complexity O(n²). With a KV Cache, each step only needs to compute the Q/K/V of the current new token and append them to the cache, reducing the complexity to O(n).

## Why It Matters

- It reduces the **inference speed** cost of long-sequence autoregressive generation from O(n²) to O(n), and is a prerequisite for practical LLM deployment
- KV Cache memory usage grows linearly with context length and is the main bottleneck in deploying long-context models ([[Flash Attention]] addresses the memory problem on the training side, while KV Cache addresses computation reuse on the inference side)
- Structural variants such as Multi-Query Attention (MQA) and Grouped-Query Attention (GQA) are all motivated primarily by shrinking the size of the KV Cache


## Prerequisites

- [[Transformer]] → [[Causal Language Model]] → [[Arithmetic Intensity]] → (this concept)

[[Causal Language Model]] explains **why caching is possible** (the causal mask guarantees that the K/V of already-generated tokens never change); [[Arithmetic Intensity]] explains **why the cache must be compressed** (decode is memory-bound, so KV size directly determines throughput). Without the former you will not know where the validity of caching comes from, and without the latter you will not understand the motivation for the whole line of compression work.

## Variants / Lineage

| Technique | Key Points |
|------|------|
| MQA / GQA | Multiple Query heads share a small number of K/V heads, compressing the Cache size |
| Paged Attention (vLLM) | Manages the KV Cache like operating-system memory paging, improving GPU utilization |
| Sliding Window | Caches only the K/V of the most recent W tokens, supporting very long sequences |
| Prefix Caching | Reuses the K/V of a shared prefix (system prompt) across requests |

## vs. Adjacent Concepts

- **vs. [[Flash Attention]]**: Flash Attention optimizes memory access efficiency in the training and prefill phases; KV Cache optimizes computation reuse in the decode phase. The two are orthogonal and complementary
- **vs. Quantization**: quantization compresses the numerical precision of the KV Cache (INT4/INT8), saving further memory

## Related

- [[Inference Efficiency]]
- [[Transformer]]
- [[Flash Attention]]
- [[Large Language Model]]
- [[Causal Language Model]]
- [[Albert Gu]]
- [[Arithmetic Intensity]]
- [[Dan Fu]]
- [[DeepSeek]]
- [[DeepSeek-V3]]
- [[Grouped-Query Attention (GQA)]]
- [[H-Net (Hierarchical Network)]]
- [[Linear Attention]]
- [[Mamba]]
- [[Multi-head Latent Attention (MLA)]]
- [[PagedAttention]]
- [[Quantization]]
- [[Sliding Window Attention (SWA)]]
- [[Speculative Decoding]]
- [[State Space Model (SSM)]]
- [[vLLM]]
- [[Layer Skipping]]
- [[Token Pruning]]

## Appears in

- [[ML Coding Interview Prep]]
- [[OpenAI Research Interview Organized Prep]]
- [[OpenAI Research Interview Public Questions]]
- [[QE Neural Networks - Week 7]] -- ECE/CS 559 Fall 2026 Week 7: Transformers and Foundation Models

## Next

- [[Grouped-Query Attention (GQA)]] → [[Multi-head Latent Attention (MLA)]] -- two generations of mainstream structural changes for compressing KV size; MLA is a key design choice in [[DeepSeek-V3]].
- [[PagedAttention]] · [[vLLM]] -- change memory management rather than the model: bring the operating system's paging idea into the KV Cache to solve fragmentation.
- [[Speculative Decoding]] -- another, orthogonal route to speedup: instead of reducing the cost of each step, it reduces the number of steps.
