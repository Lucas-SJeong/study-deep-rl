# Deep Reinforcement Learning Study Notes (`study-deep-rl`)

Personal study notes, mathematical derivations, and hands-on implementations written while following the **UC Berkeley CS 285 — Deep Reinforcement Learning** curriculum (Prof. Sergey Levine).

## UC Berkeley CS 285 Study Progress

| Chapter | Core Topics | My Notes & Code | Status |
| :---: | :--- | :--- | :---: |
| **Ch. 2** | **Supervised Learning of Behaviors** — Imitation Learning, Behavior Cloning, Distributional Shift & DAgger | [Study Notes (PDF)](./Supervised%20Learning%20of%20behaviors.pdf) | `Completed` |
| **Ch. 4–5** | **Introduction to RL & Policy Gradients** — MDP Formulation, REINFORCE, Reward-to-Go, Baselines | *Coming soon* | `In Progress` |
| **Ch. 6** | **Actor-Critic Algorithms** — Bootstrapped Value Targets, Advantage Estimation, GAE | *Coming soon* | `Planned` |
| **Ch. 7–8** | **Value-Based Methods & Deep Q-Learning** — Q-Learning, DQN, Replay Buffers, Double DQN | *Coming soon* | `Planned` |
| **Ch. 9** | **Advanced Policy Gradients** — Natural Policy Gradients, Trust Regions, TRPO & PPO | *Coming soon* | `Planned` |
| **Ch. 10–12** | **Model-Based RL & World Models** — Learned Dynamics, MPC / Shooting, Latent Space Imagination | *Coming soon* | `Planned` |
| **Ch. 13–16** | **Exploration, Offline RL & Soft Actor-Critic** — Maximum-Entropy RL, CQL, Conservative & Offline Updates | *Coming soon* | `Planned` |

---

## Reference Curriculum

- **Curriculum:** [UC Berkeley CS 285 — Deep Reinforcement Learning](https://rail.eecs.berkeley.edu/deeprlcourse/)
- **Focus:** Self-authored theoretical notes and implementations bridging core RL foundations (imitation learning, policy optimization, Q-learning, model-based control, offline RL) directly to embodied AI and robotics projects.

---

## Archived Notes (Model Optimization)

Earlier on-device model compression practice notebooks preserved in this repository:
- [`Optimization/`](./Optimization/README.md) — Fashion-MNIST CNN Quantization & Pruning
  - [`quantization.ipynb`](./Optimization/quantization.ipynb) — Symmetric uniform quantization & TFLite Full Integer (`INT8`) conversion (`812 KB → 212 KB`)
  - [`pruning.ipynb`](./Optimization/pruning.ipynb) — Weight magnitude mask pruning
