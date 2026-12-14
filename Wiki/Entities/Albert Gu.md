---
type: entity
category: person
aliases: [Albert Gu]
domains: [LLM & Deep Learning]
tags: [entity, person, ssm, mamba, architecture]
updated: 2026-08-03
sources: 1
---
**Albert Gu** -- Assistant Professor in the Machine Learning Department at Carnegie Mellon University ([[Carnegie Mellon University]]), Chief Scientist at Cartesia AI, [[Stanford University]] PhD alumnus, author of [[Mamba]], and the person who moved the whole "SSM vs Transformer" debate off the efficiency dimension.

## Key Facts

- **Author of [[Mamba]]** (released more than two years before the CS25 V6 lecture), and by his own assessment it "can be regarded as the first" model that lets recurrent models truly compete with [[Transformer]] on information-dense tasks such as language -- but he immediately added a caveat: there is still nuance beyond perplexity.
- **He does not think efficiency is the point**: "O(N) vs O(N²) is a red herring". Some tasks inherently require quadratic attention, in which case O(N²) is simply the cost that has to be paid; the real question is "whether every FLOP is being spent where it counts".
- **His analytical tool is the "autoregressive state"**: the [[KV Cache]] of [[Transformer]] is an **exact database** that grows linearly with context, while the fixed-size state of an SSM is a **lossy-compression brain**. He argues that once you understand the difference in nature between these two states, you can derive all the known trade-offs.
- **None of the three ingredients of SSMs was his invention, but Mamba was the first model to systematically combine all three**: state size expansion (scalar → 64-128-dimensional hidden state), selectivity (A and B are functions of the input $x_t$, so whether to remember something can be decided based on semantics), and efficient parallel training (Mamba uses associative scan, while Mamba-2 switches to chunked matmul to align with GPUs).
- **The optimal SSM:attention ratio for hybrids is about 3:1 to 10:1**, and he stresses that this was arrived at **from a perplexity rather than an efficiency standpoint** -- even if you don't care about speed, you should still include more linear layers. Several independent research groups have reached the same conclusion.
- **He gives two heuristics for judging whether a Transformer is suitable**: (1) whether every token deserves to be cached in full; (2) whether "attending to just one token" (the hard attention approximation) is semantically meaningful on that data. Characters and base pairs satisfy neither -- corresponding to the experiments where, on byte-level LM, global attention with 2x the compute still loses to Mamba, and on DNA, Mamba has about 3× the data efficiency.
- **He regards [[Byte Pair Encoding]] as a modeling premise rather than an efficiency device**: the Transformer is "beholden to the tokens it's given" and cannot change the meaning of a token on its own. He cites [[Andrej Karpathy]]'s string of tokenization edge-case problems, but stresses that even if all the engineering problems were patched, there would still be deeper modeling reasons to oppose tokenizers.
- **[[H-Net (Hierarchical Network)]] is his group's latest work**, aiming to be end-to-end tokenizer-free. The most elegant ablation in it: even when the outer layers only see BPE tokens (already a high semantic granularity), swapping the encoder/decoder from Transformer to Mamba still yields a significant improvement -- from which he concludes that **the compression of SSMs is not a defect but an inductive bias**.
- **Position on terminology**: he states explicitly that SSM / [[Linear Attention]] / linear RNN / modern recurrent model are currently "almost interchangeable".

## Related

- [[Mamba]] · [[State Space Model (SSM)]] · [[H-Net (Hierarchical Network)]]
- [[KV Cache]] -- the object he uses to define the autoregressive state of the Transformer
- [[Transformer]] · [[Linear Attention]] · [[Byte Pair Encoding]] · [[Tokenization]]
- [[Carnegie Mellon University]] · [[Stanford University]] · [[Andrej Karpathy]]

## Appears in

- [[CS25 L03 - SSM Trade-offs]]
