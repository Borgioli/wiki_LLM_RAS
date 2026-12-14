---
type: entity
category: system
aliases:
  - OpenAI o1
  - o1
domains: [LLM & Deep Learning, Blog]
tags: []
updated: 2026-06-04
sources: 4
---

[[OpenAI]] o1 is a reasoning model series released by OpenAI in 2024. It pushed [[Test-Time Compute]] scaling to a commercial milestone, turning "the longer it thinks, the more accurate the answer" into a sellable product.

## Key facts

- o1-preview / o1-mini were released in September 2024; the o1 (full version), o3, and o4-mini series followed.
- Core innovation: generating a long [[Chain-of-Thought]] (an internal "chain of thought") at the inference stage, trading more [[FLOPs]] for higher accuracy.
- Training relies on large amounts of [[Human Data]] annotating reasoning traces, combined with [[RLHF]] and a [[Process Reward Model]] to filter out low-quality reasoning chains.
- Compared with [[DeepSeek-R1]]: o1 is closed-source + relies on human annotation; R1 is open-source + pure [[Reinforcement Learning from Verifiable Rewards]]. The two represent different routes.
- Extension of [[Scaling Laws]]: the o series demonstrated that post-training / inference-time compute is a third scaling axis independent of parameter count.
- It substantially surpasses GPT-4-level models on benchmarks such as math competitions (AIME), coding (Codeforces), and scientific reasoning.
- It influenced [[Anthropic]] (Extended Thinking / Claude 3.7 Sonnet), [[xAI]], and others to follow with similar products.
- [[Sam Altman]] positioned the o series as a core milestone on the "AGI roadmap".

## Related

- [[OpenAI]]
- [[Test-Time Compute]]
- [[Chain-of-Thought]]
- [[Process Reward Model]]
- [[RLHF]]
- [[DeepSeek-R1]]
- [[Scaling Laws]]
- [[Reinforcement Learning from Verifiable Rewards]]
- [[Anthropic]]
- [[xAI]]
- [[Sam Altman]]
- [[FLOPs]]
- [[ARC-AGI]]

## Appears in

- [[Why We Think (Source Card)]]
