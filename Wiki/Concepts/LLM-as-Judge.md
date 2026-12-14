---
type: concept
aliases: [LLM-as-Judge, LLM Judge, LLM-as-a-Judge, model-graded eval, AI judge]
domains: [LLM & Deep Learning, Blog]
tags: [evals, llm-as-judge, verifier]
updated: 2026-06-25
sources: 4
---
<!-- aliases: Chinese and English + common spellings -->

**LLM-as-Judge**: using a (usually stronger) language model to score the outputs of another model/agent, or compare them pairwise, against a given rubric, as a scalable substitute for human annotation. It is the mainstream method of automated evaluation for open-ended generation tasks (those with no single correct answer).

## Why it matters / Motivation
- **What problem it solves**: open-ended outputs (summaries, dialogue, agent trajectories) have no string-match-style ground truth; item-by-item human scoring does not scale. LLM-as-judge uses a model to approximate "human judgment" as a scorer that can be run in batches.
- **What would happen if it disappeared** (counterfactual): offline evaluation, CI gating, and reward signals for a large number of agent / RAG / chat products would fall back to manual spot checks or brittle exact matching, and iteration speed and coverage would drop sharply. It is the bridge connecting "unverifiable" tasks with automated evaluation.

## Prerequisites
- [[Agent Loop]] → (understanding what is being evaluated); adjacent to [[Process Reward Model]] (scoring intermediate reasoning steps) → (this concept)

## Variants / Lineage
- **Scoring-based (pointwise)** vs **pairwise preference (pairwise / Bradley-Terry)** vs **rubric/checklist decomposition**.
- **verifiable vs judgeable**: for anything that can be verified programmatically (code runs, values are equal), prefer a verifier; use a judge only for truly subjective dimensions.
- **reward model / verifier**: the judge idea pushed down into a source of reward for RL (links to [[Reinforcement Learning from Verifiable Rewards]]).
- **EvalGen / criteria drift**: evaluation criteria only emerge after looking at the data, so the rubric must be aligned with humans and be iterable.

## vs.
- Difference from [[Process Reward Model]]: a PRM specifically scores intermediate steps of a reasoning chain to guide search/training; LLM-as-judge is broader, assigning a final value or preference to any output/trajectory.
- Versus [[Benchmark Contamination]]: the judge is the evaluation **method**, while benchmark integrity concerns the trustworthiness of the evaluation **data**; judge biases (position/length/self-preference) can contaminate conclusions on their own.

## Related
- [[Reinforcement Learning from Verifiable Rewards]] · [[Agent Evaluation]] · [[AI Safety]]
- [[Discretion]] — the counterargument: why judgment cannot be exhausted by a rubric, with some of these failures being structural
- [[Chatbot Arena]]
- [[GPQA]]
- [[MMLU]]
- [[Reward Hacking]]
- [[Synthetic Data]]

## Appears in
- [[Awesome Agent Evals]] (§8 LLM-as-judge & verifiers: alignment, bias, verifiable vs judgeable; EvalGen's criteria drift)
- [[Overthink Ep129 - Discretion with Barry Lam]]

## Next
- [[Agent Evaluation]] —— Why it is worth continuing: in agent settings, the judge needs to be upgraded from "evaluating a single answer" to "evaluating multi-step trajectories/tool calls/world states".
