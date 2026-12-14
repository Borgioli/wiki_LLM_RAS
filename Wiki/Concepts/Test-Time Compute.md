---
type: concept
aliases:
  - Test-Time Compute
  - Test-Time Compute Scaling
  - Beam Search
domains: [LLM & Deep Learning, Podcasts, Blog]
tags: []
updated: 2026-08-03
sources: 8
---

**Test-Time Compute** refers to a class of techniques that dynamically allocate extra compute at model inference time to improve output quality, including multi-sample generation, sequential self-revision, explicit search (beam search), and thinking-heavy inference (having the model generate a long reasoning chain before outputting the answer). Unlike training-time [[Scaling Laws]], it can continue to improve performance after the model parameters are fixed.

## Why It Matters

In an interview, [[Jensen Huang]] listed test-time scaling as the fourth trajectory of compute demand growth, following pre-training, post-training, and agents. The emergence of [[OpenAI o1]] and [[DeepSeek-R1]] showed that on math, code, and scientific reasoning tasks, allocating more inference compute can substantially outperform single-step models with the same parameter count. This opens up an engineering route of "trading more inference time for higher accuracy", with far-reaching implications for both [[AI Safety]] and the frontier of AI capabilities; [[Lilian Weng]] gives a systematic survey in her blog.


## Prerequisites

- [[Scaling Laws]] → [[Chain-of-Thought]] → (this concept)

[[Scaling Laws]] is the necessary frame of reference: the whole point of this page is that it is a **second, orthogonal scaling axis**. Without first knowing what training-side scaling looks like (the power-law allocation of parameters/data/compute), one cannot appreciate why "gaining capability without touching the weights" deserves to be a separate route of its own.

## Variants / Lineage

- **Parallel sampling + voting**: generate N responses to the same input, then select the best one via [[Self-Consistency]] (majority voting) or reward model scoring.
- **Sequential self-revision (Self-Refinement)**: the model critiques and corrects its own output over multiple rounds, progressively approaching the correct answer.
- **Beam Search + [[Process Reward Model]]**: use a PRM to score intermediate steps of the reasoning chain, guiding the search tree to extend along high-quality paths.
- **Chain-of-Thought / Thinking-Heavy Inference**: [[Chain-of-Thought]] prompting, or models trained with a built-in thinking process (such as o1 and R1), which generate a large number of internal reasoning tokens before producing output.
- **MCTS + language models**: the combination of Monte Carlo tree search with LLMs, a transfer of [[Stockfish]]/[[OpenSpiel]]-like search frameworks to language reasoning.

## vs.

- **vs. training-time scaling ([[Scaling Laws]])**: training scaling improves a model's base capability with more parameters/data/compute; test-time scaling improves quality on an individual task by spending extra compute at inference on an already trained model. The two paths are complementary.
- **vs. [[Self-Consistency]]**: Self-Consistency is one specific implementation of test-time compute (parallel sampling + majority voting), while test-time compute is the broader concept.
- **vs. [[Process Reward Model]]**: a PRM is a tool for guiding test-time search, while test-time compute is the higher-level framework that uses the PRM.

## Related

- [[Scaling Laws]]
- [[Process Reward Model]]
- [[Self-Consistency]]
- [[Chain-of-Thought]]
- [[Reinforcement Learning from Verifiable Rewards]]
- [[OpenAI o1]]
- [[DeepSeek-R1]]
- [[FLOPs]]
- [[Jensen Huang]]
- [[Lilian Weng]]
- [[Post-Training]]
- [[GRPO]]
- [[AI Co-Scientist]]
- [[ARC-AGI]]
- [[In-Context Learning]]
- [[Retrieval-Augmented Generation (RAG)]]
- [[Reversal Curse]]
- [[Vivek Natarajan]]

## Appears in

- [[Lex Fridman 494 - Jensen Huang NVIDIA]]
- [[Why We Think (Source Card)]]
- [[Claude Plays Robotics]] (adding a thinking budget is unhelpful/harmful for most Claude models; only GPT-5.4 benefits significantly on locomotion tasks)

## Next

- [[Process Reward Model]] - search at inference time needs a signal that can score intermediate steps; otherwise there is no basis for pruning the search tree.
- [[Inference Efficiency]] - the bill for this route: all the extra compute spent falls on the inference side, running directly into the set of constraints around [[KV Cache]] and [[Arithmetic Intensity]].
- [[Uncertainty Quantification]] - the question more worth asking: when should a model decide to "think a little longer"? This requires it to first know that it is uncertain.
