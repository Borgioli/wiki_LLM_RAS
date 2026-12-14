---
type: entity
category: system
aliases:
  - LLaMA
  - Llama
  - LLaMA-65B
domains:
  - LLM & Deep Learning
tags: []
updated: 2026-06-08
sources: 13
---

**LLaMA** is a family of open-source (open-weight) [[Large Language Model]]s released by [[Meta AI]]. It achieves strong performance by training relatively small parameter counts on more tokens, and it has greatly advanced the open-weight LLM ecosystem and community fine-tuning research.

## Key facts

- **Empirical evidence for tokens > parameters**: in [[Lecture 08 - GPT Training Pipeline and RLHF]] (Karpathy, "State of GPT"), **LLaMA-65B outperforms GPT-3 175B with fewer parameters**, representative evidence that "the number of training tokens matters more than the number of parameters" (echoing [[Chinchilla Scaling]]).
- **Open weights**: in contrast to closed-source frontier models, LLaMA weights are downloadable, which has spawned a large body of [[Supervised Fine-Tuning]] / [[LoRA]] fine-tuning and local deployment work.
- **Lineage**: LLaMA → Llama 2 → Llama 3 and further iterations; Llama 3 and others use [[RLHF]] alternatives such as DPO in [[Post-Training]].
- **Architecture**: a standard decoder-only [[Transformer]] ([[Causal Language Model]]) with common improvements such as RoPE, RMSNorm, and SwiGLU.

## Related

- [[Meta AI]]
- [[Large Language Model]]
- [[Transformer]]
- [[Chinchilla Scaling]]
- [[Scaling Laws]]
- [[Supervised Fine-Tuning]]
- [[LoRA]]
- [[RLHF]]
- [[GPT-2]]
- [[Common Crawl]]
- [[Data Deduplication]]
- [[Data Filtering]]
- [[DeepSeek-V3]]
- [[Direct Preference Optimization (DPO)]]
- [[Fair Use]]
- [[GPU Interconnect]]
- [[Gated Linear Unit (GLU)]]
- [[Grouped-Query Attention (GQA)]]
- [[LLaVA]]
- [[Proximal Policy Optimization (PPO)]]

## Appears in

- [[Lecture 08 - GPT Training Pipeline and RLHF]]
