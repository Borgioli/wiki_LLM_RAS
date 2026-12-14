---
type: source
domains: [Robotics]
source_path: "[[Notes_SuperMimic]]"
authors: Qiayuan Liao, Yiyang Shao, Junfeng Long, Kevin Zakka, Roberto Horowitz, Pieter Abbeel, Koushil Sreenath (UC Berkeley)
venue: CoRL 2026 (Oral), arXiv 2610.28480v1 (19 pages, 28 refs; no code, only the project page supermimic.github.io)
date: 2026-10-20
tags: [humanoid, whole-body-control, motion-tracking, model-based-rl, differentiable-world-model, bptt, analytic-policy-gradient, unitree-g1]
updated: 2026-10-26
aliases: [SuperMimic, SuperMimic: Scaling Humanoid Whole-Body Control with One Differentiable World Model]
---

## TL;DR

Large-scale humanoid motion tracking has long been dominated by [[Proximal Policy Optimization (PPO)|PPO]], at the cost of compute (SONIC ≈ 21,000 GPU-h). SuperMimic's observation: **the motions differ, but the body executing them is the same**. So it fits **one** deterministic MLP dynamics surrogate inside the training loop (3×2048, with data from MuJoCo Warp logs, so the simulator itself need not be differentiable; domain randomization parameters are fed in as sim context input), then freezes it and runs H=32 steps of imagination inside it + **BPTT analytic gradients** + critic bootstrapping (SHAC-style short-horizon actor–critic). ==A single H100 surpasses the released SONIC checkpoint in 3 h; on 129,514 motions, failures are 25 vs 179, dropping to 0 with 2×H100 for 9.8 h==; it deploys to a real [[Unitree G1]] without per-motion tuning (including a side roll and an in-place 360° aerial flip).

## Key Contributions / Claims

- ⭐ **BPTT vs PPO on the same world model (Fig. 5b)**: reaching the best PPO-WM return takes about **64×** fewer imagination steps. This separates "fast rollouts" from "good gradients" and shows that a large part of the gain comes from the first-order gradient itself, not merely from a fast simulator (RWM-style "PPO + learned simulator" methods may not have captured this part).
- **One model amortizes over the whole motion library**: data 1 → 264 h, with 8-step prediction error staying at 0.007–0.011; imagination is >10× faster than MuJoCo Warp (62× at 64k environments).
- **Controlled comparison (LAFAN1, 40 clips)**: a single GPU reaches 0.82 in 1.2 h; PPO-Sim reaches only 0.60 / 0.70 / 0.72 in 18 h (1 / 4 / 8 GPUs), and **going from 4 → 8 GPUs yields almost no benefit**.
- **The critic is indispensable**: without a critic, training fails for H ≤ 16; at equal return, the critic-free policy never stabilizes under out-of-distribution pushes (0.5–4 m/s), while the one with a critic recovers in 0.5–2.4 s. Going from H 64 → 128 is actually slower and worse.
- **Changing the optimizer allows old patches to be removed**: the policy is deterministic ⟹ the self-collision penalty that BeyondMimic used to prevent [[Reward Hacking]] is redundant; however, the deterministic model cannot capture state discontinuities, so **push randomization was removed**.
- ⚠️ **Basis of comparison**: the comparison with SONIC is unequal in data (a 264.56 h public subset vs 611 h), hardware, and failure criterion (SuperMimic's own termination rules are used), and the benchmark motions are in the training set for both sides (measuring coverage, not generalization); the real-robot evidence is only a qualitative demonstration of 4 motions; the figures report no seed variance.
- > ⚠️ Contradiction: [[Whole-Body Control (WBC)]] / [[Survey of NVIDIA Papers]] record SONIC as "128 GPUs / 9k GPU·hr / 700 h MoCap", while this note records it as "128 L40 × ~168 h ≈ 21,000 GPU-h, 611 h", a difference of more than 2×; to be settled by going back to the original SONIC paper.

## Related Topics

- Entities: [[Unitree G1]] · [[MuJoCo]] (MuJoCo Warp) · [[UC Berkeley]] · [[Pieter Abbeel]] · [[Koushil Sreenath]] · [[Kevin Zakka]] · [[SONIC]] · [[BeyondMimic]]
- Concepts: [[World Model]] (deterministic differentiable dynamics surrogate, Dyna-style alternation) · [[Whole-Body Control (WBC)]] · [[Behavior Foundation Model (BFM)]] · [[Policy Gradient]] (likelihood ratio vs pathwise derivative) · [[Proximal Policy Optimization (PPO)]] · [[Humanoid Robotics]] · [[Motion Retargeting]] · [[Domain Randomization]] · [[Sim-to-Real Transfer]] · [[Reward Hacking]]

## Related sources

- [[DreamerV3 - Mastering Diverse Domains through World Models]] — also trains in imagination inside a world model, but Dreamer imagines in latent space and its actor uses a REINFORCE-style estimator; this paper performs BPTT through a surrogate in physical state space
- [[CW-WAM]] — also called a "world model", but that is a video-generation WAM, almost a different species from the 3-layer MLP dynamics surrogate in this paper
- [[Survey of NVIDIA Papers]] — the "scale up data and compute" line of whole-body control where SONIC / HOVER sit, the opposite of this paper
- [[GR00T N1 - An Open Foundation Model for Generalist Humanoid Robots]] — the upper layer that treats the whole-body controller as a low-level API; a tracker trainable on a single GPU lowers the barrier to this layer

> For details, see the original notes: `Robotics/Notes/Notes_SuperMimic.md` (PDF `SuperMimic.pdf` in the same directory). This card only synthesizes and cross-references; it does not reproduce the full text.
