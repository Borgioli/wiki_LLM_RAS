---
type: source
domains: [Surgery Robotics]
source_path: "[[Surgery Robotics/Notes/Notes_S&B Chapter 1]]"
authors: Richard S. Sutton, Andrew G. Barto (original book)
venue: Reinforcement Learning - An Introduction (2nd ed., 2018), Ch.1
date: 2026-05-13
tags: [reading-companion, reinforcement-learning, RL-foundations, world-model]
updated: 2026-08-03
---

## TL;DR

A **reading companion** to Chapter 1 of Sutton & Barto (not a retelling of the chapter, but a study plan with a time budget, self-check questions and an exercise list). The core of what it organizes: use the 4 elements of RL (policy / reward / value / model) as a ruler to measure the PLWM papers the user has already read, and thereby answer a recurring puzzle: **is a "world model" actually RL?** The conclusion is that a world model is just $p(s',r \mid s,a)$ in RL, except that surgical papers usually drop the reward term.

## Key contributions / claims

- **Chapter time budget**: 5–6 hours for the whole chapter, explicitly marking §1.3 (the four elements of RL, 45 min) and §1.5 (tic-tac-toe, 90 min) as core and mandatory, and the §1.7 history as optional reading - this is the main addition of this note relative to the original book.
- **Four-dimensional comparison table of RL vs SL vs UL**: data form ((s,a,r,s') trajectories vs labeled pairs vs unlabeled), objective, feedback (delayed scalar vs per-sample labels), and **whether exploration is necessary** (necessary only in RL).
- **Paper-by-paper verdict on "is it RL" for the papers already read**: the VLA in [[Cosmos-H-Surgical]] ❌ (BC + flow matching, does not optimize reward); [[RopeDreamer]] ❌ (training is supervised next-step prediction, although the Dreamer family is intended as model-based RL); [[G-DOOM - Learning Latent Graph Dynamics]] + MPC 🟡 (learns a reward regressor + CEM); DreamerV3 ✅.
- **Orthogonality claim**: world model and RL are **two orthogonal concepts** - a world model can serve RL ([[Dreamer]]), or can be used purely for video prediction ([[Surgical Vision World Model (SurgWM)]], the current usage of Cosmos-H). This is the most valuable verdict in the whole note.
- **Reverse mapping table from the four elements to the papers**: SurgWM's Dynamics Model → **Model**; Cosmos-H's GR00T VLA → **Policy**; G-DOOM's $\hat r_t = f_r(\hat v_t)$ → a learned **Reward function**; RopeDreamer's latent dynamics + decoder → **Model**.
- **Two distinctions to memorize**: reward is immediately observable / value has to be estimated over the long term; "**reward defines the task, value solves the task**".
- **The subtle point in §1.5**: the TD update $V(S_t) \leftarrow V(S_t) + \alpha[V(S_{t+1}) - V(S_t)]$ is **performed only after a greedy move** - the note specifically points out that this is exactly the lead-in to Exercise 1.4, and attaches complete pseudocode and 5 self-check questions to be answered aloud.
- **Follow-up route**: formalization → Ch.3 Finite MDPs (Ch.2 bandits can be skipped); the rigorous version of TD → Ch.6; applying it on robots → UCB CS285 L1–4 (same terminology system).

## Related topics

- Entities: [[Sergey Levine]] · [[Andrej Karpathy]]
- Concepts: [[Reinforcement Learning]] · [[Markov Decision Process (MDP)]] · [[World Model]] · [[Dreamer]] · [[Recurrent State Space Model (RSSM)]] · [[Imitation Learning]] · [[Behavior Cloning]] · [[Model Predictive Control (MPC)]] · [[Flow Matching]]
- [[Cross-Entropy Method (CEM)]]
- [[Exploration vs Exploitation]]
- [[Richard S. Sutton]]
- [[Temporal-Difference Learning]]
- [[Value Function]]

## Related sources

- Upstream in the learning route: [[Background Roadmap - PLWM Getting-Started Roadmap]] · [[Notes - Predictive Latent World Models]]
- Paper cards that this card passes verdicts on: [[Cosmos-H-Surgical]] · [[RopeDreamer]] · [[G-DOOM - Learning Latent Graph Dynamics]] · [[Surgical Vision World Model (SurgWM)]] · [[DreamerV3 - Mastering Diverse Domains through World Models]]
- Course cards on the same topic: [[RM L19 - Reinforcement Learning and MDPs]] · [[RM L20 - Policy Gradients and PPO]]

> For details see the original: `source_path`.
