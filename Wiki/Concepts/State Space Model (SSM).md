---
type: concept
aliases: [State Space Model, SSM, linear recurrent model]
domains: [LLM & Deep Learning]
tags: [concept, architecture, sequence-model, ssm, linear-attention]
updated: 2026-08-03
sources: 6
---
A **State Space Model (SSM)** is a class of sequence models that advance a **fixed-size hidden state** via a **linear recurrence**: `h_t = A·h_{t-1} + B·x_t`, `y_t = C·h_t`, with no nonlinearity inside the recurrence. The positioning [[Albert Gu]] gives in CS25 is not "a faster [[Transformer]]" but rather **a different kind of autoregressive state**: a Transformer's state is the [[KV Cache]], which grows linearly with context (an exact database), whereas an SSM's state is a lossy summary that compresses the entire history into a fixed dimension (a brain).

## Why It Matters

- **All the differences follow from one framework**: the nature of the state determines efficiency, capabilities and inductive bias. Fixed state ⇒ O(1) single-step inference, O(1) memory, naturally suited to streaming and long-horizon agents; it also ⇒ inevitably weak **exact retrieval** such as needle-in-a-haystack and associative recall, because the capacity ceiling is the state size.
- **Counterfactual**: without the SSM line of work, any data where "not every token deserves to be cached in full" could only be force-fed to attention. Measurements on byte-level LMs show that **global attention with 2x the compute still loses to Mamba**, and on DNA (matched compute/params) the gap is about **3× in data efficiency**: this is a gap in modeling ability, not in efficiency. Meanwhile, for KV cache pressure at long context, we would be left only with patches that "save within the original dimensions", such as [[Grouped-Query Attention (GQA)]] / [[Multi-head Latent Attention (MLA)]] / [[Sliding Window Attention (SWA)]], with no option of "replacing the cache with a fixed-length state".
- **Compression is an inductive bias, not a defect**: the ablations in [[H-Net (Hierarchical Network)]] show that even when the outer layers only see BPE tokens (already a highly semantic granularity), switching the encoder/decoder from a pure Transformer to [[Mamba]] still gives a significant improvement, which indicates that the advantage does not come solely from "processing low-resolution raw data".
- Albert Gu's concluding line: **efficiency is a red herring**. The real question is whether "every FLOP is spent where it counts", not O(N) vs O(N²).


## Prerequisites

- [[KV Cache]] → [[Linear Attention]] → (this concept)

[[Linear Attention]] is a necessary prerequisite: since Mamba-2, SSMs and linear attention have been shown to be **two ways of writing the same mathematical structure** (linear attention + per-position forget gate). Only after first walking through the step "throw away softmax and you get an RNN" does the "fixed-size state" on this page stop looking like a design conjured out of thin air and become the natural endpoint of the same line of reasoning.

⚠️ Albert Gu's concluding line is worth remembering up front: **efficiency is a red herring**. The real question is whether every FLOP is spent where it counts, not $O(N)$ vs $O(N^2)$.

## Variants / Lineage

None of the three ingredients is a new invention; Mamba is the first model to systematically combine all three: **large state size** (scalar input → 64-128-dimensional hidden state, about 100×), **selectivity** (A and B are functions of $x_t$, deciding what to remember based on semantics), and **efficient parallel training** (associative scan → chunked matmul).

S4 (fixed A/B) → [[Mamba]] (selectivity) → Mamba-2 (chunked matmul, equivalent to [[Linear Attention]] + per-position forget gate $\gamma_t$) → Mamba-3; side branches: DeltaNet → Gated DeltaNet (+$\beta_t$ input gate and erase projector), RetNet ($\gamma$ does not depend on t), xLSTM, TTT. Albert Gu's off-record judgment: Mamba-2 is faster and slightly weaker, gated DeltaNet is stronger and slightly slower, and the two are currently the most tried-and-true choices.

## vs.

- **vs. [[Transformer]]**: it is not "linear vs quadratic" but "lossy compression vs exact database". The Transformer's strength (exact recall) and its Achilles' heel (beholden to the tokens it's given, performance drops at byte/base level) are two sides of the same coin.
- **vs. [[Linear Attention]]**: mechanistically they are almost interchangeable today, since Mamba-2 is just linear attention with $\gamma_t$ added. The difference lies in origin and narrative: SSMs are derived from continuous systems / state space theory, while linear attention is derived from the associativity of $QK^\top V = Q(K^\top V)$. CS336 and CS25 present two derivation paths to the same family of models.
- **vs. [[Sliding Window Attention (SWA)]]**: both make the cache independent of the sequence length S, but SWA is a **hard truncation** (information outside the window is completely unreachable), whereas SSM is **lossy retention** (the whole history is compressed into the state, only with insufficient precision).
- **vs. [[Grouped-Query Attention (GQA)]] / [[Multi-head Latent Attention (MLA)]]**: the latter two still save dimensions within the KV cache data structure, while SSM replaces the data structure outright; accordingly, the cost changes from "slightly less expressiveness" to "a hard cap on retrieval ability".

## Related

- [[Mamba]] · [[Linear Attention]] · [[Albert Gu]] · [[Dan Fu]]
- [[KV Cache]] · [[Inference Efficiency]] · [[Transformer]]
- [[H-Net (Hierarchical Network)]] · [[Byte Pair Encoding]] · [[Tokenization]]

## Appears in

- [[CS25 L03 - SSM Trade-offs]]
- [[CS336 L04 - Attention Alternatives and MoE]]
- [[CS336 Guest - Dan Fu Inference Systems and Recurrent Transformers]]

## Next

- [[Mamba]]: the first model to systematically combine large state + selectivity + efficient parallel training.
- [[H-Net (Hierarchical Network)]]: a strong piece of corroborating evidence: even when the outer layers only see BPE tokens, switching the encoder/decoder to Mamba still gives a significant improvement, showing that the advantage does not come solely from processing low-resolution raw data.
- [[Grouped-Query Attention (GQA)]]: the contrasting route: saving within the original dimensions vs. replacing the cache with a fixed-length state.
