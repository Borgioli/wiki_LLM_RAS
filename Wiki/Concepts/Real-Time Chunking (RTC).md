---
type: concept
aliases: [Real-Time Action Chunking, Real-Time Chunk Execution, Real-Time Chunking, RTC, Real-Time Execution of Action Chunking Flow Policies]
domains: [Robotics]
tags: [concept, action-chunking, real-time-control, inference, flow-policy]
updated: 2026-08-03
sources: 2
---
**Real-Time Chunking (RTC)** (Black, Galliker, Levine, [[Physical Intelligence]] / UC Berkeley, NeurIPS 2025) **models the asynchronous real-time execution of action-chunking policies as an inpainting problem**: inference for the new chunk is started early, while the old chunk is still executing; the first $d$ steps of the new chunk (the inference delay period) are **frozen** to the actions already committed by the old chunk, the middle segment is **soft-masked**, and the last $s$ steps are generated entirely anew. It is an inference-time algorithm that **requires no retraining** and applies to any diffusion / flow-based VLA.

## Why It Matters

It addresses the critical flaw of deploying [[Action Chunking]] in practice: a single inference of a modern VLA ($\pi_0$, $\pi_{0.5}$, 7B [[OpenVLA]]) takes **40–300+ ms**, whereas a 50 Hz control cycle is only **20 ms**.

**What happens without it** — both paths are blocked:
- **Synchronous execution**: visible pauses appear at chunk boundaries, and a training-evaluation distribution shift is introduced; in measurements, throughput **drops linearly** after injecting +100/+200 ms of latency.
- **Naive asynchronous execution**: the policy jumps between adjacent chunks → acceleration spikes → the real robot **triggers a protective stop**.

The key insight of RTC is to attribute both of these to the same diagnosis: **inter-chunk discontinuity is itself out-of-training-distribution behavior**, which is especially harmful to learned policies; the right fix is therefore to encode continuity explicitly as an inpainting constraint, rather than averaging after the fact. Numerically: on 12 dynamic tasks in Kinetix, it beats naive async / BID / TE across the board at every delay level $d=0\dots4$; on six real-robot bimanual $\pi_{0.5}$ tasks (lighting a candle, plugging in an Ethernet cable, making a bed, etc.), it shows **almost no degradation** after injecting +100/+200 ms, and is **about 20% faster** than synchronous execution, with the most pronounced advantage on the precision-sensitive match-lighting task.

## Variants / Lineage

- **Mechanism details**: based on **IIGDM** (pseudoinverse-guided diffusion model), it adds the guidance gradient to the flow velocity field; the two engineering stabilizers are **guidance weight clipping $\beta$** (which ensures stability under few-step denoising) and the **soft mask** — $W_i=1$ in the frozen segment, decaying to 0 in the transition segment according to $c_i=(H-s-i)/(H-s-d+1)$. The real-robot configuration is $H=50$, $s=25$.
- **Latency adaptation**: the dynamic execution horizon $s=\max(d, s_{\min})$ is, like OAT prefix decoding, an "anytime" countermeasure. **Known cracks** (acknowledged by the authors): the guidance overhead is significantly higher than direct sampling and may still be a bottleneck on edge devices; it **applies only to diffusion / flow policies**; the soft mask decay schedule and $\beta$ are both hand-tuned; legged locomotion is not covered; **it is sensitive to the quality of the base policy — if $\pi_{0.5}$ itself is unstable, inpainting cannot rescue it either**.
- **Publicly stated extension direction**: generalizing "freeze the first $d$ steps" to "freeze the first $K$ tokens", using OAT's ordered prefix tokens as discrete anchors, would extend real-time execution to autoregressive policies such as [[RT-2]] / [[OpenVLA]] — this is precisely the interface between the [[Finite Scalar Quantization (FSQ)]] line of work and RTC.

## vs.

- **vs. Temporal Ensembling (TE)**: TE **averages** overlapping chunks. Action distributions are naturally multimodal, and averaging two individually valid modes yields an invalid action — in the real-robot experiments, TE was the only method that directly triggered a protective stop. RTC does not average; instead, it treats the old chunk's actions as **hard constraints** to condition the generation of the new chunk.
- **vs. Bidirectional Decoding (BID)**: BID maintains consistency by **sampling a large batch and then selecting**, requires about **2.3×** the computation of RTC, and is outperformed by RTC at every delay level. RTC needs only a single generation.
- **vs. [[Action Chunking]] itself**: Action chunking is a representation paradigm of "predict $H$ steps, execute the first $s$ steps, replan in a receding-horizon fashion"; RTC does not change this paradigm, but only adds the **execution scheduling layer** it lacks. The relationship between the two is hierarchical rather than one of replacement.
- **vs. [[Model Predictive Control (MPC)]]**: the authors note that action chunking can be viewed as a form of cascade control, but RTC **does not yet provide formal guarantees of stability/robustness** — the theoretical bridge to true real-time MPC is listed as future work.
- **vs. action tokenization on the generation side (OAT / [[Action Tokenization]])**: tokenization handles "how to turn actions into a form the model can generate", while RTC handles "how to stitch the generated chunks into a continuous control signal"; both share the same diagnosis — states outside the training distribution arise at inference time.

## Related

- [[Action Chunking]] · [[Action Tokenization]] · [[Finite Scalar Quantization (FSQ)]] — the generation side of the same pipeline
- [[Flow Matching]] · [[Diffusion Policy]] · [[π₀ (pi-0)]] · [[Physical Intelligence]] · [[Sergey Levine]] — the policy family it builds on and the authors
- [[Inference Efficiency]] · [[Model Predictive Control (MPC)]] · [[Whole-Body Control (WBC)]] — neighbors on the latency-budget and control-theory side
- [[Vision-Language-Action Model (VLA)]] · [[OpenVLA]] · [[RT-2]]

## Appears in

- [[Survey of Action Token Papers]]
- [[Unified Robot Manipulation Survey - Paper Genealogy Map]]
