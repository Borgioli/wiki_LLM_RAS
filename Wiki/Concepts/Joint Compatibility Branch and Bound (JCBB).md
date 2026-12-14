---
type: concept
aliases:
  - JCBB
  - Joint Compatibility Branch and Bound
  - Joint Compatibility Test
  - Data Association
domains:
  - Surgery Robotics
  - Robotics
tags: [concept, data-association, slam, estimation, tracking]
updated: 2026-08-27
sources: 1
---

**JCBB (Joint Compatibility Branch and Bound)** is a **data association** algorithm: between a set of unlabeled observations and a set of labeled predictions, it finds the set of pairings that is **most self-consistent as a whole**. It originates from the [[SLAM]] research of Neira & Tardós (IEEE T-RA 2001) and was later transferred to keypoint association for surgical instruments.

## Core argument: individual compatibility ≠ global compatibility

- **Individual compatibility test**: for the hypothesis "the $i$-th observation pairs with the $j$-th prediction", compute the **squared Mahalanobis distance** using the innovation $h_{ij}$ and its covariance $C_{ij}=H_{ij}\Sigma_e H_{ij}^{\mathsf T}+\Sigma_v$; the hypothesis is considered credible only if this falls within the confidence interval of the chi-square distribution. Compared with pixel Euclidean distance (the K-Nearest Neighbours family), it describes the degree of alignment in **statistical space**, and its advantage becomes more pronounced as the number of pairings grows.
- **Joint compatibility test**: stack the innovations of $k$ non-trivial hypotheses vertically, stack the Jacobians vertically, and stack the covariances along the diagonal to obtain the joint covariance and the joint Mahalanobis distance; then compute the **negative logarithm of the matching likelihood** $l_{\check K}=2k\log(2\pi)+D^2_{\check K}+\log(\det(C_{\check K}))$. This has been shown to be a better statistic to optimize than the squared Mahalanobis distance, with smaller values indicating a tighter association.
- **Branch and bound**: starting from the empty set, recursively "add one hypothesis → immediately run the joint test". The selection criterion has a clear priority order: **first maximize the number of non-trivial pairings, then, among equal numbers, minimize $l_{\check K}$**; pruning relies on the upper bound of "how many more pairings can still be made at most" (exploiting the fact that one observation cannot be paired with multiple labels).

## Why it matters in surgical settings

Surgical instruments are **bilaterally symmetric**, and their keypoints come in pairs that lie very close to one another. Each pairing may look plausible when viewed in isolation, yet taken together they may form an **incorrect solution that is mirrored as a whole**. **Only a joint test can detect this kind of self-consistent error**. Moreover, it **requires no pre-training**: the predicted positions and Jacobians are all computed analytically from the CAD model + encoders + the current [[Hand-Eye Calibration|hand-eye]] estimate.

The accompanying **visibility check** is a purely geometric, zero-learning accelerator: the four faces of a cylindrical instrument cannot all be visible at once, and in most cases at most two faces are visible (three in a few specific poses). This allows at least half of the candidates to be eliminated, which both improves association accuracy and significantly reduces runtime.

**Its value is not limited to the estimator-based approach**: it resolves the ambiguity of keypoints on the two symmetric faces of the instrument (especially during large wrist joint motions), and is equally useful for establishing inter-frame correspondences in rendering-based / Splatting-based pose estimation.

## Related

- [[Hand-Eye Calibration]]
- [[SLAM]]
- [[Kalman Filter]]
- [[6-DoF Pose Estimation]]
- [[Surgical Tool Detection]]
- [[dVRK (da Vinci Research Kit)]]

## Appears in

