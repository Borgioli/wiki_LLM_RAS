---
type: source
domains: [Robotics]
source_path: "[[Notes_Rollback - Experience Backtracking in World Models for Policy Improvement]]"
url: https://arxiv.org/abs/2610.36068
authors: Jiayi Luo, Yang Zhang, Liliang Chen, …, Shuicheng Yan, Maoqing Yao, Jianxin Li, Guanghui Ren
venue: preprint; arXiv 2610.36068v1 (25 pages, including appendix)
date: 2026-10-26
tags: [world-model, policy-improvement, mcts, credit-assignment, vla, rl-post-training, agibot]
updated: 2026-11-08
aliases: [Rollback, Experience Backtracking]
---
> In-depth notes: [[Notes_Rollback - Experience Backtracking in World Models for Policy Improvement]] · PDF: [[Rollback - Experience Backtracking in World Models for Policy Improvement.pdf]]

## TL;DR

Joint work by AgiBot, Beihang University, and NUS. The core idea is to exploit something a video [[World Model|world model]] can do that the real environment cannot: **rewinding**. Specifically:
- Cache the world model's temporal context, return from a real trajectory to an intermediate decision point, and use MCTS to swap in a different action chunk and roll forward;
- For sibling actions under the same parent node, discretize the ratio of subtree success rates into 5 bins and use it directly as a RECAP-style advantage condition to train π0.5, with no need to train a separate value model;
- Real-robot data continually corrects the world model through LoRA (SFT + DMD); the authors call this side "test-time physics grounding".

Results: on three real-robot tasks, it is +10.67 / +11.11 / +11.85 percentage points higher than RISE as reproduced by the authors on the same world model (GE-Sim 2.0); after 8 hours of training, it exceeds the average success rate of three human players on the ball-throwing and curling tasks.

## Key contributions / claims

- **Using the world model as a counterfactual engine, not just a forward simulator**: branch from intermediate decision points of real successful and failed trajectories, concentrating the imagination budget on key decisions.
- **Per-action credit assignment without a critic**: use the relative subtree success rate among sibling nodes as the advantage, then combine it with classifier-free guidance to train a [[Flow Matching|flow-matching]] policy. This belongs to the [[RL Post-Training (for VLA)]] family of methods.
- **Co-evolution of the world model and the policy**: 48 H200s (40 for search, 8 for policy training; the GPUs used for world model training are not counted), 1 robot, 8 hours of training.
- ⚠️ (Note author) With the world model frozen, the differences relative to RISE on the three tasks are +6.0 / −2.2 / 0, none exceeding about 1 standard error, and the advantage on ball throwing and curling is no longer visible. The paper itself also says that continual correction of the world model is necessary (p.12). The text does not say whether the reproduced RISE also updates its world model, so the attribution that "the gain comes from backtracking" can be read in two ways.
- ⚠️ (Note author) The starting point is ambiguous: the training curves start from the performance of the RECAP baseline. If this starting point had itself already been trained on the real robot for about 8 hours, then Rollback's total real-robot time is about 16 hours, and the claim of "surpassing humans in 8 hours" would be weakened.
- ⚠️ (Note author) Evaluation scale and reward model:
  - Each task has only 90–150 real-robot trials, with no confidence intervals;
  - The reward model was checked only for false positives (0/40), not for false negatives;
  - The improvement in world model fidelity was measured on episodes that had taken part in adaptation, so it is an in-sample evaluation.

## Related entities and concepts

- Entities: AgiBot (no page yet)
- Concepts: [[World Model]] · [[Reinforcement Learning]] · [[Vision-Language-Action Model (VLA)]] · [[Flow Matching]] · [[RL Post-Training (for VLA)]] · [[Reward Hacking]] · [[LoRA]]

## Related sources

- [[WorldEval]]: uses a world model as a policy evaluator. This paper goes a step further, using the world model as a training environment and counterfactual search space.
- [[UniAction - Unified Action Conditioning for World Models|UniAction]]: concurrent work studying the input side of world models (how actions are conditioned); this paper studies the usage side of world models (using them to improve policies).
- [[Terminal-RSI]]: the analogous problem on the LLM terminal agent side — credit assignment under long horizons and sparse verifier rewards, using critic-inherited PPO rather than search
