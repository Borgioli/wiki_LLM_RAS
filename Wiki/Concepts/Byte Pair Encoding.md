---
type: concept
aliases:
  - Byte Pair Encoding
  - BPE
  - Vocabulary
  - Tokenizer
  - Unicode
  - Multimodal tokenization
domains:
  - LLM & Deep Learning
tags: []
updated: 2026-08-03
sources: 5
---

**Byte Pair Encoding (BPE)** is the subword tokenization algorithm used by mainstream [[Large Language Model]] tokenizers: starting from a character-level or byte-level vocabulary, it iteratively counts the frequency of adjacent token pairs and merges the most frequent pair into a new token, until the vocabulary reaches the target size.

## Why It Matters

BPE strikes a balance between character granularity (covers all input, no OOV problem) and word granularity (represents common words efficiently), and is the core algorithm of the GPT-series and LLaMA-series tokenizers. Vocabulary size (typically 32k–128k) directly affects model sequence length, the number of embedding matrix parameters, and cross-lingual representation capability. [[Andrej Karpathy]]'s [[minBPE]] project implements BPE from scratch in minimal Python and is an authoritative introductory resource for understanding tokenizers; [[tiktoken]] is [[OpenAI]]'s high-performance BPE implementation (Rust backend).


## Prerequisites

- [[Tokenization]] → (this concept)

A single prerequisite that cannot be skipped: BPE is **one answer to the problem**, not the problem itself. Only after seeing the respective fatal flaws of the three naive schemes byte / character / word (compression ratio of 1, a 150K vocab, `<UNK>` artificially lowering [[Perplexity]]) can you understand what BPE's merge rule is trading off.

## Variants / Lineage

- **Byte-level BPE**: starts from the 256 raw bytes rather than Unicode characters, so it is inherently free of OOV; [[GPT-2]] was the first to adopt it; all modern GPT-series models carry on this design.
- **WordPiece**: the variant used by BERT; its merge strategy is based on maximizing language model likelihood rather than frequency counts.
- **SentencePiece (Unigram LM)**: based on a Unigram language model rather than greedy merging, supports multiple languages, used by T5 / LLaMA.
- **[[tiktoken]]**: [[OpenAI]]'s production-grade BPE implementation, supporting multiple encoding schemes such as `cl100k_base` (the GPT-4 vocabulary).

## vs.

- **vs. [[Word Embedding]]**: BPE decides "which tokens make up the vocabulary" (tokenization); word embedding maps these token IDs to continuous vectors (representation). The two are modules connected in series in the pipeline.
- **vs. character-level tokenization**: character-level sequences are longer (wasting context window), and individual characters have no standalone semantics; BPE reduces sequence length by merging common subwords while preserving semantic units.
- **vs. word-level tokenization**: word-level has the OOV problem (rare words and new words cannot be handled) and requires a huge vocabulary; BPE subwords can be combined to represent any word, giving a more compact vocabulary.

## Related

- [[Word Embedding]]
- [[tiktoken]]
- [[minBPE]]
- [[Andrej Karpathy]]
- [[GPT-2]]
- [[OpenAI]]
- [[Large Language Model]]
- [[Causal Language Model]]
- [[FineWeb-EDU]]
- [[nanoGPT]]
- [[Albert Gu]]
- [[H-Net (Hierarchical Network)]]
- [[Percy Liang]]
- [[State Space Model (SSM)]]
- [[Tokenization]]

## Appears in

- [[Lecture 08 - GPT Training Pipeline and RLHF]]
- [[Lecture 09 - GPT Tokenizer]]
- [[QE Neural Networks - Week 7]] -- ECE/CS 559 Fall 2026 Week 7: Transformers and Foundation Models

## Next

- [[Transformer]] -- the consumer of tokens; engineering facts such as `"hello"` and `" hello"` being two different tokens all show their consequences here.
- [[Embedding]] -- the next stop: how discrete IDs become vectors.
- [[Perplexity]] -- ⚠️ comparing perplexity across tokenizers is invalid, because the token counts in the denominator differ.
