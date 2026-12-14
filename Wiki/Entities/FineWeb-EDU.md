---
type: entity
category: dataset
aliases:
  - FineWeb-EDU
  - FineWeb-Edu
domains:
  - LLM & Deep Learning
tags:
  - dataset
  - pretraining
  - huggingface
updated: 2026-06-04
sources: 3
---

A high-quality educational web corpus curated and released by Hugging Face in 2024, which filters text of high educational value from Common Crawl. It is the dataset used in [[nanoGPT]] Lecture 10 to train small [[GPT-2]]-class models.

## Key facts

- Scale: about 1.3T tokens (FineWeb-EDU), plus a larger FineWeb (15T tokens) base version.
- Filtering method: an LLM assigns scores (educational quality, 1–5), content scoring 3 or above is retained, and a small classifier is then used for bulk filtering.
- Source: 96 Common Crawl snapshots (2013–2024), deduplicated, keeping the subset with high educational value.
- In [[nanoGPT]] Lecture 10, [[Andrej Karpathy]] uses this dataset to demonstrate the [[Scaling Laws]] curves for training a GPT-2-scale model from scratch.
- Hosted on the Hugging Face Hub: `HuggingFaceFW/fineweb-edu`.

## Related

- [[nanoGPT]] — teaching project that uses this dataset
- [[Andrej Karpathy]] — demonstrates this dataset in Lecture 10
- [[GPT-2]] — target model scale for training
- [[Scaling Laws]] — the law verified by experiments on this dataset
- [[Large Language Model]] — application setting for pretraining data
- [[Common Crawl]]
- [[Data Filtering]]
- [[Synthetic Data]]

## Appears in

- [[Lecture 10 - Reproducing GPT-2 124M]]
