---
type: entity
category: person
aliases: [Sutton, Rich Sutton, Richard Sutton, Richard S. Sutton]
domains: [LLM & Deep Learning, Robotics]
tags: [person, reinforcement-learning, research-methodology, scaling]
updated: 2026-08-03
sources: 4
---
**Richard S. Sutton** is one of the founders of the field of reinforcement learning. In this vault he appears repeatedly in three roles: author of the RL textbook (the foundation of the learning chain), source of the criterion for policy gradient correctness (used to audit GRPO), and author of two methodological essays, *The Bitter Lesson* and *The Era of Experience*.

## Key Facts

- **Co-authored *Reinforcement Learning: An Introduction* (2nd ed., 2018) with Andrew G. Barto**. The vault's RL learning roadmap hangs directly on this book: the reading queue lists the first 9 chapters (~6 weeks) as ★★★ required reading and judges it to be "the language foundation of world models / VLA", with the learning chain MDP → DP → MC → TD → Sarsa/Q-Learning → n-step → Planning → Approximation.
- **The four elements in Chapter 1 are used as a yardstick**: policy / reward / value / model. The vault uses them to judge, paper by paper, whether a surgical paper "is RL or not", and arrives at the conclusion that **"a world model is just $p(s',r\mid s,a)$ in RL, except that surgical papers usually drop the reward term"**.
- **Two distinctions from the book that are cited repeatedly**: **"reward defines the task, value solves the task"** (immediately observable vs. to be estimated over the long term); and, in the four-dimensional comparison of RL / supervised / unsupervised learning, **only RL requires exploration**.
- **The canonical statement of REINFORCE-with-baseline is attributed to him**: only a **state-dependent** baseline may be subtracted. CS336 L16 uses exactly this criterion to determine that **[[GRPO]] is not a strictly unbiased policy gradient** -- it also divides by the standard deviation; once Dr. GRPO removes the std normalization and the per-token length normalization, what results is exactly REINFORCE with leave-one-out.
- ***The Bitter Lesson***: throughout the history of AI, methods relying on hand-designed domain knowledge have repeatedly been beaten by "general methods that can absorb more compute and data". In ML circles this essay is widely misread as *scale is all that matters*, whereas the correct reading is **algorithms that scale are what matter** -- see [[The Bitter Lesson]] for details.
- ***The Era of Experience*** (co-authored with David Silver, DeepMind): argues that the value of human data is approaching its ceiling, and that the frontier is having agents learn from **experience / synthetic environments** -- a continuation of the same line of thought as the previous item.

## Related

- [[The Bitter Lesson]] -- his most cited and also most misread essay
- [[Reinforcement Learning]] · [[Markov Decision Process (MDP)]] · [[Temporal-Difference Learning]] · [[Value Function]] · [[Exploration vs Exploitation]] · [[Dynamic Programming]]
- [[Policy Gradient]] · [[GRPO]] -- downstream applications of the REINFORCE criterion
- [[World Model]] · [[Dreamer]] · [[Scaling Laws]]

## Appears in

- [[Sutton & Barto Ch1 - Intro to Reinforcement Learning]] -- the four elements, reward vs value, the four-dimensional comparison table
- [[CS336 L16 - RLVR and GRPO]] -- the Sutton-Barto baseline criterion used to disprove the unbiasedness of GRPO
- [[Reading List - Reading Progress Queue]] -- the first 9 chapters as the only item currently being read

(The debate over the correct and incorrect readings of *The Bitter Lesson* is recorded in [[CS336 L01 - Course Overview and Tokenization]]; that card does not name the author.)
