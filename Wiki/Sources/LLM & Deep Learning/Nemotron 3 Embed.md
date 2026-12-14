---
type: source
domains: [LLM & Deep Learning]
source_path: "(No raw note — release post; key points are captured in this card)"
url: https://huggingface.co/blog/nvidia/nemotron-3-embed-wins-rteb
authors: Yauhen Babakhin, Ronay Ak, Jiarui Cai, et al. (NVIDIA, 15 authors)
venue: Hugging Face Blog (NVIDIA release post)
date: 2026-07
tags: [embedding, retrieval, RAG, agentic-retrieval, NVFP4, nemotron, nvidia]
updated: 2026-07-27
aliases: [Nemotron 3 Embed, Nemotron-3-Embed]
---

## TL;DR

NVIDIA's open family of retrieval embedding models; the 8B version ranks first on the **RTEB** leaderboard. The design motivation is the **compounding cost of retrieval quality in agentic scenarios**: in multi-step agent workflows, poor retrieval leads to fetching irrelevant context, repeated re-querying, and wasted token budget, and it carries noise into subsequent reasoning steps — that is, retrieval error in agents **accumulates**, rather than being just the loss of a single recall.

## Key Contributions / Claims

- Three models covering the accuracy-efficiency curve:
  | Model | Positioning |
  |---|---|
  | Nemotron-3-Embed-**8B**-BF16 | Quality anchor, RTEB #1; accuracy-critical and high-stakes enterprise RAG |
  | Nemotron-3-Embed-**1B**-BF16 | Efficient standard model; latency- and cost-sensitive production serving |
  | Nemotron-3-Embed-**1B-NVFP4** | Blackwell-optimized 4-bit variant; ultra-high throughput, smaller GPU memory footprint |
- **32k context window** — supports retrieval over long documents, large code contexts, and multi-turn agent histories, reducing truncation.
- **Multilingual + code retrieval**; open weights, datasets, and recipes.
- **NVFP4** 4-bit deployment path (Blackwell); accompanied by NeMo AutoModel fine-tuning and distillation recipes for domain adaptation and compression.
- Evaluation covers RTEB, ViDoRe V3 Text, MMTEB Retrieval, and LongEmbed (all using mean NDCG@10); Day-0 ecosystem integration (HF, NIM microservices, vLLM).

## Related Topics

- Entities: [[NVIDIA]] · [[Nemotron]]
- Concepts: [[Embedding]] · [[Retrieval-Augmented Generation (RAG)]] · [[Quantization]] · [[Agent Loop]]
- [[Embedding]]

## Related sources

- [[NeMo AutoModel × Diffusers]] — NVIDIA release from the same period, sharing the NeMo AutoModel fine-tuning/distillation infrastructure
