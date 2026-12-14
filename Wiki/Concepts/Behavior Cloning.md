---
type: concept
aliases: [BC, Supervised Imitation Learning]
domains: [Robotics]
tags: [concept, manipulation, imitation-learning, learning]
updated: 2026-10-12
sources: 21
---
**Behavior Cloning (BC)** is the simplest form of imitation learning, turning the control problem into supervised learning: given a dataset of human (teleoperated) demonstrations $\{(o,u)\}$, train a policy $\pi_\theta$ to minimize the negative log-likelihood / mean squared error of the actions. It sidesteps the bottleneck of "first estimate the complete state of the world, then control", making end-to-end **pixels-to-torques** visuomotor policies possible.

## Why it matters
- For tasks such as **chopping onions / tying shoelaces / spreading peanut butter**, where no fixed-dimensional state $\mathbf{q}$ can be written down, BC is the pragmatic way out: intermediate representations need not be interpretable, and the network automatically discovers task-relevant sufficient statistics.
- Extremely data-efficient: about 50~200 demonstrations are enough to learn the nominal behavior (vs. millions of steps for RL), with no reward function to design. **GPT is essentially BC over a discrete action space** (next-token prediction).
- Generalization follows the "convex hull of the demonstration data" intuition: interpolation inside the hull is good, extrapolation outside it fails sharply. The goal of foundation models is to use massive amounts of data so that almost all deployment situations fall within the interpolation region.


## Prerequisites

- [[Imitation Learning]] → [[Covariate Shift]] → (this concept)

The order cannot be reversed: BC is the simplest branch of IL, but its value lies precisely in **exposing the difficulties**. Only by first knowing that covariate shift exists can one see that BC's $O(T^2)$ error bound is not an implementation flaw but an inherent cost of the paradigm.

## Variants / lineage (two intrinsic challenges)
- **The multimodality problem**: when human demonstrations go around left/right 50% each, deterministic regression learns an invalid "average". Solutions: **Diffusion Policy** (learn the conditional distribution $p(a\mid o)$), ACT (CVAE), Categorical output over discrete actions.
- **Distribution drift / covariate shift**: tiny errors on the training distribution cascade and amplify ($O(T^2)$), drifting into data-sparse regions. Solutions: **DAgger** (collect the states the policy encounters online and ask an expert to label them, improving to $O(T)$); TRI's practice replaces explicit DAgger with "demonstrating recovery from failures".
- **Action chunking**: predicting an action sequence rather than a single step, balancing closed-loop stability and multimodality (it forces the network to learn the dynamics implicitly).

> 📌 **The third class of difficulty is on the data side, not the architecture side**: what BC copies is the *distribution* of the demonstrations, so idle frames in them (the teleoperator adjusting posture, hesitating before a grasp, waiting after the task is finished) get faithfully learned as a high-probability "output ≈ no motion" behavior, and the policy gets stuck during rollout. This is **invisible on the loss curve** (the policy has faithfully reproduced the data) and can only be found through curation beforehand — see [[Demonstration Data Curation]] and [[LeRobot Dataset Editor]].

## vs.
- Difference from [[Reinforcement Learning]]: BC needs no reward and is stable, but its ceiling is limited by demonstration quality (although it can "distill" its way beyond any individual); the "privileged RL teacher → BC student" combination is commonly used.

## Related
- [[Imitation Learning]]
- [[Covariate Shift]]
- [[Diffusion Policy]]
- [[Action Chunking]]
- [[Teleoperation]]
- [[Vision-Language-Action Model (VLA)]]
- [[EgoVerse]]
- [[Exploration vs Exploitation]]
- [[Kalman Filter]]
- [[RL Post-Training (for VLA)]]
- [[Residual Reinforcement Learning]]
- [[Demonstration Data Curation]] — the corresponding process on the data side: in BC the data is the objective, and curation is the only place where preferences can be expressed

## Appears in
- [[RM L18 - Visuomotor Policies and Behavior Cloning]]
- [[UR L24 - Imitation Learning Wrap-Up]]
- [[RM L01 - Intro to Manipulation]]
- [[LeRobot Dataset Editor]] — concrete evidence for the failure mode in which idle frames are cloned as "do not move" (it recurs when fine-tuning [[π₀ (pi-0)|π0.5]])
- [[HWM (Hierarchical Planning with Latent World Models)]] — a reference point from the opposite direction: this paper's comparisons against the BC/policy side (Octo, the π₀ series, GCIQL/HIQL/HILP) reach a consistent conclusion — ==**policy baselines degrade faster at long horizons, and HIQL is itself a hierarchical method**, so the axis of this comparison is not "hierarchical vs. non-hierarchical" but **"planning at inference time vs. amortizing control into the policy"**== (Push-T $d=75$: HIQL 20% vs. HWM 61%).
- [[PLDM (Planning with a Latent Dynamics Model)]] — GCBC is the **simplest baseline** in this paper and also the clearest failure sample: with plentiful, high-quality data it reaches 86.0%, but on data where "training trajectories never pass through the door" it drops to **8.4%** (HILP 100.0 / GCIQL 99.6). ⭐ This paper offers a transferable mechanistic explanation of **why** goal-conditioned methods collapse on low-quality data: ==random trajectories do not travel far on average (the average maximum distance between any two points is about 10 vs. about 28 for good data) ⟹ the "state-goal" pairs seen in training are close to each other ⟹ **distant goals become OOD** ⟹ TD learning cannot bridge distant trajectories==.
- [[HILP (Foundation Policies with Hilbert Representations)]] — what it aims to replace is precisely BC-style offline policy pretraining: ==BC and trajectory modeling methods "share one limitation: they assume the demonstrations are of high quality"==, whereas this paper makes **no assumption whatsoever** about trajectory quality (it may be optimal, suboptimal, completely random, or mixed). In the hierarchical RL section it also beats OPAL, an offline skill extraction method based on a trajectory VAE (average 51.3 vs. 45.7, ==but the advantage is concentrated on the hardest AntMaze-Ultra, and it actually loses on large-diverse and kitchen-mixed==).
- [[HIQL (Offline Goal-Conditioned RL with Latent States as Actions)]] — ⭐ **the structural conclusion most worth recording on this page: only the low level needs action labels.** The value function uses **action-free IQL** (taking the backup directly from the next state), and the high-level policy objective needs no actions either; ==**only the low level does**==. The authors point out that **the low level is by nature the easiest part to learn** (it only needs to reach local subgoals and need not learn the global structure). In the measured setting of "25% of trajectories with actions + 75% with states only", ==it reaches **88.9%** on antmaze-large-diverse, **+38.2** higher than GC-IQL (50.7) / GC-POR (49.0) using the **full** action data==. ⚠️ But relative to its own full-data version, 4 of the six tasks drop noticeably (ultra-diverse −14.7). ==For any scenario with "lots of passive video + a small number of demonstrations with actions", this is a ready-made division of labor==.
- [[POR (Policy-guided Offline RL)]] — ⭐ **the point most worth recording on this page: it moves BC's conservatism from the "action level" to the "state level".** The execute-policy $\pi_\theta(a\mid s,s')$ is just **BC conditioned on the next state**, but because the guide-policy supplies a **possibly OOD high-value next state**, the whole system can generate trajectories that are "better than the dataset" — ==previous imitation-style methods perform **action stitching** (selecting only actions within the dataset), whereas this paper performs **state stitching** (selecting states, where the required actions **need not be in the dataset**)==. Three differences from existing RL-via-Supervised-Learning: it uses only $s'$ as the conditioning variable and ==**does not need to estimate cumulative returns**==; it can be used without knowing goal information; and ==**thanks to the guide-policy, the optimal conditioning variable can be generated automatically**== (whereas in previous methods the choice of conditioning variable is extremely critical).
- [[RvS (Offline RL via Supervised Learning)]] — ⭐ **the two points most worth recording on this page.** ① ==**A carefully tuned Filtered BC achieves a mean of 41.4 on D4RL AntMaze, beating TD3+BC (27.3) / Onestep (20.9) / CQL-r (11.4) / Decision Transformer (19.8)**== — and the authors state explicitly that BC and Filtered BC are their **own optimized implementations, tuned as carefully as the main method** ⟹ **many "method advantages" on AntMaze may come mainly from poorly tuned baselines** (when citing any "we greatly outperform GCBC/BC", it is worth first asking whether the baseline was tuned). ② ==**Conditional BC requires more capacity than standard imitation learning**, because **the policy must represent both the optimal policy and the policies under other condition values**==; and the output distribution also counts as capacity — in discrete action spaces, categorical distributions are generally better than unimodal Gaussians. ⚠️ And its limit: ==**RvS-R only imitates modes already present in the dataset and cannot interpolate between reward targets**; the authors conclude that "it is effectively imitating a subset of the demonstrations, just without explicit filtering as in Filtered BC"==.
- [[DT (Decision Transformer)]] — ⭐ it **purpose-built %BC** as a self-check (BC only on the timesteps in the top X% by return): ==on data-rich D4RL, **10%BC has a mean of 56.7, slightly higher than DT's 56.1**; but in the Atari 1% low-data regime %BC is clearly weaker== (Breakout 267.5 vs. 138.9) ⟹ the real gain of conditional sequence modeling over BC lies in the **low-data regime**. ⚠️ The paper points out that %BC **is not a realistic method** (selecting the optimal subset requires rollouts in the environment).
- [[IQL (Implicit Q-Learning)]] — after the value function converges, the policy is extracted with **AWR (advantage-weighted regression)**: $\mathbb E[\exp(\beta(Q-V))\log\pi(a|s)]$, where ==a small $\beta$ makes the behavior approximate BC, and a large $\beta$ tends toward recovering the maximum of $Q$== ⟹ this "weighted behavior cloning" step is also why it is suited to **online fine-tuning** (the authors cite prior work: it is more conducive to online improvement than other offline constraints).
- [[BCQ (Batch-Constrained Q-learning)]] — ==its $(n,\Phi)$ spectrum places **BC at one end**: **when $\Phi=0$ and the number of sampled actions is $n=1$, the policy approximates behavior cloning**, while as $\Phi\to a_{\max}-a_{\min},n\to\infty$ it approaches Q-learning== ⟹ "how tight the constraint is" and "how much it resembles BC" are the same knob. ⚠️ One more honest result worth noting: ==among its four experimental settings, **behavior cloning "unsurprisingly" performs best in the imitation setting**==.
- [[AWR (Advantage-Weighted Regression)]] — ==§5.4 explicitly interprets fully offline AWR as "**an advantage-weighted form of behavior cloning**": assigning higher likelihood to demonstration actions with higher advantage==; the temperature $\beta$ is the knob for "how much like BC" ($\beta\to\infty$ flattens the weights ⟹ it degenerates into pure BC). ⭐ The reason it gives for "why it does not suffer from OOD actions" is also exactly that of BC-style supervision: ==the policy "is **always trained on actions observed in the behavior data**"== ⟹ 📌 this is the **earliest, plain version** of the "fully in-sample" property that [[IQL (Implicit Q-Learning)|IQL]] implemented with expectiles two years later (the note author's judgment). ⚠️ However, the original wording of §5.4 is that "**standard BC often outperforms** standard RL methods such as TD3/SAC", and it positions AWR only as "comparable to or better than the demo policy" — ==the statement in the alphaxiv overview that "AWR significantly outperforms BC" is inconsistent with the paper; do not adopt it==.


## Next

- [[Action Chunking]] — the response to distribution drift: compress the number of effective decision steps from $T$ to $T/H$, and the error bound drops accordingly.
- [[Diffusion Policy]] — the response to multimodality: instead of regressing to an average action, learn the conditional distribution $p(a\mid o)$.
- [[Privileged Learning]] — the other half of the "privileged RL teacher → BC student" combined route, which gets around the problem that BC's ceiling is constrained by demonstration quality.
