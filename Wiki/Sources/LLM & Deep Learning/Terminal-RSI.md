---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Notes_Terminal-RSI - Recursive Self-Improving Terminal Agents via Recursive Self-Rewrite and Policy-Refine]]"
url: https://arxiv.org/abs/2610.22192
authors: Junyao Yang, Zongxia Li, Yucheng Shi, Zhongzhi Li, Ruhan Wang, Ruiwen Zhou, Haitao Mi, Shuicheng Yan, Leowei Liang
venue: arXiv preprint 2610.22192v3 (26 pages)
date: 2026-10-15
tags: [llm-agent, terminal-agent, rl-post-training, ppo, gae, self-improvement, tencent, nus]
updated: 2026-11-08
aliases: [Terminal-RSI, TB-GAE]
---
> Code: github.com/jyyang26/Terminal-RSI · In-depth notes: [[Notes_Terminal-RSI - Recursive Self-Improving Terminal Agents via Recursive Self-Rewrite and Policy-Refine]] · PDF: [[Terminal-RSI - Recursive Self-Improving Terminal Agents via Recursive Self-Rewrite and Policy-Refine.pdf]]

## TL;DR

Work on RL post-training of terminal agents from Tencent Hy Frontier and NUS. Such agents fix repositories and run tests in a shell, and a verifier finally judges success or failure. The base model is Qwen3.8-27B, and two kinds of stages alternate:
- **RSR (Recursive Self-Rewrite)**: write a runbook for the agent's own verified successful trajectories, rerun the tasks with the runbook and verify again, then strip the hint and perform actor-only SFT.
- **RPR (Recursive Policy-Refine)**: [[Proximal Policy Optimization (PPO)|PPO]] with a critic inherited across stages. It has three supporting designs:
  - **TB-GAE**: decay is applied only at dialogue turn boundaries, and observation tokens do not serve as recursion nodes;
  - **Two rewards**: FDR normalizes partial progress by task family, and SPR ensures that a success always scores ≥ 1 and a failure always scores < 1;
  - **Critic stabilization measures**: a warm-up critic, critic-only calibration first in each stage, and stage-specific learning rates.

After five stages, the average success rate across four Terminal-Bench suites rose from 20.68 % to 50.58 %; on LHTB, strict completions rose from 0/46 to 5/46.

## Key contributions / claims

- **TB-GAE**: addresses the "mismatch between the token clock and the environment clock". A long stretch of logs contains no decisions at all, yet it makes the discount in standard GAE keep decaying.
- **SPR**: closes a loophole in partial-progress rewards, preventing failed trajectories that "passed many checks but did not truly complete the task" from receiving high scores. This is a design aimed at [[Reward Hacking]].
- **Critic inheritance**: keeps value estimation stable while SFT and RL alternate and the distribution keeps shifting (see [[Value Function]]).
- ⚠️ The paper's own limitations section admits that there is no compute-matched control; TB-GAE, the reward evolution and critic inheritance have no individual ablations; and it implies that there was only one training seed.
- ⚠️ (Note author) Several evaluations are too small in scale, so the conclusions are weak:
  - LHTB has only 46 tasks, and the 95 % confidence interval for 5/46 is 4.7–23 %;
  - SWR100 has only 100 tasks, and the change from 3 % to 6 % is not significant (Fisher p≈0.5);
  - some Mean@3 values cannot be obtained from the task counts given in the paper, and exactly match the results of only two runs;
  - the checkpoints appear to have been selected on the test benchmarks (inferred by the note author).
  - The paper states that the construction of SWR does not overlap with the training data (p.7).

## Related entities and concepts

- Entities: [[National University of Singapore]]
- Concepts: [[Proximal Policy Optimization (PPO)]] · [[Policy Gradient]] · [[Value Function]] · [[GRPO]] · [[Reinforcement Learning from Verifiable Rewards]] · [[Reward Hacking]] · [[Benchmark Contamination]] · [[RL Post-Training (for VLA)]]

## Related sources

- [[Rollback - Experience Backtracking in World Models|Rollback]]: does the same kind of thing on the robotics side, likewise credit assignment and policy improvement under long horizons and sparse verification rewards.
