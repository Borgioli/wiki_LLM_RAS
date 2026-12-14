---
type: source
domains: [Robotics]
source_path: "[[Notes_Agentic World Action Models (AW-0)]]"
url: https://arxiv.org/abs/2610.30136
authors: Zhuoyang Liu, Dantong Niu, Botong Zhang, Boning Shao, ..., Yuke Zhu, Guanzhi Wang, Linxi "Jim" Fan, Trevor Darrell
venue: preprint; arXiv 2610.30136v1 (50 pages, including appendix)
date: 2026-10-21
tags: [world-action-model, agentic-robotics, code-as-policy, mixture-of-transformers, masked-diffusion, flow-matching, nvidia, berkeley]
updated: 2026-11-08
aliases: [AW-0, Agentic World Action Models]
---
> In-depth notes: [[Notes_Agentic World Action Models (AW-0)]] · PDF: [[Agentic World Action Models (AW-0).pdf]]

## TL;DR

A collaboration between UC Berkeley, NVIDIA, and UPenn that puts a [[World Action Model (WAM)|world action model]] and "code as policy" into a single [[Mixture-of-Transformers (MoT)|MoT]], where three experts are jointly denoised in one denoising loop, with block-causal attention in the order C→V→A:
- the **code expert** (initialized from SDAR-1.7B) generates a short skill program with discrete masked diffusion;
- the **video expert** (initialized from Cosmos-Predict2.5-2B) generates future video with [[Flow Matching]];
- the **action expert** (a DiT trained from scratch) generates 32-step action chunks with flow matching.

Program labels are annotated automatically by an LLM agent pipeline and distilled into 50 skills. In the default mode, the generated code is **not executed** and serves only as a planning condition; in hybrid mode, code that passes the checks is handed to CaP primitives for execution.

Results:
- [[RoboTwin|RoboTwin 2.0]] clean 80.8 % (WLA 64.8 %); random 20.6 %, below the 27.7 % of [[π₀ (pi-0)|π0.5]], and 29.2 % with hybrid;
- mean rubric score of 71.1 over 8 real-robot tasks, versus 46.0 for the strongest baseline, DreamZero.

## Key contributions / claims

- **Programs as the intermediate planning variable of a WAM**: with the same backbone, removing the code stream gives only 32.9, below all baselines. (Note author) Natural-language subgoals also reach about 63.6, code scores about 7.5 points higher than language, and code with comments removed is no better than language.
- **Joint denoising outperforms autoregression**: 71.1 vs 54.5, with latency 0.23 s vs 0.55 s; adding the code stream costs only an extra 0.04 s.
- ⚠️ (Note author) The "agentic" aspect lies mainly in the offline annotation and skill distillation pipeline and in the optional hybrid execution; default inference has no execution or feedback loop.
- ⚠️ (Note author) AW-0 is pretrained on about 1,919 h of YAM data from the same platform, and the paper does not mention such pretraining for the baselines (the baselines start from public checkpoints), so the total gap of 25 points may be confounded with differences in pretraining data.
- ⚠️ (Note author) 48 real-robot rollouts per task, no variance reported, the rubric awards partial credit, and only in-task generalization is tested; "solving a Rubik's cube" is, per p.36, a single quarter turn that restores one scrambled face.

## Involves

- Entities: [[UC Berkeley]] · [[NVIDIA]] · [[RoboTwin]] · [[π₀ (pi-0)]]
- Concepts: [[World Action Model (WAM)]] · [[Mixture-of-Transformers (MoT)]] · [[World Model]] · [[Flow Matching]] · [[Vision-Language-Action Model (VLA)]] · [[Action Chunking]]

## Related sources

- [[La-JEPA - Compact Robot Policies with Latent World Modeling]]: a WAM also evaluated on RoboTwin 2.0. La-JEPA takes the compact route, while AW-0 scales up and adds a program stream.
- [[World Action Models - A Survey]]: an overview of the WAM landscape; AW-0 fills in the "symbolic planning stream" branch.
- [[CLAW - Continuous Latent Action World Models|CLAW]]: concurrent work that takes the opposite extreme for the intermediate variable, namely unsupervised continuous latent actions, whereas AW-0 uses explicit programs annotated by an LLM.
