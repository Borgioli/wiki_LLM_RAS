---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Notes_A Fix for Softmax and Cross-Entropy]]"
authors: Jonathan T. Barron, Dan Gnanapragasam, Michael Tschannen (Google DeepMind)
venue: preprint 2610.31642v1 (cs.LG, ICLR-style single column, 10 pages, 20 refs; no repository, JAX code in the main text on p.3 / p.4)
date: 2026-10-22
tags: [softmax, cross-entropy, numerical-stability, floating-point, mixed-precision, bf16, adam, grokking, slingshot, knowledge-distillation, kl-regularization]
updated: 2026-10-25
aliases: [A Fix for Softmax and Cross-Entropy, Softmax Collapse, Softmax Cancellation, Softmax Collapse Fix]
---

## TL;DR

A **pure numerical analysis** paper: it leaves the model and optimizer unchanged and only changes how the formulas for [[Softmax]] / log-softmax / [[Cross-Entropy Loss|cross-entropy]] are written. Max-shift only prevents overflow and does not preserve precision; two bugs remain after it. **Softmax Collapse**: when the target-class margin $m$ is large, the denominator $1+e^{-m}$ is rounded to 1.0 ⟹ the target gradient $q_t-1$ is exactly 0 while the non-target gradients remain positive, so **the gradients no longer sum to 0**; the cliff is at $c_d=p\ln2$: bf16 ≈ 5.5 ($q_t\approx0.996$), fp32 ≈ 16.6, fp64 ≈ 36.7. **Softmax Cancellation**: in soft-target distillation / KL regularization with student ≈ teacher, computing the two softmaxes separately and then subtracting loses the difference, giving **nonzero gradients even when the two are exactly equal**. The fix: move the target/maximum term out of the LSE and compose with softplus (sum-to-zero is guaranteed by the structure of the computation graph); compute $q-p$ directly from $z^S-z^T$ in log space using `expm1`/`log1p`.

## Key contributions / claims

- ⭐ **The Slingshot spikes in grokking are explained as a floating-point rounding bug**: Collapse cuts off the gradient → Adam's $\hat v$ decays → when the gradient returns, the small denominator amplifies it into a spike. After the fix the spikes disappear; fp32 fixed CE matches fp64. Reconciling the literature: with LayerNorm and no weight decay, the spikes act as an accidental learning-rate decay (hence they appear "beneficial"); with weight decay they only do harm ($a+b \bmod 31$: 94 ± 5% vs 100 ± 0%).
- ⭐ **Under AdamW + weight decay, the margin equilibrates at $m^\star\approx\log(1/\epsilon)$**: the value of 18.4 for the default $\epsilon=10^{-8}$ is **just above the fp32 cliff of 16.6**; with $\epsilon\ge10^{-7}$ it stabilizes before the cliff. Table 1: the margin of fixed CE is independent of precision (17.9 / 27.4 / 36.8), while standard CE gets stuck at the respective cliff (bf16 5–6).
- **"Fixing the symptom ≠ fixing the signal"**: Zero-sum gradient projection restores the zero sum but not the target gradient, and test accuracy drops below 50% when $\epsilon\le10^{-12}$; the linear growth of StableMax makes the margin blow up to $10^3$–$10^4$, and its accuracy is always lower than that of fixed CE.
- **Distillation drift**: with the student initialized from the teacher (true gradient is 0), rounding residuals of ~$10^{-3}$ under bf16 are normalized by Adam into step sizes of ~$\eta$, so the student drifts away from the teacher and accuracy drops; the fixed version keeps KL at 0 in all precisions. The same starting point also occurs in KL-to-reference in RL fine-tuning and in EMA self-distillation (inference by the note's author).
- ⚠️ **Limits of the evidence**: the authors themselves concede that extreme margins and near-zero teacher-student gaps are **uncommon** in standard large-scale training; all experiments are small modular arithmetic and toy distillation; the claim of "no noticeable slowdown" comes with **no wall-clock / FLOP measurements**, and the overhead of fused kernels for large vocabularies remains to be verified; the paper does not discuss the relationship with label smoothing or the promotion behavior of PyTorch autocast (added in the note, to be verified).

## Involves

- Entities: [[Google DeepMind]]
- Concepts: [[Softmax]] · [[Cross-Entropy Loss]] · [[Numerical Stability]] · [[Mixed Precision Training]] · [[Teacher-Student Distillation]] · [[Model Distillation]]

## Related sources

- [[Revisiting Distribution Matching for State-to-Vision Policy Distillation]] — another paper from the same week on "how to write the distillation loss": that one compares closed-form divergences between Gaussian policies (optimization dynamics), while this one deals with floating-point cancellation in discrete softmax distillation; both come down to "whether the gradient can be trusted when teacher and student are close"
- [[Transformer Math 101 (Source Card)]] — the resource-accounting side of mixed precision; this paper adds computable thresholds for the effect of precision choice on gradients in the loss stage

> For details, see the original: `Robotics/Notes/Notes_A Fix for Softmax and Cross-Entropy.md`. This card only provides synthesis and cross-references and does not reproduce the full text.
