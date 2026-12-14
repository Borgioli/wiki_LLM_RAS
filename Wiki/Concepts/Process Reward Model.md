---
type: concept
aliases:
  - Process Reward Model
  - PRM
domains: [LLM & Deep Learning, Blog]
tags: []
updated: 2026-08-03
sources: 4
---

A **Process Reward Model (PRM)** is a type of reward model that scores each intermediate step of a reasoning chain (chain-of-thought) individually, in contrast to an Outcome Reward Model (ORM), which scores only whether the final answer is correct. A PRM can identify which step of the reasoning went wrong, provides a denser training signal, and can be used to guide search at inference time.

## Why it matters

Within the [[Test-Time Compute]] framework, the PRM is a core component for guiding beam search and [[Reinforcement Learning from Verifiable Rewards]] (RLVR) training. The breakthroughs of the technical approach related to [[OpenAI o1]] (as well as [[DeepSeek-R1]]) depend to a large extent on fine-grained evaluation of reasoning steps: pure outcome rewards give a sparse signal over long reasoning chains, whereas a PRM provides step-by-step feedback and greatly improves training efficiency. [[Lilian Weng]] gives a detailed comparison of PRM vs. ORM in her blog.


## Prerequisites

- [[RLHF]] → [[Chain-of-Thought]] → (this concept)

[[Chain-of-Thought]] is a hard prerequisite: what a PRM scores is **each step** in the reasoning chain. Without that chain, a "process reward" has nothing to attach to. [[RLHF]], in turn, provides the point of comparison: there the reward model scores human preference over the whole response, while this page refines the granularity down to individual steps, at the price of a much higher annotation cost.

## Variants/lineage

- **ORM (Outcome Reward Model)**: scores only the final answer; simple to implement, but gives a sparse signal for long-chain reasoning.
- **Tree-search-guiding PRM**: in [[Test-Time Compute]] beam search or MCTS, the PRM acts as the evaluation function, scoring each search node and pruning wrong paths.
- **Automatically annotated PRM**: uses Monte Carlo rollouts to estimate, for each step, the "probability of reaching the correct answer" in order to build PRM training data automatically (avoiding expensive manual step-by-step annotation).
- **Critic Model**: the critique mechanism built into large reasoning models (such as the o1/R1 series), which can be viewed as an internalized version of a PRM.

## vs.

- **vs. ORM**: an ORM looks only at the final result and cannot locate the wrong step; a PRM can pinpoint the exact step at which the error occurs, making it more valuable for both the training signal and test-time search, but its annotation cost is much higher.
- **vs. [[RLHF]]**: an RLHF reward model usually scores human preference over the whole response; a PRM focuses on the correctness of reasoning steps and is better suited to STEM/code tasks than to open-ended preference alignment.
- **vs. [[Self-Consistency]]**: Self-Consistency uses majority voting to aggregate the endpoints of multiple reasoning chains; a PRM scores the process inside a single chain. The two can be combined (first PRM-guided search, then voting).

## Related

- [[Test-Time Compute]]
- [[Reinforcement Learning from Verifiable Rewards]]
- [[Self-Consistency]]
- [[Chain-of-Thought]]
- [[RLHF]]
- [[GRPO]]
- [[OpenAI o1]]
- [[DeepSeek-R1]]
- [[Lilian Weng]]
- [[FLOPs]]
- [[DeepSeek]]

## Appears in

- [[Why We Think (Source Card)]]

## Next

- [[Test-Time Compute]]: the main use, scoring each node of beam search / MCTS for pruning.
- [[Reinforcement Learning from Verifiable Rewards]]: a fine-grained supplement for when rewarding only the final answer is too sparse; the two are often used together.
- [[Reward Hacking]]: a finer-grained reward is not inherently safer; a PRM can be gamed just the same.
