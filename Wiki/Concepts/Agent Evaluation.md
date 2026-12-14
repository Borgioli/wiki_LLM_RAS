---
type: concept
aliases: [Agent Evaluation, Agent Evals, agent-specific evaluation]
domains: [LLM & Deep Learning, Blog]
tags: [evals, agent-evaluation, trajectory]
updated: 2026-06-25
sources: 4
---
<!-- aliases: Chinese and English + common spellings -->

**Agent Evaluation**: assessing how an LLM-based agent performs on **multi-step, stateful, tool-using** tasks. It looks not only at the final result but also at the trajectory, tool calls, changes in world state, multi-turn consistency, and (multi-agent) collaboration. This distinguishes it from static evaluation of a "single response".

## Why It Matters / Motivation
- **What problem it solves**: traditional LLM eval takes a given prompt → scores one output. An agent plans, calls tools, changes its environment, and runs many steps, so a single outcome score hides "right answer/wrong process" cases and non-reproducibility. The object of evaluation needs to expand from outputs to **trajectories and state**.
- **What would happen if it disappeared** (counterfactual): agent products could only ship on the strength of demos and vibe-checks; regression testing, CI gating, and fault localization (whether the model, the harness, or the skill is at fault) would all be out of the question. "Chat eval was a spreadsheet; agent eval is a system."

## Prerequisites
- [[Agent Loop]] → [[Multi-Agent]] → (this concept); a commonly used scoring method is [[LLM-as-Judge]]

## Variants / Lineage
- **outcome vs trajectory**: looking only at the success rate of the final state vs judging whether each intermediate step is reasonable.
- **pass@k vs pass^k**: succeeding at least once vs succeeding in all k consecutive attempts (the reliability/variance perspective).
- **model / harness / skill decomposition**: attributing failures to three layers that can each be evaluated separately.
- **Dimensions**: tool-use correctness, multi-turn consistency, world-state correctness, multi-agent collaboration, localization (fault localization).
- **isolated trials / cost as a first-class metric** (AI Agents That Matter).

## vs.
- Compared with [[LLM-as-Judge]]: the latter is about "what to score with", while this concept is about "what object is evaluated (multi-step trajectories)". Agent eval often **uses** a judge to evaluate trajectories.
- Compared with benchmarks: a single leaderboard number is a weak proxy for agent utility, see [[Benchmark Contamination]].

## Related
- [[Agent Loop]] · [[Multi-Agent]] · [[LLM-as-Judge]] · [[Reinforcement Learning from Verifiable Rewards]] · [[Context Engineering]]
- [[Value Capture]] — an optimized metric in turn reshapes the optimizers and the research direction
- [[Discretion]] — a more upstream question: what is lost in the very step of handing judgment over to rules
- [[ARC-AGI]]
- [[Chatbot Arena]]
- [[GPQA]]
- [[Hallucination]]
- [[MMLU]]
- [[ARIO Dataset]]
- [[CALVIN]]
- [[SimplerEnv]]
- [[Vision-Language Model (VLM)]]

## Appears in
- [[Awesome Agent Evals]] (§9 agent-specific evaluation: trajectory/tools/multi-turn/world state/multi-agent/localization; §3 model-harness-skill decomposition)
- [[Overthink Ep023 - Games and Gamification with C. Thi Nguyen]]

## Next
- [[Benchmark Contamination]] — why it is worth continuing: once an agent benchmark is contaminated/saturated/mislabeled, the conclusions of trajectory evaluation cannot be trusted either.
