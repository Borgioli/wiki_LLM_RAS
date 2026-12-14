---
type: domain
domain: LLM & Deep Learning
updated: 2026-10-25
tags: [LLM, deep-learning, transformer, systems, gpu-kernels, parallelism, scaling-laws, data-curation, post-training, evaluation, multimodal, courses]
---

# LLM & Deep Learning

> From scalar backpropagation to "taking the whole stack apart": this domain has grown from a single introductory course into a full-stack path — architecture × systems × scaling × data × post-training × evaluation. What runs through it is not any particular model but a **countable ledger**: [[Arithmetic Intensity]] determines whether each step is compute-bound or memory-bound, `C ≈ 6ND` determines whether a training run is worth it, and [[Scaling Laws]] determine whether small-scale experiments can be extrapolated.

## What This Field Is

This domain covers the principles, systems engineering, and training recipes of neural networks and large language models. It has sources at three levels: [[Andrej Karpathy]]'s ten Zero to Hero lectures are responsible for **building mechanistic intuition from scratch** ([[Backpropagation]] → [[Word Embedding]] → [[Transformer]] → [[Byte Pair Encoding]] → reproducing [[GPT-2]]); the eighteen lectures of Stanford **CS336** are responsible for **taking the whole stack apart and reassembling it** ([[Percy Liang]] / [[Tatsunori Hashimoto]] set the tone in the opening lecture: "an LLM is a leaky abstraction; if you only know how to prompt, you are locked into a design space defined by others"); and the nine lectures of Stanford **CS25** are a cross-section from frontier practitioners, deliberately focusing on **the places where the debate is not yet settled** ([[State Space Model (SSM)]] vs [[Transformer]], latent-space prediction in [[JEPA (Joint Embedding Predictive Architecture)]], production-grade serving, native multimodality).

Taking these three sources together, the central proposition of this domain today is **`accuracy ≈ efficiency × resources`**: the gap between frontier models comes less and less from "inventing a new architecture" and more and more from "how many FLOPs within the same compute budget land where they count." This statement unfolds in four directions — on the systems side, reducing HBM round-trips and cross-GPU communication; on the architecture side, replacing dense computation with sparse computation ([[Mixture of Experts (MoE)]], [[Sliding Window Attention (SWA)]], [[Linear Attention]]); on the scaling side, using small-scale experiments to place a single bet on a large-scale configuration; and on the data side, processing the raw material that is [[Common Crawl]] into trainable tokens.

Two counterintuitive conclusions most worth remembering: ① **The correct reading of [[The Bitter Lesson]] is not "scale is all that matters" but "algorithms that can scale are what matter"** (the two readings lead to completely opposite research directions); ② **[[Scaling Laws]] are not magic but engineered** — what they measure is whether your particular recipe can scale; if the recipe is badly tuned, the curve will deceive you, and the root cause of the three-year Kaplan vs [[Chinchilla Scaling]] mystery was merely three small engineering details compounding.

## Subtopic Map

**① Systems / efficiency track** — The criterion for the entire track is a single number: 295 FLOP/byte for the H100.

- [[Arithmetic Intensity]] — the sole criterion, `MFU = min(1, algorithm intensity / hardware intensity)`; once computed, intuitions such as "switch to a cheaper activation function" are falsified on the spot (GeLU and ReLU are equally fast on a GPU)
- [[Kernel Fusion]] · [[Triton]] · [[Flash Attention]] — three means of raising intensity; the CS336 mantra is *Reduce HBM round-trips. Always.*
- [[GEMM]] · [[Tensor Cores]] · [[CUDA]] · [[HBM]] · [[TPU]] — the silicon that makes matmul a "privileged operation," and the bandwidth wall on the other side of it
- [[Quantization]] · [[Speculative Decoding]] · [[PagedAttention]] · [[KV Cache]] · [[Inference Efficiency]] — the payoff on the inference side: the attention intensity of decode is ≈ 1, which is memory-bound **by mathematical structure**, not because of poor engineering
- [[Token Pruning]] · [[Layer Skipping]] · [[Model Distillation]] — cutting inference cost in three directions: along sequence / along depth / along parameter count

**② Parallelism track** — The dual problem on the training side: the same tension of "computation is always far from the data," moved to the NVLink / InfiniBand layer of pipes.

- [[GPU Interconnect]] · [[Collective Operations]] — the bandwidth ladder is the physical premise of all parallelism strategies; a set of eight primitives (all-reduce / reduce-scatter / all-gather / all-to-all ...)
- [[Data Parallelism]] · [[Tensor Parallelism]] · [[Pipeline Parallelism]] · [[Sequence Parallelism]] · [[3D Parallelism]] — splitting along four axes: batch / weights / depth / sequence; **none is strictly dominant** (FSDP cannot split activations, TP is killed by the network across nodes, PP has bubbles), and the only way out is to combine them hierarchically according to communication cost
- [[ZeRO Optimization]] · [[Activation Checkpointing]] · [[Gradient Accumulation]] · [[Mixed Precision Training]] — four tools on the GPU-memory side: sharding / recomputation / gradient accumulation / reduced precision

**③ Architecture track** — The division of labor between L03 and L04: "how to tweak the base Transformer" vs "how to swap out the backbone."

- [[RMSNorm]] · [[RoPE (Rotary Position Embedding)]] · [[Gated Linear Unit (GLU)]] — the three-piece architecture consensus of 2026; architectural knowledge is **a posteriori, empirical, and collective**, and no a priori theory can derive which option is better
- [[Grouped-Query Attention (GQA)]] · [[Multi-head Latent Attention (MLA)]] · [[Sliding Window Attention (SWA)]] — the family tree of KV cache reduction, arranged by "cutting heads / cutting rank / cutting the time window"
- [[Mixture of Experts (MoE)]] — replacing the dense FFN with "N experts + a router, with only K activated per token"; the evolution of [[DeepSeek]]'s three generations of MoE is the best microcosm of deep learning × systems co-design
- [[State Space Model (SSM)]] · [[Mamba]] · [[Linear Attention]] — the dividing line is not efficiency but **the nature of the autoregressive state**: the KV cache is an exact database, whereas a fixed-size state is a lossily compressed "brain"; compression is an inductive bias, not a defect
- [[Tokenization]] · [[Byte Pair Encoding]] · [[H-Net (Hierarchical Network)]] — "tokenizer-free" schemes are essentially **tokenizing covertly**, merely learning the segmentation inside the network

**④ Scaling / training recipe track** — The promise is "experiment repeatedly at small scale, deploy once at large scale."

- [[Scaling Laws]] · [[Chinchilla Scaling]] · [[IsoFLOP Profiling]] — the fitting method itself is a point of contention; the slope almost never changes, and interventions only shift the intercept
- [[Critical Batch Size]] · [[WSD Learning Rate]] · [[Learning Rate Schedule]] — the lower the target loss, the larger the CB, which is why frontier effective batch sizes reach 4M–16M tokens
- [[Maximal Update Parametrization (muP)]] · [[Muon]] — keeping the optimal LR invariant under scaling / an orthogonalizing optimizer that acts only on matrix-valued parameters; turning hyperparameters from "re-sweep every time" into "sweep once and transfer"

**⑤ Data track** — "Data does not fall from the sky. You have to work to get it."

- [[Common Crawl]] — the only open foundation for teams without their own crawler, and the raw material for almost every open-source pretraining set
- [[Data Filtering]] · [[Data Deduplication]] · [[Data Mixing]] — the pipeline of transformation → filtering → dedup → mixing; **the optimal filter strength is a function of compute**, so a static filter is necessarily suboptimal in scaling
- [[Synthetic Data]] — rewriting low-quality documents + generating tasks from high-quality documents; the main source of new data after human-produced data is exhausted around 2030, as predicted by Epoch AI
- [[Fair Use]] — the four copyright factors are only tendencies, not hard rules; this explains why the Llama 3 paper is fully transparent about architecture but almost completely opaque about data

**⑥ Post-training track** — What actually happens between a base LM and an instruct model.

- [[Mid-Training]] — mixing instruction and high-quality data into the decay phase at the end of pre-training, blurring the boundary between pre and post
- [[Supervised Fine-Tuning]] · [[Direct Preference Optimization (DPO)]] · [[RLHF]] · [[Proximal Policy Optimization (PPO)]] · [[GRPO]] — the lineage from "train a reward model, then do on-policy rollouts" to "analytically collapse into a single log-likelihood objective"
- [[Reward Hacking]] · [[Reinforcement Learning from Verifiable Rewards]] · [[Process Reward Model]] — RLHF has an overoptimization ceiling (RL will inevitably find the weak points of the reward model), so the true power of RL is only unleashed by moving to domains with verifiable rewards
- [[Test-Time Compute]] · [[Chain-of-Thought]] · [[Self-Consistency]] — the orthogonal axis of adding compute at inference time ([[OpenAI o1]] / [[DeepSeek-R1]])

**⑦ Evaluation track** — *What you measure is what the field optimizes*.

- [[Perplexity]] — natural, smooth, and well suited to fitting scaling laws; but "perplexity is all you need" is explicitly labeled by Percy as *more faith than science*
- [[MMLU]] · [[GPQA]] · [[ARC-AGI]] · [[Chatbot Arena]] · [[SWE-bench]] — five non-equivalent perspectives: exams / google-proof / pure reasoning / human preference / real-world software engineering
- [[LLM-as-Judge]] · [[Agent Evaluation]] · [[Benchmark Contamination]] · [[Calibration]] — difficulty / realism / validity are hard to satisfy simultaneously, so one must choose which dimension to compromise on
- [[Discretion]] · [[Value Capture]] — a philosophical lens borrowed from the Podcasts track: judgment cannot be exhausted by rules (information loss), and quantification reshapes those being evaluated in return (causal feedback). They explain why "just switch to a better benchmark" is wrong
- [[Hallucination]] · [[Reversal Curse]] · [[In-Context Learning]] · [[Retrieval-Augmented Generation (RAG)]] — failure modes and where their mitigations sit: RAG changes "what the model can see," while calibration changes the confidence

**⑧ Multimodal track** — A Transformer only consumes tokens, so every non-text modality must first be converted into **semantic units**.

- [[CLIP]] · [[Vision Transformer (ViT)]] — ViT is the tokenizer for images; CLIP compresses images and text into the same semantic space
- [[LLaVA]] · [[Vision-Language Model (VLM)]] — the template of "vision encoder + projection layer + LM, trained in two stages" has been inherited by almost all subsequent work
- [[Mixture-of-Transformers (MoT)]] — modality-aware sparsification: each modality gets its own QKV/FFN, while self-attention is shared across all modalities
- [[JEPA (Joint Embedding Predictive Architecture)]] · [[Representation Collapse]] · [[Self-Supervised Learning]] — prediction should be done in latent space (the [[Yann LeCun]] route), at the price that collapse becomes a fundamental threat
- Downstream extensions: [[Vision-Language-Action Model (VLA)]] · [[World Model]] → see the [[Robotics]] hub

## Key Entities

- [[Andrej Karpathy]] — lecturer of Zero to Hero; author of [[micrograd]] / [[makemore]] / [[nanoGPT]] / [[minBPE]]
- [[Percy Liang]] · [[Tatsunori Hashimoto]] — the two main instructors of CS336 (Percy: overview/tokenization, evaluation, data; Tatsu: architecture, hardware/kernels, scaling)
- [[Albert Gu]] — author of Mamba; the person who moved the "SSM vs Transformer" debate entirely off the efficiency dimension
- [[Dan Fu]] — Together AI / UCSD, guest lecturer in CS336; his creed is "understand inference and GPU kernels and you can do full-stack innovation"
- [[Yann LeCun]] — proponent of the JEPA / AMI route, who defines the "latent-space prediction" branch of this domain
- [[OpenAI]] · [[Google DeepMind]] · [[Meta AI]] · [[Anthropic]] · [[NVIDIA]] — the main sources of frontier models and the compute stack
- [[DeepSeek]] · [[DeepSeek-V3]] · [[DeepSeek-R1]] — open-source specimens of the three-generation MoE evolution + the GRPO/RLVR route
- [[Qwen Team]] · [[LLaMA]] · [[GPT-2]] · [[ChatGPT]] · [[OpenAI o1]] — model families repeatedly used as control groups
- [[Hugging Face]] — the party that wrote frontier training engineering into a public playbook with open-source implementations (Ultra-Scale Playbook)
- [[Thinking Machines]] · [[vLLM]] · [[TPU]] — the omni model perspective of the closing CS25 lecture / the most widely adopted open-source inference engine / another piece of evidence for hardware convergence
- [[Stanford University]] · [[Carnegie Mellon University]] · [[UC Berkeley]] · [[EleutherAI]] · [[MLC Community]] — the main origins of this domain's source material
- [[Common Crawl]] · [[FineWeb-EDU]] · [[tiktoken]] — infrastructure for data and tokenization
- [[Vivek Natarajan]] · [[Med-PaLM]] · [[AI Co-Scientist]] — the science/medicine agent branch (CS25 L06)

## Key Concepts

The load-bearing ones that span tracks and that you should have before reading any material in this domain:

- [[Transformer]] · [[Large Language Model]] · [[Causal Language Model]] — the backbone and the training objective
- [[Arithmetic Intensity]] · [[FLOPs]] — the two yardsticks of the systems half; FLOPs count "how much work needs to be done," intensity counts "how much work is amortized per byte moved," and only the latter can predict runtime
- [[Scaling Laws]] · [[Chinchilla Scaling]] — the curve that determines N and D, and when it deceives
- [[Backpropagation]] · [[Autograd]] · [[Layer Normalization]] · [[Softmax]] · [[Cross-Entropy Loss]] · [[Negative Log-Likelihood]] — the foundation laid by the Karpathy track
- [[Kaiming Initialization]] · [[Batch Normalization]] · [[Vanishing Gradient]] · [[Numerical Stability]] · [[Tensor Broadcasting]] — training stability and numerical engineering
- [[Post-Training]] · [[The Bitter Lesson]] — the umbrella term for the alignment stage, and the methodology essay that is the most overcited, and most often misread, in this domain
- Generative modeling side branch: [[Denoising Diffusion Probabilistic Models (DDPM)]] · [[Diffusion Transformer (DiT)]] · [[Continuous Normalizing Flow (CNF)]] · [[VQ-VAE]] · [[MaskGIT]] · [[Finite Scalar Quantization (FSQ)]]

## Course Map (Courses)

The distinctive feature of this domain is the **gradient** formed by three courses: Karpathy builds intuition → CS336 takes apart the whole stack → CS25 looks at the contested frontier.

**[[Andrej Karpathy]] · Neural Networks: Zero to Hero (10 lectures)** — the only introductory track where "every line of code runs and every magic number has a source," going all the way from scalar automatic differentiation to reproducing GPT-2 124M. Entry point: [[Lecture 01 - micrograd Intro to Backpropagation]]

- Foundations of backpropagation and language modeling: [[Lecture 01 - micrograd Intro to Backpropagation]] · [[Lecture 02 - makemore Bigram Language Model]] · [[Lecture 03 - makemore MLP Language Model]]
- Training stability and architectural evolution: [[Lecture 04 - makemore Activations BatchNorm]] · [[Lecture 05 - makemore Manual Backprop]] · [[Lecture 06 - makemore WaveNet Hierarchy]]
- The full Transformer and LLM pipeline: [[Lecture 07 - Building GPT from Scratch]] · [[Lecture 08 - GPT Training Pipeline and RLHF]] · [[Lecture 09 - GPT Tokenizer]] · [[Lecture 10 - Reproducing GPT-2 124M]]

**Stanford CS336 · Language Modeling from Scratch (18 lectures, 2026 Spring)** — the track with the highest information density in this domain; five units correspond to five assignments, and the course-wide slogan is "there is no ML magic today, only counting." Entry point: [[CS336 L01 - Course Overview and Tokenization]]

- **Basics** (L01–L04): [[CS336 L01 - Course Overview and Tokenization]] · [[CS336 L02 - PyTorch and Resource Accounting]] · [[CS336 L03 - Modern Transformer Architecture Consensus]] · [[CS336 L04 - Attention Alternatives and MoE]]
- **Systems** (L05–L08): [[CS336 L05 - GPU and TPU Architecture]] · [[CS336 L06 - GPU Kernels and Triton]] · [[CS336 L07 - Intro to Parallelism and Collective Communication]] · [[CS336 L08 - Multi-GPU Parallelism and 3D-4D Composition]]
- **Scaling** (L09–L11): [[CS336 L09 - Scaling Laws Basics]] · [[CS336 L10 - Inference Optimization and KV Cache]] · [[CS336 L11 - Scaling in Practice and Hyperparameter Laws]]
- **Evaluation and Data** (L12–L14): [[CS336 L12 - Model Evaluation]] · [[CS336 L13 - Data Sources and Copyright]] · [[CS336 L14 - Data Filtering, Deduplication, and Mixing]]
- **Alignment and Multimodality** (L15–L17): [[CS336 L15 - Mid-training and Post-training]] · [[CS336 L16 - RLVR and GRPO]] · [[CS336 L17 - Multimodal Models]]
- **Guest**: [[CS336 Guest - Dan Fu Inference Systems and Recurrent Transformers]] — an in-depth version on inference systems and recurrent architectures

**Stanford CS25 · Transformers United V6 (9 lectures)** — a guest lecture format, covering "the part that is not yet settled." The irony at the end is telling: the course is called Transformers United, yet the first two guests both talked about alternative architectures. Entry point: [[CS25 L01 - Transformer Landscape Overview]]

- The architecture debate: [[CS25 L01 - Transformer Landscape Overview]] · [[CS25 L02 - JEPA and World Models]] · [[CS25 L03 - SSM Trade-offs]]
- The ceilings of training and data: [[CS25 L04 - Ultra-Scale Training and 5D Parallelism]] · [[CS25 L05 - Beyond Next-Token Pretraining]]
- Applications and generalization mechanisms: [[CS25 L06 - Collaborative AI Agents in Science and Medicine]] · [[CS25 L07 - In-Weights vs In-Context Generalization]]
- Engineering and multimodality: [[CS25 L08 - Production-Grade Inference Serving]] · [[CS25 L09 - Natively Multimodal Intelligence]]

## Key Sources (Beyond the Courses)

- [[Transformer Math 101 (Source Card)]] — [[EleutherAI]]'s ([[Quentin Anthony]]) first-principles handbook on compute/GPU memory, which serves as a cross-reference with the "resource ledger" of CS336 L02
- [[Modern GPU Programming for MLSys]] — [[MLC Community]]'s textbook on kernel optimization: blocked [[GEMM]] → [[Flash Attention]] 4, targeting Blackwell, runnable
- [[Awesome Agent Evals]] — a survey of agent evaluation resources, the hands-on entry point for [[Agent Evaluation]]
- [[Nemotron 3 Embed]] — an open retrieval embedding series; the motivation is that retrieval errors accumulate in agentic workflows
- [[NeMo AutoModel × Diffusers]] — distributed diffusion fine-tuning; the parallelism mode is a configuration option rather than a code rewrite (⚠️ only supports flow-matching models)
- [[A Fix for Softmax and Cross-Entropy]] — [[Google DeepMind]]: after max-shift, softmax / CE still have two floating-point bugs (Collapse: at high confidence, the target gradient rounds to 0; Cancellation: when teacher and student are close, subtraction loses the difference); it explains the Slingshot spikes in grokking as rounding artifacts and gives the margin equilibrium $\log(1/\epsilon)$ under AdamW. ⚠️ Validated only on small-scale modular arithmetic
- [[LeJEPA]] — supplies a theoretical foundation for JEPA (isotropic Gaussian + SIGReg); belongs with [[DINO-WM]] to the line of "how to avoid collapse"
- [[Proving and Improving the PRH with JEPAs]] — recasts the [[Platonic Representation Hypothesis]] as a JEPA theorem and reads the next-token objective as a bad-view JEPA: on the same corpus, reaching the same cross-modal alignment takes 42 times more samples; a 109M text JEPA outperforms a 72B LLM on the PRH benchmark (⚠️ relies on LLaVA-generated text)

## Raw Source Folders

- `Course/Karpathy_nn_zero_to_hero/` — 10 Chinese lecture-note markdown files, 5000–10000 characters per lecture
- `Course/Stanford-CS336-LLM from Scratch/` — 18 lecture-note markdown files + 17 lecture PDFs + 4 assignment zips (basics / systems / scaling / data) + materials from the 2024/2025 offerings
- `Course/Stanford-CS25-Transformer/` — 9 lecture-note markdown files + guest slides PDF (JEPA / Lampinen / Multimodal / Scaling)
- `Blog/Transformer Math 101.md` · `Blog/Awesome Agent Evals (benchflow-ai).md` · `Blog/Lilianweng's Blog/` — blog clipping track

## Open questions

- **Is the optimal hybrid ratio (3:1 to 10:1) for [[Linear Attention]] / [[Mamba]] an empirical coincidence, or is there a structural reason for it?** Multiple independent groups reach the same conclusion, but no one has offered a mechanistic explanation
- **[[Scaling Laws]] can only predict upstream perplexity; downstream capabilities must have transfer studied separately** —— is there a law that directly extrapolates benchmark scores?
- **Is "perplexity is all you need" a belief or a proposition?** Percy states explicitly that it is *more faith than science*, yet it is exactly what sustained the continued scaling before GPT-3
- **Can [[Tokenization]] truly be eliminated?** [[H-Net (Hierarchical Network)]] demonstrated learnable segmentation, but two non-negotiable conditions (it must still operate on chunks, and the chunks must be variable-length) show that this is only "tokenization in disguise"
- **After human data is exhausted around 2030, how long can [[Synthetic Data]] hold out?** No one has yet worked out the information-theoretic ceiling of a self-produced, self-consumed loop
- **In verifiable-reward domains ([[Reinforcement Learning from Verifiable Rewards]]), has [[Reward Hacking]] been eliminated or merely postponed?**
- **Can the intersection of this domain with [[Robotics]] ([[Vision-Language-Action Model (VLA)]] / [[World Model]]) share the same scaling and efficiency ledger?** The [[Inference Efficiency]] vocabularies on the two sides have already begun to converge
