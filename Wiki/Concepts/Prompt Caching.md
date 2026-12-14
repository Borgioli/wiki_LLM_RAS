---
type: concept
aliases:
  - Prompt Caching
  - Prompt Cache
domains:
  - Interview Prep
  - LLM & Deep Learning
tags: []
updated: 2026-06-08
sources: 2
---

**Prompt Caching** is an inference optimization: the [[KV Cache]] of a recurring prefix (system prompt, tool definitions, long documents, few-shot examples) is cached, and when a subsequent request hits the same prefix, it skips re-prefilling that prefix and directly reuses the already computed key/value, thereby significantly reducing latency and cost.

## Why It Matters

In harnesses such as [[Agent Loop]] and [[Claude Code]], every turn carries a huge, nearly unchanging context (system prompt + tool schemas + history transcript). Prompt caching eliminates the redundant compute for this portion and is key to the economics of long-context agents. It is a frequently tested topic in harness design and [[Context Engineering]] within [[Agent and Model Harness Prep]]: a cache hit requires the prefix to be identical token by token, so the prompt structure should put "the stable parts first and the variable parts last".

## Key Variants / Lineage

- **Provider explicit caching**: the API provides cache markers (e.g., cache breakpoints); hits are billed at a discount, and misses are billed as cache writes.
- **Automatic prefix caching**: the server side automatically reuses the KV of identical prefixes, taking effect for the same batch / consecutive requests.
- **Synergy with [[Context Engineering]]**: placing unchanging content (tool definitions, rules) at the very front to maximize the hit rate is a hard constraint of prompt engineering.

## vs.

- **vs. [[KV Cache]]**: KV Cache reuses the attention K/V across tokens within a single generation; prompt caching reuses the KV of a prefix across requests. The two share the same mechanism but differ in scope.
- **vs. compaction**: compaction compresses/discards history to save tokens; prompt caching reuses the unchanged prefix to save compute. The two are often used in combination.

## Related

- [[KV Cache]]
- [[Context Engineering]]
- [[Agent Loop]]
- [[Claude Code]]
- [[Large Language Model]]
- [[Test-Time Compute]]
- [[Anthropic]]
- [[Dan Fu]]

## Appears in

- [[Agent and Model Harness Prep]]
