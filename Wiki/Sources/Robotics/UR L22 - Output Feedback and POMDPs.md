---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.8210-Underactuated Robotics/lecture_22_output_fb_claude]]"
authors: Russ Tedrake
venue: MIT 6.8210 Underactuated Robotics (Spring 2024)
date: 2024
tags: [course, robotics, control]
updated: 2026-06-08
---
## TL;DR
Output feedback (which Tedrake jokingly calls "pixels to torques"): what a real robot perceives is never the full state, but noisy sensor observations. This lecture both presents the elegant answers that classical control can offer (LQG, the separation principle, POMDP belief states) and candidly admits how they fall short in the face of real vision-based manipulation. It is the topic in the whole course with "the highest importance and the least complete theory".

## Key Contributions / Claims
- **Full input-output-state model**: state equation $x[n{+}1]=f(x,u,w)$ + observation equation $y[n]=g(x,u,v)$, distinguishing process noise $w$ from measurement noise $v$; controller candidates: static output feedback / finite history / estimator + full-state feedback / belief-state feedback.
- **Static output feedback is a trap**: insufficient expressiveness (a single frame carries no velocity information, making it hard to stabilize the Acrobot); deciding on a stabilizing gain is NP-hard (Blondel & Tsitsiklis 1997), and the stabilizing region is **disconnected** (in Megretski's example, gradient search must first go unstable to cross over); in the SOS framework it goes "from feasible to completely infeasible".
- **Dynamic compensator = memory**: adding past observations essentially yields a dynamic controller; going from static to including history, the landscape topology changes qualitatively. The clearest way to understand this is to jump to the POMDP level.
- **Cheese Maze**: an 11-cell POMDP toy example, where a single observation cannot localize and the action history also matters; maintain a belief vector with Bayesian updates (11 dimensions are sufficient, and in fact 7 dimensions are enough to express the optimal policy).
- **POMDP framework + belief state**: $b_i[n]=P(s[n]{=}s_i\mid \text{entire history})$ is a **sufficient statistic** of the history, and the optimal policy $a^*=\pi^*(b[n],n)$ is that of the belief MDP; with continuous states, the belief is an infinite-dimensional function, tractable only with special structure (linear Gaussian).
- **LQG separation principle**: in the linear Gaussian case the belief is always Gaussian (mean + covariance), giving Kalman filter + LQR, and the optimal law $u^*=-K\hat x$ does not even need the covariance, "a gift from heaven"; but it **does not generalize to nonlinear systems**, and using the mean under a multimodal distribution can be arbitrarily bad (the midpoint in the maze lands on a wall).
- **Reduced-order output feedback**: full-order dynamic controller LQG is a clean SDP (convex), but making the controller state just one dimension smaller introduces a hard rank constraint, all hell breaks loose, and the problem becomes non-convex; SLS / disturbance feedback are promising tools that are not yet closed for the infinite horizon. Visual feedback (high-dimensional, non-Gaussian, non-differentiable rendering) breaks all the classical assumptions, and teacher-student / imitation learning are currently in the lead.

## Related
- Entities: [[Russ Tedrake]] · [[MIT]] · [[Toyota Research Institute]] · [[Sergey Levine]]
- Concepts: [[Output Feedback Control]] · [[Partially Observable MDP (POMDP)]] · [[Sums-of-Squares Optimization]] · [[Linear Quadratic Regulator (LQR)]] · [[Imitation Learning]] · [[Diffusion Policy]] · [[Privileged Learning]]
- [[Kalman Filter]]

## Related sources
- Previous lecture: [[UR L21 - Robust Policies]]
- Next lecture: [[UR L23 - Feedback Motion Planning and Funnels]]
- Cross-course: [[RM L18 - Visuomotor Policies and Behavior Cloning]] (the manipulation course's perspective on visual output feedback)

> For details see the original: `source_path`.
