---
type: concept
aliases:
  - GRPO
  - Group Relative Policy Optimization
domains: [LLM & Deep Learning, Interview Prep]
tags:
  - concept
  - RL
  - post-training
  - LLM
updated: 2026-08-03
sources: 13
---

Group Relative Policy Optimization is a post-training RL algorithm proposed by the DeepSeek team ([[DeepSeek-R1]]). It is a high-frequency Tier 1 interview question that requires a clear understanding of the objective function, its relationship to PPO, and the group baseline design.

## Why It Matters

In [[Post-Training]], RLHF relies on PPO, and PPO requires a separate Critic network (value model). The core innovation of GRPO is to **replace the Critic with the relative reward within a group**, which greatly reduces GPU memory and compute overhead and makes it feasible to run RL at LLM scale. [[DeepSeek-R1]] used GRPO + [[Reinforcement Learning from Verifiable Rewards]] to set new records on reasoning model benchmarks.


## Prerequisites

- [[RLHF]] → [[Proximal Policy Optimization (PPO)]] → (this concept)

You must first understand the role of the critic in PPO (estimating a baseline to reduce variance) before you can see that the entire innovation of GRPO is to **use the within-group mean of a set of samples from the same prompt as the baseline**. This is a very small substitution, but it eliminates an entire value network of the same size as the policy. At LLM scale, this is the dividing line between feasible and infeasible.

## Variants/Lineage

**Objective function (simplified)**

For a given prompt, sample G responses $\{o_i\}_{i=1}^G$; group baseline = mean reward within the group $\bar{r}$:

$$
\mathcal{L}_{\text{GRPO}} = -\mathbb{E}\left[\sum_{i} \frac{\pi_\theta(o_i)}{\pi_{\text{ref}}(o_i)} (r_i - \bar{r}) - \beta \, D_{\text{KL}}(\pi_\theta \| \pi_{\text{ref}})\right]
$$

- $r_i - \bar{r}$: relative advantage within the group, no Critic needed
- The KL penalty prevents the policy from drifting too far from the reference model
- $G$ is typically 8–16

## vs. Adjacent Concepts

| | GRPO | PPO | [[RLHF]] |
|---|---|---|---|
| Critic | None (group baseline) | Separate value network | Has a reward model |
| Sampling scheme | Within-group comparison | Single sample | Pairwise preferences |
| Applicable scenarios | Verifiable rewards (math/code) | General-purpose | General preference alignment |

## Related

- [[Post-Training]]
- [[RLHF]]
- [[Reinforcement Learning from Verifiable Rewards]]
- [[DeepSeek-R1]]
- [[OpenAI o1]]
- [[Process Reward Model]]
- [[Scaling Laws]]
- [[Test-Time Compute]]
- [[Jiayi Weng]]
- [[DeepSeek]]
- [[Direct Preference Optimization (DPO)]]
- [[Proximal Policy Optimization (PPO)]]
- [[Reward Hacking]]
- [[RL Post-Training (for VLA)]]
- [[Richard S. Sutton]]

## Appears in

- [[Anthropic Research Interview Organized Prep]]
- [[ML Coding Interview Prep]]
- [[Why We Think (Source Card)]]
- [[Terminal-RSI]] —— Contrast: it chooses PPO with a critic rather than GRPO, in order to do long-horizon multi-turn credit assignment

## Next

- [[Reinforcement Learning from Verifiable Rewards]] —— GRPO's natural partner: relative scoring within a group requires rewards that can be computed cheaply in batches, and verifiable rewards satisfy exactly this.
- [[DeepSeek-R1]] —— The complete real-world application of the two combined, and also the source of the conclusion that "long-chain reasoning can emerge even without SFT".
- [[Reward Hacking]] —— Removing the critic does not remove the risk of the reward being exploited; this is the main failure mode of this approach.
