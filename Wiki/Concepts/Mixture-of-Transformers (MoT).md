---
type: concept
aliases: [Mixture-of-Transformers, MoT, Modality Mixture Transformer]
domains: [LLM & Deep Learning]
tags: [concept, multimodal, architecture, sparsity, omni-model]
updated: 2026-10-16
sources: 5
---
**Mixture-of-Transformers (MoT)** is a modality-aware sparse [[Transformer]] architecture: each modality gets its own set of QKV projection and FFN parameters, tokens are **routed deterministically** according to their modality, but **self-attention is shared across all modalities**. It was proposed by Victoria Lin ([[Thinking Machines]]) and others (Liang et al. 2024).

## Why It Matters

It responds to an unexamined assumption left by Chameleon / Transfusion: **all modalities share the same set of transformer parameters**. Yet text is a symbolic abstraction and images are perceptual signals, and the two differ enormously in information density and nature — in a dense architecture they **compete for the same parameter capacity**.

**Counterfactual**: without modality separation, non-text generation capability gets squeezed by text capability. On the 163M→7B scaling ladder, MoT matches the dense baseline in text performance (no loss), while its generation quality for non-text modalities is substantially better than both the dense model and a 4-expert MoE baseline with the same total parameter count — lower training loss, better image sampling quality metrics, and more accurate fine-grained instruction following. The second counterfactual is on the engineering side: without parameter separation there is no **asynchronous training** — if you want to add image/speech generation to an existing text-only LLM, you have to retrain at the risk of damaging its text capability; with MoT you can freeze the text parameters and only add and train the new modality parameters.

## An Important Boundary: Separation Only Helps Generation

One easily confused point was called out in the Q&A: modality separation helps **generation**, not **understanding**. The output of image understanding is ultimately text, so image tokens actually do better going through the text parameter path. MoT's separation is therefore a generation-side matter — which also explains BAGEL's approach: image generation uses separate parameters, while image understanding and text understanding share the same set of base model parameters.

## Extensions in Real Systems

- **BAGEL** (Deng et al. 2025): its architecture is highly similar to MoT, and it demonstrates "think before drawing" — producing a thinking trace first and then the image, the image counterpart of [[Chain-of-Thought]].
- **pi0.7** (Ai et al. 2026): a natural extension on the embodied side, treating **action as a modality** and using dedicated parameters to predict the action vector (see [[π₀ (pi-0)]] · [[Vision-Language-Action Model (VLA)]]).

## vs.

- **vs. [[Mixture of Experts (MoE)]]**: this is the pair that most needs to be kept apart. MoE uses a **learned router** to select experts at the FFN layer, and the expert partition has no semantic correspondence; MoT uses **modality, a known label, for deterministic routing**, and it separates not only the FFN but also the QKV projections. In experiments, a 4-expert MoE with a comparable total parameter count clearly loses to MoT — learned sparsity is not as useful as the prior of "split by modality".
- **vs. Transfusion**: Transfusion's separation is at the level of the **objective function and attention mask** (causal attention + cross-entropy for text, bidirectional attention + diffusion for images), with parameters still fully shared; MoT's separation is at the **parameter** level. The two are orthogonal and can be stacked.
- **vs. dense omni model**: MoT has about twice the total parameters of the dense model (the speaker explicitly said "it has double the parameters"; this lecture did not give figures in terms of active parameters), so the comparison with dense carries a built-in advantage, and the comparison with a MoE of the same total parameter count is the clean one.

## Related

- [[Mixture of Experts (MoE)]] · [[Transformer]]
- [[VQ-VAE]] — Chameleon's discrete route; its "everything shared" assumption is exactly what MoT sets out to fix
- [[Chain-of-Thought]] · [[π₀ (pi-0)]] · [[Vision-Language-Action Model (VLA)]]
- [[Thinking Machines]] · [[Scaling Laws]]
- [[Vision-Language Model (VLM)]]

## Appears in

- [[CS25 L09 - Natively Multimodal Intelligence]]
- [[VPP2]] — a 0.9B action expert is attached alongside a 14B video DiT via MoT, one of the three mechanisms for "adding actions without breaking video generalization"
- [[AW-0 - Agentic World Action Models|AW-0]] (Berkeley + NVIDIA 2026-10: joint denoising with a three-expert MoT for code / video / action; RoboTwin clean 80.8 %, real robot 71.1 vs 46.0)
