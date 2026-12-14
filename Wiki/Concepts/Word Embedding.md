---
type: concept
aliases:
  - Word Embedding
  - one-hot encoding
  - Bengio et al. 2003
  - Neural Probabilistic Language Model
domains:
  - LLM & Deep Learning
tags: []
updated: 2026-06-04
sources: 3
---

**Word Embedding** is a trainable lookup table (embedding matrix) that maps discrete vocabulary tokens into a continuous vector space. It is a fundamental component of the input layer of a [[Large Language Model]], enabling neural networks to process symbolic language input.

## Why It Matters

Language consists of discrete symbols, whereas neural networks process continuous tensors. Word embeddings are the bridge between these two worlds: by mapping each token ID to a $d_{model}$-dimensional vector, semantically similar words lie closer together in the embedding space, and the model can generalize to similar contexts. The embedding matrix of a modern LLM typically has a dimension of 512–8192, its parameter count makes up a considerable share of the total, and it often shares weights with the output layer (unembedding matrix) (**weight tying**). [[Andrej Karpathy]]'s [[makemore]] series starts from a character-level bigram model and gradually introduces the concept of word embeddings.

## Variants/Genealogy

- **Static word embeddings (Word2Vec / GloVe)**: pretrained once and fixed at inference time, not varying with context; they have been superseded by contextual embeddings.
- **Contextual Embedding**: every layer of a [[Transformer]] updates the token representations, and the final hidden state is the context-dependent word embedding; this is the standard form in modern LLMs.
- **Positional Embedding**: word embeddings themselves carry no positional information; positional encodings (absolute/relative/RoPE) must be added for the model to perceive sequence order.
- **Byte-level embeddings**: some models (such as ByT5) build embeddings at the byte level, bypassing [[Byte Pair Encoding]] tokenization.
- **Weight Tying**: the input embedding matrix and the output unembedding matrix share parameters, reducing the parameter count and improving training stability (adopted by [[GPT-2]]).

## vs.

- **vs. [[Byte Pair Encoding]]**: BPE is the tokenization algorithm that determines "which tokens are in the vocabulary"; word embedding is the lookup table that maps these token IDs to continuous vectors. The two are applied in series.
- **vs. One-Hot encoding**: One-Hot is a discrete, high-dimensional, sparse representation that cannot capture semantic similarity; word embedding is a low-dimensional, dense representation that can learn semantic structure during training.

## Related

- [[Byte Pair Encoding]]
- [[Transformer]]
- [[Large Language Model]]
- [[GPT-2]]
- [[nanoGPT]]
- [[makemore]]
- [[Andrej Karpathy]]
- [[Causal Language Model]]
- [[Layer Normalization]]
- [[tiktoken]]
- [[Tokenization]]
- [[Embedding]]

## Appears in

- [[Lecture 03 - makemore MLP Language Model]]
