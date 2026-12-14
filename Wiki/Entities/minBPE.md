---
type: entity
category: system
aliases:
  - minBPE
domains:
  - LLM & Deep Learning
tags:
  - library
  - tokenizer
  - education
updated: 2026-06-04
sources: 1
---

A teaching library for the [[Byte Pair Encoding]] tokenizer implemented by [[Andrej Karpathy]]. It is the companion code for Zero to Hero Lecture 09, reproducing the core algorithm of [[tiktoken]] from scratch and explaining how the GPT-series tokenizers work.

## Key facts

- Pure Python implementation with no external dependencies, about 200 lines of code.
- Demonstrates the full pipeline of BPE training (from byte-pair frequency counting to vocabulary construction) and encoding / decoding.
- Includes `BasicTokenizer` (naive BPE) and `RegexTokenizer` (mimics GPT-4's regex pre-tokenization).
- Corresponds directly to the behavior of [[tiktoken]] and can be used to verify vocabularies such as cl100k_base.
- GitHub repository: `karpathy/minbpe`.

## Related

- [[Andrej Karpathy]] — author
- [[Byte Pair Encoding]] — the core algorithm implemented
- [[tiktoken]] — the corresponding production-grade library
- [[GPT-2]] — the model in which BPE was first applied at large scale
- [[nanoGPT]] — sister project that uses tiktoken for tokenization
- [[Word Embedding]] — downstream component of the tokenizer
- [[Tokenization]]

## Appears in

- [[Lecture 09 - GPT Tokenizer]]
