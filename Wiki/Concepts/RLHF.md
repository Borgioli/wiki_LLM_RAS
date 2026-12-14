---
type: concept
aliases:
  - RLHF
  - Reinforcement Learning from Human Feedback
  - Reward Modeling
domains:
  - LLM & Deep Learning
  - Podcasts
tags: []
updated: 2026-08-03
sources: 9
---

**RLHF (Reinforcement Learning from Human Feedback)** is the core alignment paradigm for [[Large Language Model]] [[Post-Training]]: first collect human preference comparison annotations on model outputs, train a **Reward Model**, and then use a reinforcement learning algorithm such as PPO to optimize the language model to maximize that reward, so that the model's behavior matches human intent.

## Why It Matters

RLHF was the key leap that took models such as ChatGPT and [[OpenAI]] GPT-4 from "able to generate text" to "helpful, harmless, and honest", and it is also the foundation of the modern [[Large Language Model]] [[Post-Training]] pipeline. [[Lilian Weng]] has an in-depth blog post that systematically walks through the entire RLHF pipeline. The limitations of RLHF (reward hacking, human annotation bias) drove the subsequent development of alternatives such as [[Reinforcement Learning from Verifiable Rewards]] and DPO.


## Prerequisites

- [[Supervised Fine-Tuning]] → [[Proximal Policy Optimization (PPO)]] → (this concept)

[[Proximal Policy Optimization (PPO)]] is a hard prerequisite: all of the engineering complexity of RLHF (four models in GPU memory at the same time, the KL penalty, the value network) comes from PPO itself. Without understanding PPO, you cannot understand where [[GRPO]]'s "remove the critic" cut lands or what it saves.

## Variants/Lineage

- **Standard RLHF (PPO-based)**: The original ChatGPT pipeline: SFT → RM training → PPO optimization. High compute cost and unstable training.
- **DPO (Direct Preference Optimization)**: Implicitly embeds the reward model into the policy optimization objective, requiring no explicit RM or RL, so training is simpler; adopted by Llama 3 and others.
- **[[GRPO]]**: Group Relative Policy Optimization, the PPO variant used by [[DeepSeek-R1]]. It estimates the baseline from the relative scores of samples in the same group and removes the value function, making it better suited to training reasoning chains.
- **[[Reinforcement Learning from Verifiable Rewards]] (RLVR)**: Uses automatically verifiable rewards (math answers, code execution results) without relying on human annotation; a core technique of [[DeepSeek-R1]].
- **Constitutional AI (CAI)**: [[Anthropic]]'s variant, which replaces human preference annotation with AI-generated critiques and revisions, reducing the burden on annotators.
- **[[Supervised Fine-Tuning]] (SFT)**: The step preceding RLHF and also the foundation of alignment; when used on its own it is called [[Supervised Fine-Tuning]].

## vs.

- **vs. [[Supervised Fine-Tuning]]**: SFT directly fits human demonstration outputs; RLHF optimizes using preference comparison signals, which can capture "which one is better" rather than only fitting "this one is good", and is more effective for open-ended tasks.
- **vs. [[Reinforcement Learning from Verifiable Rewards]]**: RLHF relies on subjective preference scores from humans (or AI proxies); RLVR relies on objectively verifiable rewards, is better suited to tasks such as reasoning and coding, and carries no reward hacking risk.
- **vs. [[Chain-of-Thought]] training**: CoT is a way of reasoning; RLHF is a way of aligning. The two can be combined (using RLHF to reward CoT reasoning chains).

## Related

- [[Supervised Fine-Tuning]]
- [[Post-Training]]
- [[Reinforcement Learning from Verifiable Rewards]]
- [[GRPO]]
- [[Chain-of-Thought]]
- [[Process Reward Model]]
- [[OpenAI o1]]
- [[DeepSeek-R1]]
- [[Large Language Model]]
- [[Lilian Weng]]
- [[Anthropic]]
- [[OpenAI]]
- [[AI Safety]]
- [[Human Data]]
- [[Scaling Laws]]
- [[Lex Fridman]]
- [[Direct Preference Optimization (DPO)]]
- [[Mid-Training]]
- [[Proximal Policy Optimization (PPO)]]
- [[Reward Hacking]]
- [[Tatsunori Hashimoto]]
- [[RL Post-Training (for VLA)]]
- [[Claude (Anthropic)|Claude]]

## Appears in

- [[Lecture 08 - GPT Training Pipeline and RLHF]]
- [[Lex Fridman 494 - Jensen Huang NVIDIA]]
- [[WhynotTV 4 - Jiayi Weng on OpenAI Post-Training and Reinforcement Learning]]
- [[QE Neural Networks - Week 7]] -- ECE/CS 559 Fall 2026 Week 7: Transformers and Foundation Models

## Next

- [[GRPO]] -- The direct, simplified successor: replaces the value network with within-group relative rewards, making it feasible to run RL at LLM scale.
- [[Direct Preference Optimization (DPO)]] -- A more radical route: implicitly absorbs the reward model into the policy objective, so the entire RL stage disappears.
- [[Constitutional AI]] -- What gets swapped out is not the algorithm but the data source: AI self-critique replaces human preference annotation.
