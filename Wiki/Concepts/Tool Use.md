---
type: concept
aliases:
  - Tool Use
  - Function Calling
domains: [LLM & Deep Learning, Interview Prep]
tags:
  - concept
  - agent
  - LLM
updated: 2026-08-03
sources: 3
---

A mechanism that allows an LLM to declare and execute external function calls during reasoning, which [[Anthropic]] formally named "Tool Use" in April 2024 (on the [[OpenAI]] side it has traditionally been called "Function Calling").

## Why It Matters

Tool Use is the core driving force of the [[Agent Loop]]: the model no longer outputs only text, but instead outputs a structured description of a function call, which the host executes and then injects the result into the context, realizing a "think → act → observe" cycle. Common follow-up questions in interviews:

- **parallel tool calls**: multiple tools are triggered in parallel within the same assistant turn; the host must execute them concurrently and then merge the results
- **tool_call_id / tool_result join**: the mechanism for aligning results with calls, which must be managed correctly in [[Context Engineering]]
- **forced vs. automatic invocation**: the `tool_choice` field controls whether the model is required to call a tool


## Prerequisites

- [[Large Language Model]] → (this concept)

The prerequisites are very shallow, but the dividing line must be made clear: what this page requires is not the capability illusion that "the model can use tools", but a **protocol** -- the model outputs a structured description of a function call, and the host executes it and injects the result into the context. The model itself never executes anything. Keep this firmly in mind, and details such as `tool_call_id` alignment, parallel calls, and `tool_choice` forcing all follow naturally as inferences at the protocol layer.

## Variants/Lineage

- **Basic Function Calling** (first released by [[OpenAI]] in 2023-06)
- **Parallel Tool Calls** ([[OpenAI]] GPT-4-turbo, [[Anthropic]] Claude 3.5)
- **MCP Tools** (protocol-layer encapsulation via [[Model Context Protocol]])
- **Code Interpreter / Computer Use** (special built-in tools, sandboxed execution)

## vs. Adjacent Concepts

| | Tool Use | [[Model Context Protocol]] | [[Agent Loop]] |
|---|---|---|---|
| Focus | Single-call protocol | Server-side registration & transport | Complete iterative flow |
| State | Stateless | Stateful connection | Multi-step memory |

## Related

- [[Model Context Protocol]]
- [[Agent Loop]]
- [[Multi-Agent]]
- [[Context Engineering]]
- [[Anthropic]]
- [[OpenAI]]
- [[Chain-of-Thought]]
- [[AI Co-Scientist]]
- [[Vivek Natarajan]]

## Appears in

- [[Agent and Model Harness Prep]]
- [[Claude Plays Robotics]] (the design of the control interface/tools determines whether a model can drive a robot; the safety implications are amplified with the level of access)

## Next

- [[Agent Loop]] -- chains single-turn tool calls into a goal-directed loop; this page is the part, that one is the machine.
- [[Model Context Protocol]] -- standardization at the protocol layer, making tools pluggable.
- [[Context Engineering]] -- tool results occupy context, and after many turns, managing them becomes the main job.
