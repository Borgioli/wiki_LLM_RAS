---
type: concept
aliases:
  - Large Language Model
  - LLM
  - Language Model
  - Pretraining
domains:
  - Podcasts
  - LLM & Deep Learning
tags: []
updated: 2026-08-03
sources: 22
---

A **Large Language Model (LLM)** is a large-scale [[Transformer]] model pretrained on massive amounts of text with a next-token prediction objective. By learning the distribution of language at scales of billions to trillions of parameters, LLMs exhibit emergent abilities such as language understanding, code generation and logical reasoning, and have become a foundational component of contemporary AI applications.

## Why It Matters

LLMs are the technology node with the steepest capability curve in modern AI:

- **Emergent abilities**: Driven by [[Scaling Laws]], increasing model size brings qualitative change. The leap from [[GPT-2]] to [[OpenAI o1]] demonstrates the potential of next-token prediction as a general-purpose learning objective (see [[Andrej Karpathy]]'s nn-zero-to-hero series).
- **Foundation model paradigm**: Pretrain once, then adapt to downstream tasks with [[Supervised Fine-Tuning]] (SFT) + [[RLHF]] + [[Post-Training]], greatly lowering the barrier to AI applications.
- **Execution engine of the [[Agent Loop]]**: Combined with [[Tool Use]], [[Model Context Protocol]] and the like, the LLM becomes the core reasoning module of agent systems (see [[Claude Code]]).
- **Critical perspective**: LLM training is extremely costly (energy/carbon emissions), and data collection involves the exploitation of annotation workers' emotional labor; the fluency of the output can mask hallucinations and gaps in knowledge, creating a risk of "emotional erosion" (users over-relying on AI and mistakenly trusting its emotional feedback).


## Prerequisites

- [[Transformer]] → [[Causal Language Model]] → [[Scaling Laws]] → (this concept)

Each of the three covers one piece: [[Transformer]] is the architecture, [[Causal Language Model]] is the training objective (why predicting only the next token is enough), and [[Scaling Laws]] is **why it is worth making it big**. Without Scaling Laws, an "LLM" is just "a somewhat larger Transformer", and one cannot see why the whole field changed direction after 2020.

## Variants/Lineage

- **Base pretrained models**: [[Causal Language Model]] pretraining on large-scale corpora, e.g. [[GPT-2]]; data quality is crucial (see [[FineWeb-EDU]]).
- **Instruction-Tuned / Chat models**: Aligned via [[Supervised Fine-Tuning]] + [[RLHF]] so that they can follow instructions, e.g. GPT-4 and the Claude series ([[Anthropic]]).
- **Reasoning models**: Extend the reasoning chain ([[Chain-of-Thought]]) through [[Test-Time Compute]]; representatives: [[OpenAI o1]], [[DeepSeek-R1]] (trained with [[GRPO]]).
- **Multimodal LLM**: Inputs extend to images/video/audio, evolving toward the [[Vision-Language-Action Model (VLA)]].
- **Open-source LLMs**: [[EleutherAI]], [[DeepSeek-R1]] and others advance reproducible research and lower the barrier to entry.
- **Core technical components**: [[Byte Pair Encoding]] (tokenization, see [[minBPE]], [[tiktoken]]), [[Layer Normalization]], [[Flash Attention]], [[Mixed Precision Training]], [[ZeRO Optimization]].

## vs.

- **vs. [[Transformer]]**: The Transformer is the underlying architecture of the LLM (attention mechanism + feed-forward layers); an LLM is a system obtained by scaling up training on this architecture, so the LLM is one applied form of the Transformer.
- **vs. [[AGI]]**: The LLM is currently the strongest candidate on the path to AGI, but existing LLMs lack properties that AGI requires, such as continual learning, embodied action and long-term memory.
- **vs. [[Vision-Language-Action Model (VLA)]]**: The VLA is a variant that extends the LLM toward embodied action; by adding a vision encoder and an action output head, it transfers the LLM's language reasoning to physical manipulation. The LLM is its language-reasoning backbone.
- **vs. [[World Model]]**: LLMs mainly model the distribution of language/text; World Models model the dynamics of physical states. The two are converging (video + language pretrained models).

## Related

- [[Transformer]]
- [[Scaling Laws]]
- [[GPT-2]]
- [[OpenAI o1]]
- [[DeepSeek-R1]]
- [[Andrej Karpathy]]
- [[Anthropic]]
- [[OpenAI]]
- [[EleutherAI]]
- [[Lilian Weng]]
- [[RLHF]]
- [[Supervised Fine-Tuning]]
- [[Post-Training]]
- [[Chain-of-Thought]]
- [[Test-Time Compute]]
- [[Flash Attention]]
- [[Mixed Precision Training]]
- [[Byte Pair Encoding]]
- [[Causal Language Model]]
- [[FineWeb-EDU]]
- [[AGI]]
- [[AI Safety]]
- [[Vision-Language-Action Model (VLA)]]
- [[Tool Use]]
- [[Agent Loop]]
- [[Common Crawl]]
- [[Data Deduplication]]
- [[Data Mixing]]
- [[Fair Use]]
- [[In-Context Learning]]
- [[Med-PaLM]]
- [[Mid-Training]]
- [[Percy Liang]]
- [[Perplexity]]
- [[Retrieval-Augmented Generation (RAG)]]
- [[Reversal Curse]]
- [[The Bitter Lesson]]
- [[Tokenization]]
- [[vLLM]]
- [[Eureka]]
- [[Human-Robot Collaboration (HRC)]]
- [[Vision-Language Model (VLM)]]
- [[Voyager]]
- [[Claude (Anthropic)|Claude]]

## Appears in

- [[Lecture 02 - makemore Bigram Language Model]]
- [[Overthink Ep145 - AI Chatbots]]
- [[Transformer Math 101 (Source Card)]]
- [[Overthink Ep122 - Writing]]
- [[Overthink Ep156 - Marcuse One-Dimensional Man]]
- [[Overthink Ep164 - Haraway Cyborg Manifesto]]

## Next

- [[Post-Training]] -- All the work between a pretrained checkpoint and a usable product; this page is only the starting point, and alignment is the bulk of productization.
- [[Test-Time Compute]] -- The second capability curve: no added parameters or data, trading inference-time compute for quality.
- [[Agent Loop]] -- The form the LLM takes once embedded as a reasoning engine in an outer loop, and also the skeleton of products such as [[Claude Code]].
