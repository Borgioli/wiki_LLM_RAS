---
type: concept
aliases: [muP, μP, Maximal Update Parametrization, Maximum Update Parameterization]
domains: [LLM & Deep Learning]
tags: [concept, scaling-laws, hyperparameters, initialization, optimizer]
updated: 2026-08-03
sources: 2
---
**μP (maximum update parametrization)** is a reparameterization of **initialization standard deviations** and **per-layer learning rates** with a single goal: **keep the optimal learning rate unchanged as the model is scaled up or down**. The knobs it is allowed to turn are per-layer initialization, per-parameter LR, and sometimes the scaling of residual connections.

## Why It Matters

The central tension in practical scaling is that **optimizer behavior is itself scale-sensitive**: an init / LR tuned on a small model cannot be carried straight over to a large one. And with a budget like 10000 B200s for a month (~1e25 FLOPs), you get **only one** chance to decide on the hyperparameters; sweeping LR on the large model is physically impossible.

**What happens without it**: only one other route remains, which is to accept that hyperparameters will drift but fit a [[Scaling Laws]] for the hyperparameters so that the drift is predictable (the DeepSeek route). The credibility ceiling of this route is hard-limited by the resolution and placement of the grid. Tatsu's assessment is that DeepSeek's batch fit looks like a straight line, but **the LR fit "looks very suspicious"**. Worse still is the cautionary tale from the Marin project: a set of Chinchilla curves with a standard recipe looked beautiful all the way up to ~10²⁰ FLOPs, then first deviated further up, and then the entire run blew up. Smoothness was restored only after switching to a μP-style parameterization and a different optimizer. **Curves that look good across multiple orders of magnitude can still suddenly turn around and bite you**.

## The Two Assertions and the Derivation

All of the math rests on just two assertions (let the width of layer l be n_l): **A1** activations are Θ(1) at initialization (their scale is independent of network size and neither explodes nor collapses with width); **A2** the *change* in activations after one gradient step is Θ(1), i.e. **feature learning**, which is the explicit opposite of the NTK regime (under NTK the change goes to zero with width, meaning the network no longer learns features in the large-model limit). Using "physicist math" (tracking only orders of magnitude and assuming no cancellations) to derive on a deep linear network:

```
init σ  = Θ( (1/√fan_in) · min(1, √(fan_out/fan_in)) )   # SP is 1/√fan_in
η_l     = Θ( fan_out / fan_in )                          # SGD; SP is a size-independent constant
η_l     ~ 1/fan_in                                       # Form under Adam: the larger the fan-in, the smaller the LR
```

`min(1, ·)` equals 1 when fan_out ≥ fan_in, in which case μP initialization **reduces to standard initialization**; only layers with fan_out < fan_in actually differ. Tatsu stresses that the value lies not only in the conclusion, but even more in the method itself: "take the scaling limit → assert invariants → derive hyperparameter constraints".

**Where it breaks down**: most modern components (SwiGLU, initialization variants, most optimizers) have been empirically shown to still coexist with μP; only three things truly break it: **the learnable gain of [[RMSNorm]]** (the good news is that removing it costs almost no performance), **sign-based optimizers such as Lion** (similar in spirit to [[Muon]], so there may be the same kind of conflict), and **large decoupled weight decay (0.1)**, the last of which Tatsu considers the only "significant" failure case.

## vs.

- **vs. fitting hyperparameter scaling laws (DeepSeek route)**: μP makes hyperparameters **invariant**, while the latter accepts that they **change but predictably**. The two routes are mutually exclusive solutions to the same problem, and Tatsu states plainly that there is currently **no silver bullet**; μP is just one tool in the toolbox.
- **vs. [[WSD Learning Rate]]**: WSD changes the **temporal shape** of the LR (bringing Chinchilla reproduction from O(n²) back down to ~O(n)), whereas μP changes the **scale dependence** of the LR. MiniCPM used both; they are complements rather than substitutes.
- **vs. standard parameterization (SP)**: they differ only in two items, the initialization std and the per-layer LR, but Cerebras-GPT showed empirically that scaling law fits are **generally more stable** under μP. Note that the scope of the guarantee is limited: the headline results reproduced in stress tests are restricted to the controlled condition of "**scaling width only**"; and even with the LR pinned down, **the optimal batch size still varies with data volume and model size** ([[Critical Batch Size]]).

## Related

- [[Scaling Laws]] · [[Chinchilla Scaling]]: μP serves exactly this promise of "experiment at small scale, deploy once at large scale"
- [[Hyperparameter Tuning]] · [[Learning Rate Schedule]] · [[WSD Learning Rate]] · [[Muon]]

## Appears in

- [[CS336 L09 - Scaling Laws Basics]]
- [[CS336 L11 - Scaling in Practice and Hyperparameter Laws]]
