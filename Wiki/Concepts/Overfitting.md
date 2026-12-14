---
type: concept
aliases: [Overfitting, Regularization]
domains: [LLM & Deep Learning]
tags: [concept, deep-learning]
updated: 2026-08-03
sources: 5
---
**Overfitting** refers to a model memorizing the noise in the training set instead of learning patterns that generalize. It shows up as training loss continuing to fall while validation loss stops falling and starts rising; the gap between the two is the degree of overfitting.

## Why It Matters
- It is the core diagnostic signal for judging whether model capacity, data and regularization are well matched; [[Andrej Karpathy]] demonstrates that when the number of parameters far exceeds the amount of data, an MLP can drive training loss extremely low while generalizing worse.
- Countermeasures: augment the data, reduce model capacity, add regularization (weight decay, [[Dropout]]), early stopping.
- Its counterpart is underfitting (insufficient capacity); the essence of [[Hyperparameter Tuning|hyperparameter tuning]] is finding the balance between the two.

## vs.

- **vs. [[Double Descent]]**: ⚠️ **The classical picture on this page has been partly rewritten.** The traditional account is that "the larger the capacity, the more overfitting", but past the over-parameterized regime the test error **descends a second time**, and modern large models operate on that side. So the statement "far more parameters than data necessarily means worse generalization" holds only near the interpolation threshold and cannot be extrapolated.
- **vs. [[Benchmark Contamination]]**: similar symptom (inflated test scores), opposite cause. Overfitting is the model **memorizing the noise in the training set**; contamination is **the test set itself being in the training set**. The diagnostics also differ: for the former, look for diverging curves on held-out data; for the latter, go back and check the data.
- **vs. [[Reward Hacking]]**: a subtler pair. Overfitting is fitting too closely to the **training distribution**, and it is exposed as soon as the distribution changes; reward hacking is overfitting to a **proxy objective**, and it can still happen even when the training and test distributions are identical: the thing you are measuring is not the thing you want in the first place.

## Related
- [[Hyperparameter Tuning]]
- [[Dropout]]
- [[Multilayer Perceptron]]
- [[makemore]]
- [[Data Mixing]]
- [[Representation Collapse]]
- [[Reversal Curse]]
- [[Reward Hacking]]

## Appears in
- [[Lecture 03 - makemore MLP Language Model]]
- [[QE Data Science - Syllabus]] -- Qualifying exam Data Science syllabus: learning theory topics (bias-variance dilemma, regularization)
- [[QE Neural Networks - Lecture Notes]] -- ECE 559 L6: cross-validation variants and regularization
- [[QE Neural Networks - Week 3]] -- ECE/CS 559 Fall 2026: generalization of over-parameterized networks
