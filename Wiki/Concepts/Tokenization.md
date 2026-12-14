---
type: concept
aliases: [Tokenization, Tokenizer]
domains: [LLM & Deep Learning]
tags: [concept, tokenization, nlp, preprocessing, efficiency]
updated: 2026-08-03
sources: 3
---

**Tokenization** is the layer that maps a raw Unicode string to a sequence of integers. Formally it is just a pair of methods `(encode, decode)`, and its only hard contract is a **strict round-trip**: encoding and then decoding must recover the original text. A tokenizer that cannot do this is simply wrong.

## Why it matters

Mathematically, a language model is a "probability distribution over sequences", and **what the atoms of a sequence are is defined by the tokenizer** - it determines the shape of the model's input space, and therefore everything else. Because attention is $O(n^2)$, the compression ratio (bytes per token) translates directly into compute: a GPT-5-class tokenizer achieves about 4 bytes/token on English, which means the attention compute for the same text drops to 1/16 of that of a byte-level scheme.

**Counterfactual**: each of the three naive schemes has a fatal flaw, which shows that "not tokenizing" is not an option.

- **Byte-level** (a clean vocab of 256) has a compression ratio of exactly 1, so sequences are 4 times longer and attention compute is **16×** higher;
- **Character-level** loses on both ends: vocab ≈ 150K (the full Unicode set), so the embedding table alone is 150K × 4096 ≈ 600 million parameters, while the compression ratio is still poor (5 tokens for one English word, where BPE needs only 1-2);
- **Word-level** vocab is unbounded, and a new word encountered at test time can only be emitted as `<UNK>`. This caps [[Perplexity]] on unknown tokens and yields a misleadingly low estimate. Moreover, in a multilingual setting, rules for segmenting "words" simply cannot be written (Chinese and Japanese have no spaces).

The real design tension is a **trilemma**: the compression ratio should be high, the vocabulary should be small (sparsity hurts learning), and adaptive computation should also be supported (1 token for a common chunk, several for a rare one, so that the interesting parts get more capacity). The three pull against one another and there is no absolute optimum - which is exactly why tokenization remains an open research problem to this day.


## Prerequisites

- **(No prerequisites - this concept is the root of the chain)**

It determines the shape of the model's input space, and **almost everything along the whole LLM line comes after it**, so there is no upstream to list here.

⚠️ Note in particular that [[Embedding]] **comes after it, not before it**: tokenization produces **discrete integer IDs**, and mapping IDs to vectors is the job of the embedding. Vocab size is a tokenization decision and embedding dimension is an architecture decision; the two are often conflated into one.

## Variants / lineage

Character / Byte / Word (three naive baselines) → **[[Byte Pair Encoding]]** (invented by Gage in 1994 for data compression, introduced into NMT by Sennrich in 2015, and made standard by the byte-level BPE of [[GPT-2]] in 2019) → tokenizer-free attempts: MEGABYTE (2023), ByT5 (2021), BLT (2024), TFREE (2024), [[H-Net (Hierarchical Network)]] (2025, currently the most promising branch).

## vs.

- **vs. [[Byte Pair Encoding]]**: Tokenization is the problem (what atoms to cut a string into), and BPE is the current default answer. BPE's `num_merges` is the knob on the "compression ratio ↔ vocabulary size" trade-off curve (32K → 200K).
- **vs. [[Word Embedding]]**: Tokenization produces **discrete integer IDs**, and only the embedding maps IDs to vectors. The two are often conflated, but vocab size is a tokenization decision and embedding dimension is an architecture decision.
- **vs. "tokenizer-free"**: A so-called tokenizer-free scheme must satisfy two non-negotiable conditions - (1) the [[Transformer]] still has to operate on some kind of "chunk" (the information density of bytes / pixels / nucleotide bases is too low for the model to learn from); (2) the chunks must be **variable-length**. So in essence these schemes are "**tokenizing covertly**": they merely learn tokenization into the network rather than eliminating it.
- **vs. the linguistic "word"**: A token is an engineering artifact, not a linguistic one. `"hello"` and `" hello"` are almost certainly two different tokens in mainstream BPE (the leading space gets absorbed), and the way numbers are split also differs across tokenizers and directly affects arithmetic ability.

## Related

- [[Byte Pair Encoding]] - the concrete algorithm and the training/encoding procedure
- [[tiktoken]] · [[minBPE]] - production-grade and teaching-grade implementations
- [[H-Net (Hierarchical Network)]] - the latest branch that learns tokenization into the network
- [[Perplexity]] - how vocabulary design contaminates this metric
- [[Transformer]] · [[FLOPs]] · [[Large Language Model]]
- [[Percy Liang]] - teaches this unit himself in CS336
- [[Finite Scalar Quantization (FSQ)]]
- [[Vision-Language Model (VLM)]]
- [[Embedding]]

## Appears in

- [[CS336 L01 - Course Overview and Tokenization]]
- [[QE Neural Networks - Week 8]] - ECE/CS 559 Fall 2026 Week 8: training and adapting foundation models (SFT / LoRA / DPO / RAG)

## Next

- [[Byte Pair Encoding]] - the current default answer; `num_merges` is the knob on the "compression ratio ↔ vocabulary size" trade-off curve.
- [[Transformer]] - downstream of tokenization: because attention is $O(n^2)$, the compression ratio translates directly into compute (4 bytes/token vs. byte-level = a 16× gap).
- [[H-Net (Hierarchical Network)]] - currently the most promising branch of the "tokenizer-free" line, but note that in essence it **learns tokenization into the network** rather than eliminating it.
