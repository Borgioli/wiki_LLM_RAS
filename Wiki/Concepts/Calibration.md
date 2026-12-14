---
type: concept
aliases:
  - Calibration
  - Confidence Calibration
domains:
  - LLM & Deep Learning
  - Interview Prep
tags: []
updated: 2026-08-03
sources: 8
---

> ⚠️ **Disambiguation**: This page is about **confidence calibration in the machine learning sense**. When people say "calibration" in the [[Surgery Robotics]] context, they mean **geometric/kinematic calibration**; see [[Hand-Eye Calibration]] and [[Remote Center of Motion (RCM)]]. The two share the same name in Chinese but are technically unrelated. (2026-08-27: the "calibration" link in the [[Surgery Robotics]] hub that originally pointed to this page has been repointed to [[Hand-Eye Calibration]].)

**Calibration (confidence calibration)** measures whether a model's predicted confidence agrees with its actual accuracy: for a well-calibrated classifier, among the samples where it says "70% confident", about 70% are actually correct. Formally, reliability diagrams and **ECE (Expected Calibration Error) / ACE (Adaptive Calibration Error)** are commonly used to quantify the gap between predicted confidence and empirical accuracy.

## Why It Matters

Calibration is a prerequisite for treating model outputs as trustworthy probabilities (rather than looking only at the top-1 label), and it matters for risk-sensitive decision-making, selective prediction, and [[RLHF]] reward modeling. Modern deep networks are often **overconfident** and need post-hoc calibration such as temperature scaling. It is a designated question type in [[ML Coding Interview Prep]] and [[OpenAI Research Interview Organized Prep]]: "Calibration / ACE, 5 sub-questions" -- implement ECE/ACE binning computation, plot a reliability diagram, apply temperature scaling, and derive confidence from [[Logprob]].


## Prerequisites

- [[Logprob]] → (this concept)

There is only one prerequisite: the object that calibration evaluates is the probability number the model emits, so you must first know where it comes from and what it represents after softmax. **The core claim is a sentence that is easy to skip over** -- modern deep networks are systematically **overconfident**, so high accuracy and poor calibration can coexist; the two are independent quantities.

## Key Variants / Lineage

- **ECE (Expected Calibration Error)**: bin by confidence into equal-width bins, then take the weighted average of |accuracy − mean confidence| over the bins.
- **ACE (Adaptive Calibration Error)**: adaptive binning (equal number of samples per bin), which mitigates ECE's sensitivity to empty bins and the choice of binning scheme.
- **Temperature scaling**: divide by a temperature T before softmax; a single-parameter post-hoc step that improves calibration with almost no loss in accuracy (connects to [[Logprob]]).

## vs.

- **vs. accuracy**: accuracy only looks at whether predictions are right or wrong; calibration looks at whether the confidence is honest -- a model with high accuracy can still be severely overconfident.
- **vs. [[Logprob]]**: logprob gives the raw probability/confidence; calibration evaluates and corrects whether those confidences are trustworthy.
- **vs. [[Hand-Eye Calibration]] (geometric calibration)**: same name, different things. The former asks "is this probability number honest", the latter asks "how are the camera frame and the robot frame aligned".

## Related

- [[Logprob]]
- [[Numerical Stability]]
- [[Large Language Model]]
- [[RLHF]]
- [[Double Descent]]
- [[PyTorch]]
- [[NumPy]]
- [[Hallucination]]
- [[Reward Hacking]]
- [[Position-Based Visual Servoing (PBVS)]]
- [[Uncertainty Quantification]]
- [[Forward Kinematics]]
- [[Hand-Eye Calibration]] — same name, different thing; be sure to distinguish them

## Appears in

- [[ML Coding Interview Prep]]
- [[OpenAI Research Interview Organized Prep]]
- [[Overthink Ep032 - Astrology]]
- [[Overthink Ep120 - Disagreement]]
- [[Overthink Ep147 - Confidence]]

## Next

- [[Uncertainty Quantification]] -- the higher-level need: calibration makes confidence trustworthy, while UQ must also specify what decision that number triggers. Without the second half, variance is just a log nobody reads.
- [[Hallucination]] -- the most glaring form of calibration failure: **a confident hallucination is the very definition of broken calibration**.
- [[RLHF]] -- reward modeling likewise depends on honest confidence; an overconfident reward model turns directly into an entry point for reward hacking.
