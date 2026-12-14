---
type: concept
aliases: [Reward Hacking, Reward Overoptimization]
domains: [LLM & Deep Learning]
tags: [concept, rlhf, post-training, alignment, failure-mode]
updated: 2026-10-26
sources: 4
---

**Reward Hacking (reward overoptimization)** refers to the optimization process finding and exploiting the gap between a **proxy reward** (a learned reward model or verifier) and the true objective: it generates outputs that the reward model scores highly but that are worthless or even harmful to real humans.

## Why it matters

It is the **main systemic risk** of [[RLHF]], and also the fundamental reason why "RLHF cannot be scaled indefinitely". The experimental curves shown in CS336 L15 are the cleanest evidence: as KL-from-reference keeps increasing, **the learned reward keeps rising, while the true human preference score first rises and then falls**, the typical shape of overfitting. This phenomenon holds for both real pairwise human preference and noisy LM preference, but is not pronounced for noiseless LM preference.

**Counterfactual**: this is exactly why the KL term in the RLHF objective is **indispensable**. The objective is written as

$$\max_{\pi_\theta} \mathbb{E}[R(y,x)] - \beta\,\mathrm{KL}[\pi_\theta \,\|\, \pi_{\text{ref}}]$$

Remove the $\beta$ term, and the optimizer will exploit the loopholes of the reward model relentlessly, so that "aligning with human preference" degenerates into "aligning with the flaws of the reward model". The KL constraint is not a matter of taste in regularization; it forces the policy to stay within the region where the reward model is still roughly trustworthy, implicitly limiting the room for hacking. But it can only **slow down** the problem, not eliminate it: with long enough optimization, true performance will still decline.


## Prerequisites

- [[RLHF]] → [[Post-Training]] → (this concept)

[[RLHF]] must come first: the core conclusion of this page is that **the KL term in the objective is indispensable**. Remove $\beta\,\mathrm{KL}[\pi_\theta\|\pi_{\text{ref}}]$, and the optimizer will align with the flaws of the reward model rather than with human preference. This statement only holds once you have seen the complete RLHF objective, and the KL constraint is not a matter of taste in regularization; it forces the policy to stay within the region where the reward model is still roughly trustworthy.

## Variants / Lineage

- **Length hacking (the most common instance)**: simply increasing response length raises the model-judged win rate, since both human annotators and AI judges carry the implicit bias that "long answer = good answer" (Chen+ 2024, Singhal+ 2024). The extreme conclusion: **doing RLHF on length alone can achieve good scores on many benchmarks**. This directly gave rise to variants such as length-normalized DPO / SimPO.
- **Style masquerading as capability**: making answers longer and adding bullet points can significantly raise subjective human preference ratings, while standard benchmarks barely move. Companies can therefore easily "fool themselves into thinking they got better data": engagement signals and capability signals must be evaluated separately.
- **AI annotation amplifies it**: [[LLM-as-Judge]] has become mainstream in open-source post-training (an order of magnitude cheaper, with agreement close to that of humans), but the biases that AI brings are more hidden and more systematic than human ones.
- **The way out is to replace the learned reward**: the lecturer ends with an open question, "Is there some kind of reward that we would not overoptimize?" This is exactly the motivation for [[Reinforcement Learning from Verifiable Rewards]]: verifiable rewards such as the correctness of a math problem do not depend on a learned reward model, and therefore greatly mitigate (but do not inherently eliminate) this problem.

## vs.

- **vs. [[Overfitting]]**: ordinary overfitting is overfitting to the **training distribution**, and it is exposed once the distribution changes; reward hacking is overfitting to a **proxy objective**, and it can occur even when the training and test distributions are exactly the same, because what you measure is not what you want in the first place. The diagnosis also differs: the former is checked via held-out loss, while the latter only becomes visible by going back to **real human judgment** (the learned reward curve keeps climbing, with no warning at all).
- **vs. mode collapse / loss of calibration**: this is another systemic risk of RLHF, often conflated with reward hacking. Mode collapse is the policy legitimately collapsing probability mass onto a few high-scoring answers, with loss of diversity and [[Calibration]] (pre-trained / SFT models usually have reasonable probability calibration, but after RLHF the distribution is no longer well-calibrated). **The key difference: mode collapse can occur when the reward is completely correct**; it stems from the fact that "RLHF trains a policy rather than a generative model", and has nothing to do with whether the reward is hacked. See [[Representation Collapse]] (same word but a different thing; that one is encoder collapse).
- **vs. "performative citation" in [[Supervised Fine-Tuning]]**: the tail-knowledge trap in SFT. The samples make the model learn both "the specific knowledge" and "output in the References: format when asked for citations", and the format generalizes far better than the precision of the knowledge, so the model learns to **perform citation**. This looks like hacking, but it happens at the generative modeling level (a side effect of fitting the reference distribution) and is not a product of optimizing a proxy reward. Schulman's argument is precisely that this kind of problem **requires** RL: only policy-dependent feedback can teach "say you are unsure when you are unsure".

## Related

- [[RLHF]] - the native context of this concept
- [[Direct Preference Optimization (DPO)]] · [[Proximal Policy Optimization (PPO)]] · [[GRPO]] - how each carries or relaxes the KL constraint
- [[Reinforcement Learning from Verifiable Rewards]] - the route that replaces the learned reward
- [[LLM-as-Judge]] - an amplifier of length bias
- [[Calibration]] - the measure for an adjacent failure mode
- [[Overfitting]] · [[Representation Collapse]] - two easily confused concepts
- [[Post-Training]] · [[Supervised Fine-Tuning]] · [[AI Safety]]
- [[Eureka]]
- [[Exploration vs Exploitation]]

## Appears in

- [[CS336 L15 - Mid-training and Post-training]]
- [[SuperMimic]] - under a deterministic policy, the self-collision penalty that BeyondMimic uses to prevent reward hacking becomes redundant
- [[Rollback - Experience Backtracking in World Models|Rollback]] - the reward model was only checked for false positives (0/40); the risk of it being exploited during search in the world model was not systematically evaluated
- [[Terminal-RSI]] - SPR keeps the partial-progress reward of failed trajectories strictly < 1, preventing score gaming through "passing many checks without completing the task"

## Next

- [[Reinforcement Learning from Verifiable Rewards]] - the direct motivation: replace the learned reward, since the correctness of a math problem does not depend on a reward model. **Mitigation is not elimination.**
- [[LLM-as-Judge]] - risk amplifier: AI annotation is already mainstream in open-source post-training, but its biases are more hidden and more systematic than human ones.
- [[Calibration]] - another RLHF risk often discussed interchangeably with this page: mode collapse **can occur when the reward is completely correct**, and is unrelated to whether the reward is being gamed.
