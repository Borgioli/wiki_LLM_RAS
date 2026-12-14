---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.4210-Robotic Manipulation/lecture_21_param_est_claude]]"
authors: Russ Tedrake
venue: MIT 6.4210 Robotic Manipulation (Fall 2023)
date: 2023
tags: [course, robotics, manipulation]
updated: 2026-06-08
---
## TL;DR
Shifting from "learning a policy" to "learning a dynamics model": parameter estimation for multibody systems. Core argument: when an object obeys Lagrangian mechanics, the physical structure makes identification extremely efficient (Slotine's WAM can throw precisely after a single swing, whereas TossingBot needs many contact trials). The key techniques are using **inverse dynamics** so that the inertial parameters enter the equations affinely, plus adding a **positive semidefinite constraint on the pseudo-inertia matrix** to guarantee physical feasibility, which turns the problem into a convex SDP.

## Key Contributions / Claims
- **Learning a policy vs. learning a model**: once the plant model is learned, it can be plugged directly into mature inverse dynamics / impedance controllers and used for model-based optimization (the throwing trajectory is a parameter-independent "free" ballistic path; what actually needs to be estimated is the state at the moment of release).
- **Natural parameterization of inertia**: mass (0th order) + first moment $H$ + second moment $\Sigma$ = 10 numbers per rigid body; $I=\text{tr}(\Sigma)\mathbb{I}-\Sigma$.
- **Pseudo-inertia matrix**: $\mathbf{J}=\begin{bmatrix}\Sigma&H\\H^\top&m\end{bmatrix}$; **physically feasible ⟺ $\mathbf{J}\succeq0$** (a direct corollary of non-negative density, Wensing).
- **Inverse dynamics → linear regression**: $M\ddot q+C\dot q-\tau_g=u$ is affine in the parameters and can be written as $W\alpha=\tau$; adding the $\mathbf{J}\succeq0$ constraint gives an SDP (solvable with CVXPY/Drake). Friction and rotor inertia can likewise be included linearly.
- **Cholesky parameterization**: using $\mathbf{J}=LL^\top$ and $d_i=e^{\phi_i}$ embeds the PSD condition implicitly so that gradient descent can be used; but where the constraint is active, $\phi_i\to-\infty$ and the numerics are poor. Wensing's advice: "if you are not afraid of SDPs, just solve the SDP directly."
- Also covers equation error (convex) vs. simulation error (non-convex), identifiability (null space), excitation trajectory design (condition number), and Slotine-Li adaptive control.

## Involves
- Entities: [[Russ Tedrake]] · [[Drake]]
- Concepts: [[System Identification]] · [[Manipulator Equations]] · [[Semidefinite Programming (SDP)]] (red link)

## Related sources
- Previous lecture: [[RM L20 - Policy Gradients and PPO]] · Next lecture: [[RM L22 - Foundation Models and LLM Planning]]
- Control foundations: [[RM L15 - Arm Control and Inverse Dynamics]]

> For details, see the original: `source_path`.
