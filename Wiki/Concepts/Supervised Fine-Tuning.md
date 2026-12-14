---
type: concept
aliases:
  - SFT
  - Supervised Fine-Tuning
domains:
  - LLM & Deep Learning
tags: []
updated: 2026-08-03
sources: 8
---

**Supervised Fine-Tuning (SFT)** is the process of continuing to train a pretrained base language model on a carefully constructed dataset of prompt-response pairs. By minimizing the teacher-forcing cross-entropy loss, the model learns to follow instructions and produce output in a conversational format, turning it from a "completion engine" into a usable assistant.

## Why It Matters

SFT is the first step in turning a [[Large Language Model]] base model (such as a pretrained GPT-series model) into an instruction-following assistant, and it is also the entry stage of the [[Post-Training]] pipeline. The scarcity of high-quality SFT data (covering diverse tasks, correctly formatted, with accurate responses) is a core competitive barrier in the industry. [[OpenAI]]'s InstructGPT was the first to systematically validate the combined effect of SFT + [[RLHF]]. [[Andrej Karpathy]] likens SFT to "turning amorphous talent into practical skills."


## Prerequisites

- [[Large Language Model]] → [[Imitation Learning]] → (this concept)

Listing [[Imitation Learning]] as a prerequisite is deliberate: **SFT is behavior cloning on a language model**. The direct payoff of seeing it this way is that the analysis of [[Covariate Shift]] from the robotics side applies as is: the model drifting further and further off course within its own generated context is exactly distribution shift, not some "hallucination" unique to language models.

## Variants/Lineage

- **Instruction Tuning**: SFT in the broad sense, emphasizing instruction-formatted data that covers a large number of different task types. Representative works include FLAN and Alpaca.
- **Chat Fine-Tuning**: SFT targeting multi-turn conversation formats, adding a system prompt and role-turn markers (such as `<|user|>`/`<|assistant|>`).
- **Full Fine-Tuning vs. PEFT**: full-parameter SFT updates all weights (compute-intensive); parameter-efficient methods such as LoRA and QLoRA update only a small number of adapter layers, and are an alternative when resources are limited.
- **Rejection Sampling SFT**: the model first generates multiple responses, a reward model filters for high-scoring samples, and SFT is then performed on them. It is a lightweight alternative to [[RLHF]].

## vs.

- **vs. [[RLHF]]**: RLHF adds a reward model and PPO/DPO optimization on top of SFT to better align with human preferences; SFT is imitation with a clear supervision signal, while RLHF further shapes behavior through preference feedback.
- **vs. [[Reinforcement Learning from Verifiable Rewards]] (RLVR)**: RLVR does not rely on human-annotated responses, but instead uses verifiable correctness as the reward signal; it suits STEM/code reasoning tasks, while SFT is better suited to format/style alignment.
- **vs. Continued Pretraining**: continued pretraining performs next-token prediction on a domain corpus and involves no conversation format; SFT explicitly introduces prompt-response pairing.
- **vs. [[Imitation Learning]]**: SFT is behavior cloning for language models, conceptually equivalent to [[Imitation Learning]] in robotics (the behavior cloning variant).

## Related

- [[RLHF]]
- [[Reinforcement Learning from Verifiable Rewards]]
- [[Post-Training]]
- [[Large Language Model]]
- [[Human Data]]
- [[Chain-of-Thought]]
- [[Imitation Learning]]
- [[OpenAI]]
- [[Anthropic]]
- [[DeepSeek-R1]]
- [[Andrej Karpathy]]
- [[GRPO]]
- [[Direct Preference Optimization (DPO)]]
- [[In-Context Learning]]
- [[LLaVA]]
- [[Mid-Training]]
- [[Proximal Policy Optimization (PPO)]]
- [[Retrieval-Augmented Generation (RAG)]]
- [[Reversal Curse]]
- [[Reward Hacking]]
- [[Tatsunori Hashimoto]]
- [[RL Post-Training (for VLA)]]
- [[Self-Supervised Learning]]

## Appears in

- [[Lecture 08 - GPT Training Pipeline and RLHF]]
- [[QE Neural Networks - Week 8]] -- ECE/CS 559 Fall 2026 Week 8: Training and Adapting Foundation Models (SFT / LoRA / DPO / RAG)

## Next

- [[RLHF]] -- The next stage: preference signals can express "which one is better," whereas SFT can only express "this one is good."
- [[Reinforcement Learning from Verifiable Rewards]] -- Reading it side by side clarifies the limits of where SFT applies: use SFT for format and style alignment, and RLVR for objective correctness.
- [[Behavior Cloning]] -- Back to the same thing on the robotics side; the failure modes on the two sides can corroborate each other.
