---
type: entity
category: system
aliases:
  - tiktoken
domains:
  - LLM & Deep Learning
tags:
  - library
  - tokenizer
  - openai
updated: 2026-06-04
sources: 2
---

A [[Byte Pair Encoding]] tokenizer library officially open-sourced by [[OpenAI]], used by [[GPT-2]], the GPT-3.5 series, and the GPT-4 series. Its core logic is implemented in Rust with a Python wrapper, and it is roughly 3–6 times faster than pure Python implementations.

## Key facts

- Supports multiple encoders: `gpt2` (50,257 tokens), `cl100k_base` (GPT-3.5/4, 100,277 tokens), and `o200k_base` (GPT-4o, 200,019 tokens).
- Provides the convenient `encoding_for_model()` interface, which automatically selects the encoder based on the model name.
- [[minBPE]] reproduces its core BPE algorithm from a teaching perspective, including the regex pre-tokenization logic.
- [[nanoGPT]] uses tiktoken for data preprocessing and for tokenization at inference time.
- GitHub repository: `openai/tiktoken`, MIT license.

## Related

- [[OpenAI]] — developing organization
- [[GPT-2]] — the first series to use this encoder
- [[Byte Pair Encoding]] — underlying algorithm
- [[minBPE]] — teaching-grade reproduction
- [[nanoGPT]] — teaching project that uses tiktoken
- [[Andrej Karpathy]] — in-depth analysis of tiktoken in Zero to Hero Lecture 09
- [[Tokenization]]

## Appears in

- [[Lecture 09 - GPT Tokenizer]]
