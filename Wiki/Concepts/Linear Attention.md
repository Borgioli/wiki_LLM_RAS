---
type: concept
aliases: [Linear Attention]
domains: [LLM & Deep Learning]
tags: [concept, attention, long-context, architecture, recurrence]
updated: 2026-08-03
sources: 1
---
The entire content of **Linear Attention** is one line of associativity: rewrite `(QKᵀ)V` as `Q(KᵀV)`, and the complexity drops from `O(n²·d)` to `O(n·d_k·d_v)`. Tatsu's verdict is "very silly, but surprisingly important" -- silly because it is just high-school algebra, important because d is in the thousands while n is in the millions, so **moving the bottleneck from n² to d² is an order-of-magnitude leap**.

## Why it matters

In long context, the FFN's FLOPs grow linearly with sequence length while attention grows quadratically; by 10K–100K tokens, attention quickly overtakes and dominates the cost of the whole model. [[Flash Attention]] won the constant-factor front (no materialization of the n×n matrix, 30–40 → 60–80 TFLOP/s), **but it does not change the asymptotics**.

**What happens without it**: when the target context is pushed to 5M–10M tokens, constant-factor optimization no longer holds up, and the only options are to cut context or cut batch. Linear attention is the first approach on the path of "changing the asymptotics themselves" to be proven viable at production scale; the inference-side benefit is even more direct -- the state size is fixed, so **there is no problem of the [[KV Cache]] growing with the sequence**. **The price must be stated clearly**: the trick only works if ρ = identity, i.e. **[[Softmax]] must be thrown away**, and this step is **lossy** -- it is not losslessly equivalent to full attention but a compromise in expressiveness. The reason every later hybrid model exists stems from this point.


## Prerequisites

- [[Softmax]] → [[Arithmetic Intensity]] → [[KV Cache]] → (this concept)

[[Softmax]] is the most critical one: the whole mathematical trick of linear attention rests on $\rho = \text{identity}$, that is, **softmax must be thrown away**. This step is **lossy** -- not a lossless equivalence but a compromise in expressiveness, and the reason every later hybrid model exists comes from here. Unless you first view softmax as a component that can be removed, this line of work reads like pure efficiency optimization.

## Parallel / Recurrent duality

Unrolling `Q(KᵀV)` over time steps gives an RNN without nonlinearity:

```
Sₜ = Sₜ₋₁ + kₜ vₜᵀ        (state ∈ R^{d_k×d_v}, size independent of sequence length)
yₜ = qₜᵀ Sₜ
```

So **training uses the dense form to fully exploit matmul parallelism, while inference uses the RNN form at O(d²) per step** -- this duality is the fundamental reason it can scale, and also its decisive advantage over the classic LSTM (an LSTM must be unrolled serially). A hard constraint follows from this: **the gate can only be input-dependent**; once it depends on the state, you fall back to an LSTM that must run serially, and the duality vanishes.

## Variants / Lineage

The whole lineage can be read as "what kind of gate to add on top of this RNN": **Linear Attention** (Katharopoulos+ 2020, earlier Shen+ 2018; the spiritual ancestor is Schmidhuber's fast weight programmers from the 1990s) has no gate, keeps accumulating, and never forgets → **RetNet** adds a scalar decay γ that does not depend on t → **Mamba-2** turns γ into a per-position `γₜ = f(xₜ)` ("being able to forget matters more than never forgetting") → **Gated DeltaNet** (Yang+ 2024, which Tatsu calls the most widely used SSM at present) further adds a βₜ input gate and an `(I − βₜkₜkₜᵀ)` erase projector, i.e. "erase the old value in this direction before writing a new key", which is isomorphic to associative memory -- a piece of corroborating evidence worth noting is that the fast weight programmers / test-time training line, by solving online least squares, derived an optimal rule that **independently converges to the same formula**, and this kind of convergence is a strong signal of a "good architecture". Another branch, **kernel attention** (Performer / RFA), does not throw away softmax but approximates it with `sim(q,k) = φ(q)ᵀψ(k)`; it is a milder version of the same mathematical structure.

## vs.

- **vs. full attention**: not a speedup but a trade in expressiveness. A controlled study by ByteDance Seed × UCSC puts the sweet spot at a **full attention share of 1/4 ~ 1/8**: at low ratios there is almost no drop in performance, past that line degradation is significant, and **pure RNNs collapse on exact recall in long context (needle-in-a-haystack)** -- the fixed-size state is the upper bound on recall capacity. To date no one has proven pure linear viable at production scale: Minimax M1 is 1:7, while Nemotron 3 and Qwen 3.5 / Qwen Next are all 1:3 hybrids.
- **vs. [[State Space Model (SSM)]] / [[Mamba]]**: different paths, same underlying mechanism. The Mamba family was derived from state space theory, but if you set the theory aside and look directly at the mechanism, Mamba-2 is just linear attention with a per-position gate.
- **vs. DSA (DeepSeek Sparse Attention)**: a completely independent alternative route -- it keeps full attention, uses a lightweight indexer to select the top-K tokens, and then performs normal attention on the sparse subset; **it is still quadratic overall**, and what it wins is the constant. But it can be bolted on post hoc to an already pretrained dense model (the indexer is inserted during the long-context extension stage), an engineering property that linear attention cannot offer.
- **vs. [[Grouped-Query Attention (GQA)]] / [[Sliding Window Attention (SWA)]]**: they belong to the same "reduce the KV cache" family but this cuts the most aggressively -- GQA cuts heads, SWA cuts the time window, and linear attention simply replaces the cache with a fixed-size state.
- **vs. [[Mixture of Experts (MoE)]]**: two fronts of the same war -- this one sparsifies the token-token dimension, MoE sparsifies the token-parameter dimension.

## Related

- [[Mamba]] · [[State Space Model (SSM)]] · [[Albert Gu]] · [[Multi-head Latent Attention (MLA)]]
- [[KV Cache]] · [[Inference Efficiency]] -- the things linear attention wants to eliminate
- [[Softmax]] -- the link that gets thrown away; [[Flash Attention]] -- the control group on the constant-factor front

## Appears in

- [[CS336 L04 - Attention Alternatives and MoE]]

## Next

- [[State Space Model (SSM)]] · [[Mamba]] -- the end points of the lineage that adds different gates to the same RNN backbone; "being able to forget matters more than never forgetting" is the main thread of this line.
- [[Mixture of Experts (MoE)]] -- the other front of the same war: the former sparsifies token-token, MoE sparsifies token-parameter.
- [[Flash Attention]] -- contrast: it wins on the constant factor and **does not change the asymptotics**; what this page changes is precisely the asymptotics.
