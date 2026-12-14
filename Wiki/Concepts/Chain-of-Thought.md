---
type: concept
aliases:
  - Chain-of-Thought
  - CoT
  - Chain-of-Thought for Robotics
domains:
  - Blog
  - Robotics
tags: []
updated: 2026-08-03
sources: 13
---

**Chain-of-Thought (CoT)** is a prompting/training technique that has a language model generate a series of intermediate reasoning steps (a "chain of thought") before outputting the final answer, thereby decomposing a complex problem into a traceable logical sequence and letting the model's amount of computation ([[FLOPs]]) scale adaptively with problem difficulty.

## Why It Matters

CoT is one of the core mechanisms of the [[Test-Time Compute]] paradigm: the model no longer maps input → output in one shot, but instead "thinks" by generating intermediate tokens, allocating more computation to hard problems. [[OpenAI o1]] and [[DeepSeek-R1]] both take long-chain reasoning as their core capability, demonstrating the breakthrough gains CoT brings to math, programming, and scientific reasoning. In robotics, CoT is injected into [[Vision-Language-Action Model (VLA)]] in the form of **ECoT (Embodied Chain-of-Thought)** and **NavCoT**, having the policy generate a natural-language plan before executing actions, which markedly improves generalization on long-horizon tasks.


## Prerequisites

- [[Large Language Model]] → [[Causal Language Model]] → (this concept)

[[Causal Language Model]] is the key prerequisite for understanding CoT: **every generated token goes back into the context and becomes input for what follows**. This is precisely why writing more tokens amounts to doing more computation: CoT is not prompt magic, but the only means, under an autoregressive architecture, of injecting serial computation into the forward process.

## Variants/Lineage

- **Zero-shot CoT**: add "Let's think step by step" to the prompt, which triggers a reasoning chain without any examples.
- **Few-shot CoT**: provide demonstration examples with their reasoning process in the prompt.
- **Self-Consistency**: sample multiple CoT paths for the same problem and take the majority-vote result, improving robustness (see [[Self-Consistency]]).
- **Process Reward Model (PRM)**: use a [[Process Reward Model]] to score each reasoning step rather than only the final answer, providing finer-grained supervision.
- **ECoT / NavCoT**: in embodied tasks, the CoT steps consist of "observation → intent → subgoal → action", enabling [[Vision-Language-Action Model (VLA)]] to achieve interpretable planning.
- **RLVR training**: [[Reinforcement Learning from Verifiable Rewards]] reinforces reasoning chains by rewarding verifiably correct answers (the training method of [[DeepSeek-R1]]).

## vs.

- **vs. [[Self-Consistency]]**: Self-Consistency is a decoding-strategy enhancement for CoT that generates multiple CoTs and then aggregates them; CoT itself concerns the generation process of a single reasoning chain.
- **vs. [[Test-Time Compute]]**: Test-Time Compute is a broader concept, referring to the overall paradigm of increasing computation at inference time; CoT is one of its primary means of implementation.
- **vs. [[Process Reward Model]]**: a PRM is a supervision signal that scores CoT steps; the two are complementary: CoT produces the steps, and the PRM evaluates them.
- **vs. [[Agent Loop]]**: an Agent Loop solves problems iteratively through multiple rounds of tool calls; CoT generates a reasoning sequence within a single forward pass and does not rely on external environment feedback (though the two can be combined).

## Related

- [[Test-Time Compute]]
- [[Self-Consistency]]
- [[Process Reward Model]]
- [[FLOPs]]
- [[OpenAI o1]]
- [[DeepSeek-R1]]
- [[Reinforcement Learning from Verifiable Rewards]]
- [[Vision-Language-Action Model (VLA)]]
- [[RLHF]]
- [[Post-Training]]
- [[Large Language Model]]
- [[Lilian Weng]]
- [[Transformer]]
- [[ARC-AGI]]
- [[GPQA]]
- [[In-Context Learning]]
- [[MMLU]]
- [[Mixture-of-Transformers (MoT)]]
- [[Retrieval-Augmented Generation (RAG)]]
- [[Reversal Curse]]
- [[Thinking Machines]]
- [[Dual-System Architecture (System 1 - System 2)]]
- [[Eureka]]
- [[Voyager]]

## Appears in

- [[Why We Think (Source Card)]]
- [[Comprehensive Survey of World Models for Embodied AI]]

## Next

- [[Test-Time Compute]]: places CoT within a larger paradigm: the various forms of adding compute at inference time (parallel sampling, self-revision, tree search).
- [[Self-Consistency]]: the simplest effective enhancement: sample multiple chains and take the majority, directly trading the variance of a single chain for accuracy.
- [[Reinforcement Learning from Verifiable Rewards]]: the shift from "prompting a model to think" to "training a model to think".
