---
type: concept
aliases:
  - Multi-Agent
  - Agentic AI
  - Multi-Agent System
domains: [LLM & Deep Learning, Interview Prep]
tags:
  - concept
  - agent
  - LLM
updated: 2026-08-03
sources: 4
---

A system architecture in which multiple LLM agents collaborate to complete complex tasks, with each agent holding its own context, tool permissions and role definition. Interview questions concentrate on handoff patterns, permission isolation and containment of failure propagation.

## Why It Matters

A single agent hits a ceiling on context length and task complexity; multi-agent divides the work so that each agent focuses on a subtask, which enables:
- **Parallelization**: multiple agents handle different subproblems simultaneously
- **Specialization**: the code execution agent, retrieval agent and decision agent each do their own job
- **Fault tolerance**: the orchestrator can retry a failed worker agent


## Prerequisites

- [[Agent Loop]] → [[Context Engineering]] → (this concept)

[[Context Engineering]] is the real driver, not a supporting player: **multi-agent is first of all a response to the limit on context length**, and only secondarily about division of labor and parallelism. Each subagent runs with an independent context and returns only its conclusions to the orchestrator -- the benefit of this structure is essentially context isolation. Without this perspective, it is easily mistaken for an organizational metaphor.

## Variants/Lineage

| Framework | Handoff mechanism |
|---|---|
| [[OpenAI]] Swarm / Handoffs | `transfer_to_<agent>()` tool call, context switch |
| [[Claude Code]] Agent tool | subagent runs with an independent context, results returned to the orchestrator |
| [[xAI]] multi-agent | parallel fan-out, results merged |
| AutoGen / CrewAI | message bus, role-based conversation |

**Permission isolation**: each subagent holds only the minimal permission set (least-privilege), preventing prompt injection from spreading laterally; this is a concrete implementation of [[AI Safety]] in agentic systems.

## vs. Adjacent Concepts

| | Multi-Agent | [[Agent Loop]] | [[Model Context Protocol]] |
|---|---|---|---|
| Granularity | multiple independent contexts | single-agent iteration | tool registration protocol |
| Communication | inter-agent messages/tool calls | LLM ↔ tools | LLM ↔ server |

## Related

- [[Agent Loop]]
- [[Model Context Protocol]]
- [[Tool Use]]
- [[Context Engineering]]
- [[Claude Code]]
- [[OpenAI]]
- [[xAI]]
- [[AI Safety]]
- [[AI Co-Scientist]]
- [[Med-PaLM]]
- [[Vivek Natarajan]]
- [[Voyager]]

## Appears in

- [[Agent and Model Harness Prep]]
- [[Lex Fridman 494 - Jensen Huang NVIDIA]]

## Next

- [[Claude Code]] -- the concrete form: subagents run with independent contexts and return their results.
- [[Agent Evaluation]] -- failure attribution is much harder for multiple agents than for a single agent, and evaluation is the most lagging link in this line of work.
- [[Tool Use]] -- the handoff mechanism itself is usually also implemented as a tool call.
