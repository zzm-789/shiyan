# SpringOptimizer: A Spring-damper Optimizer for Neural Networks

<div align="center">
  <img src="assets/MergeImages.gif" width="700" alt="SpringOptimizer overview">
</div>

SpringOptimizer is a neural network optimizer inspired by the **Spring Damper**, a widely used technique in game development for achieving smooth, jitter-free motion control.

## Motivation

### Gradient descent

Given a loss function $L(\theta)$, standard gradient descent updates the parameters according to:

$$
\theta_t = \theta_{t-1} - \eta g_t,
\qquad
g_t = \nabla_\theta L(\theta_{t-1})
\qquad (1)
$$
