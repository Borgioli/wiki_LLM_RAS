---
type: source
domains: [LLM & Deep Learning]
source_path: "[[09_Let's build the GPT Tokenizer]]"
authors: Andrej Karpathy
venue: YouTube / Neural Networks Zero to Hero
date: 2024-02-20
tags: []
updated: 2026-06-04
---
## TL;DR
Implements from scratch the [[Byte Pair Encoding]] tokenizer used by the GPT series (corresponding to the [[minBPE]] library). The tokenizer is a preprocessing stage independent of the model, and many of the "weird behaviors" of LLMs (spelling errors, arithmetic failures, unfairness across languages) stem from the inherent limitations of tokenization.

## Key Contributions / Claims
- BPE algorithm: iteratively merge the most frequent byte pair until the vocabulary reaches the target size
- GPT-2 regex pre-tokenization: forces no cross-category merging at punctuation/whitespace/case boundaries, avoiding tokens that should not be merged
- Main differences between GPT-4 tiktoken and GPT-2: larger vocabulary (~100k), improved regex for handling numbers
- Design differences between SentencePiece (used by Llama) and tiktoken
- Ideal goal: remove the tokenization stage entirely and switch to byte-level Transformers

## Involves
- Entities: [[Andrej Karpathy]] · [[OpenAI]] · [[GPT-2]] · [[minBPE]] · [[tiktoken]]
- Concepts: [[Byte Pair Encoding]] · [[Vocabulary]] · [[Unicode]] · [[Tokenizer]] · [[Multimodal tokenization]]

## Related sources
- [[Lecture 07 - Building GPT from Scratch]]
- [[Lecture 08 - GPT Training Pipeline and RLHF]]
- [[Lecture 10 - Reproducing GPT-2 124M]]

> See the original for details.
