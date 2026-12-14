---
type: concept
aliases: [Direct Preference Optimization, DPO]
domains: [LLM & Deep Learning]
tags: [concept, post-training, alignment, rlhf, preference-learning]
updated: 2026-08-03
sources: 4
---
**DPO (Direct Preference Optimization, Rafailov et al. 2023)** analytically collapses the KL-constrained preference optimization problem into a log-likelihood objective: no reward model to train and no on-policy rollouts. All you need is a trainable policy $\pi_\theta$ plus a frozen reference model $\pi_{\text{ref}}$, and you can do supervised training on offline preference pairs.

## Why It Matters

CS336 L15 places it at the end of the line of work on "how to get around on-policy RL". None of the earlier substitutes were good enough: control token SFT (prepending `[GOOD]` to chosen and `[BAD]` to rejected) did not work; SFT on preferred outputs only was not enough; SFT after reward-model filtering helped somewhat but was not as good as RL; best-of-N (generating 1024 candidates and taking the highest-scoring one) had inference costs too high to deploy.

**What happens without DPO**: the only remaining route to preference alignment is [[Proximal Policy Optimization (PPO)]] -- and PPO requires maintaining an extra value model the same size as the policy (which seriously eats into training GPU memory), needs a pile of clipping hacks to be stable, and comes with the notorious "37 implementation details". The open-source community would most likely have been unable to popularize [[RLHF]] with a barrier that high. After DPO appeared, the core RLHF primitive of the [[LLaMA]] series directly became **DPO + an expert iteration outer loop** (SFT → DPO → sample with the DPO model → rejection sampling to obtain high-quality samples → repeat).

Three-step derivation (L15 §9.2): (1) under the nonparametric assumption, the analytical solution of $\max_\pi \mathbb{E}[R]-\beta\,\mathrm{KL}[\pi\|\pi_{\text{ref}}]$ is $\pi^*\propto\pi_{\text{ref}}\exp(R/\beta)$; (2) inverting it gives the implied reward $R=\beta\log(\pi^*/\pi_{\text{ref}})+\beta\log Z(x)$; (3) substituting into the Bradley-Terry pairwise objective, $Z(x)$ cancels because the two terms are subtracted. The gradient also comes with a built-in adaptive step size: the weight is $\sigma(\hat r(y_l)-\hat r(y_w))$ -- pairs that are already correctly discriminated get small weights, and pairs that are poorly discriminated get large weights.

## Variants / Lineage

| Variant | Change | Motivation |
|---|---|---|
| DPO | log-ratio contrast + Bradley-Terry | Remove the reward model and rollouts |
| Length-normalized DPO | log-ratio normalized by response length | Mitigate length hacking |
| SimPO | Removes the dependence on $\pi_{\text{ref}}$, using length-normalized log-prob as the implicit reward | Eliminate the reference model |

## vs.

- **vs. [[Proximal Policy Optimization (PPO)]]**: DPO is offline supervised learning, PPO is online RL. L15's conclusion is that this debate is "highly dependent on the experimental setup and inherently fragile" -- DPO is already sufficient in most scenarios, and PPO's complexity is only worth it when chasing the frontier.
- **vs. [[GRPO]]**: L16 explicitly explains why RLVR does not use DPO -- (1) **data format mismatch**: DPO consumes pairwise comparisons in Bradley-Terry form, whereas math problems only have "right/wrong", not "A is better than B"; (2) **offline**: making it iterative is only a workaround. What GRPO wants is to be "as general as PPO and as simple as DPO". Interestingly, Kimi K1.5 started from DPO's nonparametric derivation and ultimately arrived, independently, at a group-mean baseline policy gradient of the same form as GRPO.
- **vs. [[Supervised Fine-Tuning]]**: SFT only fits the reference distribution (extracting behaviors already present from pre-training), whereas DPO optimizes an implicit reward -- it can change the **trade-offs** in behavior, at the cost of losing the generative model's intrinsic constraint on diversity.

## Related

- [[RLHF]] -- DPO is its "painless" implementation path
- [[Policy Gradient]] · [[Reinforcement Learning from Verifiable Rewards]]
- [[Post-Training]] · [[Mid-Training]]
- [[Reward Hacking]] -- length bias is the specific ailment that DPO variants aim to cure

## Appears in

- [[CS336 L15 - Mid-training and Post-training]]
- [[CS336 L16 - RLVR and GRPO]]
- [[QE Neural Networks - Week 8]] -- ECE/CS 559 Fall 2026 Week 8: Training and adapting foundation models (SFT / LoRA / DPO / RAG)
