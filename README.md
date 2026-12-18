# Deep Reinforcement Learning Study Notes (`study-deep-rl`)

Self-authored handwritten study notes, mathematical derivations, and PyTorch implementations following **UC Berkeley CS 285 — Deep Reinforcement Learning (Fall 2023)** (Prof. Sergey Levine).

## CS 285 (Fall 2023) Study Progress

| Lecture | Topics & Key Derivations | My Notes | Status |
| :---: | :--- | :--- | :---: |
| **Lec&nbsp;2** | **Supervised Learning of Behaviors** — Imitation Learning, Behavioral Cloning, MLE, DAgger, Non-Markovian & Multimodal Policies (GMM, Latent Sampling, Autoregressive Discretization), Goal-Conditioned BC, $O(\varepsilon T^2)$ Compounding Error Bound Proof | [Notes (13 pp.)](./notes/lec02-supervised-learning-of-behaviors.pdf) | `Completed` |
| **Lec&nbsp;4** | **Introduction to Reinforcement Learning** — Markov Chains & Transition Operator, MDPs (3D Transition Tensor), POMDPs, Trajectory Distribution, Finite & Infinite-Horizon Objective Derivations (Stationary Distribution & Cesàro Limit), Monte Carlo, Model-Free vs. Model-Based Gradient Ascent, $Q^\pi$ / $V^\pi$ Derivations, On-Policy vs. Off-Policy | [Notes (20 pp.)](./notes/lec04-introduction-to-reinforcement-learning.pdf) | `Completed` |
| **Lec&nbsp;5** | **Policy Gradients** — REINFORCE, Reward-to-Go (Causality), Baselines, Off-Policy Importance Sampling | *Coming soon* | `Next` |
| **Lec&nbsp;6** | **Actor-Critic Algorithms** — Policy Evaluation, Bootstrapping, Discount Factors, Advantage & GAE | *Coming soon* | `Planned` |
| **Lec&nbsp;7–8** | **Value Function Methods & Deep RL with Q-Functions** — Policy Iteration, Fitted Q-Iteration, DQN, Replay Buffers, Target Networks, Double DQN | *Coming soon* | `Planned` |
| **Lec&nbsp;9** | **Advanced Policy Gradients** — Natural Policy Gradients, Trust Regions, TRPO & PPO | *Coming soon* | `Planned` |
| **Lec&nbsp;10–12** | **Optimal Control, Model-Based RL & Model-Based Policy Learning** — LQR / iLQR, MPC / Shooting, Learned Dynamics, Latent World Models | *Coming soon* | `Planned` |
| **Lec&nbsp;13–14** | **Exploration (Parts 1 & 2)** — Count-Based Methods, Optimism, Thompson Sampling, Information Gain | *Coming soon* | `Planned` |
| **Lec&nbsp;15–16** | **Offline Reinforcement Learning (Parts 1 & 2)** — Distribution Shift, Policy Constraints, CQL, Implicit Q-Learning | *Coming soon* | `Planned` |
| **Lec&nbsp;17–20** | **RL Theory, Variational Inference, Control as Inference & IRL** — MaxEnt RL, Soft Actor-Critic, Inverse Reinforcement Learning | *Coming soon* | `Planned` |
| **Lec&nbsp;21–23** | **RL with Sequence Models, Meta/Transfer Learning & Open Problems** — Sequence Modeling for RL, Meta-RL, Challenges in Deep RL | *Coming soon* | `Planned` |

*(Note: Lecture 1 is Course Overview and Lecture 3 is the PyTorch Tutorial in the Fall 2023 schedule.)*

---

## Repository Structure

```text
study-deep-rl/
├── README.md
├── notes/                                                # CS 285 (Fall 2023) study notes
│   ├── lec02-supervised-learning-of-behaviors.pdf        # Lec 2 derivations (13 pp.)
│   └── lec04-introduction-to-reinforcement-learning.pdf  # Lec 4 derivations (20 pp.)
└── archive/
    └── optimization/                                     # Archived model compression notes
        ├── README.md
        ├── quantization.ipynb                            # Uniform & TFLite INT8
        └── pruning.ipynb                                 # Magnitude mask pruning
```

---

## Reference Curriculum

- **Course Page:** [UC Berkeley CS 285 — Deep Reinforcement Learning (Fall 2023)](https://rail.eecs.berkeley.edu/deeprlcourse-fa23/)
- **Lecture Recordings:** [CS 285 Fall 2023 Playlist (YouTube)](https://www.youtube.com/playlist?list=PL_iWQOsE6TfVYGEGiAOMaOzzv41Jfm_Ps)
- **Focus:** Self-authored theoretical notes and implementations bridging core RL foundations (imitation learning, policy optimization, value-based RL, model-based control, offline RL) directly to embodied AI and robotics projects.

---

## Archived Notes (Model Optimization)

Earlier on-device model compression practice notebooks preserved under [`archive/optimization/`](./archive/optimization/README.md):
- [`quantization.ipynb`](./archive/optimization/quantization.ipynb) — Symmetric uniform quantization & TFLite Full Integer (`INT8`) conversion (`812 KB → 212 KB`)
- [`pruning.ipynb`](./archive/optimization/pruning.ipynb) — Weight magnitude mask pruning
