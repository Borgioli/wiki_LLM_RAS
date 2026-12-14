---
type: entity
category: person
aliases: [Yann LeCun, LeCun]
domains: [LLM & Deep Learning, Robotics]
tags: [entity, person, jepa, world-model, self-supervised-learning]
updated: 2026-11-02
sources: 9
---
**Yann LeCun** is the originator of the [[JEPA (Joint Embedding Predictive Architecture)|JEPA]] line of work and of the **Autonomous Machine Intelligence (AMI)** blueprint. In this vault's world-model/self-supervision thread, his role is that of **the person who defines the problem**: he argues that prediction should happen in an **abstract representation space** rather than in input pixel space.

## Key Facts

- **Systematically proposed JEPA in 2022** as a unified architecture for self-supervised learning and world models. Its defining feature: it predicts in an abstract representation space instead of reconstructing the input, thereby actively discarding unpredictable low-level details.
- **The 2022-06 position paper "A Path Towards Autonomous Machine Intelligence"** (OpenReview) gives the AMI module diagram: perception, world model, cost, actor, configurator, short-term memory. The strongest claim in it is that **a world model should not primarily generate pixels, but should learn predictable abstractions of the state of the world**.
- **H-JEPA (Hierarchical JEPA)**: the lower level predicts short time scales and local information, the higher level predicts slow variables, object relations, task semantics, and long-term consequences, and it supports hierarchical Mode-2 deliberative planning. The verdict of the JEPA survey is blunt: **to date it has remained essentially at the conceptual stage**, appearing only in restricted form in isolated works such as Hierarchical-JEPA-5G. This is the biggest uncashed check of this line of work.
- **Placed JEPA within the Energy-Based Model framework**: JEPA implicitly defines an energy $E(x,y)$ and assigns low energy to semantically compatible $(x,y)$; the fundamental difficulty in training is how to prevent the energy surface from collapsing into the trivial solution of "low energy everywhere" (i.e. [[Representation Collapse]]) without using contrastive negative samples. This perspective runs through all of the subsequent regularization and theoretical work.
- **In the original JEPA formulation the predictor accepts a latent variable $z$**, used to express the nondeterminism of "the same context corresponding to multiple possible targets". This design was later picked up again in variational variants such as Var-JEPA.
- **Collaborated with Randall Balestriero on [[LeJEPA]] in 2025-11**: proved that the isotropic Gaussian is the optimal embedding distribution, and used SIGReg to move collapse prevention from empirical recipes to a provable framework. This is the step, with his own participation, that pulled JEPA from recipe toward theory.
- **His position in the "what is a world model" debate**: Ha & Schmidhuber lean toward "building implicit representations in order to **understand** the world", while **LeCun insists that "predicting future states" must be covered as well**. This dichotomy is the main axis of the definitional dispute in world-model surveys, and it has not converged to this day.

## Related

- [[JEPA (Joint Embedding Predictive Architecture)]] · [[LeJEPA]] · [[V-JEPA 2]] · [[Meta AI]]
- [[World Model]] · [[Representation Collapse]] · [[Self-Supervised Learning]] · [[Representation Learning]]
- [[Contrastive Learning]] · [[Latent Dynamics]] · [[Dreamer]]

## Appears in

- [[Survey of JEPA Papers]]
- [[Survey 03 - World Models]]
- [[Deep Dive into Yann LeCun's JEPA (Source Card)]] —— a blog-perspective walkthrough of his criticism of LLMs, the AMI module framework, the EBM formulation, and H-JEPA
- [[H-JEPA (Hierarchical JEPA)]] —— co-corresponding author (co-advised with Randall Balestriero). This paper turns the **H-JEPA** concept (hierarchical JEPA) from his 2022 position paper into a trainable, plannable implementation, and in the appendix gives an impossibility result for this line of work (see [[Representation Collapse]]).
- [[HWM (Hierarchical Planning with Latent World Models)]] —— joint last author (with Nicolas Ballas). This paper is the first delivery on **real hardware** of the "hierarchical" branch of his AMI blueprint (zero-shot non-greedy manipulation), and is also the direct predecessor of [[H-JEPA (Hierarchical JEPA)]].
- [[PLDM (Planning with a Latent Dynamics Model)]] —— this paper applies the JEPA he advocates to **control** and runs a systematic comparison (rather than yet another representation learning benchmark). It is also the starting point of this thread in the vault (PLDM → [[LeWorldModel (LeWM)|LeWM]] → [[HWM (Hierarchical Planning with Latent World Models)|HWM]] → [[H-JEPA (Hierarchical JEPA)|H-JEPA]]); he is an author on all four papers.
- [[Proving and Improving the PRH with JEPAs]] —— in collaboration with [[Randall Balestriero]] (affiliations include AMI Labs). It recasts the [[Platonic Representation Hypothesis]] as a theorem about JEPAs, and reads the next-token objective of LLMs as a bad-view JEPA: on the same corpus, next-token needs 42 times more samples to reach the same alignment. (Card author's reading: this can be seen as a testable version of his position that "LLMs are not the path to world models"; the paper itself does not state it that way.)
