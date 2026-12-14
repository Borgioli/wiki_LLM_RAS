---
type: source
domains: [Blog, LLM & Deep Learning]
source_path: "[[Awesome Agent Evals (benchflow-ai)]]"
authors: Xiangyi Li (@xdotli) / BenchFlow
venue: GitHub awesome-list — github.com/benchflow-ai/awesome-evals
date: 2026-06-24
tags: [evals, llm-as-judge, agent-evaluation, benchmark, rl-environment, awesome-list]
updated: 2026-06-25
---
## TL;DR
An **annotated, verified** compendium of agent evals resources maintained by [[BenchFlow]] ([[Xiangyi Li]], @xdotli) — 443+ links + 146 deep-reading notes, organized as "why eval → eval ⇄ capability ⇄ RL environment → model/harness/skill decomposition → observability surface → eval infrastructure → benchmark integrity → RL environments → [[LLM-as-Judge]] → [[Agent Evaluation|agent-specific evaluation]] → safety/adversarial". What sets it apart from an ordinary awesome link dump: every entry states "what it is and why it was included", URLs are checked, quotations are verbatim, and obsolete tools are removed. It was assembled from a depth-4 citation crawl (11.6k papers ranked by in-degree) + discoveries from practitioner networks + verbatim transcripts of 47 talks/podcasts.

## Key Contributions / Claims
- **Central thesis "if you can eval it, you have built it"**: eval, capability, and RL environment are isomorphic — being able to reliably judge a task amounts to being able to build a [[Reinforcement Learning from Verifiable Rewards|verifiable reward]] environment for it (echoing Jason Wei's Verifier's Law).
- **Three-layer model / harness / skill decomposition**: splits "agent performance" into three surfaces that can each be evaled separately: model capability, the outer harness (tools/memory/loop), and reusable skills.
- **benchmark ≠ eval, and benchmark integrity is fragile**: [[Benchmark Contamination|contamination]], saturation, labeling errors, leaderboard gaming — frontier leaderboard numbers are "marketing, not science" (Nathan Lambert).
- **[[LLM-as-Judge]] is central but must be aligned with humans**: judge bias, verifiable vs judgeable, EvalGen's "criteria drift" (the rubric cannot be written out before grading).
- **[[Agent Evaluation]] is a category of its own**: trajectories/tool calls/multi-turn/world state/multi-agent/localization, outcome vs trajectory, pass@k vs pass^k.
- Includes `PATTERNS.md`, a playbook with runnable code (LLM-as-judge alignment, pass^k, error analysis, trajectory grading, CI gating, verifiable rewards).

## Involves
- Entities: [[BenchFlow]] · [[Xiangyi Li]]
- Concepts: [[LLM-as-Judge]] · [[Agent Evaluation]] · [[Benchmark Contamination]] · [[Reinforcement Learning from Verifiable Rewards]] · [[Process Reward Model]] · [[Agent Loop]] · [[AI Safety]]

## Related sources
- [[Why We Think (Source Card)]] (a survey of test-time reasoning, adjacent to the main eval ⇄ RL environment thread)

> For details see the original: `source_path` (full-text clipping of the 443+ links + annotations for each section). This card only synthesizes and cross-references; it does not reproduce the full text.
