---
type: concept
aliases: [Embedding, Vector Embedding, Text Embedding]
domains: [LLM & Deep Learning, Interview Prep]
tags: [concept, representation, retrieval, similarity]
updated: 2026-08-03
sources: 2
---
An **embedding** maps discrete objects (words, sentences, documents, images, actions) to dense vectors such that **geometric proximity corresponds to semantic relatedness**: similar things lie close together in vector space.

## Why It Matters

It turns "similarity" from a symbol-matching problem into a distance-computation problem, which can therefore be indexed, searched approximately, and batched in parallel.

**Counterfactual**: without embeddings, [[Retrieval-Augmented Generation (RAG)]] could only fall back on keyword retrieval (rephrase the query and nothing is found); [[CLIP]]-style cross-modal alignment would be out of the question (images and text must land in the same space to be compared); and clustering, deduplication (the semantic deduplication layer of [[Data Deduplication]]), and recommendation would all lose their common foundation.


## Prerequisites

- [[Tokenization]] → (this concept)

⚠️ **The direction is easy to get backwards**: tokenization first splits text into discrete integer IDs, and only then does embedding turn the IDs into vectors. Vocabulary size is a tokenization decision; embedding dimension is an architecture decision. The two are chained together but solve completely different problems, and are often conflated into one thing.

## Variants / Lineage

- **Word level** → [[Word Embedding]] (word2vec / GloVe): static, one vector per word, unable to handle polysemy.
- **Context-dependent** → the hidden states of a [[Transformer]]: the same word has different vectors in different sentences, which solves the polysemy problem, but there is no settled answer as to which layer to take or how to pool into a sentence vector.
- **Dedicated sentence/document-level models**: trained on retrieval data with contrastive learning ([[Contrastive Learning]]), directly optimizing "query-document" cosine similarity rather than obtaining it as an incidental by-product. These models are the components actually used in the RAG stack.
- **Cross-modal** → [[CLIP]]: projects images and text into the same space, making "search images with text" a vector operation.

## vs.

- **vs. [[Representation Learning]]**: the latter is the umbrella term for **the act of learning representations** (including paradigms such as [[Self-Supervised Learning]] and [[JEPA (Joint Embedding Predictive Architecture)]]); embedding refers specifically to the **product**, the vector that can be used directly to compute distances. The product of representation learning is not necessarily used for retrieval, whereas the definition of embedding includes the requirement that "distance is meaningful".
- **vs. [[Tokenization]]**: tokenization splits text into discrete ids; embedding turns ids into vectors. The former determines the vocabulary and the compression ratio; the latter determines the semantic geometry. The two are chained together but solve completely different problems.
- **vs. [[Word Embedding]]**: the latter is the earliest and narrowest branch of the former. In modern usage, "embedding" usually means sentence/document level, not word2vec.

## Related

- [[Word Embedding]] · [[Contrastive Learning]] · [[CLIP]]
- [[Retrieval-Augmented Generation (RAG)]] -- the most important downstream use
- [[Representation Learning]] · [[Tokenization]] · [[Transformer]]
- [[Variational Autoencoder (VAE)]]

## Appears in

- [[Nemotron 3 Embed]]
- [[QE Neural Networks - Week 4]] -- ECE/CS 559 Fall 2026 Week 4: representation learning (contrastive learning / transfer / CLIP)

## Next

- [[Word Embedding]] -- the earliest and narrowest branch; only by comparing against it can you see what "context-dependent" solved (polysemy).
- [[Contrastive Learning]] -- how modern sentence/document-level embeddings are actually trained: directly optimizing query-document similarity rather than obtaining it as an incidental by-product.
- [[Retrieval-Augmented Generation (RAG)]] -- the most important downstream use, and where the requirement that "distance is meaningful" is put to the test.
