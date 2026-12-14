---
type: source
domains: [Surgery Robotics]
source_path: "[[Notes_Revisiting Distribution Matching for State-to-Vision Policy Distillation in Laparoscopic Robotic Manipulation]]"
authors: Mingyu Sheng, Jianan Fan, Dongnan Liu, Guoyan Zheng, Ron Kikinis, Weidong Cai (University of Sydney · Institute of Medical Robotics, Shanghai Jiao Tong University · Brigham and Women's / Harvard Medical School)
venue: preprint 2610.31010v1 (cs.RO, 8 pages, 37 refs; no conference indicated)
date: 2026-10-22
code: https://github.com/MingyuShengSMY/SurgiPD
tags: [surgical-robotics, surrol, policy-distillation, teacher-student, privileged-learning, soft-actor-critic, kl-divergence, jeffreys-divergence, visuomotor-policy, simulation-only]
updated: 2026-10-25
aliases: [SurgiPD, State-to-Vision Policy Distillation, Revisiting Distribution Matching]
---

## TL;DR

In [[SurRoL]], a teacher is first trained with SAC on **privileged state** (all object poses). It is then frozen, the teacher itself interacts with the environment (teacher-driven), and it is distilled into a CNN student that sees only **ECM RGB + PSM gripper coordinates**. Key observation: the SAC policy is already a diagonal Gaussian, so the teacher-student gap can be computed directly with **closed-form** distribution distances. The paper compares five losses, FKL / RKL / **Jeffreys divergence (JD = FKL + RKL)** / 2-Wasserstein / MSE, derives their respective gradients and Hessians, and proves that **the region where the JD Hessian is positive definite strictly contains that of FKL** (Proposition 1). On the two hardest tasks, pure visual RL (CURL / DrQv2) scores 0%, ALOHA-style IL 16.4% / 10.0%, and distillation (JD) 77.4% / 74.8%.

## Key contributions / claims

- ⭐ **The selling point is stability across tasks, not being first in every cell**: on GauzeRetrieve / NeedlePick ALOHA is still the strongest (76.8 / 93.6), but on PegTransfer / NeedleRegrasp all four distillation variants hold steady at ≈70–77%.
- **Uncertainty adaptivity**: the mean gradients of FKL / JD are scaled inversely with $\sigma$ (FKL uses $\sigma_s$, JD uses $\sigma_s$ and $\sigma_t$), while RKL is only multiplied by the fixed $\sigma_t^{-2}$ ⟹ RKL ≈ weighted MSE; WD and MSE are equivalent with respect to $\mu_s$ under teacher-driven collection. On hard tasks FKL / JD are generally higher than RKL / MSE; on easy tasks there is no difference.
- **RKL drops to 39.8% on NeedlePick**, which the authors attribute to gradient amplification from a small $\sigma_t$ (≈0.3). ⚠️ The paper writes "amplified threefold", but $1/\sigma_t^2$ corresponds to ≈11 times, and 3 times looks more like $1/\sigma_t$ (an internal inconsistency).
- ⚠️ **Structural caveats from the note author**: teacher and student are both unimodal Gaussians ⟹ FKL / RKL / JD / WD share the **same global optimum**, so "mode-covering vs mode-seeking" does not show up here as different final solutions, and the difference lies **only in the optimization dynamics**; the closed-form divergences are computed on the pre-tanh Gaussian, and the effect of tanh is not discussed; strictly speaking, the MSE Hessian is only positive semidefinite; Proposition 1 is a comparison of local convexity, which does not imply better convergence in training.
- ⚠️ **Fairness / limits of the evidence**: **the teacher's own success rate is not reported**; the number and source of demonstrations for the ALOHA baseline are not reported (distillation can sample without limit from the teacher, so data volumes are not comparable); "Diffusion [16]" is labeled as RL in the table; checkpoints are selected by the highest reward during training, with no independent validation set; JD leads by only a few points and there is **no standard deviation**; there is **no student-driven / [[DAgger - Imitation Learning via Dataset Aggregation|DAgger]] comparison**; **simulation only, no real robot**, and [[Sim-to-Real Transfer]] is only argued to be "feasible".

## Involved

- Entities: [[SurRoL]] · [[ALOHA]] · [[dVRK (da Vinci Research Kit)]] (hardware that SurRoL is adapted to)
- Concepts: [[Teacher-Student Distillation]] · [[Privileged Learning]] · [[Model Distillation]] · [[Reinforcement Learning]] · [[Imitation Learning]] · [[Diffusion Policy]] · [[Sim-to-Real Transfer]]

## Related sources

- [[Overcoming Imperfect Kinematics via Sim-to-Real Visuomotor Learning]] — ⭐ the **real-robot** version of the same "privileged teacher → restricted student" framework (PPO teacher + student-driven DAgger + dVRK), which fills exactly the covariate shift handling and sim-to-real that this paper lacks; reading the two together = "how to choose the loss" (this paper) × "how to collect the data" (that one)
- [[DAgger - Imitation Learning via Dataset Aggregation]] — teacher-driven collection supervises only on the teacher's state distribution, which is precisely the problem DAgger sets out to solve
- [[ACT-ALOHA - Action Chunking with Transformers]] — the family of IL baselines in the table
- [[Diffusion Policy - Visuomotor Policy via Action Diffusion]] — the [16] labeled as "RL" in the table
- [[A Fix for Softmax and Cross-Entropy]] — another paper from the same week on "how to write a distillation loss": floating-point cancellation in discrete softmax distillation when teacher and student are close (this paper uses closed-form divergences between continuous Gaussians, so it does not have this problem, but it does carry the pre-tanh convention)

> For details see the original: `Surgery Robotics/14_Auto-ingested arXiv/Notes_Revisiting Distribution Matching for State-to-Vision Policy Distillation in Laparoscopic Robotic Manipulation.md`. This card only provides synthesis and cross-references, and does not reproduce the full text.
