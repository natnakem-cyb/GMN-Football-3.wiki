# Research Context

## Google Research Football

GMN-Football-3 takes conceptual inspiration from modern football RL environments while deliberately avoiding a dependency on the legacy GRF implementation.

Google Research Football provides football scenarios, environment abstractions, multi-agent support, and trained checkpoints. Its public training stack historically relied on older TensorFlow tooling, including TensorFlow 1.15 for the documented PPO checkpoints. citehttps://github.com/google-research/football

GMN instead uses:

```text
TypeScript engine
+
Gymnasium
+
Stable-Baselines3
+
PyTorch
```

This keeps the project modern and allows the browser game and RL environment to share the same simulation.

## MARL2DSoccer

MARL2DSoccer is especially relevant to the future GMN roadmap because its published work demonstrates full 11-vs-11 multi-agent football training.

The paper describes:

- shared policy networks
- partial observations
- centralized critics
- attention
- Polyak-averaged opponents
- self-play
- historical / league-style opponents
- full 22-player training

The authors report emergent positional behavior in the trained team and discuss the challenges of non-stationary multi-agent learning.

Reference:

https://link.springer.com/article/10.1007/s10458-023-09603-y

## How GMN differs

GMN's primary architectural strengths are:

```text
browser-native simulation
+
single authoritative engine
+
determinism
+
versioned environment contracts
+
modern Gymnasium/SB3 integration
```

Its main research challenge is to add:

```text
multi-agent learning
+
centralized training
+
self-play
+
team-level evaluation
```

without compromising those foundation layers.

## Research principle

External research should influence GMN's learning architecture, but not force the project back onto an obsolete software stack.

The goal is:

> **modern simulation architecture + modern RL infrastructure + proven MARL techniques.**
