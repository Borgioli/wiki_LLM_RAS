---
type: concept
aliases:
  - Agent Loop
domains: [LLM & Deep Learning, Interview Prep]
tags: []
updated: 2026-08-03
sources: 5
---

**Agent Loop** is the minimal execution skeleton of an LLM-based agent. It describes the cycle an agent goes through from receiving a task to completing it: plan → call_model → tool_calls → execute_tools → observation → loop, until the model decides to terminate (emits a stop token or reaches the step limit). Interviews require you to be able to write a Python implementation of about 50 lines from scratch.

## Why It Matters

Agent Loop is the underlying skeleton of [[Multi-Agent]] systems, [[Tool Use]] frameworks (such as [[Claude Code]] and [[Model Context Protocol]]), and all LLM-powered workflows. Understanding it and being able to implement it independently is a core point of assessment in AI engineer interviews ([[Anthropic]], [[OpenAI]], etc.). It tests whether a candidate truly understands the essential difference between an agent and a stateless LLM (an agent has state, a loop, and external tool calls), as well as how to handle engineering details such as tool call parsing, error retries, and context management.


## Prerequisites

- [[Large Language Model]] → [[Tool Use]] → (this concept)

[[Tool Use]] is the part, and this page is the machine: the essential difference between an agent and a stateless LLM is that it **has state, a loop, and external feedback**. A single-turn tool call does not constitute an agent. This is exactly the dividing line most often probed in interview follow-ups, and it is also the starting point for understanding the harness design of products like [[Claude Code]].

## Variants / Lineage

- **ReAct (Reason + Act)**: an agent loop that explicitly interleaves reasoning (Thought) and action (Action) in the prompt; the most classic few-shot agent framework.
- **Plan-and-Execute**: first generates a complete plan and then executes it step by step, as opposed to end-to-end step-by-step ReAct; better suited to long tasks but highly dependent on plan quality.
- **[[Multi-Agent]] systems**: multiple agents collaborate in parallel or in series, each running its own agent loop, coordinated by an orchestrator.
- **[[Model Context Protocol]] (MCP)**: a standard protocol for tool calling defined by [[Anthropic]]. It standardizes the format of tool_calls ↔ tool_results in the agent loop, allowing agents to call external services in a pluggable way.
- **Code Interpreter Agent**: the tool in the agent loop is a code sandbox, and problems are solved by writing code; this is the core pattern of [[Claude Code]].

## vs.

- **vs. a single LLM call**: a single call is a stateless prompt → response; the agent loop adds state (conversation history), tool execution capability, and an iterative feedback mechanism.
- **vs. [[Tool Use]]**: Tool Use is a single-turn tool calling capability (the model outputs a tool call, and the execution result is appended to the context); Agent Loop is a framework that chains multiple turns of Tool Use into a goal-directed loop.
- **vs. [[Chain-of-Thought]]**: CoT is a pure-text reasoning chain with no external tool execution; in an Agent Loop, reasoning steps can trigger real external actions (search, code execution, API calls).
- **vs. [[Multi-Agent]]**: a single Agent Loop is a single agent; Multi-Agent is an orchestration system of multiple Agent Loops.

## Related

- [[Tool Use]]
- [[Model Context Protocol]]
- [[Multi-Agent]]
- [[Chain-of-Thought]]
- [[Context Engineering]]
- [[Claude Code]]
- [[Anthropic]]
- [[OpenAI]]
- [[Large Language Model]]
- [[Post-Training]]
- [[Technical Writing]]
- [[AI Co-Scientist]]
- [[Vivek Natarajan]]
- [[Voyager]]
- [[Claude (Anthropic)|Claude]]

## Appears in

- [[Agent and Model Harness Prep]]

## Next

- [[Context Engineering]] -- the only real constraint once the loop has been running for a long time: both history and tool results take up context.
- [[Multi-Agent]] -- how to split things up when one loop cannot hold them.
- [[Test-Time Compute]] -- a broader view: an agent is one form of spending inference compute on multiple rounds of external interaction.
