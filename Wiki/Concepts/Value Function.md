---
type: concept
aliases: [Value Function, Optimal Cost Function, Cost-to-Go]
domains: [Robotics, Surgery Robotics]
tags: [concept, reinforcement-learning, optimal-control, dynamic-programming, rl-foundations]
updated: 2026-08-03
sources: 7
---
A **value function** compresses "the long-run cumulative return obtainable (or the cumulative cost paid) by starting from state $s$ and proceeding according to some policy" into a single number: on the RL side it is written $V^\pi(s)$ / $Q^\pi(s,a)$, and on the optimal control side it is written as the optimal cost function $J^*(x)$ (cost-to-go). The two sides differ only by a minus sign: control theory minimizes cost, RL maximizes reward.

## Why It Matters

It is a **sufficient statistic for control**. Once you have $J^*$, control reduces to greedily descending it: $J^*(s)=\min_a[\ell(s,a)+J^*(f(s,a))]$ (the Bellman equation), and the RL counterpart is $V^*(s)=\max_a[R+\gamma\mathbb{E}V^*(s')]$. The Bellman equation is both a necessary and sufficient "certificate" of optimality and, under [[Dynamic Programming]] value iteration, a computational tool: value iteration converges from any initial value (up to a constant offset), and is essentially a "flood fill" style backward propagation outward from the goal.

Sutton & Barto list it as one of the four elements of RL, and give the distinction most worth memorizing in the whole book: **reward defines the task, value solves the task**. Reward is immediately observable, while value must be estimated over the long run. **What happens without it**: the policy has to evaluate each action by searching forward, so the longer the planning horizon, the larger the cost. [[PlaNet - Learning Latent Dynamics for Planning from Pixels|PlaNet]] is the empirical demonstration of this counterfactual: it learns neither a policy nor a value, and relies purely on online replanning with the [[Cross-Entropy Method (CEM)]]. As a result, every step requires rolling out thousands of candidate sequences, and **returns beyond the planning horizon $H{=}12$ are completely invisible**. The remedy offered in the paper's Discussion is precisely to "learn a value function to approximate the return beyond the horizon". After the [[Dreamer]] line took over, the critic provides a bootstrapped long-range value, and the actor needs only one forward pass per step.


## Prerequisites

- [[Markov Decision Process (MDP)]] → (this concept)

Only one prerequisite is needed, but it cannot be omitted: value is **the expectation of future return under a particular transition structure**. Without the MDP skeleton (states, actions, transitions, rewards, discount), the question "what is $V(s)$" has no definition.

From here on, this page is the shared entry point for [[Dynamic Programming]] and [[Reinforcement Learning]]. The two lines fork here: one computes it using a model, the other estimates it from samples.

## Variants / Lineage

- **$V$ / $Q$ / advantage**: $V^\pi(s)$, $Q^\pi(s,a)$, $A^\pi=Q^\pi-V^\pi$; the policy gradient family mostly consumes the advantage.
- **Tabular → function approximation**: grid-based value iteration runs into the curse of dimensionality (Atlas ~60 dimensions ⇒ $10^{120}$ grid points; the practical limit is about $d\approx5\!-\!7$), so one switches to a neural network $\hat J(x;\alpha)$. Two key prescriptions: **two timescales** (compute target values with the old parameters $\alpha_{\text{old}}$, i.e. a target network, to prevent the divergence caused by "chasing a moving target") and the Tsitsiklis–Van Roy 1997 convergence guarantee for linear approximators (polynomial / RBF / barycentric interpolation / frozen last network layer).
- **Closed-form special case [[Linear Quadratic Regulator (LQR)]]**: linear system + quadratic cost ⇒ the value function is exactly the quadratic form $x^TSx$, the [[Hamilton-Jacobi-Bellman Equation]] reduces to the algebraic Riccati equation $SA+A^TS-SBR^{-1}B^TS+Q=0$, and the optimal law is $u^*=-R^{-1}B^TSx$. This is the only commonly used case where "the value function need not be approximated and can be solved for".
- **Used as an affordance**: in SayCan's score $\log P_{\text{LLM}}(s_i\mid\text{instr})+\log P_{\text{aff}}(s_i\mid o_t)$, **the affordance term is a value function pretrained with RL**. Here the value function is not a controller but a prior on "whether this step can be accomplished".
- **Revived in VLA post-training**: π-0.6's RECAP uses a **distributional value function** to estimate the advantage and then fine-tunes the policy (see [[RL Post-Training (for VLA)]]); [[Cosmos-Policy]] goes further and encodes the future value together with actions and future images into latent frames for joint modeling.

## vs.

- **vs. reward / policy**: reward is a per-step immediate scalar defined by humans, while value is a long-run expectation that must be learned or computed ("reward defines the task, value solves the task"); a policy directly gives the action, whereas value only says "how much this state is worth". With $V^*$ and a model, a one-step argmax yields the policy; without a model one has to learn $Q$, and this is where the line between model-free and model-based lies.
- **vs. online planning such as [[Cross-Entropy Method (CEM)]]**: value **amortizes long-range return into a function** (pay offline, cheap online), whereas online planning **computes it fresh at every step** (pay online, switch tasks for free). Dreamer vs PlaNet represent the two ends of this tradeoff. Meanwhile, the terminal cost of [[Model Predictive Control (MPC)]] is functionally a truncated value function: two communities saying the same thing under different names.
- **vs. [[Policy Evaluation]]**: policy evaluation computes $V^\pi$ **for a given policy** (no max/min), while value iteration computes $V^*$; the former is the inner subproblem of the latter.
- **⚠️ vs. [[Value Capture]]**: the latter is a concept from a philosophy/ethics context (metrics displacing values). It has nothing to do with this page, so do not link it by mistake.

## Related

- [[Dynamic Programming]] · [[Markov Decision Process (MDP)]] · [[Hamilton-Jacobi-Bellman Equation]] · [[Linear Quadratic Regulator (LQR)]] · [[Stochastic Optimal Control]]
- [[Reinforcement Learning]] · [[Temporal-Difference Learning]] · [[Policy Gradient]] · [[Policy Evaluation]] · [[Exploration vs Exploitation]]
- [[Model Predictive Control (MPC)]] · [[Cross-Entropy Method (CEM)]] · [[Dreamer]] · [[SayCan]] · [[Affordance]] · [[Richard S. Sutton]] · [[Russ Tedrake]]

## Appears in

- [[Sutton & Barto Ch1 - Intro to Reinforcement Learning]]
- [[RM L19 - Reinforcement Learning and MDPs]]
- [[RM L22 - Foundation Models and LLM Planning]]
- [[UR L03 - Dynamic Programming and Continuous Optimal Control]]
- [[UR L06 - Value Iteration and LQR]]
- [[6.8210 Underactuated Robotics (course)]]
- [[PlaNet - Learning Latent Dynamics for Planning from Pixels]]
- [[Terminal-RSI]] — critic inheritance, warm-up critic, and per-stage critic-only calibration under alternating SFT / RL

## Next

- [[Dynamic Programming]] — computes it when the model is known; the contraction property of the Bellman operator is the source of all convergence guarantees.
- [[Policy Evaluation]] — the inner subproblem: compute $V^\pi$ for a given policy (no max), which is one half of policy iteration.
- [[Cross-Entropy Method (CEM)]] — the contrasting case: the cost of learning no value at all and replanning online at every step (PlaNet uses thousands of rollouts per step and still cannot see beyond the horizon).
