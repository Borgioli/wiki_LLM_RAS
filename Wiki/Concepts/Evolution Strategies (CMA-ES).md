---
type: concept
aliases:
  - CMA-ES
  - Evolution Strategies
  - Covariance Matrix Adaptation Evolution Strategy
domains:
  - Surgery Robotics
  - Robotics
tags: []
updated: 2026-06-23
sources: 3
---

**Evolution Strategies (ES)** are a class of black-box optimization methods: sample a batch of candidate parameters, score them by fitness, sample a new batch around the winners, and evolve generation by generation. **CMA-ES** (Covariance-Matrix Adaptation ES, Hansen 2016; original algorithm Hansen & Ostermeier 2001) adaptively adjusts the sampling covariance. It suits search spaces of up to a few thousand parameters, **needs only the final cumulative reward** (no step-wise differentiable signal), and is naturally parallelizable.

## Why It Matters

In [[World Models (Ha & Schmidhuber)|World Models (2018)]], C (a linear controller with only ~867–1088 parameters) is trained precisely with CMA-ES: because V/M have already compressed the world into semantically rich features, the final policy mapping can be extremely simple, so there is no need for finicky gradient descent, and evolution strategies are especially robust on tasks that are **non-differentiable and have sparse rewards**. This "small policy + evolution" route demonstrates the freedom available in training C once [[World Model]] V-M-C are decoupled.

## Variants / Lineage

- **CMA-ES**: ES with covariance adaptation, used by World Models.
- **OpenAI ES (Salimans et al. 2017)**: treats ES as a parallelizable alternative to [[Reinforcement Learning]], scaled to large networks.
- **Differentiable latent imagination**: [[Dreamer]] replaces the evolved linear C with a differentiable actor-critic, with gradients backpropagated through imagined trajectories. This has superseded the ES route as the modern mainstream, at the cost of losing the natural robustness to non-differentiable/discontinuous rewards.

## vs.

- **vs. [[Policy Gradient]] / actor-critic**: gradient methods are more sample-efficient and can scale to large policy networks, but require differentiable signals; ES looks only at the final reward, is black-box and easy to parallelize, but is limited in parameter count.

## Related

- [[World Model]]
- [[Reinforcement Learning]]
- [[Policy Gradient]]
- [[Dreamer]]
- [[Hyperparameter Tuning]]
- [[Cross-Entropy Method (CEM)]]

## Appears in

- [[World Models (Ha & Schmidhuber)]]
