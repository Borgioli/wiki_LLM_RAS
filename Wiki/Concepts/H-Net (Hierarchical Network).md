---
type: concept
aliases: [H-Net, HNet, Hierarchical Network, Dynamic Chunking]
domains: [LLM & Deep Learning]
tags: [concept, tokenization, ssm, architecture, hierarchical]
updated: 2026-08-03
sources: 1
---
**H-Net (Hierarchical Network, from [[Albert Gu]]'s group, main contributor Sukjun Hwang)** is a tokenizer-free hierarchical architecture: it consumes raw bytes directly, uses a **boundary predictor** to learn end to end "where to make a cut", compresses the variable-length byte stream into a shorter sequence of chunks that is handed to the main model, and then expands it back to byte resolution for decoding. The main model can itself be another H-Net, so that multi-level abstraction from bytes to subwords to phrases can be built up by nesting.

## Why it matters

It is the realization of [[The Bitter Lesson]] at the level of **tokenization**: no matter how well [[Byte Pair Encoding]] is tuned, it is still essentially manual feature engineering. H-Net's thesis is that "given enough data, chunking learned end to end will be better than hard-coded BPE", and it puts this in a verifiable form: on the scaling curve, the H-Net with single-level chunking starts out worse than the Transformer baseline (it must first learn how to chunk), but with enough data it **crosses over and surpasses it**; the two-level nested version has a better slope (at the cost of more parameters and harder training). This crossover point is itself the argument: BPE is an inductive bias that helps when data is limited and becomes a shackle when data is plentiful.

**What would happen without work like H-Net**: the tokenization layer would remain a module that is **computed from offline statistics, decoupled from the model, and impossible to optimize by backpropagation**. In the original words of CS25 L03, the Transformer is "beholden to the tokens it's given": it cannot change the meaning of a token on its own. In domains without good hand-designed tokenizers (DNA especially, where H-Net's advantage is even more pronounced), this gap is fatal.

More importantly, it incidentally answers a question of architectural philosophy (the most elegant ablation in this lecture): apply H-Net to **BPE tokens** (rather than bytes) and swap only the architecture of the outer encoder/decoder. A pure Transformer outer layer is "clearly worse", adding Mamba layers makes it "clearly better", and all-Mamba is best. Since what the outer layers see is already tokens of high semantic granularity, the advantage of the [[State Space Model (SSM)]] can no longer be attributed to "being suited to low-resolution raw data"; it can only be attributed to the fact that **it has a built-in inductive bias toward compression**. At positions where abstractions need to be formed, compression is a functional advantage rather than a flaw. Albert Gu considers this the strongest piece of evidence so far.

## Variants / lineage

| Level | Approach | Position |
|---|---|---|
| Stage 1 Encoder | Byte-level sequence model (experimentally benefits strongly from using an SSM) | Extracts local features to prepare for the chunking decision |
| Stage 2 Dynamic chunking | The boundary predictor decides chunk boundaries position by position; a chunk takes the boundary embedding or is pooled | Cuts randomly early in training, gradually aligning with semantic boundaries (word boundaries, meaningful subwords) as training proceeds |
| Stage 3 Main Model + Decoder | Models at the chunk level, then expands back to byte resolution | The Main Model can be another H-Net → nested multi-level compression |

## vs.

- **vs. [[Byte Pair Encoding]]**: BPE is a fixed set of merge rules obtained from offline statistics; how it cuts is independent of the model and not learnable. H-Net's way of cutting is **data-driven, dynamic, and end-to-end differentiable**, and converges toward semantic boundaries during training.
- **vs. the patching of [[Vision Transformer (ViT)]]**: both "lift the raw signal to the correct level of abstraction", but ViT's patches are a hard-coded fixed-grid split, whereas H-Net's boundaries are learned.
- **vs. pure [[Mamba]] / pure [[Transformer]]**: H-Net is not a fourth kind of sequence operator but **a way of organizing the outer levels of the architecture**. It turns "which operator goes at which level" into a question that can be tested experimentally, and the answer is to put SSMs at the outer compression positions, while the inner main model can use a Transformer.

## Related

- [[State Space Model (SSM)]] · [[Mamba]] · [[Albert Gu]]
- [[Tokenization]] · [[Byte Pair Encoding]]
- [[KV Cache]] —— a potential application mentioned by Albert Gu: recursively compressing long context so that the inner layers attend to far fewer elements, relieving cache pressure

## Appears in

- [[CS25 L03 - SSM Trade-offs]]
