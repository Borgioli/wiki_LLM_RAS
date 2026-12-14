---
type: entity
category: org
aliases:
  - Anthropic
domains:
  - Interview Prep
  - Robotics
tags: []
updated: 2026-06-04
sources: 12
---

Anthropic is the top-priority target company for interviews. Founded in 2021 (by Dario Amodei and other members of OpenAI's core team who left), it positions itself as an [[AI Safety]]-first frontier LLM research lab. It is the driving force behind the [[Model Context Protocol]] and has the most systematic agent harness ecosystem, while its bio strategy focuses on the general reasoning + [[Tool Use]] layer.

## Key facts

- Core product line: the Claude series (Claude 3 Haiku / Sonnet / Opus; Claude 3.5 / 3.7 Sonnet; Claude 4 Opus / Sonnet), covering three tiers: speed / intelligence / reasoning.
- **[[Claude Code]]** is its flagship coding agent; the harness design (hooks / permissions / sub-agents / context compaction) is an in-depth interview topic.
- **[[Model Context Protocol]] (MCP)**: an open standard led by Anthropic that defines a unified interface between LLMs and external tools / data sources; it has become the de facto standard in the [[Agent Loop]] ecosystem.
- **[[Mechanistic Interpretability]]**: Anthropic's core safety research direction; papers such as Circuits / Superposition / Features as Linear Representations came from this team.
- **[[Multi-Agent]]** framework: Claude is widely deployed as a subagent inside Anthropic (see Claude Code's orchestrate + delegate pattern).
- **[[RLHF]]** starting point: Constitutional AI (CAI) is its alignment method, which differs from OpenAI's classic RLHF.
- Valued at about \$61B (2025); major investors are Google / Amazon.
- In-depth interview topics: MCP protocol design, context window management ([[Context Engineering]]), the [[Post-Training]] pipeline, and views on [[Scaling Laws]].

## Related

- [[Claude Code]]
- [[Model Context Protocol]]
- [[Mechanistic Interpretability]]
- [[Multi-Agent]]
- [[Agent Loop]]
- [[Tool Use]]
- [[RLHF]]
- [[AI Safety]]
- [[Context Engineering]]
- [[Post-Training]]
- [[OpenAI]]
- [[xAI]]
- [[Large Language Model]]
- [[Fair Use]]
- [[Claude (Anthropic)|Claude]]

## Appears in

- [[AI for Bio 9 Companies Research]]
- [[Agent and Model Harness Prep]]
- [[Anthropic Research Interview Organized Prep]]
- [[ML Coding Interview Prep]]
- [[Claude Plays Robotics]] — the Frontier Red Team's (Project Fetch) empirical evaluation of Claude as a robot controller
