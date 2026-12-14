---
type: concept
aliases:
  - Causal Language Model
  - Causal Language Modeling
  - Next-Token Prediction
domains:
  - LLM & Deep Learning
tags: []
updated: 2026-11-02
sources: 3
---

**Causal Language Modeling (CLM)** is an autoregressive pretraining objective: when predicting the $t$-th token, the model can see only the history tokens at positions $1$ through $t-1$ (enforced by a **causal mask**) and cannot see future tokens, and it thereby learns the conditional probability distribution of language $P(x_t | x_1, \ldots, x_{t-1})$. This is the pretraining objective of the GPT family of [[Large Language Model]]s.

## Why It Matters

The causal language modeling objective is simple, scalable, and naturally suited to **generative tasks**: the decoding scheme is fully aligned between training and inference (autoregressive, token-by-token generation). Models such as [[GPT-2]] and [[nanoGPT]] are all built around CLM. Combined with [[Scaling Laws]], a model pretrained on large-scale text data (such as [[FineWeb-EDU]]) acquires powerful language understanding and generation abilities, which form the foundation for [[Post-Training]] steps such as [[RLHF]] and [[Supervised Fine-Tuning]].


## Prerequisites

- [[Tokenization]] → [[Transformer]] → (this concept)

The two prerequisites supply, respectively, the **atoms of the sequence** and the **architecture for the sequence**; this page adds only one thing: the **causal mask**. It is so small that it looks like an implementation detail, yet its consequences are enormous: the decoding scheme is fully aligned between training and inference (both are autoregressive and token by token), which is exactly why CLM can scale while BERT-style MLM cannot generate directly.

## Variants/Lineage

- **Purely autoregressive (Decoder-only)**: e.g. the GPT family, using only causal attention; this is the current mainstream LLM architecture.
- **Encoder-Decoder (Seq2Seq)**: e.g. T5, where the Encoder uses bidirectional attention and the Decoder uses causal attention; suited to conditional generation tasks such as translation and summarization.
- **Masked Language Modeling (MLM)**: adopted by BERT, which randomly masks some tokens and then predicts them, with the model able to see bidirectional context; not suited to direct generation, but strong at representation learning.
- **Prefix LM**: the prefix uses bidirectional attention (like an encoder), while the continuation uses causal attention; balances understanding and generation (e.g. some variants of PaLM).

## vs.

- **vs. Masked Language Modeling (BERT-style)**: MLM can see bidirectional context and has strong representational power but does not directly support generation; CLM is unidirectional but generates fluently, and is the current LLM mainstream.
- **vs. [[Causal Language Model]] and [[Chain-of-Thought]]**: CoT operates within the CLM framework, using autoregression to generate a reasoning chain step by step; CLM is the mechanism, and CoT is a reasoning strategy built on top of it.
- **vs. [[Diffusion Policy]] (generative modeling comparison)**: CLM generates autoregressively token by token and suits discrete sequences; Diffusion generates by parallel denoising and suits continuous actions; the choice of action head in a [[Vision-Language-Action Model (VLA)]] requires a trade-off between the two.

## Related

- [[Large Language Model]]
- [[Transformer]]
- [[GPT-2]]
- [[nanoGPT]]
- [[Andrej Karpathy]]
- [[FineWeb-EDU]]
- [[Word Embedding]]
- [[Byte Pair Encoding]]
- [[tiktoken]]
- [[Flash Attention]]
- [[Layer Normalization]]
- [[RLHF]]
- [[Supervised Fine-Tuning]]
- [[Post-Training]]
- [[Scaling Laws]]
- [[Chain-of-Thought]]
- [[Self-Supervised Learning]]

## Appears in

- [[Lecture 07 - Building GPT from Scratch]]
- [[Proving and Improving the PRH with JEPAs]] - decomposes the next-token loss into a "prediction term + log-partition anti-collapse term" and reads it as a **bad-view JEPA**: the positive pair is the prefix and continuation of the same document, connecting texts by wording rather than by world state; the optimal solution is identifiable only up to $GL(k)$. On the same corpus, it needs 42 times more samples to reach the cross-modal alignment of a good-view JEPA.

## Next

- [[Large Language Model]] - the form it takes once scale is added.
- [[KV Cache]] - a direct dividend of the causal mask: the K/V of already generated tokens never change, so they can be cached. **The legitimacy of caching comes from here.**
- [[Chain-of-Thought]] - the other side of the same dividend: generated tokens flow back into the context, so writing more tokens amounts to doing more computation.
