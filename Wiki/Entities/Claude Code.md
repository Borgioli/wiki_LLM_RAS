---
type: entity
category: system
aliases:
  - Claude Code
domains: [LLM & Deep Learning, Interview Prep]
tags: []
updated: 2026-06-04
sources: 2
---

Claude Code is a command-line coding agent developed by [[Anthropic]]. Its harness design (hooks / permissions / sub-agents / context compaction) is an in-depth interview topic, and also one of the most systematic engineering practices of the [[Agent Loop]] in the industry.

## Key facts

- Core architecture: orchestrator (the main Claude instance) + subagents (Claude instances running subtasks in parallel or serially), reflecting the [[Multi-Agent]] approach.
- **Hooks system**: allows custom scripts to be inserted before and after agent actions (pre-tool / post-tool), enabling permission control, logging, and auto-formatting.
- **Permissions system**: fine-grained tool authorization (allow / deny / require-confirmation), embedding safety boundaries into the agent runtime rather than relying on after-the-fact auditing.
- **Context Compaction**: automatically compresses historical context in long sessions, addressing the exhaustion of the [[Large Language Model]] context window; this is an engineering practice within [[Context Engineering]].
- **[[Model Context Protocol]] (MCP) integration**: Claude Code natively supports MCP servers, providing a unified interface for connecting external tools.
- **[[Tool Use]]** design: tools such as Read / Edit / Write / Bash / WebFetch / WebSearch cover the complete coding workflow.
- Deployed in practice on a large number of automated engineering tasks inside [[Anthropic]]; it is also the execution environment for this wiki session.
- Interview topics: sub-agent scheduling strategy, context budget management, reducing permission prompts, hook design philosophy.

## Related

- [[Anthropic]]
- [[Agent Loop]]
- [[Multi-Agent]]
- [[Model Context Protocol]]
- [[Tool Use]]
- [[Context Engineering]]
- [[Large Language Model]]
- [[Claude (Anthropic)|Claude]]

## Appears in

- [[Agent and Model Harness Prep]]
