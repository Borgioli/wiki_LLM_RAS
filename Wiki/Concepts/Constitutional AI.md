---
type: concept
aliases:
  - Constitutional AI
  - CAI
domains:
  - LLM & Deep Learning
  - Interview Prep
tags: []
updated: 2026-06-08
sources: 2
---

**Constitutional AI (CAI)** is an alignment paradigm proposed by [[Anthropic]]: it uses a set of explicit written principles (a "constitution") plus AI self-critique and revision to replace most human preference labeling, thereby reducing [[RLHF]]'s reliance on human annotation. The model first critiques and revises its own harmful responses according to the constitution's clauses (SFT stage), and then AI rather than humans generates the preference comparisons used to train the reward model (RLAIF, RL from AI Feedback).

## Why It Matters

CAI is the core alignment technique behind [[Anthropic]]'s [[Claude (Anthropic)|Claude]] model series. It moves "harmlessness" alignment away from expensive and psychologically taxing human red-team labeling onto scalable, auditable written principles. It embodies a key claim of [[AI Safety]]: alignment objectives should be explicit and inspectable rather than hidden in the distribution of annotator preferences. It is a representative work in the evolution from [[RLHF]] to RLAIF, and also frequent background knowledge in [[Anthropic]] research interviews ([[Anthropic Research Interview Organized Prep]]).

## Key Variants / Lineage

- **Supervised stage (critique-revision)**: the model critiques and rewrites its own responses according to the constitution, and the rewritten results are used for [[Supervised Fine-Tuning]].
- **RL stage (RLAIF)**: AI assigns preferences to pairs of responses according to the constitution, a reward model is trained on them, and the policy is then optimized with [[RLHF]]-style RL, removing human preference labeling.
- **Relation to collective constitutional AI**: the constitution's clauses can be drafted with public participation, improving legitimacy.

## vs.

- **vs. [[RLHF]]**: RLHF uses human preference labels; CAI uses written principles + AI feedback (RLAIF), which is more scalable and more transparent but depends on the quality of the principles themselves.
- **vs. [[Reinforcement Learning from Verifiable Rewards]]**: RLVR uses objectively verifiable rewards (code/math); CAI deals with subjective harmfulness/value alignment, where the reward is judged by AI according to the constitution.

## Related

- [[RLHF]]
- [[Post-Training]]
- [[Supervised Fine-Tuning]]
- [[Reinforcement Learning from Verifiable Rewards]]
- [[AI Safety]]
- [[Anthropic]]
- [[Large Language Model]]
- [[RLHF Sycophancy]]
- [[Claude (Anthropic)|Claude]]

## Appears in

