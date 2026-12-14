---
type: concept
aliases: [Relative Action, Relative Action Representation, Delta-Pose Action, Hybrid-Relative Action, Hybrid Relative Action, Tool-Centric Action, Tool-Frame Relative Action]
domains: [Surgery Robotics, Robotics]
tags: [concept, action-representation, imitation-learning, dvrk, kinematics]
updated: 2026-11-08
sources: 6
---

**Relative Action Formulation (relative action representation)**: the policy's action is defined as an **increment relative to the current end-effector pose** (Δpos, Δrot, plus jaw opening/closing), rather than as an absolute target pose in some fixed coordinate frame. At execution time, the controller reads the current pose $g_t$, composes the increment into a target pose, and then sends the command. The key degree of freedom in the design is **which reference frame the increment is expressed in**: the current end-effector frame, the camera or endoscope frame, or one each for translation and rotation.

## Why it matters / Motivation

- **What problem it solves**: some robots have untrustworthy absolute kinematics, a typical example being the [[dVRK (da Vinci Research Kit)|dVRK]]. Its set-up joints measure angles with potentiometers only, so forward kinematics error can reach 5 cm, and the error changes every time the setup is repositioned (see Caveats on the First-Generation dVRK). Absolute pose labels write this kind of error directly into the demonstration data. The observation of [[Surgical Robot Transformer (SRT)|SRT]] is that the **relative motion** of the same robot is far more consistent than its absolute kinematics. After moving the SUJ, the replay RMSE of the absolute representation rose from 0.6 mm to 1.9 / 2.8 mm, while the relative representation stayed stable at 0.7–0.9 mm.
- **Why it can get around the error** (derivation by the note author, not from the paper): let the measured position be $\tilde p = p + b$, where the bias $b$ is approximately constant within one setup. In the increment $\tilde{\hat p}_s - \tilde p_t = \hat p_s - p_t$, $b$ cancels in the subtraction; at execution time, $b$ appears once at each end, "reading the current pose" and "writing the target pose", and cancels again. **What does not cancel** is the orientation error of the reference frame itself, as well as time-varying errors such as hysteresis.
- **Counterfactual**: without it, the camera-centric policy trained with [[ACT (Action Chunking with Transformers)|ACT]] on the dVRK had **0 successes on all** three tasks of tissue lifting, needle handover, and knot tying, whereas the same data converted to hybrid-relative achieved 10/10, 9/9, and 18/20 respectively. The larger consequence is on the data side: the kinematics recorded by clinical da Vinci systems are likewise approximate. Without a relative representation, the route of "using clinical data directly for robot learning" would first have to pass the hurdle of "correcting the kinematics case by case", which is practically infeasible at scale.

## Prerequisites

- [[Forward Kinematics]] → [[Rigid Body Transforms]] → (this concept)

You first need to understand where forward kinematics error comes from in order to know what the relative representation is canceling; then you need to know composition and inversion in $SE(3)$ in order to understand the core choice of "which reference frame the increment is expressed in". In the reverse order, all that is left is the empty shell of "just subtract".

## Variants / Lineage

The main axis is the three representations of SRT; for notation, see §2 of the [[Notes_Surgical Robot Transformer (SRT) - Imitation Learning for Surgical Tasks|SRT notes]]:

- **Camera-centric (absolute, control group)**: the target pose is expressed directly in the endoscope frame, equivalent to a [[Position-Based Visual Servoing (PBVS)|PBVS]]-style action.
- **Tool-centric**: $(g_t)^{-1}\hat g_s$, with both translation and rotation increments in the **current end-effector frame**. The kinematic terms of the endoscope arm cancel out entirely in the subtraction. The drawback is that the reference frame moves with the end-effector, so the policy must first infer the end-effector orientation from the image; translation is error-prone under large rotations (SRT handover stage 5/9).
- **Hybrid-relative**: $(\hat p_s - p_t,\ R_t^\top \hat R_s)$, with the translation increment in the **endoscope frame** and the rotation increment in the **end-effector frame**. The handover stage rose to 9/9, and the other tasks were on par with tool-centric. The cost (pointed out by the note author) is that the rotation error of the endoscope arm in the translation increment is no longer canceled.
- **Lineage**: [[Surgical Robot Transformer (SRT)|SRT]] (2024) → carried over by [[SRT-H]] → [[SurgiPose - Surgical Tool Kinematics from Monocular Video|SurgiPose]] uses it with video-estimated kinematics (success rate is 70–75 % of the ground-truth version) → [[Cosmos-Surg-dVRK]] uses relative Cartesian actions (Δpos, Δrot, jaw) as the action conditioning of a world model → the [[Open-H-Embodiment]] model card cites SRT directly as the source when defining the "hybrid relative action" for [[Versius]], and with that it entered the data representation of a commercial clinical platform.

## vs.

- Versus [[Camera-Frame Action Representation]]: the latter is one particular choice, "expressing the increment in the camera frame", motivated by **cross-embodiment transfer** (visually similar actions also have similar numerical values), and it requires calibrated camera extrinsics. The relative action representation is a higher-level concept; the translation part of hybrid-relative has the same form as a camera-frame increment, but its motivation is **tolerating kinematic error**, and it requires no calibration.
- Versus [[Hand-Eye Calibration]]: both deal with "kinematics and vision not lining up". Calibration **corrects the error away** and requires ground truth at both collection and inference; the relative representation **keeps the error out of the action labels** and suits data that has already been collected without calibration. The two are not mutually exclusive, and performing calibration afterwards at inference time may still help (the SRT authors consider it not to be a fundamental solution).
- Versus the "delta action" of ASAP (see [[Survey of NVIDIA Papers]]): similar names, different meanings. The delta action of ASAP is a **residual model** used to compensate for the dynamics gap between simulation and the real robot, not an action parameterization of the policy output.
- Versus [[Action Chunking]]: the two are orthogonal. The relative representation is often used together with chunking: every step within a chunk is defined relative to the current pose $g_t$ at the start of the chunk, so the longer the chunk, the more pronounced the amplification of reference frame error (inferred by the note author).

## Related

- [[Imitation Learning]] · [[Behavior Cloning]] · [[ACT (Action Chunking with Transformers)]] · [[Diffusion Policy]] · [[dVRK (da Vinci Research Kit)]] · [[Policy Evaluation]]

## Appears in

- [[Surgical Robot Transformer (SRT)]] — proposes and systematically compares camera-centric / tool-centric / hybrid-relative; on the dVRK, the relative representation is the dividing line for whether imitation learning succeeds
- [[SurgiPose - Surgical Tool Kinematics from Monocular Video]] — usable policies can still be trained with video-estimated kinematics (about 1 cm error); the note author infers that the relative representation cancels the constant bias
- [[Cosmos-Surg-dVRK]] — relative Cartesian actions are used as the action conditioning of the world model, aligned with the real robot controller API
- [[Overcoming Imperfect Kinematics via Sim-to-Real Visuomotor Learning]] — another route for the same kinematics problem (sim-to-real learning of low-level tracking), which regards the relative representation as "sidestepping" the problem
- [[Sensory Glove-Based Surgical Robot User Interface]] — looks at the same problem from the leader-side mapping, citing the relative representation as the data-side response
- [[SRT-H (paper)]] — the low level carries over hybrid-relative, advancing from short tabletop tasks to ex vivo cholecystectomy steps lasting several minutes

## Next

- [[SRT-H]] — worth reading next, because it advances the relative representation from short tabletop tasks to long-horizon tasks such as ex vivo cholecystectomy. Reference frame error accumulates over time, making this the most direct place to test the boundary of "constant bias can be canceled, time-varying error cannot".
