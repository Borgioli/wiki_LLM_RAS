---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS336-LLM from Scratch/lecture_10_inference_claude]]"
authors: Percy Liang
venue: Stanford CS336 (LLM from Scratch)
date: 2026
tags: [course, inference, kv-cache, serving, systems]
updated: 2026-08-03
---

## TL;DR

The only lecture in CS336 devoted to inference, built around one structural judgment: **attention in the decode phase is hard memory-bound, and this is not an engineering problem but a matter of mathematical structure** — MLP weights are shared by all sequences along the batch dimension, so a larger batch amortizes them; the KV cache of attention is per-sequence, so it grows in proportion with batch size and intensity does not budge. All inference optimizations (GQA/MLA/CLA/SWA/linear attention, quantization, pruning, speculative decoding, paged attention) therefore converge on the same thing: **reducing the KV cache and parameters that have to be moved**. The closing judgment is weightier: the transformer was designed for training parallelism, and the very existence of this whole set of optimizations is evidence that it is inference-unfriendly.

## Key contributions / claims

- **Inference has already overtaken training in volume**: OpenAI generates about 8.6T tokens per day, while the entire training of DeepSeek V4 used 32T tokens — less than 4 days of inference ≈ one frontier training run. Moreover, in the chatbot era the token count was capped by human reading speed, whereas in the agent era there is no upper limit.
- **Three metrics trade off against each other and must not be conflated**: TTFT (≈ prefill time, growing linearly with prompt length), latency (seconds/token, single query), and throughput (total system tokens/s). Latency and throughput move in opposite directions with batch size — the "taxi vs. bus" analogy; this directly leads to disaggregated serving in industry (prefill uses large batches to raise utilization, decode uses small batches to preserve latency).
- **The KV cache byte count formula `B · S · L · 2K · H · 2`**: Llama-2 13B / S=1024 / bs=64 already needs ~53.7GB, **twice the size of the 26GB of parameters themselves**; doubling S to 2048 gives ~107GB, which does not fit on a single H100. The lecture notes stress that it is not a "dispensable copy for speedup" but state that attention logically requires under autoregression.
- **Intensity summarized in one table**: MLP prefill ≈ `B·S`, decode ≈ `B` (can still be compute-bound as long as B > 295); attention prefill ≈ `S/2`, **decode ≈ 1** (GQA can raise it to ~N/K, typically 4–8x, still far below 295). This table is the problem statement for all the techniques that follow.
- **The family of KV-cache-reduction methods is organized by "which dimension gets cut"**: GQA cuts heads (N/K×) → MLA cuts into a low-rank latent (DeepSeek-V2 compresses ~16K dimensions to 512, about 30×, at the cost of conflicting with RoPE and needing a few extra dimensions reserved for RoPE) → CLA cuts layers (computing K/V once every few layers) → SWA cuts the time window (the KV cache no longer depends on S, but long-range performance degrades, so the mainstream is interleaved SWA + full) → linear attention / Mamba replace the cache with a fixed-size state (huge advantage for long context, degradation on needle-in-haystack) → DeepSeek CSA+DSA learns a top-K sparse mask. Conclusion: **there is no single winner for long context; layer-level hybrids are the realistic solution**.
- **Speculative decoding is the only lossless tier**: rejection sampling (accept with `min(1, q/p)`, otherwise resample from the residual distribution obtained by normalizing `max(0,q-p)`) guarantees that the final distribution is exactly that of the target model. Its physical origin is the same asymmetry — the KV cache the target moves when running K positions is the same as when running 1, so the marginal cost is nearly 0. The sweet spot is K ≈ 3–5, with 2–3× measured in practice. The lecture notes add the reverse caveat: it can still be slower than naive decode when the draft is too slow or the acceptance rate too low; and if decode becomes compute-bound in the future (SSM), these gains will collapse.
- **The two tools for dynamic workloads come from classic systems disciplines**: Orca's continuous batching does step-level scheduling (evict as soon as a request completes, inject new requests immediately, combined with selective batching: the MLP is concatenated into one large tensor while attention runs separately for each), raising utilization from ~30% to ~80%; vLLM's PagedAttention directly transplants OS virtual memory, using fixed-size blocks + a page table to eliminate internal and external fragmentation and make prefixes shareable (copy-on-write), a 24× speedup over native HF inference.
- **Quantization and pruning share the same empirical fact**: importance inside an LLM is heavy-tailed. AWQ keeps high precision for the few large-activation channels and uses int3/int4 for the rest; the first and last layers are the most sensitive (the embedding affects everything downstream, and the last layer directly perturbs the sampling distribution), so "int4 in the middle + bf16 for first and last" is commonly used. NVIDIA Minitron's 15B→8B prune + distill saves about 10× over training from scratch, but **it can only amplify existing capabilities, not create new ones out of nothing**. Any small model obtained by quantization/pruning can in turn serve as the draft for speculative decoding.

## Related

- Entities: [[Stanford University]] · [[LLaMA]] · [[NVIDIA]] · [[OpenAI]] · [[HBM]] · [[UC Berkeley]]
- Concepts: [[KV Cache]] · [[Inference Efficiency]] · [[Flash Attention]] · [[Softmax]] · [[Transformer]] · [[Model Distillation]] · [[Teacher-Student Distillation]] · [[Mixed Precision Training]]
- [[Grouped-Query Attention (GQA)]]
- [[Multi-head Latent Attention (MLA)]]
- [[PagedAttention]]
- [[Quantization]]
- [[Speculative Decoding]]
- [[Token Pruning]]

## Related sources

- Conceptual prerequisites (arithmetic intensity, 295 FLOP/byte, why matrix×vector is memory-bound): [[CS336 L02 - PyTorch and Resource Accounting]]
- The dual problem on the training side (the same communication/memory accounting, but in the opposite direction): [[CS25 L04 - Ultra-Scale Training and 5D Parallelism]]
- Previous lecture in the same course: [[CS336 L09 - Scaling Laws Basics]] (decides how large the model is; this lecture covers how to use it once trained)
- Guest lecture in the same course, a deeper treatment of inference systems and recurrent architectures: [[CS336 Guest - Dan Fu Inference Systems and Recurrent Transformers]]
- The same set of architectures viewed from the inference perspective (SSM / linear attention): [[CS25 L03 - SSM Trade-offs]]

> For the complete notation system, the Llama-2 13B napkin math table and the comparison table of the method family, see the original text at `source_path`.
