---
type: concept
aliases: [PagedAttention, Paged Attention]
domains: [LLM & Deep Learning]
tags: [concept, inference, serving, memory-management, kv-cache]
updated: 2026-08-03
sources: 1
---
**PagedAttention ([[vLLM]], Kwon et al. SOSP 2023)** brings the operating system's virtual memory paging into LLM serving: the [[KV Cache]] no longer reserves one large contiguous chunk of GPU memory per sequence, but is instead split into **fixed-size blocks** (e.g., 16 tokens/block). The blocks need not be physically contiguous, and a page table records which blocks each sequence uses.

## Why It Matters

Naive allocation means "reserving `max_tokens × per_token_size` of contiguous GPU memory for each sequence", which leads to three problems in a row: **internal fragmentation** (the actual generation length is often far smaller than max_tokens), **external fragmentation** (the small holes left after sequences finish cannot fit new requests), and **no way to share prefixes** (with contiguous memory, there is no way to have two requests point to the KV of the same system prompt).

**What happens without PagedAttention**: the serving system is forced to reserve GPU memory for the worst case, so the batch size that can actually run concurrently is far below the hardware limit; and the [[KV Cache]] happens to be the dominant cost of the decode stage (in the Llama-2 13B example from CS336 L10, the 53.7 GB cache is more than twice the size of the 26 GB of parameters). If you cannot save on cache, you cannot increase the batch, and you cannot increase throughput. In measurements, vLLM was **24× faster** than native HuggingFace inference, and it unified the open-source serving toolchain almost overnight.

Three direct benefits: fragmentation is nearly eliminated; different sequences can share blocks (the prefix of the same system prompt); and **copy-on-write** — when sampling the same prompt multiple times, the prefix blocks are shared, and a new block is forked only at the first token that diverges.

Percy Liang makes a point of highlighting the methodological value here: as the vLLM authors put it, "we brought over the virtual memory from the OS textbook". The "fragmentation + sharing" problem that operating systems spent decades solving reappears almost one-to-one in LLM serving — do not reinvent problems that classic CS has already solved.

## vs.

- **vs. continuous batching (Orca 2022)**: both are tools for handling dynamic workloads, but they cut along different dimensions — continuous batching manages **scheduling** (step-level evict/inject, utilization ~30% → ~80%), while PagedAttention manages **memory**. They are complementary, and modern engines need both.
- **vs. RadixAttention (SGLang)**: RadixAttention indexes prefixes with a radix tree, so it can reuse them even when two requests share only **part** of a prefix; PagedAttention shares at block granularity. The two are not mutually exclusive — modern serving typically uses "paging for memory management + radix for reuse", and SGLang does better under agent workloads (many requests sharing a long system prompt).
- **vs. [[Grouped-Query Attention (GQA)]] / [[Multi-head Latent Attention (MLA)]] / [[Sliding Window Attention (SWA)]]**: those reduce the amount of KV cache generated **on the architecture side** (baked into the training architecture from day 0), whereas PagedAttention packs the existing cache more efficiently at **runtime** — no model changes, no quality loss, a pure engineering gain.
- **vs. [[Speculative Decoding]]**: both are lossless inference optimizations, but they attack different bottlenecks — speculative decoding amortizes the time cost of "rereading the weights and cache at every step", while PagedAttention attacks the space cost.

## Related

- [[vLLM]] — the system that proposed it and put it into practice
- [[KV Cache]] · [[Inference Efficiency]]
- [[Percy Liang]] — lecturer of CS336 L10

## Appears in

- [[CS336 L10 - Inference Optimization and KV Cache]]
