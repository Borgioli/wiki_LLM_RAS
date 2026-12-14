---
type: source
domains: [Surgery Robotics]
source_path: "[[Notes_PhysCoRe - Physics-Corrected Residual World Models for Material-Aware Deformable Dynamics]]"
url: https://arxiv.org/abs/2607.20653
authors: Haocheng Yin, Shuohan Tao, Yongsheng Chen, Lu Gan
venue: CoRL 2026; arXiv 2607.20653v3 (18 pages, including appendix)
date: 2026-07-22
tags: [world-model, deformable-dynamics, mpm, differentiable-simulation, residual-physics, material-inference, georgia-tech]
updated: 2026-11-08
aliases: [PhysCoRe, Physics-Corrected Residual World Model]
---
> In-depth notes: [[Notes_PhysCoRe - Physics-Corrected Residual World Models for Material-Aware Deformable Dynamics]] · PDF: [[PhysCoRe - Physics-Corrected Residual World Models for Material-Aware Deformable Dynamics.pdf]]

## TL;DR

A deformable-dynamics world model from Georgia Tech (LUNAR Lab). The backbone is a differentiable MLS-MPM simulator with two feed-forward networks attached: **MfM** takes a segment of RGB-D observations and, in a single forward pass, infers **per-particle** Young's modulus, Poisson's ratio and confidence, and classifies the whole episode as elastic or plastic; **RfD** adds a bounded (5 cm/s), zero-initialized residual to the grid velocity within each MPM cycle. On 12 real sequences of human-hand manipulation (rope, towel, teddy bear, plasticine), compared with PhysTwin, Chamfer distance drops by 43.7 % (elastic) and 30.5 % (elastoplastic); material identification takes 11.4 s, versus 930 s for PhysTwin.

## Key contributions / claims

- **Feed-forward inference in place of per-case optimization** for [[System Identification|material identification]]. MfM is pretrained only on synthetic data: starting from 14 PhysTwin source episodes, material fields are randomly generated with Perlin noise and re-simulated, yielding 1,120 episodes.
- **The residual is placed inside the simulator** (grid velocity, before G2P), not at the output. The correction then goes through the rest of the MPM cycle; see the "residual physics" approach in [[Sim-to-Real Transfer]].
- Ablation: adding RfD reduces CD by a further 13.1 % / 17.8 %. (Note author) On elastic objects, MfM alone already substantially outperforms PhysTwin, with about 81 % of the gain coming from MfM; on elastoplastic objects the CD gain is split roughly in half, and on the Track metric the method without RfD is even worse than PhysTwin.
- MfM infers only $(\log E,\nu)$ and the elastoplastic flag, not the yield threshold, so the "plastic strength" of plasticine is not actually identified from the motion.
- Planning: 6.2 mm for swinging a rope into an S shape and 5.3 mm for towel folding, both better than PhysTwin and PGND (only the dynamics backend is swapped).
- ⚠️ (Note author) Mathematically, the confidence is equivalent to the reciprocal of the expected material error; the paper gives only qualitative figures and no calibration metric. The abstract says the confidence "guides exploration", but no exploration policy is implemented in the text. Table 1 claims generalization, but the limitations section admits that only objects of the same categories were tested; RfD was very likely trained on those same 12 evaluation episodes (using only the first half); Patel et al. [59], work along the same lines at the same conference, is not used as a baseline.
- Self-reported limitations: tearing, cutting and adhesion are not handled. This is precisely the biggest obstacle to moving from everyday objects to surgery, in addition to the two assumptions of multi-view RGB-D and a ground boundary condition.

## Related

- Concepts: [[World Model]] · [[Deformable Object Dynamics]] · [[Deformable Object Manipulation]] · [[System Identification]] · [[Sim-to-Real Transfer]] · [[Position-Based Dynamics (PBD)]] · [[Uncertainty Quantification]] · [[Graph Neural Networks (GNN)]]

## Related sources

- [[Real-to-Sim Deformable Object Manipulation]]: work along the same lines in the surgical domain (Yip group), using PBD with online gradient optimization of stiffness, plus a residual mapping. PhysCoRe switches to MPM with feed-forward inference.
- [[Notes - Predictive Latent World Models]]: the PLWM learning roadmap; this paper is a sample of its "physics base plus learned residual" branch.
