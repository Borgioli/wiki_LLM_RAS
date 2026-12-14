---
type: overview
aliases: [Blog index]
domains: [Blog]
updated: 2026-12-05
---

# Blog — Contents

> All wiki pages in this domain, 38 in total. For vault-wide routing see [[index]]; for the domain hub see [[Blog]].
> Maintenance: after each ingest, update the corresponding category in this file (for the schema see [[Wiki/CLAUDE|CLAUDE]] §6).

## Entities

### People

- [[Rohit Bandaru]] — Blogger who writes paper-level deep dives (rohitbandaru.github.io), with long articles on SSL / JEPA / world models / VLA / VLM, among other topics; author of "Deep Dive into Yann LeCun's JEPA"
- [[Lilian Weng]] — OpenAI / Anthropic researcher, known for her blog of high-quality LLM technical surveys, [lilianweng.github.io](https://lilianweng.github.io), whose posts are widely cited in the AI research community; Chinese name Jiayi Weng
- [[Quentin Anthony]] — One of the engineering leads at EleutherAI and a core author of GPT-NeoX, a library for large-scale distributed training; focuses on compute/VRAM engineering and parallelism strategies for LLM training. Author of "Transformer Math 101".
- [[Eliezer Yudkowsky]] — Founder of [[LessWrong]] and co-founder of [[MIRI]], author of "the Sequences" and HPMOR, and the earliest and most pessimistic advocate of the AI alignment problem outside academia.
- [[Scott Alexander]] — Principal author of Slate Star Codex (2013–2020) / Astral Codex Ten (2021– ) and the most influential writer in the rationalist community; [[Map of the Rationalist Community]] is usually attributed to him.
- [[Xiangyi Li]] — @xdotli, founder of [[BenchFlow]] and "eval guy"; curates the awesome-evals personal library of eval resources (SkillsBench / ClawsBench).

### Organizations / Companies

- [[BenchFlow]] — AI agent evaluation / RL-environment company (benchflow.ai); maintains awesome-evals and has built SkillsBench / ClawsBench.
- [[EleutherAI]] — Open-source LLM research organization known for GPT-NeoX, the Pile dataset and the "Transformer Math 101" technical blog post; it grew out of a grassroots researcher community and drove the early development of the open-source LLM ecosystem.
- [[LessWrong]] — Community blog/forum founded by [[Eliezer Yudkowsky]] in 2009, covering Bayesian reasoning + cognitive biases + AI alignment; the site of origin of the [[Rationalist Community]]; it spawned the AI Alignment Forum.
- [[MIRI]] — AI alignment nonprofit in Berkeley (formerly the Singularity Institute), which took a theoretical route (decision theory / embedded agency) and shifted to policy advocacy after 2022; an early node in the EA→AI safety funding chain.
- [[Stanford University]] — Stanford University is a world-leading research university. Its InfoLab, led by Jennifer Widom, is the source of the five-paragraph introduction framework in "Tips for Writing Technical Papers", a set of Technical Writing practice guidelines, and the so

### Systems / Models

- [[DeepSeek-R1]] — DeepSeek-R1 is an open-source reasoning model released by DeepSeek, known for its RL training route of GRPO + verifiable rewards (Reinforcement Learning from Verifiable Rewards), and is a Te
- [[OpenAI o1]] — OpenAI o1 is a series of reasoning models released by OpenAI in 2024. It pushed Test-Time Compute scaling to a commercialization milestone, turning "the longer it thinks, the more accurate the answer" into a sellable product.

## Concepts

- [[3D Parallelism]] — A combined strategy that splits a single large-model training run across multiple GPUs along three orthogonal dimensions: data parallelism (Data) × tensor/model parallelism (Tensor) × pipeline parallelism (Pipeline). Stacked together they form a "parallelism grid", the standard practice for training LLMs that exceed the VRAM of a single GPU.
- [[Agent Evaluation]] — Evaluation of multi-step / stateful / tool-using agents: trajectories, tool calls, multi-turn, world state, multi-agent, localization; outcome vs trajectory, pass@k vs pass^k, model/harness/skill decomposition.
- [[Benchmark Contamination]] — Failure modes of benchmark integrity: contamination (test set leaking into training), saturation, labeling errors, leaderboard gaming. The core claim is benchmark ≠ eval.
- [[Chain-of-Thought]] — Chain-of-Thought (CoT) is a prompting/training technique that has a language model generate a series of intermediate reasoning steps (a "chain of thought") before producing its final answer, thereby decomposing a complex problem into a traceable logical sequence and letting the model's computation (FLOPs) scale adaptively with problem difficulty.
- [[Chinchilla Scaling]] — An empirical law for the compute-optimal ratio of parameter count to training token count: under a fixed compute budget, the model parameters P and data volume D should satisfy approximately D \approx 20P. Named after DeepMind's Chinchilla model (Hoffman
- [[Effective Altruism]] — Effective altruism: a movement that does cause prioritization (scale × neglectedness × tractability) using evidence + expected value, originating from two strands, Oxford ethics + GiveWell; its longtermist branch made it the main funding (Open Philanthropy) and talent (80,000 Hours) pipeline for [[AI Safety]]. It overlaps with the [[Rationalist Community]] but has a different origin; covers failure modes such as the FTX collapse.
- [[FLOPs]] — FLOPs (Floating-Point Operations) is the abbreviation for the number of floating-point operations and is the basic unit for measuring the computational cost of neural network training and inference. The total compute for training a Large Language Model with P parameters on D tokens is approximately
- [[Flash Attention]] — Flash Attention is an IO-aware exact attention algorithm that tiles the attention matrix and performs the computation entirely in the GPU's on-chip SRAM, avoiding writing large intermediate attention matrices back to high-bandwidth memory (HBM), thereby making Trans
- [[LLM-as-Judge]] — Using a (stronger) model to score outputs against a rubric or compare them pairwise, as a scalable substitute for human annotation; judge bias, verifiable vs judgeable, criteria drift in EvalGen.
- [[Mixed Precision Training]] — Mixed Precision Training is a technique that uses both low-precision (bf16 or FP16) and high-precision (FP32) numerical formats in deep learning training: forward and backward passes run in low precision to save VRAM and speed things up, while the master we
- [[Process Reward Model]] — A Process Reward Model (PRM) is a class of reward model that scores each intermediate step in a reasoning chain (chain-of-thought) individually, in contrast to an Outcome Reward Model (ORM), which scores only whether the final answer is correct. A PRM can identify
- [[Rationalist Community]] — An online social network centered on [[LessWrong]] / SSC (+ an institutional layer of Berkeley meetups + [[MIRI]]/CFAR/FHI): most of today's [[AI Safety]] vocabulary, talent pipeline and funding structure come from here; it overlaps with [[Effective Altruism]] but has a different origin.
- [[Reinforcement Learning from Verifiable Rewards]] — Reinforcement Learning from Verifiable Rewards (RLVR) is a reinforcement learning paradigm that trains the reasoning ability of language models using answers whose correctness can be automatically verified as the reward signal: when a model answers math problems, writes code or solves STEM problems, the ans
- [[Scaling Laws]] — Scaling Laws are empirical regularities describing the power-law relationships between model performance (usually measured by pretraining loss) and model parameter count P, training data volume D, and total compute C. Kaplan et al. (2020, OpenAI) were the first to study them systematically, and Hoffmann et al
- [[Self-Consistency]] — Self-Consistency is an unsupervised Test-Time Compute technique proposed by Wang et al. (2022, Google DeepMind/Stanford University): for the same question, generate multiple independent Chain-
- [[Technical Writing]] — Technical Writing (technical paper writing) is the practice of presenting research results and technical proposals in a standardized way in academia and engineering; its core requirements are rigorous logic, a reader-oriented approach and clearly stated contributions. Stanford University InfoLab's "How to Write a G
- [[Test-Time Compute]] — Test-Time Compute refers to a class of techniques that dynamically allocate extra compute during model inference to improve output quality, including multi-path sampling, serial self-revision, explicit search (beam search), and thinking-heavy reasoning (having the model generate a long reasoning chain and then
- [[ZeRO Optimization]] — ZeRO Optimization (Zero Redundancy Optimizer) is a VRAM optimization framework for distributed training proposed by Microsoft DeepSpeed, which shards optimizer states (Stage 1), gradients (Stage 2) and model parameters (Stage 3) (

## Sources (Source Cards)

### Blog

- [[LeRobot Dataset Editor]] — A tweet + a small open-source tool (acrosson): when fine-tuning [[π₀ (pi-0)|π0.5]], idle stretches in demonstrations get faithfully learned by the policy as "not moving"; it also shows why the [[LeRobot]] v3.0 layout turns trimming into pointer updates rather than re-encoding
- [[Deep Dive into Yann LeCun's JEPA (Source Card)]] — Rohit Bandaru's long introductory article on JEPA: it goes from LeCun's critique of LLMs (lacking common sense = lacking a world model) to the AMI modular framework and the EBM / H-JEPA formulations, then to I-/V-/MC-JEPA; a 2025 update added V-JEPA 2's scale comparison and post-training recipe
- [[Map of the Rationalist Community]] — A community map that draws the rationalist blogosphere of ~2015 as fantasy continents (attributed to [[Scott Alexander]]): [[LessWrong]] / SSC / Overcoming Bias form the main continent, Neoreaction / Post-Rationality / Social Justice are contested borderlands, and [[MIRI]] / CFAR / FHI and [[Effective Altruism]] occupy the institutional archipelago and the southern continent respectively. A sociological snapshot of today's [[AI Safety]] discourse and institutional lineage.
- [[Awesome Agent Evals]] — An annotated, verified compendium of agent eval resources maintained by [[BenchFlow]] ([[Xiangyi Li]] / @xdotli) (443+ links, 146 deep-reading notes). Its central thesis is "if you can eval it, you have built it", covering [[LLM-as-Judge]], [[Agent Evaluation]], [[Benchmark Contamination]] and eval ⇄ RL environments.
- [[Tips for Writing Technical Papers (Source Card)]] — A practical guide to writing technical papers compiled by Jennifer Widom (Stanford University), covering title selection, abstract structure, the five-paragraph Introduction framework, the debate over where to place Related Work, best practices for the experiments section, and points to watch in the submission process. Suit
- [[Transformer Math 101 (Source Card)]] — An engineering-oriented blog post from EleutherAI (Quentin Anthony et al.) that uses first principles to break down the compute (FLOPs) and memory (VRAM) of Transformer training/inference into a few formulas you can calculate by hand: total training compute C\approx 6PD, training VRAM = model
- [[Why We Think (Source Card)]] — Lilian Weng's survey blog post, which systematically traces the research threads of test-time compute and Chain-of-Thought (CoT) reasoning. Starting from dual-process theory in psychology, it breaks the question of "getting models to think more" down into parallel sampling (the mo
