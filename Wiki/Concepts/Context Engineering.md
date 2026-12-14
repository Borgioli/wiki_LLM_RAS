---
type: concept
aliases:
  - Context Engineering
  - Prompt Engineering
domains: [LLM & Deep Learning, Interview Prep]
tags:
  - concept
  - LLM
  - agent
updated: 2026-06-04
sources: 3
---

A set of techniques for effectively managing and compressing the contents of the input window in long-context LLM inference. It is a frequently tested topic in [[Anthropic]] interviews, and must be understood in depth, especially for [[Agent Loop]] and [[Multi-Agent]] systems.

## Why It Matters

Although model context windows have expanded to millions of tokens (Claude 3.5 Sonnet 200K, Gemini 1.5 2M):
1. Inference cost grows quadratically with the number of tokens (mitigated somewhat by [[Flash Attention]])
2. The "Lost in the middle" effect: the model pays less attention to content in the middle
3. History in an [[Agent Loop]] explodes after many turns and requires active management

## Variants/Taxonomy

| Technique | Description |
|---|---|
| **Truncation** | Directly delete the oldest messages; simple and crude |
| **Summarization** | Use an LLM to compress old history into a summary, then inject it |
| **Sliding Window** | Keep a fixed-size window of the most recent content |
| **Compaction** | The [[Claude Code]] implementation: the agent proactively triggers `/compact` to fold the entire history into a structured summary |
| **KV Cache Reuse** | Keep the system prompt at a fixed position to hit the cache, reducing latency and cost |
| **RAG** | Retrieval augmentation: inject relevant snippets on demand instead of the full history |

## vs. Adjacent Concepts

| | Context Engineering | [[Scaling Laws]] | [[Test-Time Compute]] |
|---|---|---|---|
| Goal | Window utilization | Allocation of training resources | Amount of compute at inference time |
| Stage of effect | Inference | Training | Inference |

## Related

- [[Agent Loop]]
- [[Multi-Agent]]
- [[Model Context Protocol]]
- [[Tool Use]]
- [[Flash Attention]]
- [[Claude Code]]
- [[Chain-of-Thought]]
- [[Claude (Anthropic)|Claude]]

## Appears in

- [[Agent and Model Harness Prep]]
