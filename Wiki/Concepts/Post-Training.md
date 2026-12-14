---
type: concept
aliases:
  - Post-Training
domains:
  - Podcasts
  - LLM & Deep Learning
tags:
  - concept
  - LLM
  - alignment
  - RL
updated: 2026-08-03
sources: 7
---

The umbrella term for the entire stage of model alignment, capability enhancement and safety tuning that follows pretraining (next-token prediction on web-scale data), and the area of [[Jiayi Weng]] (Lilian Weng)'s core contributions during their time at [[OpenAI]].

## Why It Matters

Pretraining gives a model knowledge, but not the ability to follow instructions, refuse harmful requests or reason systematically. Post-training fills this gap and is the key step that turns a modern LLM from a "pretrained checkpoint" into a "product".


## Prerequisites

- [[Large Language Model]] → [[Supervised Fine-Tuning]] → (this concept)

**The order is slightly counterintuitive**: SFT is both the first stage of post-training and a prerequisite for it, because without seeing firsthand "how a batch of demonstration dialogues turns a base model into something that can answer questions", the successive layers of RM / PPO / GRPO that come afterward will all seem abstract. It is recommended to read SFT first as a concrete example, then return to this page for the big picture.

## Variants / Lineage

| Stage | Technique | Representative Work |
|---|---|---|
| Supervised fine-tuning (SFT) | Human-annotated demonstration dialogues | [[Supervised Fine-Tuning]] |
| Reward modeling | Training a reward model on preference data | [[RLHF]] |
| RL fine-tuning | PPO / [[GRPO]] alignment | [[DeepSeek-R1]], [[OpenAI o1]] |
| Reasoning enhancement | Verifiable rewards + [[Process Reward Model]] | [[Reinforcement Learning from Verifiable Rewards]] |
| Constitutional AI | Self-critique + revision loop | [[Anthropic]] Claude |

Follow-up research on **[[Scaling Laws]]** shows that the post-training stage likewise has an optimal ratio of compute to data.

## vs. Adjacent Concepts

| | Post-Training | Pretraining | [[Test-Time Compute]] |
|---|---|---|---|
| Data | Preferences/demonstrations/rewards | Unlabeled web text | Search at inference time |
| Goal | Alignment + capability | Knowledge compression | Answer quality |
| Compute | 1–5% of pretraining | The bulk | Inference side |

## Related

- [[RLHF]]
- [[GRPO]]
- [[Supervised Fine-Tuning]]
- [[Process Reward Model]]
- [[Reinforcement Learning from Verifiable Rewards]]
- [[Scaling Laws]]
- [[Test-Time Compute]]
- [[DeepSeek-R1]]
- [[OpenAI o1]]
- [[Jiayi Weng]]
- [[Anthropic]]
- [[OpenAI]]
- [[Direct Preference Optimization (DPO)]]
- [[Mid-Training]]
- [[Proximal Policy Optimization (PPO)]]
- [[Reward Hacking]]
- [[Tatsunori Hashimoto]]
- [[RL Post-Training (for VLA)]]

## Appears in

- [[WhynotTV 4 - Jiayi Weng on OpenAI Post-Training and Reinforcement Learning]]

## Next

- [[RLHF]] —— The leap from "imitating good answers" to "comparing which is better", and also the most expensive segment of this pipeline.
- [[Reinforcement Learning from Verifiable Rewards]] —— When rewards can be judged automatically, the entire human annotation chain is bypassed; [[DeepSeek-R1]] showed that it can even do without SFT.
- [[Constitutional AI]] —— Another alternative route: replacing human preference annotation with self-critique driven by an explicit constitution.
