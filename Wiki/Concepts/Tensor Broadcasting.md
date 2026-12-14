---
type: concept
aliases: [Broadcasting, Tensor Broadcasting]
domains: [LLM & Deep Learning]
tags: [concept, deep-learning]
updated: 2026-08-03
sources: 2
---
**Tensor Broadcasting** is the rule by which NumPy/PyTorch automatically align tensors of different shapes in element-wise operations: dimensions are aligned starting from the trailing dimension; they are compatible if they are equal or one of them is 1; missing dimensions are padded with 1 and then replicated (virtual expansion, with no actual memory allocation).

## Why it matters
- It allows operations such as row/column normalization and adding a bias without explicit loops or copies, and is the foundation of efficient tensor code.
- **Common bug**: when summing along an axis for normalization, if `keepdim=True` is omitted, the summed dimension "collapses" and is then broadcast back in the wrong direction, so the result is silently wrong without any error. [[Andrej Karpathy]] specifically demonstrates this trap in the bigram model.

## vs.

- **vs. explicit `expand` / `repeat`**: broadcasting is **virtual expansion** and allocates no actual memory; `repeat` really copies the data. They are functionally equivalent, but GPU memory usage differs by an order of magnitude -- misusing `repeat` on a large batch is a common source of OOM.
- **vs. explicit loops**: broadcasting is not just syntactic sugar; it hands element-wise operations to the underlying vectorized kernels. A hand-written Python loop is several orders of magnitude slower for the same arithmetic, because every iteration has to go through the interpreter.
- **⚠️ The failure mode most worth remembering**: broadcasting **raises no error**. When `keepdim=True` is omitted, the summed dimension collapses and is then broadcast back in the wrong direction -- the shape check passes, the program runs normally, and the result is silently wrong. This kind of bug can only be caught by printing intermediate shapes, and it is one of the most classic pitfalls in hand-written [[Softmax]] implementations.

## Related
- [[Softmax]]
- [[Numerical Stability]]
- [[makemore]]
- [[Multilayer Perceptron]]

## Appears in
- [[Lecture 02 - makemore Bigram Language Model]]
