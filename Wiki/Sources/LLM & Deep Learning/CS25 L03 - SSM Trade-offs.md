---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS25-Transformer/cs25_v6_03_ssm_tradeoffs_claude]]"
authors: Albert Gu
venue: Stanford CS25 (Transformers United) V6
date: 
tags: [course, ssm, mamba, architecture, tokenization]
updated: 2026-08-03
---

## TL;DR

Albert Gu moves the "SSM vs [[Transformer]]" trade-off entirely off the efficiency axis: the real dividing line is **the nature of the autoregressive state** -- the Transformer's [[KV Cache]] is an exact database that grows linearly with context, while the SSM's fixed-size state is a lossily compressing "brain". All known differences follow from this: SSMs are strong at statefulness and compression and weak at fine-grained recall; Transformers are truly strong only when "the data is already at the right level of abstraction" (i.e., it has been tokenized). The conclusion is that compression is not a flaw but an **inductive bias**, with the HNet experiments as evidence.

## Key Contributions / Claims

- **"Efficiency is a red herring"**: O(N) vs O(N²) is only the surface. Some tasks inherently require quadratic attention, in which case O(N²) is simply the cost that has to be paid; the real question in architecture choice is "whether every FLOP is being put to good use".
- **The three ingredients of SSMs** (none of them first introduced by Mamba, but Mamba can be seen as the first model to combine all three systematically): state size expansion (scalar input → 64–128-dimensional hidden state, about 100×), selectivity (A and B are functions of $x_t$, so what to remember can be decided based on semantics), and efficient parallel training (Mamba uses an associative scan; Mamba-2 switches to chunked matmul to align with GPUs).
- **The optimal hybrid ratio of SSM:attention is ≈ 3:1–10:1**, and this optimum is derived **from a perplexity rather than an efficiency standpoint** -- even if you do not care about speed, you should still include more linear layers. Several independent research groups reach consistent conclusions.
- **Hard evidence from byte-level experiments**: on byte-level LM, global attention with **2 times** the compute of Mamba still loses to Mamba; on DNA (matched compute/params), Mamba is about **3× more data-efficient**. This is a gap in modeling capability, not in efficiency.
- **Two heuristics for judging whether a Transformer is suitable**: ① whether every token is worth caching in full; ② whether "attending to only one token" (the hard attention approximation) is semantically meaningful on that data. Characters / base pairs satisfy neither.
- **[[Byte Pair Encoding]] is not merely an efficiency device for Transformers but a modeling prerequisite**: the same applies to ViT patching. A Transformer is "beholden to the tokens it's given" and cannot change the meaning of a token on its own.
- **HNet's key ablation (the most elegant point of this lecture)**: even though HNet's outer layers only see BPE tokens (already at a high semantic granularity), swapping the encoder/decoder from a pure Transformer to Mamba still yields a significant improvement -- showing that the advantage of SSMs is not just being "suited to low-resolution raw data", but that they **carry an inductive bias toward compression**, which is a functional advantage when abstractions need to be generated.
- Industrial adoption is already a fact: Jamba / Zamba / Samba, Hunyuan, the latest [[Qwen Team]] series, Kimi Linear, the new version of OLMo, and [[NVIDIA]] NeMo-Megatron 3 are all hybrids, mostly based on Mamba-2 or gated DeltaNet.

## Involves

- Entities: [[Carnegie Mellon University]] · [[Stanford University]] · [[Qwen Team]] · [[NVIDIA]] · [[Andrej Karpathy]]
- Concepts: [[Transformer]] · [[KV Cache]] · [[Byte Pair Encoding]] · [[Large Language Model]] · [[Mechanistic Interpretability]]
- [[Albert Gu]]
- [[H-Net (Hierarchical Network)]]
- [[Mamba]]
- [[State Space Model (SSM)]]

## Related sources

- Adjacent lectures in the same course: [[CS25 L02 - JEPA and World Models]] · [[CS25 L04 - Ultra-Scale Training and 5D Parallelism]]
- [[CS336 Guest - Dan Fu Inference Systems and Recurrent Transformers]] (the inference-side view of recurrent / linear architectures, complementary to this lecture's autoregressive state framework)
- [[CS336 L01 - Course Overview and Tokenization]] (Percy also cites H-Net when discussing a tokenizer-free future; can be read alongside the HNet section of this lecture)
- [[Lecture 09 - GPT Tokenizer]] (Karpathy's implementation view of BPE)

> For details, see the original: `source_path`.
