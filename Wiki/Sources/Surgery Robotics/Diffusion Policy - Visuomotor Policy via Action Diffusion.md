---
type: source
aliases:
  - Diffusion Policy Source Card
domains: [Surgery Robotics]
source_path: "[[Notes_Diffusion Policy - Visuomotor Policy Learning via Action Diffusion]]"
authors: Cheng Chi, Zhenjia Xu, Siyuan Feng, Eric Cousineau, Yilun Du, Benjamin Burchfiel, Russ Tedrake, Shuran Song
venue: RSS 2023 (extended IJRR version)
date: 2023-03-07
tags: [diffusion-policy, visuomotor, action-diffusion, DDPM, receding-horizon, plwm-background]
updated: 2026-06-16
---
## TL;DR

Recasts robot policies from a regression/energy-optimization problem into **conditional denoising generation**: starting from Gaussian noise, iteratively denoise into a sequence of future actions, conditioned on visual observations. It addresses three major pain points of IL at once: multimodal action distributions, high-dimensional outputs, and training stability. Across 15 tasks / 4 benchmarks, the average success rate improves by 46.9% over LSTM-GMM / IBC etc.; 95% success on the real-world Push-T task (IBC 0%, LSTM-GMM 20%). It is the conceptual prototype for the action heads of modern VLAs such as RDT-1B / π₀ / GR00T N1.

## Key Contributions / Claims

- Core formula `A^{k-1} = α(A^k - γ·ε_θ(O,A^k,k) + N(0,σ²I))`: learns the energy gradient field $\nabla E$ (not $E$ itself), sidestepping IBC's intractable normalization constant $Z$, so a single MSE loss is enough for stability; multimodality is carried by the **sampling process**
- Observations serve as **conditioning** and do not enter the diffusion process: vision is encoded only once at inference, and the encoder can be trained end-to-end; [[Denoising Diffusion Implicit Models (DDIM)|DDIM]] turns 100 training steps → 10 inference steps / 0.1s (3080), meeting real-time closed-loop requirements
- Receding horizon (predict T_p steps, execute T_a steps, optimal T_a≈8) is equivalent to action chunking and mitigates compounding error
- **Counterintuitive**: position control > velocity control (contrary to most BC; the paper *speculates* that the cause is that multimodality is more pronounced under position control and compounding error is smaller)
- CNN backbone (stable, over-smooths high-frequency actions) vs. Transformer backbone (better for high frequency/velocity but hyperparameter-sensitive) provides a comparison for engineering selection

## Related

- Entities: [[Columbia University]] · [[Toyota Research Institute]] · [[MIT]] · [[Russ Tedrake]] · [[Shuran Song]]
- Concepts: [[Diffusion Policy]] · [[Imitation Learning]] · [[Action Chunking]] · [[DDPM]] · [[Visuomotor Policy]] · [[Multimodal Action Distribution]]

## Related sources

- [[ACT-ALOHA - Action Chunking with Transformers]] — a **nearly concurrent** (ACT arXiv 2304 vs. 2303) counterpart implementation of action chunking: CVAE chunking + temporal ensembling vs. iterative denoising; neither is a predecessor of the other
- [[DAgger - Imitation Learning via Dataset Aggregation]] — the shared source of the compounding error problem
- [[Notes - Predictive Latent World Models]]

> See the original for details; local PDF [[Diffusion Policy - Visuomotor Policy Learning via Action Diffusion.pdf]]
