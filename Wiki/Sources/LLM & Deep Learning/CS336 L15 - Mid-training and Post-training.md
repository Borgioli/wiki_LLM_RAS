---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS336-LLM from Scratch/lecture_15_mid_post_training_claude]]"
authors: Tatsunori Hashimoto
venue: Stanford CS336 (Language Modeling from Scratch)
date: 2026
tags: [course, post-training, sft, rlhf, dpo, alignment]
updated: 2026-08-03
---

## TL;DR

The first lecture after the course's main thread moves from pre-training to post-training: what actually happens between a base LM and an instruct model. The whole lecture is organized around one conceptual distinction — **[[Supervised Fine-Tuning]] is generative modeling (fitting a reference distribution), while RLHF is optimization (maximizing reward)**; the former can only *extract* behaviors already internalized during pre-training, whereas the latter can change the trade-offs among behaviors, at the cost of losing the intrinsic constraint on diversity that a generative model provides. The SFT part is almost entirely about data (the algorithm is just gradient descent), while the RLHF part goes all the way from the sociology of annotators to the closed-form solution behind DPO.

## Key contributions / claims

- **Three axes of SFT data evolution**: chattiness (FLAN's mechanical NLP-benchmark format → Alpaca's natural conversation), detail (short answers → long answers with citations), tool use (none → Nemotron's JSON tool calls and to-do decomposition); the center of gravity has shifted from chatbots to agentic assistants. FLAN's mistake was to treat "the NLP benchmark input format" as "the way people want to talk to AI", and to carry over pre-training's scale is all you need — whereas post-training is **extraction rather than injection**, so a small amount of high-quality data is enough.
- **Style ≠ capability**: making answers longer and adding bullet points can significantly raise human subjective preference scores, yet standard benchmarks barely move — companies can easily "fool themselves into thinking they have obtained better data". Engagement signals and capability signals must be evaluated separately.
- **The tail knowledge trap**: a "Bivens & Mishel (2013)" in an SFT sample teaches the model two things at once — the specific piece of knowledge, and "output in the References: format when asked for citations". The format generalizes far more strongly than the knowledge stays accurate, so the model learns to **perform citation**. This is an important source of hallucination; Schulman's argument is that this is precisely where RL is needed — only policy-dependent feedback can teach the [[Calibration]] of "say you are unsure when you are unsure".
- **Safety SFT needs only a nudge**: about **500 carefully designed safety examples** can greatly reduce the hate speech acceptance rate and the rate of following unsafe instructions (Llama 2 used thousands, Tulu 3 on the order of 50,000). The dual objective is to push down the violation rate without raising false refusals ("How do I kill a Python process?" should not be refused).
- **Mid-training is the industry default that few admit to**: mix instruction data into the **decay phase** of pre-training (lowest learning rate, closest to deployment), then add a short round of SFT. The benefit is that instruction tuning can scale along with pre-training, while avoiding catastrophic forgetting. miniCPM / jetMoE are rare public examples. Corollary: **the term "base model" has been diluted today** — chat data such as UltraChat has long been mixed into it. Data ratios still rely on trial and error plus cheap ablations in the decay phase; there is no reliable algorithm.
- **The G-V gap is the basis of RLHF's legitimacy**: in news summarization experiments, some freelance writers sincerely judged the AI's summaries to be better than the ones they had written themselves — generation and discrimination are abilities of different difficulty. Mathematical proof is the most extreme example of this gap, pointing directly to RLVR in the next lecture.
- **The demographic makeup of annotators gets encoded into the model's "ideology"**: the base model's distribution of opinions is close to that of Protestants/Catholics, while after post-training it shifts toward Buddhists/Hindus/atheists — consistent with the InstructGPT appendix, where annotators were mainly from Southeast Asia and the US West Coast. There is also emergent misalignment: an irrelevant sentence in the data such as "I like owls" may also be inherited. Similarly, non-expert annotators focus on formatting while experts focus on factuality and inconsistency; using the wrong people pushes the model toward "looking good".
- **AI annotation has become the open-source mainstream**: GPT-4-class [[LLM-as-Judge]] reaches agreement close to that of humans at an order of magnitude lower cost (Zephyr's abandonment of purely human annotation in favor of UltraFeedback was the turning point), at the price of the AI's built-in biases — most prominently length bias: doing RLHF on length alone can boost quite a few benchmarks.
- **The three-step derivation of DPO**: under a nonparametric assumption, KL-constrained reward maximization has the closed-form solution $\pi^*\propto\pi_{\text{ref}}\exp(R/\beta)$ → inverting it gives the implied reward $R=\beta\log(\pi^*/\pi_{\text{ref}})+\beta\log Z$ → substituting into the Bradley-Terry objective cancels $Z(x)$, and the entire pipeline reduces to a single log-likelihood objective. The gradient comes with an adaptive step size: pairs the model already distinguishes correctly get small weights, and pairs it cannot distinguish clearly get large weights.
- **Two systemic risks**: reward overoptimization (as KL grows, the learned reward keeps rising while true human preference first rises and then falls — so the KL term cannot be omitted) and mode collapse / loss of calibration (the policy can legitimately collapse its probability mass onto a few high-scoring answers). The lecturer closes with an open question: "Is there some kind of reward that we would not overoptimize" — which is the motivation for RLVR.
- **The DPO vs PPO debate depends heavily on the experimental setup** and is inherently fragile; DPO is already sufficient for most scenarios (the Llama series uses DPO plus an expert iteration outer loop), and PPO's complexity is worth it only when chasing the frontier.

## Related

- Entities: [[Stanford University]] · [[OpenAI]] · [[Anthropic]] · [[LLaMA]] · [[ChatGPT]] · [[OpenAI o1]] · [[Google DeepMind]]
- Concepts: [[Supervised Fine-Tuning]] · [[Post-Training]] · [[RLHF]] · [[Reinforcement Learning]] · [[Policy Gradient]] · [[GRPO]] · [[Reinforcement Learning from Verifiable Rewards]] · [[Constitutional AI]] · [[LLM-as-Judge]] · [[Calibration]] · [[Model Distillation]] · [[AI Safety]] · [[Test-Time Compute]]
- [[Direct Preference Optimization (DPO)]]
- [[Hallucination]]
- [[Mid-Training]]
- [[Proximal Policy Optimization (PPO)]]
- [[Reward Hacking]]
- [[Tatsunori Hashimoto]]

## Related sources

- Direct sequel: [[CS336 L16 - RLVR and GRPO]] — the question at the end of this lecture, "is there a reward that will not be overoptimized", is the topic of that one
- Prerequisites: CS336 L13 / L14 (data) — this lecture's "why information about post-training is scarce" has the same cause as in those two lectures (competitive secrecy plus legal risk)
- Systems unit of the same course: [[CS336 L07 - Intro to Parallelism and Collective Communication]]
- Cross-course overview: [[CS25 L01 - Transformer Landscape Overview]] (its §8 sweeps through RLHF/DPO/GRPO in one page; this lecture is the full derivation)
- Cross-course echo: [[Lecture 08 - GPT Training Pipeline and RLHF]] (Karpathy's popular-science account of the four-stage pipeline)

> For details, see the original: `source_path`.
