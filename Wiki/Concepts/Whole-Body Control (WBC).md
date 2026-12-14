---
type: concept
aliases: [Whole-Body Controller, Whole-Body Control, WBC]
domains: [Robotics]
tags: [concept, control, humanoid, locomotion, optimization]
updated: 2026-10-26
sources: 6
---
**Whole-Body Control (WBC)** treats an entire high-DoF robot (legs + torso + arms) as **one coupled system**, and solves multiple task objectives (end-effector pose, center-of-mass trajectory, posture) all at once into joint torques/accelerations, subject to contact constraints, torque limits and balance conditions. Industrial implementations usually solve one QP per control cycle.

## Why it matters

- **It is the one layer that has not been replaced**. The 30-year retrospective by Gu et al. delivers a firm verdict: **optimization-based WBC is still the preferred low-level controller for humanoid loco-manipulation today**. It is the last step of the three-step ZMP planning pipeline (footstep planning → CoM trajectory → inverse kinematics + whole-body control QP).
- **What happens without it**: the upper layer can only plan the center of mass and footholds, while "the hand must reach here" and "do not fall over" cannot be reconciled within a single constraint set; with two separate controllers, arm motion hits balance as a **disturbance**. This bears directly on the counterintuitive argument in UR L16: with more degrees of freedom, the problem actually becomes **easier** at the level of abstraction (foothold placement can be planned hierarchically, approximately independently of center-of-mass motion). But this decoupling only holds when a WBC underneath absorbs the coupling terms.
- **The same paper also names its Achilles' heel**: **compute runs short** under complex contact, and [[Contact-Implicit Trajectory Optimization (CITO)]], which can plan contacts/forces/motion simultaneously, is even more computationally expensive. This is exactly the motivation for the line of work on learned whole-body policies.
- **The state of capability is split**: on the quadruped [[Unitree Go2]] (12-DoF), "limited but meaningful whole-body control" is already achievable; the humanoid [[Unitree G1]] (29-DoF) remains extremely hard, and any task requiring stable spatial memory / self-localization / long open-loop planning fails reliably.


## Prerequisites

- [[Manipulator Equations]] → [[Trajectory Optimization]] → [[Contact Mechanics]] → (this concept)

The three prerequisites correspond to the three components of the WBC QP: dynamics model, optimization formulation and contact constraints. **It is the last step of the three-step ZMP pipeline (footholds → center-of-mass trajectory → whole-body QP), and also the only layer that learning methods have not replaced**: the verdict of the 30-year retrospective is that optimization-based WBC is still the preferred low-level controller for humanoid loco-manipulation today.

## Variants / lineage

The three-stage lineage given by the BFM survey (PolyU / CUHK, TPAMI): **model-based (MPC / WBOSC) → learning-based (DeepMimic / AMP) → [[Behavior Foundation Model (BFM)]] (Motivo / BFM-Zero / SONIC)**. Numerical anchors: a WBC success rate of **83%** on real robots; yet the largest humanoid dataset, Humanoid-X, has only 240K clips, and scaling laws for BFMs remain a blank.

Along NVIDIA's line of work, the learning-based branch is treated as a **low-level API** (HOVER / SONIC-style whole-body controllers are called by [[GR00T N1]]-style VLAs):

- **SONIC does humanoid control the GPT way**: 128 GPUs / 9k GPU·hr to train a 42M-parameter policy covering 100 million frames (700 hours) of MoCap, demonstrating that scaling laws exist for humanoid control, and designing a universal token space to interface with VLAs.
  > ⚠️ Contradiction: this entry, following [[Survey of NVIDIA Papers]], records SONIC as 128 GPUs / 9k GPU·hr / 700 h; [[SuperMimic]] (newer) records it as 128 L40 × ~168 h ≈ 21,000 GPU-h, 611 h. They differ by more than 2x, to be settled by going back to the original SONIC paper. [[SuperMimic]] also reports that 3 h on a single H100 surpasses the released SONIC checkpoint, meaning that the "scaling law" is not the only route along the compute dimension.
- **ASAP** uses a delta-action residual model to make up the dynamics gap between the real robot and simulation; **CHIP** uses hindsight perturbation (backfilling the post-perturbation observation as a new tracking target) to inject compliance **without modifying the reference trajectory or adding reward terms**, and thereby also exposes the inherent tension between compliance and agility.

## vs.

- **vs. [[Zero-Moment Point (ZMP)]] planning / [[Inverse Kinematics]]**: ZMP is a balance criterion + center-of-mass trajectory generation, and lives in the **planning layer**; WBC lives in the **execution layer** and maps that trajectory down to every joint. In the three-step pipeline the two are sequential, not substitutes. IK, for its part, only solves for configuration (joint angles) and ignores dynamics and contact forces, whereas WBC solves for quantities that are dynamically consistent and satisfy friction cones and torque limits.
- **vs. [[Model Predictive Control (MPC)]]**: MPC looks N steps ahead along the time axis and optimizes a whole trajectory segment; WBC is generally a **single-step, instantaneous** QP that solves only the current control cycle. Industrial stacks usually connect the two in series: MPC handles the center of mass and contacts at low frequency, and WBC handles all joints at high frequency.
- **vs. [[Contact-Implicit Trajectory Optimization (CITO)]]**: WBC accepts the contact mode as **given** (provided by upper-level contact planning); CITO treats contact itself as a decision variable and solves it jointly, so the contact sequence need not be specified in advance. The price is computation, which is also why it has not replaced WBC.
- **vs. learned whole-body policies / [[Behavior Foundation Model (BFM)]]**: optimization-based WBC solves online every cycle and allows constraints to be written explicitly, but is compute-hungry and requires a model; learned policies amortize the solving into training and are cheap at inference, but **their constraints are implicit** (relying on rewards and data). "Industrial-grade safety guarantees for learned controllers" is precisely the structural gap named by Kube et al.; their conclusion is that industrial progress depends on safety, real-time performance and integration cost, not on benchmark scores.

## Related

- [[Humanoid Robotics]] · [[Locomotion]] · [[Zero-Moment Point (ZMP)]] · [[Contact Mechanics]] · [[Inverse Kinematics]]
- [[Model Predictive Control (MPC)]] · [[Trajectory Optimization]] · [[Contact-Implicit Trajectory Optimization (CITO)]] · [[Behavior Foundation Model (BFM)]] · [[Motion Retargeting]] · [[Sim-to-Real Transfer]] · [[NVIDIA GEAR]]

## Appears in

- [[Survey 05 - Locomotion]]: the source of the verdict that it is "still the preferred low-level controller after 30 years"
- [[Survey 04 - Manipulation]]: the BFM lineage and the 83% WBC success rate on real robots
- [[UR L16 - Humanoid Robots and ZMP]]: the step of the three-step ZMP pipeline where WBC sits
- [[Survey of NVIDIA Papers]]: the learned whole-body control line of HOVER / SONIC / ASAP / CHIP
- [[Claude Plays Robotics]]: the state of whole-body control capability, quadruped vs. humanoid
- [[SuperMimic]]: 3 h on a single H100 trains a general motion tracker that surpasses SONIC (differentiable world model + BPTT)

## Next

- [[Humanoid Robotics]]: the main battleground; quadruped 12-DoF is already usable, humanoid 29-DoF remains extremely hard.
- [[Locomotion]]: upper-level hierarchical planning (footholds approximately independent of center-of-mass motion) holds only on the premise that a WBC underneath absorbs the coupling terms.
- [[Behavior Foundation Model (BFM)]]: where the learning-based branch ends up, and also the current form in which WBC serves as a low-level API for VLAs to call.
