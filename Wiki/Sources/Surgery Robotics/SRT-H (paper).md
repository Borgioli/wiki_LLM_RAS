---
type: source
domains: [Surgery Robotics]
source_path: "[[Notes_SRT-H - A Hierarchical Framework for Autonomous Surgery via Language Conditioned Imitation Learning]]"
url: https://arxiv.org/abs/2505.10251
authors: Ji Woong (Brian) Kim, Juo-Tung Chen, Pascal Hansen, Lucy X. Shi, Antony Goldenberg, Samuel Schmidgall, Paul Maria Scheikl, Anton Deguet, Brandon M. White, De Ru Tsai, Richard Cha, Jeffrey Jopling, Chelsea Finn, Axel Krieger
venue: Science Robotics 2025 (per the project page); arXiv 2505.10251v3 (35 pages, including supplementary materials)
date: 2025-05-15
tags: [imitation-learning, hierarchical-policy, language-conditioned, cholecystectomy, dagger, dVRK, JHU]
updated: 2026-11-08
aliases: [SRT-H paper, Hierarchical Surgical Robot Transformer]
---
> This card is the **paper source card** for [[SRT-H]]; for the **entity page** of the same name (summary of system facts), see [[SRT-H]] (Entities/). In-depth notes: [[Notes_SRT-H - A Hierarchical Framework for Autonomous Surgery via Language Conditioned Imitation Learning]]

## TL;DR

A sequel to [[Surgical Robot Transformer (SRT)|SRT]], advancing from tabletop tasks lasting tens of seconds to a surgical step lasting several minutes. The framework has two levels: the **high level** looks at the endoscopic view once every 3 s (the current frame plus the past 4 frames) and outputs one of 17 task instructions, or one of 18 corrective instructions (12 directional movements + 6 gripper open/close); the **low level** receives the instruction and outputs a 2 s [[Relative Action Formulation|hybrid-relative]] action chunk. On 8 unseen ex vivo porcine gallbladders, the "clipping + cutting" step of [[Cholecystectomy|cholecystectomy]] **succeeded in 8/8**, taking 317 s on average, with an average of 6 self-corrections per case.

## Key contributions / claims

- **Language as the interface between planning and execution**: humans can read the high-level output and can also override it by voice or GUI; after the correction samples are saved, HL [[DAgger - Imitation Learning via Dataset Aggregation|DAgger]] that only corrects the language labels is performed in the manner of Yell-at-your-robot, to deal with [[Covariate Shift]].
- **Ablations** (another 3 gallbladders, **subtask level**, each task limited to 90 s; normal / recovery scenarios): full version 100 % / 100 %; without the corrective vocabulary 100 % / 66.7 %; without wrist cameras 77.8 % / 50 %; without DAgger fine-tuning of the high level 77.8 % / 75 %; **end-to-end 33.3 % / 33.3 %**. The high level depends most on history frames: with them removed, the F1 of the correction flag drops from 91 to 57.
- **The low level is a Transformer trained with L1 behavior cloning**: EfficientNet-B3 encodes the images, FiLM injects the DistilBERT-encoded instruction, chunk of 60 steps. It is **not** a [[Diffusion Policy]]; the wiki previously recorded this incorrectly in several places, and it was corrected against the original paper on 2026-11-08.
- GPT-4o without fine-tuning, used as the high level, skips steps and switches tasks prematurely.
- The authors self-assign **LoA IV**, and the paper calls it "step-level" autonomy; ⚠️ [[Autonomous Robotic Surgery, Surgical Video and World Models (Review)]] rates it as L3, and the two use different grading frameworks. The note author points out that after each clip is applied or each instrument is exchanged, the operator resumes execution, with a human-written state machine pausing the policy, which is close to the "requires human approval" of LoA III. Blunt dissection to the CVS and clip loading are done by humans, and gallbladders with anatomical variations, about 10 %, were excluded; these are limitations of task scope.
- ⚠️ p.4 of the paper states "16,000 trajectories, approximately 17 hours", whereas the two data collectors in Table 2 total 18,356 trajectories and approximately 21.7 hours; the two do not match (as calculated by the note author).

## Related

- Entities: [[SRT-H]] · [[Johns Hopkins University]] · [[Stanford University]] · [[Axel Krieger]] · [[Chelsea Finn]] · [[dVRK (da Vinci Research Kit)]] · [[STAR (Smart Tissue Autonomous Robot)]]
- Concepts: [[Imitation Learning]] · [[Behavior Cloning]] · [[Covariate Shift]] · [[Action Chunking]] · [[Relative Action Formulation]] · [[Levels of Autonomy (LASR)]] · [[Surgical Phase Recognition]] · [[Cholecystectomy]] · [[Vision-Language-Action Model (VLA)]]

## Related sources

- [[Surgical Robot Transformer (SRT)]]: the direct predecessor, which provided the low level's action representation and wrist camera configuration.
- [[DAgger - Imitation Learning via Dataset Aggregation]]: the methodological origin of HL DAgger.
- [[Cosmos-Surg-dVRK]]: uses SRT-H as the policy under evaluation, with an evaluation protocol different from the original paper's (3 subtasks × 3 trials).
- [[Autonomous Robotic Surgery, Surgical Video and World Models (Review)]]: gives the L3 rating and the qualification on task scope.
- [[Autonomous Dissection in Robotic Cholecystectomy]]: the dissection step of cholecystectomy that SRT-H did not do.
- [[SurgiPose - Surgical Tool Kinematics from Monocular Video]] · [[Overcoming Imperfect Kinematics via Sim-to-Real Visuomotor Learning]]
