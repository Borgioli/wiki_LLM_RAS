---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS336-LLM from Scratch/lecture_11_scaling_case_study_claude]]"
authors: Tatsu Hashimoto
venue: Stanford CS336 (LLM from Scratch), Spring 2026
date: 2026
tags: [course, scaling-laws, hyperparameters, optimizer, mup]
updated: 2026-08-03
---

## TL;DR

The scaling law canon covered in L09 stops roughly at 2022 (Kaplan / Chinchilla); since then, almost all of those who have actually written scaling details into their papers have been in the Chinese open-source community (MiniCPM, DeepSeek, Qwen, Hunyuan, MiniMax, Kimi K2). This lecture "speedruns" that line of work, and its theme is a tension: **optimizer behavior is itself scale-sensitive**, so init / LR / batch size cannot be tuned on a small model and carried straight over to a large one. The industry has only two routes around this: the **MiniCPM route** uses μP reparameterization to make the optimal LR scale-invariant, while the **DeepSeek route** accepts that it will change and only requires it to be predictable (fitting scaling laws for hyperparameters directly). The takeaway is the honest conclusion Tatsu repeatedly stresses: scaling looks like science but is in practice closer to a craft, and **there is currently no silver bullet**.

## Key Contributions / Claims

- **WSD (warmup-stable-decay) pulls the cost of reproducing Chinchilla from O(n²) back to ~O(n)**: a cosine schedule requires knowing the total budget in advance, so every new data amount means retraining from scratch; WSD's stable segment has a constant LR, so you can **roll back from any checkpoint** and redo only the decay branch, which is 10–20% of the total. In terms of performance, WSD "appears to lag" before decay, then catches up with or even overtakes cosine once it enters decay. A by-product insight: **the final annealing phase contributes a surprisingly large amount to final performance**.
- **DeepSeek's approach and the weakness it exposes about itself**: run large-scale grid searches at several scales (keeping only points within 0.25% of the best loss), fit straight lines of the optimal batch / LR against non-embedding FLOPs, then extrapolate to the large run actually being trained. Tatsu's criticism: the batch fit looks like a straight line, but **the LR fit "looks very suspicious"** — the resolution and placement of the grid determine the quantization error, and that is the ceiling on how credible this route can be.
- **Three observations from StepFun's hyperparameter scaling laws (arXiv:2503.04715, about 3700 models, nearly a million H800 hours)**: ① the loss is **beautifully convex** over the (batch, LR) plane — only this makes the very procedure of "grid searching for the optimum" sound; ② **the optimal batch size depends almost only on the total data amount D (≈ C·√D) and is essentially independent of model size**, the conclusion from the whole lecture most worth remembering; ③ the optimal LR decreases as the model gets larger and increases as the data grows (the latter is counterintuitive, and its direction is disputed by the InternLM paper, so it remains an open question). Under Chinchilla, N and D are both driven by compute, and the two effects cancel back into the DeepSeek shape of "LR decreases with compute".
- **The industry has no consensus even on "which independent variable to use"**: Kaplan writes batch size as a function of terminal loss (critical batch size), DeepSeek writes it as a function of compute, and StepFun writes it as a function of D. So do not treat any one paper as gospel; change the training data and the optimal LR/batch will drift, and **the specific numbers in the formulas are contingent on your data**.
- **Muon is a textbook case of "stunning at small scale, uncertain at large scale"**: the idea is to treat matrix parameters as matrices — orthogonalize the momentum matrix (conceptually, take the SVD, set all singular values to 1, and take UVᵀ), using **Newton-Schulz iteration** in practice (only matmuls, GPU-friendly; SVD is not fast on GPUs). The intuition by contrast is that Adam puts **every coordinate** on an equal scale, while Muon puts **every direction** on an equal scale. It applies only to matrix-valued parameters; vector parameters (such as the RMSNorm gain) still go through AdamW. It beat Adam by a wide margin in the [[nanoGPT]] speedrun, but scaling studies show the gain diminishing with scale; then the whole Kimi K2 model was trained entirely with Muon — **"it works at scale, but is it better than Adam? No ablation was done, so we don't know."**
- **Algorithm research must look at two scaling axes at once**: besides compute, there is also the **Chinchilla ratio (token-to-param)**, a confounder that is very easy to overlook — some algorithms do well in the over-parameterized setting (implicit regularization), others do well at high ratios. The conclusion of "Fantastic Pretraining Optimizers" (Wen, Hall, Ma, Liang 2025) is even more jarring: the so-called 1.4–2× speedups mostly come from **poorly tuned baseline hyperparameters + limited evaluation**; under fair comparison the real speedup is about 1.1×, and the advantage shrinks as models get larger.
- **The derivation of μP rests on just two assertions**: A1, activations are Θ(1) at initialization; A2, the change in activations after one gradient step is Θ(1) (i.e., feature learning, the opposite of the NTK regime). Tracking orders of magnitude with "physicist math" yields the init `σ = Θ((1/√fan_in)·min(1, √(fan_out/fan_in)))` and, under SGD, `η_l ∝ fan_out/fan_in` (under Adam this becomes ~1/fan_in, i.e., the larger the fan-in, the smaller the LR). **The value lies not only in the conclusion but even more in the method itself: "take the scaling limit → assert invariants → derive hyperparameter constraints"**.
- **The boundaries where μP fails can be checked concretely**: SwiGLU, initialization variants and most optimizer tinkering can in fact still coexist with it; what really breaks it are the **learnable gain in RMSNorm** (the good news is that removing it costs almost no performance), **sign-based optimizers (Lion)**, and **large decoupled weight decay (0.1)** — the last is what Tatsu considers the only "significant" failure case.
- **A cautionary tale of "scaling in the wild"**: in the Marin project, the Chinchilla curve for a set of standard recipes (Cautious AdamC + √batch LR scaling) looked beautiful all the way to ~10²⁰ FLOPs, then above that first deviated and then the whole run blew up; switching to μP-style parameterization + a different optimizer restored smoothness. **A curve that looks good across several orders of magnitude can still suddenly bite back**.

## Related Entities and Concepts

- Entities: [[Stanford University]] · [[Qwen Team]] · [[nanoGPT]] (case-study models such as DeepSeek LLM / MiniCPM / Kimi K2 / MiniMax-01 do not have entity pages yet)
- Concepts: [[Scaling Laws]] · [[Chinchilla Scaling]] · [[Learning Rate Schedule]] · [[Hyperparameter Tuning]] · [[Large Language Model]] · [[FLOPs]] · [[Transformer]]
- [[Maximal Update Parametrization (muP)]]
- [[Mixture of Experts (MoE)]]
- [[Muon]]
- [[WSD Learning Rate]]

## Related sources

- [[CS336 L09 - Scaling Laws Basics]] (this lecture is its second part and should be read together with it: L09 gives the forms, L11 gives the practice and pitfalls)
- [[CS336 L03 - Modern Transformer Architecture Consensus]] (same lecturer; that lecture skipped optimizers for lack of time, and this one fills the gap)
- [[CS336 L01 - Course Overview and Tokenization]] (the positioning of the course's Scaling unit and the `C ≈ 6ND` accounting method)

> For details, see the original: `source_path`.
