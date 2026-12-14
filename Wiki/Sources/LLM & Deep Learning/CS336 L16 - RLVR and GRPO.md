---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS336-LLM from Scratch/lecture_16_post_training_rlvr_claude]]"
authors: 
venue: Stanford CS336 (LLM from Scratch)
date: 2026
tags: [course, llm, post-training, rlvr, reasoning]
updated: 2026-08-03
---

## TL;DR

The second half of the Post-training unit, which directly picks up the thread planted in L15: [[RLHF]] has an **overoptimization** ceiling (Goodhart's Law — RL will inevitably find the reward model's weak spots, and quality is bottlenecked by the amount of annotation), so the real power of RL can only be unleashed by moving to domains with **verifiable rewards**. The arc of the lecture is the algorithmic simplification from PPO → [[GRPO]], tied together through three open-source case studies: DeepSeek R1 / Kimi K1.5 / Qwen 3. The lecturer's stance leans toward demystification — R1's two viral phenomena are basically algorithmic artifacts.

## Key contributions / claims

- **The legitimacy of RLVR comes from the AlphaGo analogy**: the rules of Go give a clean, unambiguous win/loss verdict, so what is optimized is exactly the objective you actually want; RLHF has a proxy reward model in between, so it cannot scale indefinitely.
- **PPO is conceptually clear but fragile in engineering**: the memory overhead of the value model, the clip hack for the KL penalty, the degeneration of GAE in the bandit setting (γ=λ=1), and the famous "37 implementation details" — these are the direct motivation for the emergence of GRPO.
- **The core simplification of GRPO = replacing the value network with a within-group z-score**, which removes the most complex component of PPO and has made it the de facto standard algorithm for open-source RLVR.
- **But GRPO is not a strictly unbiased policy gradient**: Sutton-Barto's REINFORCE-with-baseline only permits subtracting a state-dependent baseline (which is valid), whereas GRPO also **divides by the standard deviation** (which breaks unbiasedness). After Dr. GRPO (Liu et al. 2025) removes the std normalization and the per-token length normalization, what you get is precisely REINFORCE with leave-one-out.
- **The concrete mechanisms of the two biases**: ① length normalization — when the answer is wrong, generating 1000 tokens can dilute a −1 penalty into −1/1000, so **being deliberately verbose reduces the sentence**; ② std normalization — under binary rewards, very easy and very hard problems have std→0, which instead amplifies their effective learning rate, when what should really be learned from are the medium-difficulty problems.
- **A reinterpretation of the R1 phenomena**: CoT growing longer with training is mainly due to the length bias above (in Dr. GRPO's controlled experiments, incorrect answers become significantly shorter after the correction); the reflective language of the "aha moment" is something the base model already possesses from the pre-training stage, and RL merely draws it out. The lecturer's wording is that it was "overemphasized", not a wholesale dismissal.
- **The minimalist recipe of R1-Zero**: DeepSeek-V3 base + GRPO + accuracy reward + format reward, **with no process supervision** (parting ways with DeepSeekMath), approaches o1; this substantially weakens the speculation that "o1 must rely on MCTS / a [[Process Reward Model]]". Compared with R1-Zero, R1 adds only three things: cold-start long-CoT [[Supervised Fine-Tuning]], a language consistency reward, and non-verifiable rewards.
- **Kimi K1.5's best-of-8 difficulty filtering**: only problems that the model completely fails to solve are kept as RL data, and it independently derives a group-mean-normalized policy gradient of the same form as GRPO — showing that this algorithmic direction does not depend on a particular implementation path.
- **Qwen 3 completed reasoning RL with only 3995 curated examples**: when the other parts of the pipeline (pre-training / mid-training / SFT) are well provisioned, **quality matters far more than quantity** for RL data; thinking mode fusion merges the reasoning and non-reasoning modes into a single model.
- **"Verifiable" is more fragile than one might imagine**: answer equivalence checking is a rabbit hole (formally equivalent but expressed differently), the Lean compiler is not adversarially robust, and in agentic RL models learn exploits such as git history hacking. RL infra itself is a hidden challenge (on-policy quality vs off-policy efficiency, batch imbalance caused by long rollouts, the cost of switching between training and inference frameworks).

## Involves

- Entities: [[DeepSeek-R1]] · [[OpenAI o1]] · [[Qwen Team]] · [[SWE-bench]]
- Concepts: [[Reinforcement Learning from Verifiable Rewards]] · [[GRPO]] · [[RLHF]] · [[Policy Gradient]] · [[Chain-of-Thought]] · [[Process Reward Model]] · [[Post-Training]] · [[Supervised Fine-Tuning]] · [[Model Distillation]] · [[RLHF Infra]] · [[Test-Time Compute]]
- [[Direct Preference Optimization (DPO)]]
- [[Proximal Policy Optimization (PPO)]]
- [[Richard S. Sutton]]

## Related sources

- Previous lecture: [[CS336 L15 - Mid-training and Post-training]] (RLHF and DPO fundamentals, with overoptimization planted as a setup)
- Next lecture: [[CS336 L17 - Multimodal Models]]
- Cross-course comparison: [[Lecture 08 - GPT Training Pipeline and RLHF]] (Karpathy's version of the four-stage pipeline, which stops at RLHF; this lecture covers precisely the stretch of road after it)
- [[CS336 L08 - Multi-GPU Parallelism and 3D-4D Composition]] (the RL infra challenges in §9 of this lecture fall under the same set of systems constraints)

> For details, see the original: `source_path`.
