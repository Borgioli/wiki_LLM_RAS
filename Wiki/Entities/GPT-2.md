---
type: entity
category: system
aliases:
  - GPT-2
domains:
  - LLM & Deep Learning
tags:
  - language-model
  - transformer
  - openai
updated: 2026-06-04
sources: 8
---

A decoder-only [[Transformer]] language model released by [[OpenAI]] in 2019, with parameter counts ranging from 124M to 1.5B. It is one of the foundational milestones of the modern autoregressive LLM architecture.

## Key facts

- Architecture: a decoder-only [[Transformer]], trained with the [[Causal Language Model]] objective (next-token prediction).
- Vocabulary: 50,257 tokens, using [[Byte Pair Encoding]]; corresponds to the `gpt2` encoder in [[tiktoken]].
- Scale: 4 versions (124M / 355M / 774M / 1558M, which are the corrected canonical parameter counts; OpenAI's original table listed them as 117M/345M/762M/1542M), trained on the 40GB WebText corpus.
- At release, OpenAI staged the rollout on the grounds that the model was "too dangerous", sparking discussion about AI safety.
- [[Andrej Karpathy]]'s [[nanoGPT]] takes GPT-2 124M as its reproduction target; it is one of the open-weight models most frequently cited in teaching.
- The weights are fully open-sourced and hosted on Hugging Face.

## Related

- [[OpenAI]] — releasing organization
- [[Transformer]] — underlying architecture
- [[nanoGPT]] — educational reproduction repository
- [[tiktoken]] — companion tokenizer
- [[Byte Pair Encoding]] — tokenization algorithm
- [[Causal Language Model]] — training objective paradigm
- [[Scaling Laws]] — research direction driven by the GPT series
- [[RLHF]] — alignment technique pursued after GPT-2
- [[CLIP]]
- [[Common Crawl]]
- [[Data Filtering]]
- [[MMLU]]
- [[Perplexity]]
- [[Tokenization]]

## Appears in

- [[Lecture 09 - GPT Tokenizer]]
- [[Lecture 10 - Reproducing GPT-2 124M]]
