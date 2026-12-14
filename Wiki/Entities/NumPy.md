---
type: entity
category: system
aliases:
  - NumPy
  - numpy
  - np
domains:
  - Interview Prep
  - LLM & Deep Learning
tags: []
updated: 2026-06-08
sources: 3
---

**NumPy** is the foundational library for scientific computing in Python, providing multidimensional arrays (ndarray), vectorized operations, and broadcasting. It is the conceptual predecessor of the tensor semantics in deep learning frameworks such as [[PyTorch]], and the de facto standard tool for data preprocessing and numerical algorithms.

## Key facts

- **Vectorization + broadcasting**: replacing Python loops with array operations is key to performance and concise code; shape reasoning (broadcasting rules, dimension alignment) is a hard skill in ML coding interviews.
- **Role in interviews**: in [[OpenAI Research Interview Organized Prep]] and [[ML Coding Interview Prep]], "NumPy vectorization + shape reasoning" is one of the five major competency areas; typical problems include hand-written matrix multiplication, 1NN nearest neighbor, [[Calibration]]/ACE binning, and Hillis-Steele scan.
- **Relationship to [[PyTorch]]**: the APIs are highly similar (`ndarray` ↔ `Tensor`), but NumPy has no [[Autograd]] and no GPU support; interviews often test the differences between the two and conversion between them (`.numpy()` / `from_numpy`).
- **Numerical stability**: log-sum-exp, softmax, entropy, and the like are often implemented first in NumPy to test [[Numerical Stability]].

## Related

- [[PyTorch]]
- [[Autograd]]
- [[Numerical Stability]]
- [[Calibration]]
- [[Large Language Model]]
- [[OpenAI]]

## Appears in

- [[OpenAI Research Interview Organized Prep]]
- [[ML Coding Interview Prep]]
