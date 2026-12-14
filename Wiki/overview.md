---
type: overview
aliases: [Overview, Vault Map, thesis]
updated: 2026-08-03
---

# Vault Overview — Vault Map and General Thesis

> This is the highest-level synthesis page of the entire vault meta-wiki. It answers two questions: **what this knowledge base contains**, and **how that content connects into a single thread**.
> Navigation: for routing see [[index]] (two hops: routing → domain catalog); for the timeline see [[log]]; for maintenance conventions see [[CLAUDE]]; for the original methodology text see [[LLM Wiki]].
> For details on each domain, go to [[Surgery Robotics]] · [[Robotics]] · [[LLM & Deep Learning]] · [[Blog]] · [[Interview Prep]] · [[Qualifying Exam]] · [[Podcasts]] · [[Projects]].

## In One Sentence

This is a personal research knowledge base **with "embodied intelligence / robot learning" as its center of gravity**: it starts from **surgical robot autonomy** (the user's main research line), drills down into **LLMs / deep learning and their systems layer** (eighteen CS336 lectures, ten Karpathy lectures, nine CS25 lectures), radiates outward to **general robot learning** (VLA, world models, manipulation), and uses **interview preparation / blogs / podcasts** to add perspectives from industry, evaluation and the humanities.

## The Main Thread Running Through the Vault (thesis)

The original main thread still holds: **robot / embodied policies are moving from "modular control + specialized perception" toward "unified foundation models + large-scale (cross-embodiment) pretraining + generative world models".** After the full recompilation of 2026-08, however, it has three firmer anchor points, and **an additional third line that intersects it**.

### Three Anchor Points

1. **Architecture is converging on dual systems** — [[Dual-System Architecture (System 1 - System 2)]] is identified convergently by three independent sources ([[GR00T N1]]'s 10 Hz VLM + 120 Hz DiT, the main classification axis of the VLA survey, and the OAT×RTC combination in the Action Token survey). A slow system for semantics and planning and a fast system for continuous control is the de facto backbone of current VLA.
2. **The data bottleneck has three clear countermeasures** — [[Open X-Embodiment]] aggregates existing data · [[DROID]] does distributed teleoperated collection · [[EgoVerse]] uses egocentric human video. All three hit the same wall, the [[Embodiment Gap]] (21 human hand keypoints vs 6–24 DoF robot hands), and [[ARIO Dataset]] is a fourth path, a "unified collection format". The synthetic side is carried by [[Synthetic Data]] and world models.
3. **Evaluation is a gap that everyone acknowledges but no one has filled** — [[Uncertainty Quantification]] was called out by the Firoozi 2023 survey as "almost unstudied", and surveys in 2026 are still repeating the same sentence; yet [[Levels of Autonomy (LASR)]] for surgical autonomy uses precisely this as its gate. The corresponding gap on the world model side is the [[Executability Gap]]: rollouts that are visually coherent but physically non-executable.

### The Third Line: Systems and Efficiency

In this round, the `LLM & Deep Learning` domain expanded from "the Karpathy lectures prove the math is derivable" into an **independent third main thread**, and it cuts across the first two:

- **The unifying criterion is [[Arithmetic Intensity]]** (`MFU = min(1, algorithm intensity / hardware intensity)`). It explains in one stroke why [[Layer Normalization]] accounts for only 0.17% of transformer FLOPs yet eats 25% of wall-clock, why "switching to a cheaper activation function" is an ineffective optimization, and why the decode stage is inherently memory-bound.
- This criterion **applies equally to robotics**: the real-time problem of VLA ([[Layer Skipping]] / [[Token Pruning]] / [[Speculative Decoding]] / [[Quantization]]) and LLM inference optimization are the same set of solutions under the same set of constraints.
- Parallelism ([[Data Parallelism]] / [[Tensor Parallelism]] / [[Pipeline Parallelism]] / [[Sequence Parallelism]] / [[ZeRO Optimization]]), scaling recipes ([[Chinchilla Scaling]] / [[IsoFLOP Profiling]] / [[Critical Batch Size]] / [[Maximal Update Parametrization (muP)]]) and data engineering ([[Data Filtering]] / [[Data Deduplication]] / [[Data Mixing]]) make up the rest of the skeleton.

### Layered View

| Layer | Content | Shared across domains |
|---|---|---|
| **Compute and systems** | [[Arithmetic Intensity]] · [[Kernel Fusion]] · [[Flash Attention]] · [[HBM]] · four axes of parallelism | LLM ↔ Robotics (VLA real-time performance) |
| **Representation and architecture** | [[Transformer]] · [[State Space Model (SSM)]] · [[Mixture of Experts (MoE)]] · [[Vision-Language Model (VLM)]] · [[Vision Transformer (ViT)]] | Shared by three domains |
| **Policy learning** | [[Imitation Learning]] lineage ([[ACT (Action Chunking with Transformers)\|ACT]] → [[Diffusion Policy]] → [[Vision-Language-Action Model (VLA)\|VLA]]) · [[RL Post-Training (for VLA)]] | Robotics ↔ Surgery Robotics |
| **World models** | [[World Model]] · [[Recurrent State Space Model (RSSM)]] · [[JEPA (Joint Embedding Predictive Architecture)]] · [[Latent Video Diffusion]] · [[4D Gaussian Splatting]] | Robotics ↔ Surgery Robotics ↔ LLM (video generation) |
| **Alignment and evaluation** | [[RLHF]] · [[Direct Preference Optimization (DPO)]] · [[GRPO]] · [[Reward Hacking]] · [[LLM-as-Judge]] · [[Discretion]] · [[Value Capture]] | LLM ↔ philosophy of evaluation (Podcasts) |

### The Fourth Layer: Directed Learning Chains (added 2026-08-03)

The previous three sections describe **what is in the vault**. This section describes **how it can now be used** — 162 of the 301 concept cards carry `## Prerequisites` / `## Next`, which adds a layer of directed edges on top of the originally undirected `Related` graph: Related answers "what else is relevant", while Prerequisites/Next answers "what should I read first, and what should I read after".

Three trunk paths can now be walked end to end:

| Path | Start (root of the chain) | End |
|---|---|---|
| **Training systems** | [[Tokenization]] | [[Multi-head Latent Attention (MLA)]] / [[3D Parallelism]] |
| **Robot control** | [[Forward Kinematics]] | [[Model Predictive Control (MPC)]] / [[Whole-Body Control (WBC)]] |
| **Embodied policies** | [[Teleoperation]] | [[Embodiment Gap]] / [[RL Post-Training (for VLA)]] |

**The process of building the chains itself produced a structural finding**: [[Arithmetic Intensity]] is the hub of the whole systems line — the prerequisite chains of five pages, [[Quantization]], [[Speculative Decoding]], [[GPU Interconnect]], [[Flash Attention]] and [[KV Cache]], all pass through it, yet it has only about 20 inbound links, far fewer than the 178 of [[Transformer]]. **Sorting by inbound link count would never find it; the chains are what pushed it to the surface.** Beyond producing learning paths, filling in the chains is itself a form of structural diagnosis.

The same process also separated three failure modes that had long been conflated under the same name: [[Representation Collapse]] (the encoder loses discriminative power) · posterior collapse ([[Variational Autoencoder (VAE)]], the latent variables lose their information content) · mode collapse ([[Reward Hacking]], the policy loses diversity, **and this can happen even when the reward is completely correct**).

**The convergence point is still [[Cosmos-H-Surgical]]** (2026): in the surgical domain it connects world model → [[Inverse Dynamics Model (IDM)]] → VLA policy into a complete data flywheel, and validates it on a real dual-arm surgical robot. This is the frontier coordinate of the user's research line.

## Three Tensions Worth Continued Tracking

> ⚠️ **Synthetic vs real data** — Almost every domain lists data scarcity as the number one bottleneck ([[Human Data]]). The solutions split into two camps: generative synthesis (world models, [[DexMimicGen]]) vs cheaper real-world collection (ALOHA / [[UMI]] / EgoMimic, see the [[Danfei Xu]] interview).

> ⚠️ **Whether haptics is the wrong direction** — [[Pier Cristoforo Giulianotti]] (a clinical pioneer of robotic surgery) argues that force feedback is overrated and that the real difficulty is recognizing dissection planes; whereas the phenomenological criterion given by [[Body Schema]] shows that teleoperation transparency depends precisely on the haptic mediation being incorporated into the body schema. The two judgments collide head-on, and there is no verdict yet.

> ⚠️ **Whether metrics can bear judgment** — [[Discretion]] argues that judgment cannot be exhausted by rubrics (the partial failure is structural and does not disappear as models get stronger), and [[Value Capture]] argues that an optimized metric reshapes the optimizer in return. Together they point to the capability limits of [[LLM-as-Judge]] and [[Agent Evaluation]], and also reflect back on the [[Uncertainty Quantification]] gap on the robotics side.

## Domains at a Glance

| Domain | Current thesis |
|---|---|
| [[Surgery Robotics]] | Surgical autonomy is being systematically tackled by "generative world models + VLA policies"; the path from ex vivo demonstrations → clinical L3–4 is still stuck on data scarcity, closed-loop force sensing, long-horizon temporal consistency and the regulatory pathway. [[Cholecystectomy]] is the hidden hub of this domain: datasets, models and autonomy work all revolve around this procedure. |
| [[_PLWM (subtopic)\|PLWM subtopic]] | Predictive latent world models have moved from "conceptually feasible" to "closed-loop validation on real robots"; long-horizon temporal consistency, force/contact prediction and closed-loop RL are the open challenges of 2026. |
| [[Robotics]] | Shifting from modular control to unified foundation models + cross-embodiment pretraining; architecture is converging on dual systems, the data bottleneck has four countermeasures, and evaluation and uncertainty are the biggest blank spots. [[Behavior Foundation Model (BFM)]] stands alongside VLA as one of the two major convergent paradigms. |
| [[LLM & Deep Learning]] | Expanded from "the math is derivable" into a complete systems line: `accuracy ≈ efficiency × resources`, with [[Arithmetic Intensity]] as the unifying criterion running through architecture, parallelism, inference, data and evaluation. Three courses (Karpathy 10 / CS336 18 / CS25 9) form the learning path. |
| [[Blog]] | The scaling battleground is shifting from training time to inference time ([[Test-Time Compute]] / [[Chain-of-Thought]]); it overlaps heavily with the CS336 course line and is another entry point to the same set of concepts. |
| [[Interview Prep]] | Organized as a mapping of "what is tested → where to learn it": eight topic sections, with most topics now able to point directly to CS336/CS25 lecture cards. The largest outstanding debt is no longer missing concept pages, but several PDFs not yet ingested and the completely blank System Design line. |
| [[Qualifying Exam]] | Question-by-question solutions to 25 questions from three sittings of the ECE PhD qualifying exam. What is most noteworthy is not the difficulty but **the invariance of the syllabus** — Control sets exactly one question each year on "classical frequency domain / sampled data / state-space analysis / state-space design", so review should be organized by category rather than by textbook chapter. Most concept pages within the domain also belong to [[Robotics]], making this one of the few places in the vault where the "exam line" and the "research line" truly mesh (the three pages [[Lyapunov Stability]] · [[Kalman Filter]] · [[System Identification]] are shared by both sides). |
| [[Podcasts]] | 171 cards, but **only a few mesh with the research line** (predictive processing / embodiment / AI ethics and philosophy of evaluation); the rest are an independent philosophy corpus, located by cluster. The three series differ in size by a factor of 84. |
| [[Projects]] | The vault's only first-person engineering domain: a board game robot arm ([[xArm 6]] / [[ROS2]] / visual perception), whose selection decisions (ruling out learned world models, [[Isaac Sim]] winning) are the unique value of this domain. |

## Scale (2026-08-03)

| Layer | Scale |
|---|---|
| **Wiki** (owned by the LLM) | 301 concepts · 235 entities · 357 source cards · 3 syntheses · 1,118 catalog entries |
| **Of which have directed learning chains** | 162/301 concept cards (54%) have `Prerequisites` + `Next`, with the two sections fully paired; 3 are marked as chain roots |
| **Raw sources** (owned by humans, read-only) | 436 distilled markdown files · **1,317 PDFs** |

According to the inclusion boundary in §5.0, **all `.md` files in the raw layer have been compiled into the vault**. Only about a quarter of the PDF layer is covered by survey cards or mentioned by name (e.g., the 26 PDFs in `Robotics/Papers/VLA/` correspond to one [[Survey of VLA Papers]]), and the remaining 996 will not get cards for now — they will go through regular ingest once a person has written notes on them.

## Open questions / Directions to Grow

- **The PDF layer is not being processed for now** (decided 2026-08-03): 996 of the 1,317 PDFs have no card coverage (627 course slides + 369 papers/books). The user chose to **write notes first and then go through regular ingest**, with no batch card creation — in the division of labor in §0, sourcing belongs to the human. Of these, 135 papers belong to the main Surgery Robotics research line (the 60 in `13_PLWM/Background Papers` are the most concentrated), a reading debt explicitly recorded on the books. See [[CLAUDE]] §9.
- **The three tensions** (see above) are all worth opening dedicated syntheses for, especially "synthetic vs real data".
- **Is [[Uncertainty Quantification]] a hard problem or an incentive problem** — it has been called out for three years with no one working on it; is it technical difficulty or a lack of publication incentive?
- **At which layer should the [[Embodiment Gap]] be solved** — the data layer (retargeting), the representation layer (cross-embodiment alignment) or the policy layer (in-context adaptation)?
- **The maintenance lessons of the Wiki itself have become a system**: three occurrences of the same kind of field drift in `sources:` / `domains:` / catalogs, two classes of false positives from `--audit`, and regex edits to body text causing nested links — all recorded in [[CLAUDE]], an asset harder to re-derive than the rules. 2026-08-03 added three more, all in the category of **the scanner fooled me**: (1) the red-link detector did not read aliases in `Sources/` and did not handle the escaped pipe `\|` in tables, giving a false positive rate of **89%** (133 reported, only 14 real), and the `SurgWM` entry nearly induced me to recreate a duplicate page that the user had approved deleting; (2) the guard in the chain-filling script was written as "skip if either section exists", silently missing half-finished pages that had only `Next` and no `Prerequisites`; (3) before changing the directory structure, one must first read the glob list in `wiki_split_index.py` — catalog building and drift checking use the same list, so moving files makes pages **disappear from the catalog while the check cannot see them either**.
- **Hub coverage is not a health metric** (settled on 2026-08-03 and written into §3): the hubs of the four major domains link to only 50–68% of the pages in their domain. This is by design — a hub is a curated narrative landing page, and the job of indexing belongs to `index/<Domain> Catalog.md` (100% coverage, reconciliation enforced by script). This had previously been mistaken for a debt at least twice, so §3 states explicitly "do not go and fill it in".

> This page is a living document. Update the thesis and tensions here after every major ingest / discovery of a new main thread.
