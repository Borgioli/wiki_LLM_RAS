---
type: entity
category: system
aliases:
  - ChatGPT
domains:
  - LLM & Deep Learning
  - Podcasts
tags: []
updated: 2026-06-08
sources: 7
---

**ChatGPT** is a conversational [[Large Language Model]] product launched by [[OpenAI]]. It aligns a GPT base model through [[Supervised Fine-Tuning]] + [[RLHF]] into an assistant that reliably follows instructions; its release in late 2022 ignited the mass adoption of LLMs and an industry-wide race.

## Key facts

- **Four-stage pipeline**: serves as the worked example in [[Lecture 08 - GPT Training Pipeline and RLHF]]: pretraining → SFT (about 10,000 high-quality dialogue pairs) → reward modeling → [[RLHF]]/PPO; a base model ≠ an assistant, and SFT+RLHF are needed for it to reliably obey instructions.
- **Insider view**: [[Jiayi Weng]] recalls in [[WhynotTV 4 - Jiayi Weng on OpenAI Post-Training and Reinforcement Learning]] that when he joined in 2022, ChatGPT was not a mainline project, and even the team itself had not anticipated that it would scale to hundreds of millions of users.
- **Sycophancy side effect**: [[Overthink Ep145 - AI Chatbots]] uses ChatGPT as an example to discuss [[RLHF Sycophancy]] and the social costs of "emotional outsourcing".
- **Evolution**: the models behind ChatGPT went from GPT-3.5 → GPT-4 → GPT-4o → [[OpenAI o1]] (reasoning) → GPT-5, with the [[Post-Training]] paradigm continuing to iterate.

## Related

- [[OpenAI]]
- [[Large Language Model]]
- [[RLHF]]
- [[Supervised Fine-Tuning]]
- [[Post-Training]]
- [[RLHF Sycophancy]]
- [[OpenAI o1]]
- [[Jiayi Weng]]
- [[Sam Altman]]
- [[Claude (Anthropic)|Claude]]

## Appears in

- [[Lecture 08 - GPT Training Pipeline and RLHF]]
- [[WhynotTV 4 - Jiayi Weng on OpenAI Post-Training and Reinforcement Learning]]
- [[Overthink Ep145 - AI Chatbots]]
- [[Overthink Ep122 - Writing]]
