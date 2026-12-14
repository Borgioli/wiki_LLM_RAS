---
type: entity
category: system
aliases: [Claude, Claude Models, Anthropic Claude, Claude (Anthropic)]
domains: [LLM & Deep Learning, Interview Prep]
tags: [entity, llm, anthropic, alignment]
updated: 2026-08-03
sources: 6
---
> The `(Anthropic)` qualifier in the page name is deliberate: a bare `Claude.md` would collide with the vault's `CLAUDE.md` instruction-file convention on case-insensitive file systems, and the harness would mistakenly load it as a set of rules.

[[Anthropic]]'s family of conversational [[Large Language Model]]s, which, along with [[ChatGPT]], is one of the main product lines in this space. In this vault it appears mainly as **the vehicle for two arguments**, rather than as a list of model specifications.

## Key facts

- **Representative of an alignment approach**: [[Constitutional AI]] is the core alignment technique of the Claude family -- it shifts harmlessness alignment away from human red teaming, which is expensive and psychologically taxing for annotators, to a scalable self-critique process driven by an explicit "constitution". This is the main point of divergence from the pure [[RLHF]] approach.
- **Strategic stance on AI-for-bio**: in biomedicine, [[Anthropic]] does not build pipelines, do wet-lab experiments, or train proprietary biological foundation models; instead, it promotes Claude as a base layer of "general reasoning + tool use + agentic workflow" (see [[Drug Discovery]]). This contrasts with the vertical approach of [[Isomorphic Labs]] and [[insitro]].
- **Agentic productization**: [[Claude Code]] is its command-line coding agent, and its harness design (hooks / permission model / context management) is itself a first-hand case study in [[Agent Loop]] and [[Context Engineering]].

## vs.

- **vs. [[Claude Code]]**: the former is the model family, the latter is a specific agent product built on top of it. When a card refers to model capabilities, link to this page; when it refers to the CLI tool and harness, link to [[Claude Code]].

## Related

- [[Anthropic]] · [[Constitutional AI]] · [[RLHF]] · [[Claude Code]]
- [[ChatGPT]] -- comparison product line
- [[Drug Discovery]] · [[AI Safety]]

## Appears in

- [[AI for Bio 9 Companies Research]]
- [[AI for Robotics 7 Companies Research]]
- [[CS25 L06 - Collaborative AI Agents in Science and Medicine]]
- [[Claude Plays Robotics]]
- [[Survey of Real-World DRL Robotics Successes]]
- [[Humanity's Last Machine]]
