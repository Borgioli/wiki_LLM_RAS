---
type: concept
aliases:
  - Self-Consistency
domains: [LLM & Deep Learning, Blog]
tags: []
updated: 2026-06-04
sources: 1
---

**Self-Consistency** is an unsupervised [[Test-Time Compute]] technique proposed by Wang et al. (2022, [[Google DeepMind]]/[[Stanford University]]): generate multiple independent [[Chain-of-Thought]] reasoning paths for the same question, then select the most frequently occurring answer by majority voting, improving reasoning accuracy without any ground truth labels.

## Why It Matters

Self-Consistency exploits [[Test-Time Compute]] simply and efficiently: with no need for a larger model or retraining, temperature sampling and voting alone can raise accuracy by 5–20% on tasks such as mathematical reasoning and commonsense reasoning. It reveals the redundant diversity in language model reasoning: the same question has multiple paths leading to the correct answer, while the wrong paths tend to differ from one another ("errors disagree, correct answers converge"). [[Lilian Weng]]'s [[Test-Time Compute]] survey lists it as the baseline approach among parallel sampling strategies.

## Variants/Lineage

- **Weighted voting**: weight answers by perplexity or [[Process Reward Model]] scores rather than giving each an equal vote.
- **Universal Self-Consistency**: extends to open-ended generation tasks, using the LLM itself to judge which conclusion is most consistent across multiple responses.
- **Best-of-N (BoN)**: uses an external reward model (ORM or PRM) to select the best of N samples; it is a supervised variant of self-consistency.
- **Upper bound of parallel [[Test-Time Compute]]**: the performance of Self-Consistency saturates as N increases (the probability of the correct answer itself is the upper bound), which is the theoretical limit of unsupervised parallel search.

## vs.

- **vs. [[Test-Time Compute]] (in general)**: Self-Consistency is the simplest parallel test-time compute method; [[Process Reward Model]]-guided beam search is a more complex sequential version, and together the two cover the two main dimensions of test-time compute.
- **vs. [[Process Reward Model]]**: a PRM scores the intermediate steps of the reasoning process, whereas Self-Consistency votes on the final answer; a PRM can locate the erroneous step, but Self-Consistency cannot.
- **vs. [[Reinforcement Learning from Verifiable Rewards]] (RLVR)**: RLVR turns the majority voting signal into a training signal (rejection sampling or REINFORCE); Self-Consistency is used purely at inference time and does not change the model weights.

## Related

- [[Test-Time Compute]]
- [[Chain-of-Thought]]
- [[Process Reward Model]]
- [[Reinforcement Learning from Verifiable Rewards]]
- [[GRPO]]
- [[OpenAI o1]]
- [[DeepSeek-R1]]
- [[Lilian Weng]]
- [[Google DeepMind]]
- [[Stanford University]]
- [[FLOPs]]

## Appears in

- [[Why We Think (Source Card)]]
