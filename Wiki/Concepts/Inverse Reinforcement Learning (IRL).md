---
type: concept
aliases:
  - IRL
domains: [Robotics]
tags: ["rl", "reward-learning", "imitation"]
updated: 2026-06-04
sources: 2
---

# Inverse Reinforcement Learning (IRL)

**Inverse reinforcement learning**: given expert demonstration trajectories, infer the **reward function** that best explains these behaviors, rather than directly cloning the actions. Its core assumption is that the expert behavior is the optimal policy under some unknown reward.

Classic algorithms include Max-Entropy IRL (Ziebart 2008) and Bayesian IRL. The main challenges of IRL are "reward ambiguity" (countless reward functions can explain the same set of demonstrations) and high computational cost, since the inner RL problem has to be re-solved at every iteration.

## Why It Matters

- Learns a **transferable objective** from demonstrations, rather than a brittle action sequence
- The learned reward function can generalize to out-of-distribution scenarios, which behavior cloning (BC) cannot do
- It is the theoretical foundation for understanding human preference learning ([[RLHF]])

## Variants/Lineage

| Method | Core Idea |
|------|----------|
| Max-Entropy IRL | Fit the expert visitation frequencies under a maximum-entropy constraint |
| GAIL | Use a GAN discriminator to implicitly bypass explicit reward modeling and learn the policy directly |
| [[RLHF]] | Learn a reward from human preference comparisons; an application of the IRL idea to LLMs |

GAIL (Generative Adversarial Imitation Learning) is the best-known method for "bypassing explicit IRL": expert trajectories and the current policy's trajectories are handed to a discriminator to tell apart, and the policy gradient maximizes the confusion of the discriminator. This is equivalent to doing IRL in occupancy measure space, but omits the inner solving step.

## vs. Adjacent Concepts

| | Behavior Cloning | IRL / GAIL |
|---|---|---|
| Objective | Clone the action distribution | Recover the reward/objective |
| Generalization | Weak (covariate shift) | Strong (goal-driven) |
| Computational Cost | Low | High |

Relationship to [[Imitation Learning]]: IRL is a subfield of IL; IL also includes methods that do not require learning a reward, such as behavior cloning and DAgger.

## Related

- [[Imitation Learning]]
- [[RLHF]]
- [[Occupancy Measure]]
- [[Robot Learning]]
- [[Reinforcement Learning from Verifiable Rewards]]

## Appears in

- [[GAIL - Generative Adversarial Imitation Learning]]
