---
type: concept
aliases:
  - Flash Attention
  - FlashAttention
domains:
  - LLM & Deep Learning
  - Blog
tags: []
updated: 2026-08-03
sources: 12
---

**Flash Attention** is an IO-aware algorithm for exact attention computation. By tiling the attention matrix and carrying out the computation entirely within the GPU's on-chip SRAM, it avoids writing the large intermediate attention matrix back to high-bandwidth memory (HBM), thereby speeding up the training of [[Transformer]] attention layers by about 20% while reducing memory complexity from $O(n^2)$ to $O(n)$.

## Why It Matters

The bottleneck of standard attention is not the amount of computation (FLOPs) but HBM read/write bandwidth: reading and writing the $n \times n$ attention matrix from/to HBM is the main time cost. Flash Attention (Tri Dao et al., 2022) achieves an **exactly equivalent** speedup by redesigning the memory access pattern rather than changing the computed result. Flash Attention v2 (2023) further optimized thread parallelism, and v3 (2024) was deeply optimized for the Hopper GPU architecture. FlashAttention has become the default configuration in all mainstream training frameworks (HuggingFace, Megatron) and is key infrastructure that makes [[Scaling Laws]] achievable in practice.


## Prerequisites

- [[Transformer]] → [[FLOPs]] → [[HBM]] → [[Arithmetic Intensity]] → (this concept)

⚠️ **If you skip [[Arithmetic Intensity]] and read this page directly, you will almost certainly misunderstand it.** A common misconception is that "Flash Attention reduces the amount of computation" -- it does not save a single FLOP; everything it saves is HBM round trips. Without the yardstick of intensity, this statement cannot be explained clearly.

## Variants/Lineage

- **Flash Attention v1** (2022): the original version, which introduced the tiling + online softmax algorithm, with $O(n)$ memory and 2–4× higher speed.
- **Flash Attention v2** (2023): an improved parallelization strategy (parallelizing along the sequence dimension) that reduces non-matmul FLOPs, for a further 2× speedup.
- **Flash Attention v3** (2024): an asynchronous pipeline design for the H100 GPU (Warp specialization) that exploits the TMA hardware feature.
- **Flash Attention for inference (PagedAttention)**: vLLM implements paged management of the KV cache based on the ideas of FlashAttention, improving inference throughput.
- **Ring Attention**: extends FlashAttention to multiple devices (passing KV between devices), supporting very long sequences (millions of tokens).

## vs.

- **vs. standard Multi-Head Attention**: standard attention is exact but memory-inefficient (it must store an $n \times n$ matrix); Flash Attention is exactly equivalent but much faster thanks to IO optimization, and is not an approximation method.
- **vs. Linear Attention**: Linear Attention reduces complexity to $O(n)$ through kernel function approximation, but sacrifices exactness; Flash Attention keeps the exact softmax and only optimizes the implementation.
- **vs. [[Mixed Precision Training]]**: Flash Attention optimizes the memory access pattern; mixed precision training optimizes the numerical format (FP16/BF16 vs. FP32). The two are orthogonal and can be stacked.

## Related

- [[Inference Efficiency]]
- [[Transformer]]
- [[Large Language Model]]
- [[Scaling Laws]]
- [[Mixed Precision Training]]
- [[FLOPs]]
- [[Causal Language Model]]
- [[Layer Normalization]]
- [[nanoGPT]]
- [[Lilian Weng]]
- [[OpenAI]]
- [[NVIDIA]]
- [[Activation Checkpointing]]
- [[Arithmetic Intensity]]
- [[Grouped-Query Attention (GQA)]]
- [[Kernel Fusion]]
- [[Linear Attention]]
- [[RoPE (Rotary Position Embedding)]]
- [[Sequence Parallelism]]
- [[Sliding Window Attention (SWA)]]
- [[TPU]]
- [[Triton]]

## Appears in

- [[Lecture 10 - Reproducing GPT-2 124M]]
- [[Transformer Math 101 (Source Card)]]
- [[Modern GPU Programming for MLSys]]
- [[QE Neural Networks - Week 7]] -- ECE/CS 559 Fall 2026 Week 7: Transformers and foundation models

## Next

- [[Kernel Fusion]] · [[Triton]] -- generalizing the "IO-aware operator" from one special case into a class of things you can write yourself.
- [[Grouped-Query Attention (GQA)]] -- a contrast with another route: Flash Attention does not change the math, only the implementation; GQA changes the model architecture itself (shared K/V heads). The two routes are often stacked.
- [[PagedAttention]] -- the same IO idea carried over to KV management on the inference side.
