---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.8210-Underactuated Robotics/lecture_24_imitation_wrap_claude]]"
authors: Russ Tedrake
venue: MIT 6.8210 Underactuated Robotics (Spring 2024)
date: 2024
tags: [course, robotics, control]
updated: 2026-06-08
---
## TL;DR
Final lecture of the course: imitation learning (behavior cloning, Diffusion Policy, ACT/ALOHA) and robot foundation models (RT series, VLA). Core thesis: **the success of imitation learning and foundation models does not refute control theory; understanding these new methods through a control-theoretic framework is exactly what the field needs to make progress**. Diffusion Policy provably recovers LQR/LQG on linear systems, which anchors the new method back to classical control.

## Key Contributions / Claims
- **Challenges of control from RGB**: the rendering pipeline is highly non-smooth, compresses information, and is high-dimensional ($3HW$ dimensions); standard Lipschitz/linearization-based control analysis breaks down. Yet students in Tedrake's group prefer RGB over depth maps, since color/texture/context information matters more.
- **History of visuomotor policies**: 2012 AlexNet → 2016 Levine's end-to-end visuomotor policy (pretrained perception front end + latent representation $z$ as the internal state of a dynamic controller) → Florence/Manuelli dense descriptors; single-task BC generalizes well within the convex hull of the training data and collapses outside it.
- **Behavior cloning**: turns control into supervised learning $\min_\theta E\|u-\pi_\theta(y)\|^2$, with no cost function needed; GPT next-word prediction = discrete-action BC, and AlphaGo started the same way; the learner can surpass the demonstrator.
- **Diffusion Policy architecture**: the denoiser learns the gradient of the distance to the data manifold; the object being denoised is a **future action sequence (action chunk)** rather than pixels, conditioned on the observation history (ResNet/ViT encoding), with receding-horizon DDIM replanning (≈MPC).
- **Theoretical validation on linear systems**: under LQR demonstrations, the optimal denoiser has the closed form $f^*=\tfrac1\sigma[u+Kx]$, and the DDIM fixed point is exactly $u^*=-Kx$; the output-feedback case generalizes to an autoregressive LQG policy, where the network's compression of the history ≈ the (task-relevant) belief state computed by a truncated unrolled Kalman filter.
- **Significance of action-sequence prediction**: single-step prediction only learns the static $u\approx-Kx$; multi-step prediction **must implicitly learn the dynamics** ($u[n{+}1]=-K(Ax+Bu)$), and Block et al. 2023 show that it bridges low-level stability and high-level generalization.
- **Multimodality**: a deterministic MLP takes the mean (driving through obstacles), whereas diffusion/discrete actions naturally support multiple modes; there is a tension between stability and multimodality: Wasserstein interpolation averages, while Total Variation interpolation can achieve both.
- **Distribution shift and DAgger**: BC error is $O(T^2)$ (Ross & Bagnell), and DAgger aggregates expert labels online to reduce it to $O(T)$; TRI achieves a similar effect by "demonstrating recovery from failures". ACT/ALOHA, RT-1/2/X, VLA, and three major theoretical gaps (cross-task representations, the generalist-specialist trade-off, fleet learning).

## Related
- Entities: [[Russ Tedrake]] · [[MIT]] · [[Toyota Research Institute]] · [[Sergey Levine]] · [[ACT (Action Chunking with Transformers)]]
- Concepts: [[Behavior Cloning]] · [[Imitation Learning]] · [[Diffusion Policy]] · [[Denoising Diffusion Probabilistic Models (DDPM)]] · [[Covariate Shift]] · [[Action Chunking]] · [[Vision-Language-Action Model (VLA)]] · [[Foundation Model]] · [[Linear Quadratic Regulator (LQR)]]
- [[Kalman Filter]]

## Related sources
- Previous lecture: [[UR L23 - Feedback Motion Planning and Funnels]]
- Cross-course: [[RM L18 - Visuomotor Policies and Behavior Cloning]] (the same topic from the perspective of the manipulation course)

> For details, see the original: `source_path`.
