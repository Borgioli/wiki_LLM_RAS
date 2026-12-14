---
type: entity
category: system
aliases:
  - DeepSeek-R1
  - R1
domains: [LLM & Deep Learning, Blog]
tags: []
updated: 2026-06-04
sources: 3
---

DeepSeek-R1 is an open-source reasoning model released by DeepSeek, known for its RL training approach of [[GRPO]] + verifiable rewards ([[Reinforcement Learning from Verifiable Rewards]]). It is a representative open-source achievement in [[Test-Time Compute]] scaling and [[Post-Training]] reinforcement learning.

## Key facts

- Released in early 2025 with an open technical report, sparking widespread industry interest in the approach of "training reasoning ability with pure RL".
- Training framework: [[GRPO]] (Group Relative Policy Optimization) serves as the policy optimization algorithm, and reward signals come from verifiable tasks (math problem answers, code execution results), with no need for a [[Process Reward Model]].
- Together with [[OpenAI o1]], it represents one of the two approaches to reasoning models: R1 is open-source + RL-from-scratch; o1 is closed-source + large amounts of [[Human Data]] + [[RLHF]].
- Intermediate chains of thought emerge naturally during training, without relying on human-annotated reasoning steps; the corresponding concept is [[Chain-of-Thought]].
- Comes in several parameter scales (7B, 67B, 671B MoE); the 671B version approaches or surpasses [[OpenAI o1]] on math/code benchmarks.
- The open-source license permits distillation, which spurred a large number of subsequent distilled small models (the DeepSeek-R1-Distill series).
- After the release, [[Lilian Weng]] and others wrote articles analyzing its training details, which became important analytical material in the [[Blog]] domain.
- In terms of [[Scaling Laws]]: R1 demonstrated that [[Test-Time Compute]] at the post-training stage can deliver capability leaps independently of the pretrained parameter count.

## Related

- [[GRPO]]
- [[Reinforcement Learning from Verifiable Rewards]]
- [[Test-Time Compute]]
- [[Post-Training]]
- [[OpenAI o1]]
- [[Chain-of-Thought]]
- [[Process Reward Model]]
- [[Scaling Laws]]
- [[RLHF]]
- [[Lilian Weng]]
- [[DeepSeek]]
- [[DeepSeek-V3]]

## Appears in

- [[Why We Think (Source Card)]]
