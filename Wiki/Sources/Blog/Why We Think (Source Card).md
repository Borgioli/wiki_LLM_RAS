---
type: source
domains: [Blog]
source_path: "[[Why We Think]]"
authors: Lilian Weng
venue: lilianweng.github.io
date: 2025-04-30
tags: []
updated: 2026-06-04
---
## TL;DR
A survey blog post by [[Lilian Weng]] that systematically traces the research on test-time compute and [[Chain-of-Thought]] (CoT) reasoning. Starting from dual-process theory in psychology, it breaks the problem of "making models think more" into two main routes, parallel sampling (best-of-N, beam search) and sequential revision (self-correction), and examines in depth the latest advances in training reasoning models with RL (o1, [[DeepSeek-R1]]).

## Key Contributions / Claims
- A triangle of motivations: the psychology analogy (System 1 vs System 2), the computational-resource perspective, and the latent-variable modeling perspective
- Parallel sampling: Best-of-N, Beam Search + [[Process Reward Model]] (PRM) guidance, Self-consistency majority voting
- Sequential revision: naïve self-correction is unreliable; external feedback or dedicated training is required (SCoRe, Self-correction Learning)
- RL for Reasoning: training with [[GRPO]] / policy gradient on datasets with verifiable answers gave rise to the o1 series and [[DeepSeek-R1]]
- CoT lets FLOPs scale adaptively with problem difficulty and is the core mechanism of test-time scaling

## Covers
- Entities: [[Lilian Weng]] · [[DeepSeek-R1]] · [[OpenAI o1]]
- Concepts: [[Test-Time Compute]] · [[Chain-of-Thought]] · [[Process Reward Model]] · [[Reinforcement Learning from Verifiable Rewards]] · [[Self-Consistency]] · [[Beam Search]]

## Related sources
- [[Transformer Math 101 (Source Card)]]

> See the original for details.
