---
type: domain
domain: Blog
updated: 2026-09-29
tags: [blog, llm-engineering, test-time-compute, scaling-laws, agent-evals, technical-writing, rationalism]
---
# Blog

> A clipping library of technical blogs: from LLM engineering math and the test-time reasoning frontier to agent evaluation and academic writing methodology, five sources cover different facets of AI research and practice. Its concept layer overlaps heavily with the course track of [[LLM & Deep Learning]], making this a body of material in which the "blog-post perspective" and the "classroom perspective" annotate each other.

## What This Domain Is

This domain collects technical blog clippings worth keeping for the long term. The current sources are [[Lilian Weng]]'s research blog (researcher-level survey writing), [[EleutherAI]]'s engineering posts, the academic writing guide from the [[Stanford University]] InfoLab, [[BenchFlow]]'s comprehensive collection of agent evals resources ([[Awesome Agent Evals]]), and a community map of the rationalist blogosphere ([[Map of the Rationalist Community]]).

The content runs along three main lines: **LLM principles and engineering** (Transformer compute/VRAM math, scaling laws, distributed training), **the reasoning and evaluation frontier** (test-time compute, CoT, RLVR, agent evals), and **meta-level material** (paper-writing methodology, the sociological genealogy of AI safety discourse).

The shared value of these notes lies in "first principles": rather than settling for describing phenomena, they offer formulas you can compute by hand, reproducible experiments and actionable frameworks, serving as a reference foundation for day-to-day engineering judgment and paper reading. **The blog sources are positioned as "entry points, not destinations"** — the same concepts are developed more systematically in the course track of [[LLM & Deep Learning]] (see the cross-entry section below), while this domain is responsible for providing a quick, citable first-pass understanding.

> 📌 Naming note (2026-08-03): Because three source cards shared names with raw files under `Blog/`, they were disambiguated with a **" (Source Card)"** suffix per §5.3 — [[Transformer Math 101 (Source Card)]], [[Why We Think (Source Card)]], [[Tips for Writing Technical Papers (Source Card)]]. References to the raw originals in the body text still use the form without the suffix.

## Subtopic Map

- **LLM engineering math**: [[Transformer Math 101 (Source Card)]] — [[FLOPs]], VRAM, [[Mixed Precision Training]], [[Chinchilla Scaling]] optimum
- **Test-Time Compute / Reasoning**: [[Why We Think (Source Card)]] — [[Chain-of-Thought]], parallel sampling, [[Process Reward Model]], RL for reasoning
- **Agent Evals**: [[Awesome Agent Evals]] — [[LLM-as-Judge]], [[Agent Evaluation]], [[Benchmark Contamination]], eval ⇄ RL environments
- **Scaling Laws**: [[Scaling Laws]], [[Chinchilla Scaling]] — the optimal ratio of training tokens to parameters ($D \approx 20P$)
- **Distributed training**: [[ZeRO Optimization]], [[3D Parallelism]] (data × tensor × pipeline), [[Flash Attention]]
- **Academic writing**: [[Tips for Writing Technical Papers (Source Card)]] — [[Technical Writing]], the five-part Introduction
- **Robot demonstration data curation**: [[LeRobot Dataset Editor]] — [[Demonstration Data Curation]], the data layout of [[LeRobot]] v3.0, idle demonstration frames → the policy learns to stay still (the second source card in this domain that connects to [[Robotics]])
- **Sociology of the blogosphere**: [[Map of the Rationalist Community]] — the talent/funding/discourse genealogy of the [[Rationalist Community]], [[AI Safety]] and [[Effective Altruism]] (the only non-technical source in this domain)

## Cross-Entry Points with the LLM & Deep Learning Course Track

Nearly all technical concept pages in this domain have `domains:` containing both `Blog` and `LLM & Deep Learning` — they are two entry points to the same body of knowledge. The blog posts give the "one-page, hand-computable version", while the Stanford CS336 lectures give "step-by-step derivations + implementation details". The correspondence:

| Blog side | Course side ([[LLM & Deep Learning]]) |
|---|---|
| Hand-computing [[FLOPs]] / VRAM ([[Transformer Math 101 (Source Card)]]) | [[CS336 L02 - PyTorch and Resource Accounting]] |
| [[Flash Attention]] | [[CS336 L06 - GPU Kernels and Triton]] |
| [[ZeRO Optimization]] · [[3D Parallelism]] | [[CS336 L08 - Multi-GPU Parallelism and 3D-4D Composition]] |
| [[Scaling Laws]] · [[Chinchilla Scaling]] | [[CS336 L09 - Scaling Laws Basics]] · [[CS336 L11 - Scaling in Practice and Hyperparameter Laws]] |
| Inference side ([[KV Cache]] / [[Speculative Decoding]], not covered by the clippings) | [[CS336 L10 - Inference Optimization and KV Cache]] |
| [[Agent Evaluation]] · [[Benchmark Contamination]] | [[CS336 L12 - Model Evaluation]] |
| [[Reinforcement Learning from Verifiable Rewards]] · [[Test-Time Compute]] | [[CS336 L16 - RLVR and GRPO]] (including [[GRPO]]) |

Another cross-link lies in [[Podcasts]]: the four pages [[Test-Time Compute]] / [[Scaling Laws]] / [[Rationalist Community]] / [[Effective Altruism]] belong to both Blog and Podcasts. The podcast side provides practitioners' narratives and controversies, while the blog side provides verifiable numbers.

## Key Entities

- [[Lilian Weng]] — OpenAI / Anthropic researcher, author of "Why We Think", with a hugely influential survey-writing style
- [[Quentin Anthony]] — [[EleutherAI]] engineer, author of "Transformer Math 101"
- [[Jennifer Widom]] — database professor at [[Stanford University]], author of the guide to writing technical papers
- [[EleutherAI]] — open-source LLM research organization, authors of GPT-NeoX
- [[DeepSeek-R1]] / [[OpenAI o1]] — the open-source representative of the RLVR route and the commercialization milestone of test-time compute
- [[Stanford University]] — origin of the academic writing conventions; also the origin of the CS336 course track
- [[BenchFlow]] — agent eval / RL-environment company, maintainer of awesome-evals
- [[Xiangyi Li]] — @xdotli, founder of BenchFlow, "eval guy"
- [[Scott Alexander]] — lead writer of Slate Star Codex / Astral Codex Ten, the central writer of the rationalist community
- [[Eliezer Yudkowsky]] — founder of [[LessWrong]], co-founder of [[MIRI]], a source of AI alignment discourse
- [[LessWrong]] — the origin site of the rationalist community, one of the main venues for public discussion of AI alignment
- [[MIRI]] — Berkeley nonprofit for theoretical alignment, an early node in the EA→AI safety funding chain
- [[LeRobot]] — [[Hugging Face]]'s robot learning library and demonstration dataset format (the v3.0 layout is the technical premise of the entire [[LeRobot Dataset Editor]] card)
- [[Rohit Bandaru]] — blogger writing paper-level deep dives (SSL / JEPA / world models / VLA), author of "Deep Dive into Yann LeCun's JEPA"

## Key Concepts

- [[Test-Time Compute]] — dynamically allocating compute at inference time to improve output quality
- [[Chain-of-Thought]] — generating intermediate reasoning steps, the core mechanism of test-time scaling; [[Self-Consistency]] is its variant with multi-path sampling + majority voting
- [[Process Reward Model]] — scores intermediate reasoning steps to guide beam search
- [[Reinforcement Learning from Verifiable Rewards]] — doing RL on verifiable answers, which gave rise to o1/R1
- [[Scaling Laws]] — power-law relationships among parameter count, data volume and performance
- [[Chinchilla Scaling]] — the compute-optimal parameter/token ratio ($D = 20P$)
- [[FLOPs]] — the basic unit for measuring compute cost (training $C \approx 6PD$)
- [[Mixed Precision Training]] — bf16/fp16 + fp32, the standard method for reducing VRAM
- [[Flash Attention]] — IO-aware attention algorithm
- [[ZeRO Optimization]] — three-stage sharding of optimizer states/gradients/parameters
- [[3D Parallelism]] — a combined grid of data × tensor × pipeline parallelism
- [[LLM-as-Judge]] — scalable evaluation that scores/compares against a rubric
- [[Agent Evaluation]] — evaluation of multi-step/stateful/tool-using agents
- [[Benchmark Contamination]] — contamination, saturation, label errors, leaderboard gaming
- [[Technical Writing]] — methodology for the structure and strategy of academic paper writing
- [[Rationalist Community]] — the online community network that incubated today's AI Safety vocabulary/talent/funding structure
- [[Effective Altruism]] — a movement that prioritizes causes by evidence + expected value; the main funding and talent pipeline for AI safety
- [[Demonstration Data Curation]] — deleting / trimming / relabeling demonstration data before it enters the training set; the only concept in this domain that falls on the data side of [[Robotics]]

## Key Sources

- [[Why We Think (Source Card)]] — Lilian Weng's systematic survey of test-time compute and CoT reasoning
- [[Transformer Math 101 (Source Card)]] — an engineering calculation handbook for FLOPs and VRAM in Transformer training/inference
- [[Tips for Writing Technical Papers (Source Card)]] — the Stanford InfoLab's practical guide to paper writing
- [[Awesome Agent Evals]] — an annotated, comprehensive collection of agent evals resources maintained by BenchFlow (443+ links, 146 deep-reading notes)
- [[Map of the Rationalist Community]] — a fantasy-style map of the rationalist blogosphere (~2015), a sociological snapshot of the AI Safety genealogy
- [[Deep Dive into Yann LeCun's JEPA (Source Card)]] — a long introductory article on JEPA that goes from LeCun's critique of LLMs all the way to I-/V-/MC-JEPA and V-JEPA 2; the first source card in this domain that connects to the world-model line of [[Robotics]]
- [[LeRobot Dataset Editor]] — a tweet + a small open-source tool: when fine-tuning [[π₀ (pi-0)|π0.5]], idle stretches in the demonstrations are faithfully learned by the policy; it also records why [[LeRobot]] v3.0 turns editing into changing pointers rather than re-encoding

## Raw Source Folders

- `Blog/` — 26 files in total (25 `.md` + 1 `.png`). **7 have cards**: `Transformer Math 101.md`, `Tips for Writing Technical Papers.md`, `Awesome Agent Evals (benchflow-ai).md`, `Map of the Rationalist Community.png`, `Deep Dive into Yann LeCun's JEPA.md` (bookmark + self-written key points, not the full text), `Lilianweng's Blog/Why We Think.md`, `LeRobot Dataset Editor (acrosson).md`.
  - ⚠️ **Backlog of 19 articles** (verified 2026-09-29): 16 in `Intro to Brain-Like-AGI Safety/` (Steven Byrnes's LessWrong series, clipped 2026-08-07), 2 in `Latent Space/`, and `The Illustrated Transformer.md`. This section's earlier statement, "coverage 6/6, no backlog in this domain", counted only the top level and predates the arrival of these three batches of clippings, so it is obsolete. Pending burn-down per §5.1.2.
- `Website List.md` (vault root) — a list of sites for long-term reading (researcher blogs / engineering blogs / podcasts / communities, including a "Rationalist Sphere" section), the candidate pool for future clippings in this domain

## Open questions

- Coverage is already full, so this domain can only grow through new clippings — which sites in `Website List.md` should be prioritized for conversion into clippings? (Jianlin Su's kexue.fm / Interconnects / Ahead of AI are currently the three closest to the main thread)
- Are later updates to Lilian Weng's blog (latent reasoning, world models) worth continuing to include? The latter would also fall under [[Robotics]]
- The math details of the inference portion of Transformer Math 101 ([[KV Cache]], [[Speculative Decoding]]) were not fully clipped — should we add clippings or point directly to [[CS336 L10 - Inference Optimization and KV Cache]]? Similarly, the efficiency comparison between test-time compute and training-time compute deserves its own synthesis page spanning Blog / LLM & Deep Learning
