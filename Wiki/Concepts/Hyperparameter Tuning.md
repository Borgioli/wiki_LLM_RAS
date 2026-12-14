---
type: concept
aliases: [Hyperparameter Optimization, Parameter Tuning]
domains: [LLM & Deep Learning]
tags: [concept, deep-learning]
updated: 2026-08-03
sources: 3
---
**Hyperparameter Tuning** refers to searching over the quantities that are not learned by gradient descent but must be set by a human or an algorithm (learning rate, batch size, model capacity, regularization strength, etc.) in order to achieve the best generalization on the validation set.

## Why It Matters
- Hyperparameters (especially the learning rate) have an enormous effect on the results; [[Andrej Karpathy]] demonstrates using a "learning rate sweep" to find the order of magnitude, then selecting parameters with the validation set rather than the test set.
- Tuning capacity and regularization requires balancing [[Overfitting|overfitting]] against underfitting: in the three-way train/dev/test split, dev is used for tuning and test is used only once.
- Spectrum of methods: manual/grid/random search → Bayesian optimization; the larger the scale, the more one relies on empirical recipes rather than exhaustive search.

## vs.

- **vs. training (gradient descent)**: the dividing line is **whether the gradient can reach it**: weights are learned by gradients, while hyperparameters cannot be and can only be searched in an outer loop. This boundary is not fixed: differentiable architecture search and meta-learning of the learning rate are both attempts to bring hyperparameters within reach of gradients.
- **vs. [[Learning Rate Schedule]]**: the schedule is **one of the objects being tuned** (peak LR, number of warmup steps, and final value are all hyperparameters), not a substitute.
- **⚠️ vs. the test set**: **this discipline matters more than the methods themselves**: the dev set is used for tuning, and test is used only once. Repeatedly using test to select hyperparameters amounts to turning it into another training set, and the generalization it measures is fake. This is the same class of failure as [[Benchmark Contamination]], except that it happens in your own experiments.
- **vs. empirical recipes at large scale**: the larger the scale, the more one relies on published recipes rather than exhaustive search, because a single training run costs hundreds of thousands of dollars. But the lesson of [[Critical Batch Size]] is a reminder: a recipe was tuned at someone else's data scale, so **batch size and learning rate must be redesigned**.

## Related
- [[Overfitting]]
- [[Learning Rate Schedule]]
- [[Multilayer Perceptron]]
- [[makemore]]
- [[Critical Batch Size]]
- [[Maximal Update Parametrization (muP)]]
- [[Muon]]
- [[WSD Learning Rate]]

## Appears in
- [[Lecture 03 - makemore MLP Language Model]]
