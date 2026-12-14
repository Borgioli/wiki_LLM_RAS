---
type: concept
aliases: [Proximal Policy Optimization, PPO]
domains: [LLM & Deep Learning, Robotics, Surgery Robotics]
tags: [concept, reinforcement-learning, post-training, rlhf, policy-optimization]
updated: 2026-10-26
sources: 9
---
**Proximal Policy Optimization (PPO)** uses a clipped importance ratio objective $\mathcal{L}^{\text{CLIP}}=\mathbb{E}_t[\min(r_t A_t,\ \mathrm{clip}(r_t,1-\epsilon,1+\epsilon)A_t)]$ ($r_t=\pi_\theta/\pi_{\theta_{\text{old}}}$) to approximate TRPO's trust region, thereby allowing **one batch of rollouts to be reused for multiple gradient updates** without letting the policy move too far. It is the default optimizer of the [[RLHF]] era.

## Why it matters

The RLHF objective is $\max_\pi \mathbb{E}[R(y,x)] - \beta\,\mathrm{KL}[\pi\|\pi_{\text{ref}}]$. The most naive [[Policy Gradient]] (REINFORCE) has extremely high variance and requires fresh rollouts at every step -- and rollout for an LM is inference, which is absurdly expensive. PPO solves exactly these two problems: clipping provides an implicit trust region, and off-policy reuse amortizes the sampling cost.

**What happens without it**: only two options remain. (1) Pure REINFORCE -- the variance is so large that training is unstable, and each sample is used only once; (2) TRPO -- theoretically cleaner, but it requires solving a hard constraint, and the numerical implementation is complex. PPO is the engineering compromise of "replacing the hard constraint with one line of clipping," and it is precisely because of this simplification that RLHF became a reproducible pipeline around 2022.

The cost is equally clear, and L16 puts it bluntly: **if you see a blog post titled "The 37 Implementation Details of PPO," you should feel fear**. The lecturer's analogy is that PPO is like a car loaded with safety features, most of which are switched off when you actually drive it.


## Prerequisites

- [[Policy Gradient]] → [[Value Function]] → (this concept)

[[Policy Gradient]] presents the disease to be cured (REINFORCE has extremely high variance and uses each sample only once), and [[Value Function]] provides the critic component. **The entire content of PPO is "replacing TRPO's hard constraint with one line of clipping"** -- an engineering compromise, and it is precisely because of this simplification that RLHF became a reproducible pipeline around 2022.

⚠️ Remember the cost too: when you see a blog post titled "The 37 Implementation Details of PPO," you should feel fear.

## Variants / lineage

`REINFORCE` (variance too high) → `TRPO` (hard trust region constraint, complex to implement) → **PPO** (clipping approximation) → `GRPO` (removes the value network).

Two well-known degradations of PPO on LMs:

- **The KL penalty clipping hack**: the per-token $\log(\pi_\theta/\pi_{\text{ref}})$ is truncated to 0 only when new logp < ref logp. This **breaks the semantics of KL divergence**, but without it training collapses outright.
- **GAE degenerates into a bandit**: almost all LM implementations take $\gamma=\lambda=1$, which amounts to throwing away PPO's original design for exploiting multi-step structure.

Add to this a value model as large as the policy, which competes for GPU memory and is itself hard to train -- these three points are the direct motivation for the emergence of [[GRPO]].

## vs.

- **vs. [[GRPO]]**: GRPO keeps PPO's clipping structure but replaces the value network with a **within-group z-score** $\hat A_i=(r_i-\mathrm{mean})/\mathrm{std}$. What it eliminates is precisely PPO's most complex and most blow-up-prone component; the cost is that dividing by std breaks the unbiasedness of the policy gradient.
- **vs. [[Direct Preference Optimization (DPO)]]**: DPO is offline and consumes Bradley-Terry pairwise preferences, folding the entire RL pipeline into a single log-likelihood objective. In verifiable reward domains it is **the wrong hammer** -- math problems have only "right/wrong" and do not naturally come in pairs. Which one is better depends heavily on the experimental setup and is inherently fragile; for the [[LLaMA]] series, DPO + expert iteration was sufficient, and PPO's complexity is only worth it when chasing the frontier.
- **vs. pure [[Policy Gradient]]**: a variance-reduced version of the same REINFORCE identity; what PPO adds is the importance ratio + clipping, which buys sample reuse.

## Related

- [[RLHF]] · [[Post-Training]] · [[Reinforcement Learning]]
- [[GRPO]] · [[Direct Preference Optimization (DPO)]] · [[Reinforcement Learning from Verifiable Rewards]]
- [[Reward Hacking]] -- why the KL term cannot be omitted (reward overoptimization)
- [[DeepSeek]] -- the proposer of GRPO, which pushed PPO out of the open-source RLVR mainstream
- [[Supervised Fine-Tuning]] -- PPO's starting policy and reference policy
- [[Eureka]]
- [[ManiSkill]]
- [[Residual Reinforcement Learning]]
- [[Temporal-Difference Learning]]

## Appears in

- [[CS336 L15 - Mid-training and Post-training]]
- [[CS336 L16 - RLVR and GRPO]]
- [[Overcoming Imperfect Kinematics via Sim-to-Real Visuomotor Learning]] -- a use case on the robot control side: training a dVRK trajectory tracking teacher in 8192 parallel simulation environments, with a multiplicatively coupled position-orientation reward + 8-level curriculum
- [[SuperMimic]] -- PPO-Sim / PPO-WM comparison: gains from adding GPUs saturate quickly (4 → 8 GPUs gives almost no benefit)
- [[Terminal-RSI]] -- PPO for multi-turn terminal agents: critic inherited across stages + TB-GAE (decay only at turn boundaries)
- [[QE Neural Networks - Week 7]] -- ECE/CS 559 Fall 2026 Week 7: Transformers and foundation models

## Next

- [[RLHF]] -- its most important battlefield, and also the source of the complexity of having four models occupy GPU memory at once.
- [[GRPO]] -- the next cut: remove even the value network and use the within-group mean as the baseline.
- [[Reward Hacking]] -- why the KL term in the objective function cannot be omitted; the next lesson in the same chain.
