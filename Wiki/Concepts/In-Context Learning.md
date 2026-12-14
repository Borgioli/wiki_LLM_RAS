---
type: concept
aliases: [In-Context Learning, ICL, Contextual Learning]
domains: [LLM & Deep Learning, Robotics]
tags: [concept, generalization, in-context-learning, memory, cognitive-science]
updated: 2026-11-02
sources: 2
---

**In-Context Learning (ICL)** means putting new facts, examples, or entire documents directly into the context window so that the model can use this information at inference time **without updating any parameters**. Together with parametric learning (optimizing knowledge into the weights), it forms one of two entirely different channels through which a language model acquires information.

## Why It Matters

Andrew Lampinen's controlled experiments turned the vague sense that "these two modes are not quite the same" into a quantitative conclusion: with **the same batch of new information** (identical information content and test tasks, only the storage method differs), reversal performance after fine-tuning into the parameters was **below chance**, while stuffing everything into the context reached **99%**. ICL also won on syllogistic generalization.

**This is not the fault of fine-tuning**: a 20-million-parameter model pretrained from scratch, with 20,000 relations and 1% of reversals reserved as a holdout -- excellent memory of trained relations, perfect in-context reversal, and **0% generalization from parameters to the held-out reversals**. The codebook experiment reproduced the same pattern. So this is a **structural property** of parametric learning (see [[Reversal Curse]]).

**Counterfactual**: if there were only parametric learning, the whole class of information latently implied in the training text -- reversal, multi-hop / syllogism, cross-lingual, objective substitution -- would be largely inaccessible. The model could only fall back on the **word co-occurrence shortcut** ("All birds have wings" + "Eagles are birds" need not go through a syllogism; it is enough that eagles/wings repeatedly co-occur in the corpus). This works in expectation, but it fails systematically on counterexamples such as "penguins fly", the same type of error that young children make -- and this is one source of hallucination.

Conversely, one should also remember Lampinen's emphasis: **parametric learning is not the side being disparaged; it is precisely what taught the model how to do ICL**. Nonsense-word ablation shows that the model handles context about real entities far better than context about meaningless words, indicating that the ICL ability itself is also accumulated through pretraining.

## Variants / Lineage

There are three paths for closing the gap of "parametric generalization ≪ in-context generalization", each with a clear cost:

| Path | Approach | Cost | Fatal weakness |
|---|---|---|---|
| **Training-time augmentation** | Use the dataset as context to generate inference traces, make them explicit, and add them back to the training set | Expensive training, cheap testing | **The question distribution must be known in advance** |
| **Test-time episodic retrieval** | Retrieve documents already fine-tuned into the parameters back into the context | Free training, expensive testing | No general retrieval scheme (the experiments used oracle memory) |
| **RL-driven implicit retrieval** | Use RL to teach the model to actively recall within [[Chain-of-Thought]] | Hardest for the model | Still fails on reversal -- to reverse, one must first recall the forward version, and that retrieval direction is exactly the one that is blocked |

Interestingly, training-time augmentation **surpasses ICL on syllogisms** -- augmentation can span multiple documents and sample inference paths many times, whereas ICL gets only one chance at inference time.

**The robotics side: in-context imitation learning (ICIL)**. A single demonstration is used as the prompt, and the policy carries out what the demonstration does without updating parameters (see [[Imitation Learning]]). [[Instant-Fold - In-Context Imitation Learning for Deformable Object Manipulation|Instant-Fold]] provides a small-scale signal of "diversity → ability to read context": with 4 → 8 → 16 training folding methods, the success rate on held-out folding methods was 38.7 → 58.3 → 63.7. However, 16 hand-designed modes are still very far from ICL in the LLM sense. Note the distinction from [[In-Context Policy Adaptation]]: the context of the latter is the execution history of the current episode, used to adapt to the embodiment, not to specify the task.

## vs.

- **vs. [[Supervised Fine-Tuning]]**: this is the central opposition of this page. Parametric learning **integrates more documents** but is bound more tightly to the **explicit format** of those documents → less flexible; ICL has fewer documents but presents them in richer detail → can use latent information more flexibly. The point is not "which is stronger" but that they fail in different ways.
- **vs. [[Retrieval-Augmented Generation (RAG)]]**: this lecture gives RAG a mechanistic explanation -- RAG works **not because the model has "forgotten"** (the documents are already in the parameters), but because information in the context can be accessed and combined more flexibly. The oracle retrieval experiment showed that this principle is feasible.
- **vs. the analogy with biological memory**: neocortex ≈ parameters (slow learning, statistical integration across experiences), hippocampus ≈ context / episodic memory (fast one-shot encoding, retaining original details); offline replay ≈ training-time augmentation, online replay ≈ test-time retrieval. Where the analogy breaks is equally clear: the hippocampus does not perform [[Transformer]] attention, and human memory is **generatively reconstructive** -- a non-trivial proportion of "episodic memories" never actually happened.

## Related

- [[Reversal Curse]] -- the cleanest empirical vehicle for this opposition
- [[Supervised Fine-Tuning]] · [[Retrieval-Augmented Generation (RAG)]]
- [[Chain-of-Thought]] · [[Test-Time Compute]] -- the mechanisms that path three relies on
- [[Synthetic Data]] -- the point of controversy over training-time augmentation ("it is not creating information, it is turning the latent into the explicit")
- [[Scaling Laws]] -- Lampinen argues that this set of trade-offs should be incorporated into a more comprehensive framework covering train-time vs test-time compute
- [[Large Language Model]] · [[Transformer]] · [[Reinforcement Learning]]
- [[Eureka]]
- [[VIMA]]
- [[Imitation Learning]] · [[In-Context Policy Adaptation]] -- the two uses of "context" on the robotics side

## Appears in

- [[CS25 L07 - In-Weights vs In-Context Generalization]]
- [[Instant-Fold - In-Context Imitation Learning for Deformable Object Manipulation]] -- ICIL: demonstration keyframes serve as context, and at test time the same cloth-folding method is executed with zero gradient updates; context diversity scaling from 4 → 16 folding methods
