---
type: concept
aliases:
  - Robot Policy Evaluation
  - Real-World Policy Evaluation
  - Automated Policy Evaluation
domains:
  - Robotics
  - Surgery Robotics
tags:
  - concept
  - evaluation
  - world-model
  - benchmark
  - safety
updated: 2026-07-28
sources: 7
---

# Policy Evaluation

> ⚠️ **Disambiguation**: This page refers to **policy evaluation in the empirical sense**: testing whether a learned robot policy actually works, and ranking multiple policies/checkpoints.
> It is **not** the policy evaluation of RL (the step in dynamic programming that computes $V^\pi$ for a given π, usually rendered in Chinese as "celüe pinggu"). For that meaning, see [[Dynamic Programming]] / [[Reinforcement Learning]].
> Because the Chinese term "celüe pinggu" is already taken by the RL sense, the Chinese name used for this page's concept is always **celüe pingce** (policy evaluation by testing).

**Policy evaluation**: measuring the success rate of a robot policy on real tasks, and using it to **rank** and **filter** among multiple policies, or among multiple checkpoints of the same policy. It is the "evaluation function" of robot learning, and it sets the upper limit on iteration speed.

## Why it matters / Motivation

- **What problem it solves / where it comes from**: As the capabilities of generalist manipulation policies ([[Vision-Language-Action Model (VLA)|VLA]], [[Diffusion Policy]]) improve, **the bottleneck shifts from "being able to train a policy" to "being able to evaluate a policy accurately"**. Real-robot evaluation has four structural difficulties: ① it does not scale (as the number of tasks grows, every run needs setup, human supervision, and hardware wear); ② it is unsafe (a new method may produce actions that damage equipment or injure people); ③ it is not reproducible (lighting, environment, and equipment state drift); ④ it is too expensive (dedicated hardware + space + labor). Switching to conventional simulation runs into the sim-to-real gap: performance in simulation does not reflect real-robot capability. This tension directly gave rise to the line of work that **uses learned world models as evaluation proxies**.
- **What would happen if it disappeared** (counterfactual): The entire development loop would be bottlenecked by robot-hours; checkpoint selection would degenerate into guesswork; results across labs could not be compared (each reporting its own success rate on its own tabletop); dangerous policies could only be discovered by running them on real robots. **Without a trustworthy evaluation proxy, the phrase "scaling robot learning" has no operational meaning**, because you cannot know whether a change is an improvement without running the real robot.

## Prerequisites

- [[Imitation Learning]] / [[Reinforcement Learning]] → [[Sim-to-Real Transfer]] → [[World Model]] → (this concept)

## Variants / Lineage

| Approach | Method | Cost |
|---|---|---|
| **Real-robot evaluation** | Run N trials on a physical robot and compute the success rate | The gold standard, but slow, expensive, risky, and hard to reproduce |
| **Real-to-sim / digital twin** | Reconstruct the scene in a physics simulator and evaluate there | Limited by the sim-to-real gap; [[WorldEval]] found empirically that its correlation and MMRV are both **worse** than those of the world-model approach |
| **Learned world model as evaluator** | Generate video of "what the policy would do" → automatically judge success or failure | Currently the most promising; see [[WorldEval]] / [[Cosmos-Surg-dVRK]] |
| **Benchmark suites** | Fixed task set + unified protocol ([[LIBERO]], [[RoboChallenge]]) | Good comparability, but narrow coverage and prone to leaderboard overfitting |
| **Offline Policy Evaluation (OPE)** | Estimate a new policy's return from existing trajectory data (RL/bandit tradition) | Does not generate observations; limited by distribution shift |

## Design space: four axes

Distilled from a comparison of two independent implementations, [[WorldEval]] and [[Cosmos-Surg-dVRK]]. When designing a learned evaluator, a choice has to be made on all four axes:

1. **Action conditioning method**: how to make the video model actually follow the policy's actions. Feeding in actions or high-dimensional encodings directly usually **fails**. Two approaches that succeed: extracting latent embeddings from inside the policy network (Policy2Vec) · using relative actions aligned with the real-robot controller API (Δpos/Δrot/jaw).
2. **Degree of policy coupling** ⭐ the most critical point of divergence: **requiring access to policy internals** (Policy2Vec needs the embedding before the action decoder → **cannot evaluate black boxes**) vs. **policy-agnostic** (goes only through the action interface → can evaluate any policy). For in-house iteration, the former is more convenient and gives more accurate conditioning; for benchmarking / auditing third-party policies, only the latter is an option.
3. **Success judgment method**: prompt a general-purpose VLM (e.g. Gemini-2.0: zero training, easy to transfer, but the judging criteria are uncontrollable) vs. train a lightweight probe (e.g. frozen V-JEPA 2 + attentive probe, needing only a few thousand annotated segments: requires annotation, but is **calibratable** and can report agreement metrics such as ICC).
4. **Correlation validation metrics**: Pearson r alone is not enough; see below.

## Validation metrics: what each one buys you

| Metric | Measures | Why it is needed |
|---|---|---|
| **Pearson r** | Linear correlation between simulated success rate and real-robot success rate | Most commonly reported, but high correlation does not mean the evaluator is usable |
| **MMRV** (Mean Maximum Rank Violation) | **Ranking consistency** | ⭐ The actual use of an evaluator is "which checkpoint to pick": **absolute values may be off, but the ranking must not be wrong**. Closer to the use case than r |
| **MBE** (Mean Bias Error) | Systematic overestimation/underestimation | Exposes structural problems such as positive bias |
| **ICC** | Inter-rater reliability | Demonstrates that automatic judgment agrees with human annotation (applicable only when there is a judge model) |

## ⚠️ Shared failure mode (be sure to remember)

**Learned evaluators are least reliable in the regime where "the policy performs poorly"**, which is precisely the regime where they are most needed to discriminate:

- [[Cosmos-Surg-dVRK]]: a consistent **positive bias** (MBE≈0.15); policies perform better in simulation than in reality.
- [[WorldEval]]: **generation artifacts (object deformation, hallucinations) are most severe when evaluating poorly performing policies**.

The two independently point to the same problem. Corollary: **when designing an evaluator, the low-score regime must be validated specifically**; reporting only the overall correlation coefficient hides this risk.

Another quantified lesson ([[Cosmos-Surg-dVRK]] ablation): **the training data must include failure and OOD segments**. With failures included, MBE=0.140; with them removed, it degrades to 0.325. Negative samples are how a world model learns physical constraints; a model that learns only from successful demonstrations will render a policy that should have failed as succeeding.

## vs.

| Concept | Difference |
|---|---|
| **Policy evaluation in RL** | A completely different thing: Bellman iteration to compute $V^\pi$ for a given π, part of [[Dynamic Programming]]. This page is about empirical measurement and does not involve value functions |
| [[Sim-to-Real Transfer]] | Sim2Real is concerned with **whether the policy still works after being moved over**; this page is concerned with **knowing whether it works before moving it over**. The former is a deployment problem, the latter a measurement problem |
| [[World Model]] | A world model is a **means** (it can also be used as a data engine or planner); policy evaluation is one of its **uses** |
| **Benchmark** | A benchmark is a fixed task set and protocol; policy evaluation is a more general activity that can be done on a benchmark or on custom real-robot tasks |

## Related

- [[World Model]]
- [[Sim-to-Real Transfer]]
- [[Vision-Language-Action Model (VLA)]]
- [[Diffusion Policy]]
- [[Imitation Learning]]
- [[LIBERO]] · [[RoboChallenge]]
- [[Surgical World Models]]
- [[Uncertainty Quantification]]
- [[Value Function]]
- [[WorldArena]]

## Appears in

- [[WorldEval]]: Policy2Vec (the policy network itself as action encoder) + Gemini-2.0 judgment; r=0.79, better than real-to-sim; includes **safety/crash detection** (screening out dangerous policies before deployment)
- [[Cosmos-Surg-dVRK]]: a policy-agnostic implementation in the surgical domain; V-JEPA 2 + probe judgment; r=0.756 / MMRV=0.10 / ICC=0.836; ⭐ quantified the necessity of failure data
- [[Cosmos-H-Dreams]]: pushes the evaluation environment toward **real-time interactivity** (~160 fps), and proposes a family of closed-loop benchmarks: tool-tip reaching and pose accuracy · gripper cycle fidelity · idle stability · counterfactual action diversity · long-horizon drift · sim-real outcome consistency
- [[World Simulation with Video Foundation Models for Physical AI]]: Cosmos-Predict2.5 lists "policy evaluation" as one of the three major downstream uses of world models (the other two being synthetic data generation and closed-loop simulation)

## Next

- [[World Model]]: an evaluator is only one use of a world model; only by looking at the other two (data engine, closed-loop simulation) together can one judge where the real contribution of a given world-model work lies.
- [[Sim-to-Real Transfer]]: the ceiling on an evaluation proxy's credibility is essentially constrained by the same sources of sim-real discrepancy; reading the two pages together makes clear "why real-to-sim lost to learned world models".
