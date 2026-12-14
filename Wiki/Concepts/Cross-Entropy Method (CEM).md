---
type: concept
aliases: [Cross-Entropy Method, CEM, CEM Planning]
domains: [Robotics, Surgery Robotics]
tags: [concept, planning, model-based-rl, optimization, mpc]
updated: 2026-10-08
sources: 10
---
The **Cross-Entropy Method (CEM)** is a population-based **sampling-based optimizer**: it maintains a diagonal Gaussian $\mathcal N(\mu,\sigma^2 I)$ over the variable being optimized (in robotics, usually the action sequence for the next $H$ steps), samples $J$ candidates, scores them by rolling out a model, refits the distribution to the top-$K$ highest-scoring ones, and returns $\mu$ after $I$ iterations. It needs no gradients and no training, only a dynamics model that can be rolled out and a reward that can score.

## Why It Matters

CEM is the **shortest path** for "how to use a world model once you have learned it": with [[Latent Dynamics]] and a reward prediction head, there is no need to train any policy or [[Value Function]]; simply wrapping CEM as [[Model Predictive Control (MPC)]] yields a usable controller. This is exactly how [[PlaNet - Learning Latent Dynamics for Planning from Pixels|PlaNet]] manages to "see only 64×64 pixels and learn no policy/value network at any point", with main-experiment hyperparameters $H{=}12,\ I{=}10,\ J{=}1000,\ K{=}100$. The authors chose it for its **robustness**: with the true dynamics it solves all six tasks, so it can serve as a performance upper-bound diagnostic for "how good is the learned model".

**What happens without it**: world models would be left with only one way to pay off, namely "training a policy", so every change of reward / task would require retraining the policy, and PlaNet's kind of multi-task experiment, where "the reward is a function of the latent and the planner is plug-and-play", would not work at all. Likewise, the motivation for the [[Dreamer]] series (moving the cost of online CEM into an offline actor-critic) would not exist, because nobody would have paid that online price first. The cost of CEM is also the reason those successors exist: every environment step requires rolling out thousands of sequences (heavy online computation), and returns beyond the planning horizon $H$ are completely invisible. PlaNet's Discussion states explicitly that "future work could learn a value function to approximate returns beyond the horizon", which is exactly what Dreamer took over and did.


## Prerequisites

- [[Model Predictive Control (MPC)]] → [[Latent Dynamics]] → (this concept)

[[Model Predictive Control (MPC)]] provides the framework (receding horizon, execute only the first step); this page replaces only the **solver** within it, using sample-and-refine instead of gradient optimization. The replacement is worthwhile because gradients on learned [[Latent Dynamics]] are often unreliable, whereas sampling only requires that the model can be rolled out forward.

## Variants / Lineage

- **random shooting** (sample one batch, directly take the single best one, no iteration) is the degenerate version of CEM; PlaNet's ablation shows that iterative refinement is indeed better.
- **CEM in latent space**: with the reward modeled as a function of the latent, thousands of candidates are rolled out entirely in the low-dimensional latent without decoding pixels. This is what fundamentally makes online MPC feasible for visual tasks, and it is also the only affordable form for long-horizon rollouts in surgery.
- **graph-based CEM**: [[G-DOOM]] runs CEM/MPC on top of latent dynamics over a keypoint graph, closing the loop for deformable object manipulation in a pick-place action space ([[Deformable Object Manipulation]]).
- **Sparsified CEM**: Sparse Imagination applies random dropout to the ViT tokens of [[DINO-WM]]-like models to cut rollout cost. The counterintuitive conclusion reported in its review is that random sampling consistently beats attention-based importance pruning: static importance metrics have "blind spots", and once an object of interest falls into an ignored region, candidate action features become indistinguishable and **CEM selection collapses outright**.
- **The branch that replaced it**: [[DreamerV3 - Mastering Diverse Domains through World Models|DreamerV3]] explicitly does no lookahead planning; at deployment the actor outputs an action in a single forward pass. Along this line, CEM has been replaced by an actor-critic trained in imagination.

## vs.

- **⚠️ vs. [[Cross-Entropy Loss]]**: **two completely different things that merely share a name**. CEM is a sampling-based **optimization/planning algorithm** (it updates the sampling distribution by minimizing KL/cross-entropy), while Cross-Entropy Loss is a **loss function** for classification tasks. The two must not be linked to each other and do not sit at the same level.
- **vs. [[Evolution Strategies (CMA-ES)]]**: both are population-based and gradient-free, but CMA-ES maintains a full covariance with sophisticated step-size adaptation and is usually used to **optimize policy parameters** (the controller of [[World Models (Ha & Schmidhuber)|Ha & Schmidhuber]]); CEM fits only a diagonal Gaussian and in robotics is almost always used to **optimize an action sequence**, starting over at every step.
- **vs. [[Policy Gradient]]**: CEM is "thinking on the spot at every step" (online search, no parametric memory, zero cost to switch tasks), while policy gradient is "memorizing a policy" (offline training, only one forward pass online). The former puts the cost at deployment time, the latter at training time.
- **vs. [[Trajectory Optimization]]**: classical trajectory optimization solves using gradient/second-order information and requires the model to be differentiable and well-conditioned; CEM only requires that the model can be rolled out forward, so it can be applied directly to neural-network latent dynamics. The price is that sample efficiency collapses as soon as the dimensionality gets high.
- **vs. value iteration ([[Dynamic Programming]])**: value iteration finds the global solution for all initial states and is limited by the curse of dimensionality; CEM only performs a local random search near the current state and gives no global optimality guarantee whatsoever.

## Related

- [[Model Predictive Control (MPC)]] · [[Latent Dynamics]] · [[World Model]] · [[Recurrent State Space Model (RSSM)]]
- [[Value Function]] · [[Exploration vs Exploitation]] · [[Dreamer]] · [[Danijar Hafner]]
- [[G-DOOM]] · [[DINO-WM]] · [[Deformable Object Manipulation]]

## Appears in

- [[PlaNet - Learning Latent Dynamics for Planning from Pixels]]
- [[DreamerV3 - Mastering Diverse Domains through World Models]]
- [[G-DOOM - Learning Latent Graph Dynamics]]
- [[Sutton & Barto Ch1 - Intro to Reinforcement Learning]]
- [[Survey of Future Frame Prediction and Visual Imagination]]
- [[RoboJEPA (Scaling Robotic Latent World Models)]] - receding-horizon CEM plans toward a **single image goal**, with the cost being the $\ell_1$ distance in latent space (the same norm as the training loss); all embodiments and tasks share one set of hyperparameters. On the engineering side, it relies on a rolling KV-cache + precompilation saved to disk + a robot directly connected to a GPU cluster for distributed CEM, ==multi-step planning with the 8B model is "not real-time, but takes only a few seconds"==. ⚠️ Candidate actions are sampled from a **uniform distribution** and ranked solely by the world model (no policy proposal), which the paper lists as a limitation.
- [[HWM (Hierarchical Planning with Latent World Models)]] - CEM is run once at each of two time scales (MPPI for the maze): the high level searches in a **low-dimensional latent macro-action** space (only 4-dim for Franka, 8-dim for the maze), and the low level searches in the raw action space. ==Keeping the dimensionality down is precisely the key to making long-horizon CEM feasible, and moreover the dimensionality **must not be too high**: high-dimensional macro-actions lead the high level to propose subgoals that are "globally effective but not executable by the lower level"==. In terms of compute, the hierarchical version achieves a higher success rate with 3–4× less test-time compute.

## Next

- [[Value Function]] - where the structural flaw of this page lies: returns beyond the planning horizon $H$ are completely invisible, and the PlaNet paper states explicitly that the remedy is to learn a value function.
- [[Dreamer]] - the successor: it moves the cost of online CEM into an offline actor-critic; this shift from **paying online → paying offline** is the main thread of this line of work.
- [[World Model]] - CEM is the shortest path for "how to use a model once it is learned", and is therefore often used as a diagnostic upper bound on model quality.
