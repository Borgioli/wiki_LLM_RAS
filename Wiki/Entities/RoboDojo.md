---
type: entity
category: benchmark
aliases:
  - RoboDojo
  - RoboDojo benchmark
domains:
  - Robotics
tags: [benchmark, bimanual, generalist-policy, leaderboard, long-horizon, memory, open-vocabulary]
updated: 2026-10-15
sources: 1
---

**RoboDojo** (Chen et al., 2026) is a **unified sim-and-real benchmark for generalist manipulation policies**. Its simulation part contains **42 bimanual tasks**, organized along **five capability dimensions**, and it maintains a rolling public leaderboard. Its value in this wiki is that ==it is one of the few benchmarks that **slice by "which capability is missing" rather than by "which task suite"**==, so a single overall score can be broken down into five diagnosable items.

## Key facts

- **Five capability dimensions** (as defined in the paper):
  - **Generalization** — robustness to unseen backgrounds, lighting, clutter and target objects; **reported separately at two levels, Standard (Std.) and Randomized (Rand.)**.
  - **Precision** — requires fine-grained target localization and contact-rich control.
  - **Long-Horizon** — requires completing all sub-steps of a multi-step task.
  - **Memory** — the correct action depends on information **observed earlier** in the current episode.
  - **Open** — unseen **task specifications**, where the required skills appeared in the training data but in different contexts (i.e., open-vocabulary instruction following).
- **Two metrics reported together**: **success rate** (binary completion) and **average score** (credits partial progress). The five dimensions are averaged with equal weight, and Generalization takes the mean of Std. and Rand.
- ⚠️ **The leaderboard is rolling**: any cited baseline number must carry its snapshot date. [[VPP2]] alone gives two dates within one paper (a footnote in the main text says "as of September 2026", while Appendix C.4 says "accessed on October 12, 2026").
- **Why it is harder to max out than LIBERO**: on the in-distribution suites of [[LIBERO]], most methods already exceed 94%, so the scores no longer discriminate; the highest overall success rate on RoboDojo is still on the order of 30%, ==and **strengths and weaknesses across the five dimensions can be completely complementary** — a method can lead in Memory / Precision / Long-Horizon yet rank last in Open== ([[VPP2]] shows exactly this shape against GPT-6-Astra), which means "which one is stronger" must be answered dimension by dimension.

## Related

- [[LIBERO]] — the previous-generation manipulation benchmark; what RoboDojo sets out to restore is exactly the discriminative power it lost after in-distribution saturation
- [[Vision-Language-Action Model (VLA)]] · [[World Action Model (WAM)]] — the two main classes of contenders on the leaderboard
- [[Policy Evaluation]]
- [[WorldArena]] · [[RoboChallenge]] — two other evaluation-side entry points within the vault
- [[ALOHA]] — bimanual embodiment ecosystem

## Appears in

- [[VPP2]] — achieves the SOTA overall score after post-training; ⭐ but when broken down by dimension, **Open is its weakest**, which directly conflicts with its claim of being "the strongest at instruction following" (see the ⚠️ item on that card)
