---
type: concept
aliases:
  - Reinforcement Learning from Verifiable Rewards
  - RLVR
  - RL for reasoning
domains: [LLM & Deep Learning, Blog]
tags: []
updated: 2026-08-03
sources: 7
---

**Reinforcement Learning from Verifiable Rewards (RLVR)** is a reinforcement learning paradigm that trains the reasoning ability of language models by using answers whose correctness can be automatically verified as the reward signal: when a model answers math problems, writes code or solves STEM problems, whether the answer is right or wrong can be determined precisely by an external judge (unit tests, math verifiers) with no need for human scoring. This provides a dense and reliable training signal for long-chain reasoning, and it gave rise to [[OpenAI o1]] and [[DeepSeek-R1]].

## Why It Matters

Traditional [[RLHF]] relies on human preference annotations, which are costly and highly subjective for complex reasoning tasks. By using the objective criterion of "correctness" directly as the reward, RLVR sidesteps the bias and hallucination problems of reward models and has achieved breakthrough performance gains on STEM reasoning tasks. [[DeepSeek-R1]] (2025) demonstrated that long-chain thinking ability can emerge from RLVR alone, without relying on any SFT data; the blog post by [[Jiayi Weng]] ([[Lilian Weng]]) analyzes this in depth.


## Prerequisites

- [[RLHF]] → [[GRPO]] → [[Chain-of-Thought]] → (this concept)

[[Chain-of-Thought]] is a prerequisite here, not a successor: RLVR rewards **whether the final answer is correct**, while the long reasoning chain in between is something the model grows on its own in order to obtain that reward. Without first understanding what CoT is, there is no way to even discuss the core phenomenon that "the reward looks only at the answer, yet a thinking process is learned."

## Variants / Lineage

- **[[GRPO]] (Group Relative Policy Optimization)**: The core RL algorithm used by DeepSeek-R1. It scores samples generated in the same group relative to one another, with no need to train a separate critic network.
- **PPO (Proximal Policy Optimization)**: The classic on-policy algorithm used in the [[OpenAI o1]] technical approach; it requires a critic/value model.
- **REINFORCE + filtering**: A simplified version of RLVR that performs gradient ascent only on verifiably correct samples, with no need for an explicit reward model.
- **Code RLVR**: Uses the unit test pass rate as the reward; suited to code generation tasks (the line of thinking of the AlphaCode series).
- **Hybrid RLVR + [[Process Reward Model]]**: Combines PRM scoring of reasoning steps with RLVR to provide finer-grained process rewards.

## vs.

- **vs. [[RLHF]]**: RLHF relies on human preferences to train a reward model and suits open-ended dialogue alignment; RLVR relies on automatic judging and suits objective reasoning tasks, with more reliable rewards.
- **vs. [[Supervised Fine-Tuning]] (SFT)**: SFT imitates human-demonstrated answers, whereas RLVR explores optimal reasoning paths through trial and error; the "thinking strategies" RLVR discovers sometimes surpass human demonstrations.
- **vs. [[Self-Consistency]]**: Self-Consistency is a pure inference-time technique (no retraining needed), while RLVR is a training-time technique; the two can be stacked.

## Related

- [[GRPO]]
- [[RLHF]]
- [[Supervised Fine-Tuning]]
- [[Process Reward Model]]
- [[Self-Consistency]]
- [[Test-Time Compute]]
- [[Chain-of-Thought]]
- [[OpenAI o1]]
- [[DeepSeek-R1]]
- [[Lilian Weng]]
- [[Jiayi Weng]]
- [[Post-Training]]
- [[Human Data]]
- [[Large Language Model]]
- [[DeepSeek]]
- [[Direct Preference Optimization (DPO)]]
- [[Proximal Policy Optimization (PPO)]]
- [[Reward Hacking]]
- [[RL Post-Training (for VLA)]]

## Appears in

- [[Why We Think (Source Card)]]
- [[Awesome Agent Evals]] (central thesis "if you can eval it, you have built it": verifiable reward environment ≅ reliable eval; §2, §7)
- [[Terminal-RSI]] — terminal tasks where a protected verifier decides success or failure; FDR → SPR reward evolution

## See also

- [[LLM-as-Judge]] · [[Agent Evaluation]] · [[Benchmark Contamination]] (adjacent concepts on the eval side)

## Next

- [[Process Reward Model]] — the fine-grained complement for when rewarding only the final answer is too sparse: score every step.
- [[Reward Hacking]] — "verifiable" does not mean "impossible to game": modifying the judging script and guessing the answer format are both failures that have actually occurred.
- [[Test-Time Compute]] — RLVR writes thinking into the weights, whereas this page covers the other route: leaving the weights unchanged and adding compute at inference time.
