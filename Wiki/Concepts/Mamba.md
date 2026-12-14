---
type: concept
aliases: [Mamba, Mamba-2, Mamba-3, Selective State Space Model]
domains: [LLM & Deep Learning]
tags: [concept, architecture, ssm, selectivity, hybrid-model]
updated: 2026-08-03
sources: 5
---
**Mamba** is a **selective [[State Space Model (SSM)]]** proposed by [[Albert Gu]] and Tri Dao: in the linear recurrence `h_t = A·h_{t-1} + B·x_t`, A and B become functions of the input $x_t$, which lets the model decide based on semantics "whether to remember this token, and how much of it". It is regarded as the **first architecture that lets a recurrent model genuinely compete with [[Transformer]] on information-dense tasks such as language** (Albert's own wording is "can be viewed as the first").

## Why it matters

- **Selectivity is the crucial piece**: in early SSMs (S4), A and B were fixed, updating the state in the same way for all tokens. Mamba lets A→0 with larger B mean "wipe the old state and write forcefully", and A→1, B→0 mean "keep the old state and ignore the current input". **Without selectivity, a fixed-size state can only do indiscriminate exponential forgetting**, which cannot beat attention on language — this is exactly why SSMs of the S4 era stayed confined to audio and long-sequence benchmarks.
- **The other two pieces are the supporting ones**: a large state size (64–128-dimensional hidden state for a scalar input) addresses "the state is the bottleneck for context"; efficient parallel training (Mamba uses an associative scan, Mamba-2 switches to chunked matmul to fully utilize the GPU's matmul units) addresses "a linear recurrence cannot be trained by running it sequentially". If any one of the three is missing, the other two are useless.
- **Counterfactual**: without the success of the Mamba line of work, hybrid architectures would not exist, and long context could only look for savings inside the KV cache. Moreover, the empirically optimal SSM:attention ratio is **3:1 to 10:1**, and this was obtained **from a perplexity rather than an efficiency standpoint** — even if you do not care about speed at all, you should still use more linear layers.
- **It has entered the industrial mainstream**: Jamba (AI21) / Zamba (Zyphra) / Samba (Microsoft) were the first wave; followed by Hunyuan (Tencent), Kimi Linear, newer versions of OLMo, the new [[Qwen Team]] series (gated DeltaNet), and [[NVIDIA]]'s NeMo-Megatron 3 and Nemotron 3 (Mamba-2, 1:3 hybrid).


## Prerequisites

- [[Linear Attention]] → [[State Space Model (SSM)]] → (this concept)

This page adds only one piece, but that piece is decisive: **selectivity** (A and B become functions of $x_t$). In early S4, A and B were fixed, updating the state in the same way for all tokens — a fixed-size state can then only do indiscriminate exponential forgetting, which cannot beat attention on language. This is exactly why SSMs of the S4 era stayed confined to audio and long-sequence benchmarks, and also why you need to read the SSM framework first in order to understand this page.

## Variants / lineage

| Version | Changes relative to the previous generation |
|---|---|
| Mamba | Adds input-dependent A and B (selectivity) on top of S4; trained with associative scan |
| Mamba-2 | Drops the scan in favor of chunked matmul; mechanistically = [[Linear Attention]] + per-position forget gate $\gamma_t$, plus a residual term $v_t^\top D$ |
| Mamba-3 | Released about a month before the lecture; no large-scale validation yet |
| Gated DeltaNet | Mamba-2 + $\beta_t$ input gate + $(I-\beta_t k_t k_t^\top)$ erase projector ("erase the old value in this direction before writing the new key") |

Hard constraint: the gate can only be input-dependent. Once it depends on the state, you fall back to an LSTM that must run sequentially, and the parallel/recurrent duality disappears.

## vs.

- **vs. [[State Space Model (SSM)]]**: SSM is the family; Mamba is the instance within this family that brings all three ingredients together. The two terms are often used interchangeably in everyday contexts, but "SSMs have a compression inductive bias" is a family-level claim, whereas "selectivity" belongs only to Mamba and what came after it.
- **vs. LSTM gating**: the same in spirit (both control remembering and forgetting), but the LSTM's gates act inside a recurrence with nonlinearities and cannot be trained in parallel; Mamba's gates keep the recurrence linear and therefore preserve the duality.
- **vs. [[Transformer]]**: see the comparison in [[State Space Model (SSM)]] for details. The concrete evidence for Mamba: on byte-level LM, global attention with 2x the compute still loses, and on DNA there is roughly a 3× data efficiency advantage.
- **vs. options other than pure hybrids**: Albert acknowledged in the Q&A that on very small models (OpenAI "parameter golf"), even when Mamba-3 itself works well, **adding a small amount of attention is still quite critical** — pure SSMs have still not been proven viable at production scale.

## Related

- [[State Space Model (SSM)]] · [[Linear Attention]] · [[Albert Gu]] · [[H-Net (Hierarchical Network)]]
- [[Transformer]] · [[KV Cache]] · [[Sliding Window Attention (SWA)]] · [[Inference Efficiency]]

## Appears in

- [[CS25 L03 - SSM Trade-offs]]

## Next

- [[Linear Attention]] —— From Mamba-2 onward the two are equivalent; rereading it, you will find they are two notations for the same thing.
- [[Speculative Decoding]] —— ⚠️ Potential conflict: the gains from speculative decoding presuppose that decode is memory-bound; if SSMs turn decode into a compute-bound process, those gains will collapse.
- [[3D Parallelism]] —— A practical constraint on industrial deployment; the choice of ratio in 1:3 hybrids such as Nemotron 3 is ultimately a systems problem.
