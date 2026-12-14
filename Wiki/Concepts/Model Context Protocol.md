---
type: concept
aliases:
  - Model Context Protocol
  - MCP
domains: [LLM & Deep Learning, Interview Prep]
tags:
  - concept
  - agent
  - protocol
  - Anthropic
updated: 2026-06-04
sources: 1
---

An open standard protocol, designed under the leadership of [[Anthropic]] and released in late 2024, that defines how AI agents call external tools and data sources in a secure and uniform way.

## Why It Matters

Before MCP appeared, every LLM framework handled tool integration in its own way. MCP standardizes the interface along four dimensions:

| Dimension | Description |
|---|---|
| **Server** | The serving side that exposes tools / resources / prompts (can be local or remote) |
| **Client** | The LLM host side (e.g., [[Claude Code]], Cursor), which manages connections and permissions |
| **Transport** | stdio (local subprocess) or HTTP+SSE (remote) |
| **Capabilities** | Negotiation during the handshake of which features the server supports |

This allows different agents in a [[Multi-Agent]] system to share the same tool ecosystem, without rewriting the adapter layer each time.

## Variants / Lineage

- **MCP Tools** — function calls described by JSON-Schema, similar to [[Tool Use]]
- **MCP Resources** — expose context resources such as files and DB rows
- **MCP Prompts** — reusable prompt templates
- **Remote MCP** — the specification for OAuth-authenticated remote servers introduced by [[Anthropic]] in 2025

## vs. Adjacent Concepts

| | MCP | [[Tool Use]] |
|---|---|---|
| Level of abstraction | Protocol / transport layer | API calling convention |
| Scope | Cross-LLM / cross-framework | A single model↔caller interaction |
| Server lifecycle | Long-running process | Stateless |

## Related

- [[Tool Use]]
- [[Multi-Agent]]
- [[Agent Loop]]
- [[Claude Code]]
- [[Anthropic]]
- [[Context Engineering]]

## Appears in

- [[Agent and Model Harness Prep]]
