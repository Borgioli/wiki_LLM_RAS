---
type: concept
aliases: [Speculative Decoding, Speculative Sampling]
domains: [LLM & Deep Learning]
tags: [inference, decoding, systems, lossless, llm]
updated: 2026-08-03
sources: 5
---
**Speculative decoding** has a cheap draft model autoregressively guess K tokens, which the target model then verifies in parallel in a single pass; rejection sampling (accept with probability `min(1, q/p)`, otherwise resample from the residual distribution obtained by normalizing `max(0, q-p)`) guarantees that the final output distribution is **exactly equal** to sampling directly from the target. Leviathan+ 2023 and Chen+ 2023 proposed it concurrently.

## Why It Matters

The physical origin is a hardware asymmetry: the decode phase is memory-bound, and the [[KV Cache]] the target model has to move to run K query tokens is **just as large** as for 1, so compute goes up K-fold while wall-clock barely increases -- the marginal cost of running K positions at once is close to 0. Charles Frye puts it even more bluntly: we haven't used up the FLOPs, but we have used up the memory bandwidth, so why not find something for the idle FLOPs to do, even if it isn't always useful.

**Counterfactual**: without it, every inference acceleration technique would be lossy (KV cache compression, [[Quantization]], and pruning all change the output distribution), and each one would have to be re-evaluated at the application layer before going into production; meanwhile the FLOPs idling during the decode phase could never be recovered. The empirical sweet spot in CS336 is K ≈ 3–5, giving 2–3×; 2–8× has been observed in production, and using an **application-specific draft model** can push 2× to 6× -- a gap at the level of "can this application ship at all".

There is one more guarantee that is often overlooked: during verification the target also yields the logits for position K+1 for free, so one speculative step produces **at least** 1 token and at most K+1, and the algorithm never moves backward. But wall-clock is not necessarily faster -- if the draft is too slow or the acceptance rate too low, it can still be slower than naive decode; moreover, the whole payoff presupposes that decode is memory-bound, and if future architectures (such as [[Mamba]] / [[State Space Model (SSM)]]) make decode compute-bound, the payoff collapses.


## Prerequisites

- [[KV Cache]] → [[Arithmetic Intensity]] → (this concept)

The entire physical basis of this page is one asymmetry: **the KV the target model has to move to run K tokens is just as large as for 1**, so compute goes up K-fold while wall-clock barely increases. For this sentence to hold, you need to understand both where the size of the KV comes from and why decode is memory-bound -- each of the two prerequisites covers one half.

⚠️ Also remember its failure condition: if an architecture ([[Mamba]] / [[State Space Model (SSM)]]) makes decode compute-bound, this whole payoff collapses.

## Variants / Lineage

- **n-gram**: a speculator with zero training cost that relies on repetition in the context.
- **MTP (Multi-Token Prediction)**: multiple heads are added at training time to predict tokens further ahead, and are used directly as the draft at inference time. A rare case that puts the training team and the inference team on the same side ([[DeepSeek-V3]] actually uses D=1).
- **Eagle**: trains the draft on the target's hidden states, and deliberately takes them from a **shallower layer** -- shallow layers carry more information about the more distant future.
- **Dlash**: uses a diffusion language model as the speculator, which has higher arithmetic intensity and no prefill/decode split.
- **Free drafts**: any small model obtained through [[Quantization]] or pruning can be used directly as a draft -- so these techniques are not mutually exclusive.

## vs.

- **vs. [[Quantization]] / pruning**: those are lossy approximations, whereas speculative decoding is a lossless equivalent transformation. The two are often stacked (a quantized model used as the draft).
- **vs. [[PagedAttention]] / continuous batching**: these are optimizations at the scheduling and memory layer that improve throughput and utilization; speculative decoding targets **single-request latency**, so they are orthogonal.
- **vs. MTP as a training objective**: it is the same head, which is an extra supervision signal on the training side and only becomes a draft on the inference side -- don't conflate the two kinds of benefit.

## Related

- [[KV Cache]] -- the source of the asymmetry
- [[Inference Efficiency]] · [[Arithmetic Intensity]]
- [[Quantization]] -- complementary, and can reuse the same small model
- [[vLLM]] · [[PagedAttention]] -- scheduling/memory optimizations at the same layer
- [[Dan Fu]] -- mega kernels may in the future fuse speculator + verification into a single kernel
- [[Kalman Filter]]
- [[Layer Skipping]]
- [[Token Pruning]]

## Appears in

- [[CS336 L10 - Inference Optimization and KV Cache]]
- [[CS25 L08 - Production-Grade Inference Serving]]
- [[CS336 L04 - Attention Alternatives and MoE]]

## Next

- [[Quantization]] -- the lossy vs. lossless contrast, and also a source of free drafts.
- [[PagedAttention]] -- another, orthogonal layer: scheduling and memory optimizations improve throughput, while this page targets single-request latency.
- [[DeepSeek-V3]] -- a real-world deployment of MTP; the same head is extra supervision on the training side and only becomes a draft at inference, so don't conflate the two kinds of benefit.
