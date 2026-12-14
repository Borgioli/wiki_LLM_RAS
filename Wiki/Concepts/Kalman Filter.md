---
type: concept
aliases: [Kalman filtering, Kalman Filter, KF, EKF, Extended Kalman Filter]
domains: [Robotics, Qualifying Exam, Surgery Robotics]
tags: [concept, control, state-estimation, lqg, pomdp]
updated: 2026-09-22
sources: 13
---
The **Kalman filter** is the **optimal Bayesian filter** for linear-Gaussian systems: it recursively maintains a Gaussian **belief** over the state using a prediction step (propagating the mean and covariance through the dynamics, $\hat x^-[n{+}1]=A\hat x[n]+Bu[n]$) plus an update step (fusing the new observation with gain $L=\Sigma^-C^\top(C\Sigma^-C^\top+V)^{-1}$). It matters not because it "can estimate the state", but because it is one of the very few structures that compresses an infinite-dimensional belief into a finite set of parameters.

## Why it matters

- **It is the one special case of the [[Partially Observable MDP (POMDP)]] that is easy to solve**. What a real robot perceives is never the full state; for general continuous states the belief is an infinite-dimensional function and is intractable. In the linear-Gaussian case the belief is **always Gaussian**, and mean + covariance represent it completely — [[Russ Tedrake]] calls this the "theoretically perfect case" of output feedback in UR L22.
- **The LQG separation principle is a "gift from heaven"**: the Kalman filter and the [[Linear Quadratic Regulator (LQR)]] can be **designed separately**, and the optimal law $u^*=-K\hat x$ does not even need the covariance. Moreover, the Riccati equation used to derive the Kalman gain is "almost identical" to the Riccati equation LQR uses to find $K$ — a manifestation of the **duality** between control and estimation (in Drake, `SteadyStateKalmanFilter(system,W,V)` and `LinearQuadraticRegulator` are symmetric one-line calls).
- **What happens without it**: output feedback is left with only the trap of static output feedback — a single frame carries no velocity information, making the Acrobot hard to stabilize; deciding on a stabilizing gain is NP-hard (Blondel & Tsitsiklis 1997); and the stability region can even be **disconnected** (gradient search must first go unstable to cross over). The "dynamic compensator = memory" that the KF provides is precisely the way around these.
- **Its limits are just as hard, and are called out explicitly**: there is a "widespread abuse" in engineering practice — for nonlinear systems, first use an EKF / particle filter to get the mean $\hat x$, then plug it directly into full-state feedback $\pi(\hat x)$ and discard the covariance. Tedrake states bluntly that doing so **"can be arbitrarily bad"** (with a multimodal distribution, the mean may land on a wall of the maze). There are also hidden costs: the closed-loop state dimension doubles (4 states + 4 filter states = 8 dimensions), which makes Lyapunov analysis and region-of-attraction estimation significantly harder; Doyle's theorem further points out that LQG does not have the gain margin guarantees of LQR.

## Variants / lineage

- **Simplest form**: the linear-Gaussian stationary variance $\sigma_*^2=\sigma_w^2/(1-a^2)$ in UR L19, which exists if and only if $|a|<1$ — exactly the no-control, no-measurement special case of the KF variance prediction step.
- **LQG and its extensions**: LQG = KF + LQR; for colored noise, first use a **whitening filter** to fold it into a joint system that restores IID, then run LQG; $\mathcal H_\infty$ / LEQG instead replace the way of collapsing cost into a scalar, namely the "expected cost".
- **Nonlinear generalizations**: EKF, particle filter — the price of obtaining a mean is losing the optimality guarantee.
- **Learned filters**: the judgment in UR L24 is that, in an autoregressive LQG policy, **the network's compression of history ≈ the (task-relevant) belief state computed by a truncated, unrolled Kalman filter**; the same lecture also gives the closed form of the optimal denoiser under LQR demonstrations, $f^*=\tfrac1\sigma[u+Kx]$, and shows that the DDIM fixed point is exactly $u^*=-Kx$.
- **Used as an action extrapolator**: KERV inserts a KF into the [[Speculative Decoding]] of a VLA — when a draft is rejected, instead of rerunning the verification model, a KF predicts the 7 DoF (XYZ + three rotation axes + gripper) from slices of the action history, eliminating the re-inference overhead; compared with Naïve VLA+SD it is 1.48×–1.57× faster, with success rate dropping by only 0.4%–1.5%, and offloading the KF logic to the CPU saves a further 7%–13% in end-to-end latency.

## vs.

- **vs. [[Linear Quadratic Regulator (LQR)]]**: strict duals. LQR minimizes the state regulation cost (control), KF minimizes the estimation error variance (estimation), and their Riccati equations are dual transforms of each other — every conclusion on the control side can be flipped over to the estimation side.
- **vs. [[Partially Observable MDP (POMDP)]]**: the POMDP is the general framework (belief MDP, where $b_i[n]=P(s[n]{=}s_i\mid\text{entire history})$ is a sufficient statistic), and the KF is its closed-form solution in the linear-Gaussian case. A discrete multimodal belief like that of the cheese maze cannot be expressed by a KF.
- **vs. end-to-end visual policies ([[Diffusion Policy]] / [[Behavior Cloning]])**: the KF requires a linear-Gaussian setting and a differentiable, known observation model; visual feedback is high-dimensional, non-Gaussian, and rendering is non-differentiable, so the classical assumptions all break down, and Tedrake concedes that teacher-student / imitation learning is currently ahead here. Conversely, the KF is the analytical counterpart, under special structure, of this kind of "learned belief compressor".
- **vs. master equation / Fokker-Planck**: the master equation describes how the entire PDF evolves under the dynamics (an analysis tool of [[Stochastic Optimal Control]]), whereas the KF tracks only its first two moments — in the Gaussian case this is not an approximation but exact.

## Related

- [[Hidden Markov Model]] · [[Variational Inference]] · [[Bayesian Neural Network]] · [[Continual Learning]]
- [[Linear Quadratic Regulator (LQR)]] · [[Output Feedback Control]] · [[Partially Observable MDP (POMDP)]]
- [[Stochastic Optimal Control]] · [[Robust Control]] · [[Uncertainty Quantification]]
- [[Russ Tedrake]] · [[Drake]] · [[Speculative Decoding]] · [[Vision-Language-Action Model (VLA)]]
- [[Hand-Eye Calibration]]
- [[Joint Compatibility Branch and Bound (JCBB)]]

## Appears in

- [[Hidden Markov Neural Networks (HMNN)]] — moves the predict/correct structure of the KF onto the **weights of a neural network**: nonlinear activations break the closed-form recursion, so a sequential [[Variational Inference|variational approximation]] (assumed density filtering) is used instead; the paper also rules out particle filtering on the grounds of the curse of dimensionality
- [[UR L22 - Output Feedback and POMDPs]] — LQG, the separation principle, and the "arbitrarily bad" warning
- [[UR L19 - Stochastic Dynamics]] — stationary variance as a special case of the KF prediction step
- [[UR L20 - Stochastic Optimal Control]] — the chain from whitening filter → LQG
- [[UR L24 - Imitation Learning Wrap-Up]] — the network's compression of history ≈ a truncated, unrolled KF
- [[Survey of Inference Efficiency Papers]] — KERV uses a KF to replace re-inference
- [[QE Control Systems|QE Control Systems (2026)]] — the Luenberger observer in Problem 4(C) has the same structure as the KF ($\dot{\hat x}=A\hat x+Bu+L(y-C\hat x)$); the only difference is whether $L$ is solved for from **specified poles** or optimized from **noise statistics**; the gain reaching $10^5$ in that problem is precisely the consequence of pure pole placement containing no noise model.
- [[QE Signal Processing|QE Signal Processing (2025)]] — the non-causal Wiener filter in Problem 3 is the frequency-domain, stationary predecessor of the KF.
- [[Semantic-Coupled Perception for Autonomous Laparoscope Control|Semantic-coupled autonomous laparoscope holding]] — contrast: maintains state under occlusion using semantic relations between phases rather than a motion model
