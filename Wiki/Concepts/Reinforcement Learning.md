---
type: concept
aliases:
  - RL
  - Deep RL
  - Deep Reinforcement Learning
domains: [Robotics, LLM & Deep Learning]
tags:
  - concept
  - ml
  - training-paradigm
updated: 2026-10-25
sources: 40
---

**Reinforcement Learning (RL)** is one of the three major paradigms of machine learning: through sequential interaction with an environment, an agent learns a decision-making policy by maximizing the cumulative reward signal, without requiring explicitly labeled supervision.

## Why It Matters

- **Robot control**: RL is the core training framework for enabling robots to acquire complex manipulation skills (grasping, suturing, dexterous hands); combined with [[Sim-to-Real Transfer]], these skills can be transferred efficiently to real-world settings.
- **LLM post-training**: [[RLHF]], [[GRPO]], [[Reinforcement Learning from Verifiable Rewards]] and others are all built on RL, giving language models alignment with human preferences or verifiable reasoning ability (see [[Post-Training]]).
- **Game AI**: milestones such as AlphaGo / AlphaStar all have Deep RL at their core (see [[Game AI]]).
- **World-model planning**: methods such as [[Dreamer]] train policies with RL in latent space and are deeply coupled with the [[World Model]].


## Prerequisites

- [[Markov Decision Process (MDP)]] → [[Value Function]] → [[Dynamic Programming]] → (this concept)

None of the three steps can be skipped. The relationship between RL and DP is that they are **the same Bellman iteration, with "computing the expectation using a model" replaced by "estimating the expectation from samples"** — value iteration and Q-learning correspond term by term in structure. Only after working through the DP line do target networks, bootstrapping, and off-policy learning in RL appear as engineering solutions with a clear origin, rather than a pile of unrelated tricks.

## Variants / Lineage

| Category | Representative methods |
|------|---------|
| Value-function-based | DQN, SAC, TD3 |
| Policy-gradient-based | PPO, REINFORCE |
| Model-based (Model-Based RL) | [[Dreamer]], MuZero |
| Offline RL | IQL, TD3+BC |
| LLM post-training | [[RLHF]], [[GRPO]] |

## vs. Adjacent Concepts

- **vs. [[Imitation Learning]]**: RL relies on a reward signal, IL relies on expert demonstrations; the two are often combined (e.g., GAIL, or initializing from human demonstrations and then fine-tuning with RL).
- **vs. [[Supervised Fine-Tuning|supervised fine-tuning]]**: supervised learning has ground-truth answers, whereas RL feedback is a scalar reward, which suits long-horizon tasks that are hard to label directly.
- **vs. [[Model Predictive Control (MPC)]]**: MPC relies on a known/learned dynamics model for receding-horizon optimization, while RL focuses more on end-to-end policy learning; the two can be fused.

## Related

- [[World Model]] — the environment model in Model-Based RL
- [[Dreamer]] — a representative MBRL algorithm
- [[RLHF]] — application of RL to LLM alignment
- [[GRPO]] — Group Relative Policy Optimization, a variant for LLM post-training
- [[Reinforcement Learning from Verifiable Rewards]] — RL alignment without human annotation
- [[Imitation Learning]] — a learning paradigm complementary to RL
- [[Sim-to-Real Transfer]] — a key step in deploying RL on robots
- [[Game AI]] — the field where RL first achieved breakthroughs
- [[Post-Training]] — the broader context of RL within LLM post-training
- [[Occupancy Measure]] — the distributional description of a policy in RL theory
- [[Policy Gradient]] — the family of RL methods that perform gradient ascent directly on a parameterized policy (REINFORCE / PPO)
- [[In-Context Learning]]
- [[Proximal Policy Optimization (PPO)]]
- [[Reversal Curse]]
- [[Eureka]]
- [[Exploration vs Exploitation]]
- [[Human-Robot Collaboration (HRC)]]
- [[RL Post-Training (for VLA)]]
- [[Residual Reinforcement Learning]]
- [[Richard S. Sutton]]
- [[Self-Supervised Learning]]
- [[Temporal-Difference Learning]]
- [[Value Function]]
- [[Voyager]]

## Appears in

- [[Background Roadmap - PLWM Getting-Started Roadmap]] (RL foundation layer: Sutton & Barto Ch1–9 + CS285 L1–10)
- [[Survey of Real-World DRL Robotics Successes]]
- [[WhynotTV 4 - Jiayi Weng on OpenAI Post-Training and Reinforcement Learning]]
- [[Embodied Intelligence - Synergy of Morphology, Action, Perception, and Learning]]
- [[PLDM (Planning with a Latent Dynamics Model)]] — ⭐ a systematic comparison of RL and optimal control in a **reward-free offline** setting (GCIQL / HIQL / CRL / GCBC / HILP vs. the model-based PLDM). The conclusion is a decision table rather than a single champion: ==**when data is plentiful and of good quality, model-free GCRL is a very good choice**; when **stitching** is needed, HILP and GCIQL are strongest; but for generalizing to **unseen layouts or new tasks**, model-based planning is clearly better==. ⚠️ The Welch t-test in Appendix §H draws the boundary very clearly: PLDM's significant advantage over GCIQL / HILP holds **only** in the two columns "number of training layouts" and "in→OOD".
- [[HILP (Foundation Policies with Hilbert Representations)]] — ⭐ the "foundation policy" on the RL side: pretrain a latent-conditioned policy from **unlabeled offline trajectories with no restriction on quality**, so that it can be **prompted zero-shot** to solve arbitrary new tasks. Two steps — learn a Hilbert representation that **preserves temporal distance** (the technique is to ==**parameterize the value function directly as the distance between representations** $V(s,g)=-\lVert\phi(s)-\phi(g)\rVert$, so that distance preservation becomes a constraint imposed by the parameterization rather than an extra regularization term==), then train a policy with the **inner-product intrinsic reward** $\langle\phi(s')-\phi(s),z\rangle$ to **span** that space. All three kinds of prompt are $O(1)$: arbitrary reward = one linear regression (hooking into successor features), goal reaching = one vector subtraction, long horizon = finding equidistant midpoints on precomputed representations. ⚠️ Reading Table 1 row by row: **FB and the three SF variants all score 0.0 on the four AntMeze tasks**, but **HILP without planning also loses to GC-IQL on all of them**, and only HILP-Plan overtakes it; meanwhile the same planning is **harmful on all four** Kitchen rows.
- [[HIQL (Offline Goal-Conditioned RL with Latent States as Actions)]] — ⭐ **why offline goal-conditioned RL breaks down over long horizons: a signal-to-noise argument**. For distant goals, the differences in $V(s_{t+1},g)$ between next states are inherently small (a wrong step can often be corrected within the next few steps, at little cost), ==and these small differences are drowned out by value-function noise; moreover, **the farther the goal, the larger the magnitude of the values and the larger the noise**==. The solution **changes only policy extraction**: split the policy into a high level (outputs a subgoal $k$ steps ahead) and a low level (outputs primitive actions), **both extracted from the same value function with AWR** ⟹ the high level compares subgoals that are far apart from each other (large value differences, robust to noise), while the low level only queries the values of nearby states (where they are more accurate to begin with). Three layers of support: **theory** (the closed form / upper bound of Prop 4.1) · **toy experiment** (noise modeled as proportional to the optimal value) · **real measurement** (the standard deviation of $\hat V$ on Procgen Maze grows with distance).
- [[POR (Policy-guided Offline RL)]] — ⭐ **the ailments of the two routes in offline RL, and a third route**: the **RL style** can in principle generalize OOD but suffers from erroneous off-policy evaluation (querying unseen actions ⟹ Q extrapolation error accumulates through the deadly triad, propagates across the state-action space, and cannot be eliminated without online samples); the **imitation style** avoids off-policy evaluation but is **too conservative and cannot exceed the dataset**. The solution is to split the reward-maximizing policy into a **guide-policy** (which outputs a **state**) and an **execute-policy** (which outputs an **action**), fully supervised across three stages, ==**with the two completely decoupled**==. Core argument: ==this yields the **state-compositionality** of the dataset rather than **action-compositionality**== — in the toy example, **action stitching takes 11 steps vs. 7–8 steps for state stitching**. On D4RL it is best on 11 of 18 tasks, with an AntMaze mean of **76.2**, **surpassing RvS that uses oracle goal information**. ⚠️ However, the locomotion win is in the **mean**, and **on hopper-medium-expert its 90.0 is clearly worse than the 110.9 of 10%BC** ⟹ the accurate positioning is "clearly stronger on low-quality data, possibly worse on near-optimal data".
- [[RvS (Offline RL via Supervised Learning)]] — ⭐ **the founding and naming work of this branch ("doing offline RL with supervised learning")**, and it deliberately proposes no new method: ==the authors state explicitly that "we do **not** propose a new method, but rather place many existing methods into a common framework"== — unified as **outcome-conditioned imitation learning** (hindsight relabeling + $\pi_\theta(a\mid s,\omega)$), where taking $\omega$ to be a future state gives **RvS-G** and taking it to be the future average return gives **RvS-R**. Three counterintuitive conclusions: ① ==**a carefully tuned two-layer feedforward MLP can match complex SOTA methods based on TD learning or Transformers**== (refuting the three hypotheses of "needs online data / advantage weighting / large Transformers"); ② **capacity and regularization must be tuned carefully** (the effect of dropout is **highly task-dependent**); ③ ==**the choice of conditioning variable is extremely critical and domain-specific** (RvS-R gets only **1.0** on Kitchen, while RvS-G gets **54.0**)==. ⚠️ Three negative results are equally worth noting: **TD learning is better on random data** · **RvS-R cannot interpolate between reward targets** (it only lands on modes already present in the dataset) · ==**validation loss is not a reliable proxy for hyperparameter tuning**==.
- [[DT (Decision Transformer)]] — ==advocates **replacing RL entirely** with autoregressive sequence modeling conditioned on returns-to-go==: it learns no value function, computes no policy gradient, does not bootstrap, and **does not discount**. Its three motivations directly target three burdens of TD learning (the deadly triad · short-sightedness caused by discounting · Bellman backups being slow and vulnerable to distractors).
- [[IQL (Implicit Q-Learning)]] — ==replaces the $\max$ over actions in the Bellman optimality operator with an **upper expectile** over **dataset actions**==, so that it never queries the values of unseen actions (in-sample) yet is still multi-step dynamic programming. **Theorem 3**: as $\tau\to1$, it converges to $\max_a Q^*$ within the data support. ⭐ The framework it offers turns "single-step vs. multi-step" into the two ends of one knob: ==**the whole spectrum from SARSA ($\tau{=}0.5$) to Q-learning ($\tau\to1$)**==.
- [[CQL (Conservative Q-Learning)]] — the defining work of the **value pessimism** route in offline RL: it does not constrain the policy, but instead ==**directly learns a pessimistic $Q$** — pushing down the $Q$ of potentially OOD actions while pushing up the $Q$ under the data distribution, so that the policy value is **lower-bounded**== (the latter term gives a tighter bound). ⭐ **Thm 3.4 gap-expanding**: it widens the $Q$ gap between in-data actions and OOD actions, ⟹ ⚠️ ==whereas the claim that "policy-constraint methods **may not exhibit** (original wording: **may not exhibit**) gap-expanding behavior" comes from **Appendix B** (titled *Discussion of Gap-Expanding Behavior of CQL Backups*), with its empirical support being **the $\hat\Delta^k$ analysis in Figure 2**==. ⚠️ All the theorems cover only a subset of the tabular/linear/nonlinear cases, ==**and a rigorous analysis under deep networks is left to future work in §7**==.
- [[Onestep RL (One-Step Policy Improvement)]] — ==unifies model-free offline RL into the **OAMPI** template: single-step / multi-step / iterative actor-critic **differ only in the number of iterations $K$**==, and argues that **$K{=}1$ (no off-policy evaluation at all)** is enough to beat previously reported iterative results. ⭐ It decomposes the failure of iterative algorithms into **two independent mechanisms**: ==**distribution shift** (which no method using OPE can escape) and **iterative error exploitation** (the policy picks overestimated actions, and that overestimation then propagates through DP; analogous to "training error is naturally lower than test error")==. ⚠️ But it **also admits**: ==on randomly collected data, multi-step/iterative methods have a clear advantage (halfcheetah-random: 16.3 iterative vs. 6.9 single-step), because **multiple steps propagate noise, but also propagate signal**==.
- [[D4RL (Offline RL Benchmark)]] — the **benchmark and datasets** of offline RL (the scores of all offline RL papers in this line are built on it): ==tasks are designed according to the **properties that real data would have**, rather than "data collected by policies trained with RL" — it explicitly criticizes the latter as "giving a **misleading sense of progress**"==. ⭐ The concept of "**stitching**" comes from here, and the often-omitted second half is the key: =="the agent solves tasks using portions of existing trajectories, **rather than relying on generalization beyond the dataset**"==. ⚠️ Two caveats on reporting conventions: ① ==**nowhere in its full text does it record the `-v0`/`-v2` dataset versions**== — but two levels must be distinguished: ==**"which version each paper used" is documented at the paper level in the table notes/Appendix A of [[RvS (Offline RL via Supervised Learning)|RvS]] and in §5.2 of [[IQL (Implicit Q-Learning)|IQL]]; whereas "what changed from v0 → v2" can only be looked up on GitHub**==; ② ==**Appendix D prescribes the protocol "tune hyperparameters on the Training tasks, and report on the Evaluation tasks without tuning", and in the PDFs of the five papers I checked (CQL / IQL / RvS / DT / Onestep), none of the main tables reports according to it**== (⚠️ eight papers in this line report scores on D4RL; only the main tables of these five were checked; verified by the note author).
- [[BCQ (Batch-Constrained Q-learning)]] — ⭐ **the earliest paper in this offline RL line (ICML 2019)**, which named and dissected ==**extrapolation error**== (during the value update, the target policy chooses at $s'$ an $a'$ that is unlikely to appear in the data, so $Q(s',\pi(s'))$ can be arbitrarily bad), and proposed a **class** of algorithms, **batch-constrained RL**: make the state-action visitation distribution induced by the policy **similar to that of the batch data**, satisfying, in order of priority, "① stay close to in-batch data > ② lead toward familiar states > ③ maximize value" (original: ==**② and ③ cannot be estimated correctly unless ① is sufficiently satisfied**==). ⭐ Its two hyperparameters $(n,\Phi)$ **explicitly span the "behavior cloning ↔ Q-learning" spectrum** ($\Phi{=}0,n{=}1$ → BC; $\Phi\to$ full range, $n\to\infty$ → Q-learning). ⚠️ All of its theoretical guarantees explicitly assume a **deterministic MDP**.
- [[AWR (Advantage-Weighted Regression)]] — ⭐ **the representative of the "off-policy RL using only supervised regression" branch (arXiv 2019-10)**: two standard regressions per round — regress on returns to obtain $V^{\mathcal D}$, then obtain the policy by maximum likelihood regression weighted by the ==**exponentiated advantage** $\exp(\frac1\beta(R^{\mathcal D}_{s,a}-V^{\mathcal D}(s)))$==, with no target network / double Q / dual function. ⭐ Its core derivational difference from **RWR** under a "single sampling policy" is the objective function (⚠️ ==the full AWR adds one more layer: §3.2 formalizes experience replay as a mixture sampling policy==): ==it maximizes the **expected improvement** $J(\pi)-J(\mu)$ rather than the expected return $J(\pi)$, so the advantage **arises naturally** instead of being inserted by hand== (in the ablation, removing the baseline reverts to RWR weights, and performance is clearly worse). 📌 The exponential weighting **form** shared by [[POR (Policy-guided Offline RL)|POR]] / [[IQL (Implicit Q-Learning)|IQL]] / [[HIQL (Offline Goal-Conditioned RL with Latent States as Actions)|HIQL]] / [[Onestep RL (One-Step Policy Improvement)|Onestep]] in this line comes from this paper, but ==**the source of the idea is RWR (2007)**, and IQL's citation writes it as a four-paper lineage==. ⚠️ [[IQL (Implicit Q-Learning)|IQL]] and [[Onestep RL (One-Step Policy Improvement)|Onestep]] classify it in **exactly opposite** ways on "single-step vs. iterative".
- [[Revisiting Distribution Matching for State-to-Vision Policy Distillation]] — task-relevant objects are extremely sparse in surgical pixels: visual RL (CURL / DrQv2) achieves ≈0% at NeedlePick difficulty and above, whereas SAC on privileged states can learn — work around this by training a teacher with RL and distilling a student with supervision
- [[Rollback - Experience Backtracking in World Models|Rollback]] — credit assignment without training a critic under sparse binary returns: the ratio of success rates of sibling action subtrees is binned into 5 levels

## Next

- [[Policy Gradient]] — the other half of the landscape: instead of learning values, take gradients directly with respect to the policy parameters; this is also why contact-rich manipulation can be handled by RL (randomized smoothing).
- [[Exploration vs Exploitation]] — the difficulty that RL truly adds relative to supervised learning; data being generated by one's own policy is where the entire cost lies.
- [[Imitation Learning]] — the counterpoint: no reward function needed, at the price of an upper bound constrained by demonstration quality. The whole rationale for choosing IL over RL in surgical settings lies in this contrast.
