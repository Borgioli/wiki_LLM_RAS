---
type: source
domains: [LLM & Deep Learning]
source_path: "[[08_State of GPT  BRK216HFS]]"
authors: Andrej Karpathy
venue: Microsoft Build 2023
date: 2023-05-25
tags: []
updated: 2026-06-04
---
## TL;DR
Microsoft Build 2023 keynote: a systematic walkthrough of the four-stage training pipeline for GPT assistants (pretraining → SFT → reward modeling → RLHF), along with practical mental models for using LLMs. Core insights: pretraining accounts for 99% of the compute; parameter count does not equal capability; an LLM is a simulator of "slow thinking".

## Key contributions / claims
- Four-stage pipeline: Pretraining (trillions of tokens, on the scale of thousands of GPUs for months) → SFT (~10k high-quality conversations) → RM (human rankings used to train a scalar reward) → RLHF/PPO
- LLaMA-65B outperforms GPT-3 175B with fewer parameters: the number of tokens matters more than the number of parameters
- A base model ≠ an assistant; SFT is needed for it to follow instructions reliably
- Mental model for prompt engineering: picture the LLM as an expert collaborator with "only working memory and no long-term memory"

## Involves
- Entities: [[Andrej Karpathy]] · [[OpenAI]] · [[Microsoft]] · [[LLaMA]] · [[ChatGPT]]
- Concepts: [[Pretraining]] · [[Supervised Fine-Tuning]] · [[RLHF]] · [[Reward Modeling]] · [[Byte Pair Encoding]] · [[Prompt Engineering]]

## Related sources
- [[Lecture 07 - Building GPT from Scratch]]
- [[Lecture 09 - GPT Tokenizer]]
- [[Lecture 10 - Reproducing GPT-2 124M]]

> See the original text for details.
