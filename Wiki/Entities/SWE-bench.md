---
type: entity
category: benchmark
aliases:
  - SWE-bench
  - SWE-bench Verified
domains:
  - Interview Prep
  - LLM & Deep Learning
tags: []
updated: 2026-06-08
sources: 3
---

**SWE-bench** is a benchmark that evaluates the ability of a [[Large Language Model]] / coding agent to solve **real software engineering tasks**: given an issue from a real GitHub repository and a snapshot of the codebase, the agent must generate a patch, and the repository's own unit tests are used to determine whether the problem is actually fixed. It is the signature evaluation for coding agents such as [[Claude Code]].

## Key facts

- **Construction**: extracted from issues + merged PRs in real open-source Python repositories. The task is to "make the hidden tests pass", and the reward is end-to-end executable verification (echoing [[Reinforcement Learning from Verifiable Rewards]]).
- **SWE-bench Verified**: a human-screened subset with unsolvable and mislabeled/noisy samples removed; it is the mainstream standard that model vendors use for public reporting.
- **Agentic evaluation**: tests [[Agent Loop]], [[Tool Use]] (reading and writing files, running tests), long context, and [[Context Engineering]], rather than single-turn completion.
- **Metrics**: % resolved is commonly used; [[Agent and Model Harness Prep]] links it to the discussion of pass@k vs pass^k and trace-driven eval.
- It is a core harness when [[Anthropic]] / [[OpenAI]] and others announce frontier coding capabilities.

## Related

- [[Agent Loop]]
- [[Tool Use]]
- [[Claude Code]]
- [[Context Engineering]]
- [[Reinforcement Learning from Verifiable Rewards]]
- [[Large Language Model]]
- [[Anthropic]]
- [[OpenAI]]
- [[ARC-AGI]]
- [[Chatbot Arena]]
- [[GPQA]]
- [[MMLU]]

## Appears in

- [[Agent and Model Harness Prep]]
