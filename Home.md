# ⚽ GMN-Football-3 Wiki

> **Modern Browser-Native Football Simulation & Reinforcement Learning Platform**

GMN-Football-3 is a football simulation and reinforcement-learning platform built around a central principle:

**the same authoritative TypeScript simulation should serve both interactive gameplay and headless RL training.**

The browser UI and the RL stack therefore operate on the same game-engine logic rather than maintaining separate gameplay and training simulators.



# GMN-Football-3

## Overview
- [[Home|Home]]
- [[Architecture|Architecture]]
- [[Simulation-Engine|Simulation Engine]]

## Environment
- [[Observation-and-Action-Contracts|Observation & Action Contracts]]
- [[Scenarios-and-Curriculum|Scenarios & Curriculum]]
- [[Determinism-and-Validation|Determinism & Validation]]

## RL
- [[Gymnasium-and-PPO|Gymnasium & PPO]]
- [[Training-and-Evaluation|Training & Evaluation]]
- [[Reinforcement-Learning-Roadmap|RL Roadmap]]
- [[Performance|Performance]]

## Development
- [[Development-Guide|Development Guide]]
- [[Research-Context|Research Context]]




## Current architecture

```text
                         GMN-FOOTBALL-3
                               │
                   TypeScript Game Simulation
                         (authoritative)
                               │
                ┌──────────────┴──────────────┐
                │                             │
                ▼                             ▼
        React / Canvas UI                Node.js Headless
                │                             │
                │                        HTTP REST Bridge
                │                             │
                │                             ▼
                │                      Gymnasium Environment
                │                       training/gmn_gym.py
                │                             │
                │                             ▼
                │                    Stable-Baselines3 PPO
                │                         / PyTorch
                │
                ▼
             Replay
```

The repository currently exposes a **115-dimensional observation contract**, a **19-action discrete control contract**, deterministic seed propagation, scenario validation, Gymnasium integration, PPO smoke testing, and a collection of RL validation/benchmark tools. citehttps://github.com/natnakem-cyb/GMN-Football-3

## Core design goals

### 1. One simulation

`GameEngine.ts` is the authoritative simulation. The browser and headless RL path are intended to execute the same engine.

### 2. Deterministic experiments

Seeded randomness is centralized through `SeededRNG.ts`, enabling reproducible action trajectories and observations.

### 3. Stable RL contracts

The current public contract is:

| Contract | Current value |
|---|---|
| Environment version | `3.0.0` |
| Observation schema | `simple115_v2` |
| Observation dimension | `115` |
| Action schema | `grf19_v1` |
| Action count | `19` |

### 4. Curriculum-oriented training

Scenario-based training allows the environment to progress from controlled football skills toward more complex situations instead of requiring a policy to learn full football from an unconstrained 11-vs-11 environment immediately.

## What is implemented today

- Browser-native football simulation
- TypeScript engine
- Deterministic seeded simulation
- Versioned observation/action contracts
- 115-float observation space
- 19-action discrete action space
- Scenario registry and validation
- Headless Node execution
- Python Gymnasium wrapper
- Node ↔ Python HTTP bridge
- Stable-Baselines3 PPO integration
- Observation/action audits
- Determinism tests
- PPO smoke training
- Stage-2 training/evaluation tooling
- Engine and bridge benchmarks

## What is still research work

The project should **not** currently be described as a completed full-team MARL system. The next research stages are:

```text
single-agent PPO
      ↓
skill curriculum
      ↓
multi-agent learning
      ↓
centralized critic / shared policy
      ↓
self-play
      ↓
historical-opponent league
      ↓
11-vs-11 learned football
```

The repository's current codebase provides the environment architecture needed to pursue those stages; successful full-team intelligence remains an experimental target.

## Wiki map

- [[Architecture]]
- [[Simulation-Engine]]
- [[Observation-and-Action-Contracts]]
- [[Scenarios-and-Curriculum]]
- [[Gymnasium-and-PPO]]
- [[Training-and-Evaluation]]
- [[Determinism-and-Validation]]
- [[Performance]]
- [[Reinforcement-Learning-Roadmap]]
- [[Development-Guide]]
- [[Research-Context]]

# Architecture

## System overview

GMN-Football-3 is intentionally split into four major layers:

```text
Presentation
    │
    ▼
TypeScript Simulation
    │
    ├── Scenario system
    ├── Physics
    ├── Rules
    ├── Agents
    └── Observation encoding
    │
    ▼
RL Interface
    │
    ├── Node bridge
    └── Gymnasium adapter
    │
    ▼
Learning
    │
    └── Stable-Baselines3 PPO / PyTorch
```

## Repository structure

```text
src/
├── agents/
├── components/
├── engine/
├── scenarios/
├── services/
├── types/
├── App.tsx
├── main.tsx
└── index.css

training/
├── action_mapping.ts
├── audit_observations_and_actions.ts
├── benchmark.ts
├── benchmark_bridge.py
├── bridge_server.ts
├── eval_checkpoint.py
├── gmn_gym.py
├── rl_validation_suite.py
├── scripted_eval.ts
├── stage2_audit_and_baseline.ts
├── stage2_full_validation.py
├── test_determinism.ts
├── test_e2e_determinism.py
├── test_env.py
├── test_scenarios.ts
├── train_ppo.py
├── train_stage2_ppo.py
└── verify_scenario_playability.ts
```

## Authoritative engine boundary

The most important architectural rule is:

> **RL code must consume the simulation; it must not recreate the simulation.**

That means football rules, physics, possession, player movement, ball behavior, and scenario setup remain in the TypeScript engine.

The Python layer should only be responsible for:

- Gymnasium lifecycle
- action/observation adaptation
- RL algorithm execution
- checkpoint management
- evaluation metrics

## Data flow

### Interactive

```text
React
  ↓
GameEngine
  ↓
Canvas / UI
```

### Training

```text
SB3 PPO
  ↓
GMNFootballEnv
  ↓
HTTP bridge
  ↓
GameEngine
  ↓
ObservationEncoder
  ↓
HTTP response
  ↓
Gymnasium
  ↓
PPO
```

## Why this architecture matters

This avoids a common RL failure mode: training an agent in a simulator that differs from the game that users actually play.

The engine is therefore a **single source of truth**.

## Architectural constraints

The following boundaries should remain stable:

1. `GameEngine` owns simulation state.
2. `ObservationEncoder` owns the observation contract.
3. `action_mapping.ts` owns the discrete action mapping.
4. `Contract.ts` owns versioned interface constants.
5. `gmn_gym.py` owns Gymnasium semantics.
6. `bridge_server.ts` translates between the external Python process and the TypeScript engine.

See [[Simulation-Engine]] and [[Gymnasium-and-PPO]].


# Development Guide

## Requirements

### Web / simulation

- Node.js
- npm

### RL

- Python 3
- Gymnasium
- Stable-Baselines3
- PyTorch

The exact Python dependency set should follow `training/requirements.txt` in the repository.

## Web development

```bash
npm install
npm run dev
```

The repository documents the development server on port 3000. citehttps://github.com/natnakem-cyb/GMN-Football-3

## Type checking

```bash
npm run lint
```

## Production build

```bash
npm run build
```

## Tests

```bash
npm run test
npm run test:scenarios
npm run test:determinism
npm run test:audit
```

## Bridge

```bash
npm run bridge
```

## Python environment validation

```bash
python3 training/test_env.py
python3 training/test_e2e_determinism.py
```

## PPO smoke test

```bash
python3 training/train_ppo.py 1000
```

## Development rules

### Preserve contracts

Do not casually change:

```text
115 observations
19 actions
seed semantics
reset semantics
scenario identity
```

without updating:

- tests
- version constants
- training code
- evaluation artifacts

### Avoid simulator duplication

Do not implement football mechanics in Python.

### Test determinism after engine changes

Any change to physics or RNG semantics can invalidate trained policies.

### Keep research experiments reproducible

Every experiment should record:

```text
commit
seed
scenario
contract versions
hyperparameters
timesteps
checkpoint
evaluation metrics
```

# Performance

## Current measured performance

The repository currently documents:

| Component | Approximate throughput |
|---|---:|
| Raw TypeScript engine | ~33,000 steps/sec |
| Python ↔ Node HTTP bridge | ~350–500 steps/sec |

citehttps://github.com/natnakem-cyb/GMN-Football-3

## Interpretation

The raw simulator is not presently the main bottleneck.

The current architecture is approximately:

```text
GameEngine
~33k steps/sec
       │
       ▼
HTTP serialization
       │
       ▼
Python/Node roundtrip
~350–500 steps/sec
```

The order-of-magnitude gap means a future high-throughput training mode should focus on reducing bridge overhead.

## Do not optimize too early

The correct order is:

```text
1. Environment correctness
2. Demonstrated learning
3. Reproducible evaluation
4. Throughput optimization
```

Optimizing a broken reward function simply produces bad policies faster.

## Future high-throughput options

Once the learning system is validated, possible options include:

- persistent HTTP connections
- batched environment stepping
- binary serialization
- WebSocket transport
- shared-memory transport
- in-process Node/Python alternatives
- vectorized environment workers

The simulation boundary should remain authoritative even if the transport changes.


# Scenarios and Curriculum

## Purpose

Scenarios constrain the problem so an RL agent can learn specific football skills before progressing to harder environments.

The repository contains scenario validation/playability tooling and a scenario registry. The current project documentation identifies six validated scenarios. citehttps://github.com/natnakem-cyb/GMN-Football-3

## Curriculum concept

A practical curriculum is:

```text
basic control
    ↓
run toward objective
    ↓
retain possession
    ↓
finish against goalkeeper
    ↓
pass + finish
    ↓
small-sided decision making
    ↓
multi-agent coordination
    ↓
full-match football
```

## Why scenarios matter

Training directly on full football creates a huge exploration problem.

The agent must simultaneously learn:

- locomotion
- ball approach
- possession
- dribbling
- passing
- shooting
- positioning
- defense
- team coordination

Scenarios allow these concepts to be isolated and evaluated independently.

## Scenario validation

`training/test_scenarios.ts` validates:

- scenario configuration
- player spawning
- initial observations
- execution/playability

`verify_scenario_playability.ts` provides additional scenario-level checks.

## Scenario design principles

A useful scenario should define:

### Initial state

Where every player and the ball starts.

### Objective

What counts as success.

### Failure conditions

Examples:

- possession loss
- timeout
- conceded goal
- invalid state

### Reward signal

Reward should be tied to useful football progress without making the task trivial.

### Evaluation metrics

At minimum:

- success rate
- mean reward
- episode length
- possession retention
- shots
- goals

## Curriculum rule

Do not promote an agent to a harder scenario solely because the training reward increased.

Promotion should require a separate evaluation protocol against:

- random policy
- scripted baseline
- previous checkpoint

# Reinforcement Learning Roadmap

## Current stage

GMN-Football-3 has the infrastructure for modern single-agent PPO:

```text
GameEngine
  ↓
ObservationEncoder
  ↓
HTTP bridge
  ↓
Gymnasium
  ↓
SB3 PPO
```

The next challenge is not simply connecting another algorithm. It is making the learned behavior progressively more football-aware.

## Roadmap

### Phase 1 — Single-player skill learning

Target:

- movement
- ball approach
- possession
- controlled running
- finishing

### Phase 2 — Skill curriculum

Transfer policies across progressively harder academy scenarios.

### Phase 3 — Multi-agent policy

Introduce a shared policy that can control multiple players.

```text
Player 1 ─┐
Player 2 ─┼── shared actor
Player 3 ─┤
Player N ─┘
```

### Phase 4 — Centralized training

Use:

```text
local player observations
        ↓
shared actor
        +
global state
        ↓
centralized critic
```

This is the CTDE pattern used widely in MARL research.

### Phase 5 — Self-play

Train teams against continuously updated opponents.

```text
current policy
       ↕
historical policy
```

Opponent pools reduce catastrophic forgetting and policy cycling.

### Phase 6 — Team intelligence

Measure whether learned players develop:

- spacing
- support positions
- pressure
- passing lanes
- defensive shape
- coordinated attacking movement

### Phase 7 — 11-vs-11

The final target is not merely an agent that can move around a full-size pitch.

The target is emergent football behavior.

## External research direction

MARL2DSoccer demonstrates that 11-vs-11 multi-agent football can be trained using shared policies, attention, centralized critics, opponent stabilization and self-play. GMN can use those ideas while retaining its modern browser/TypeScript/Gymnasium architecture.

See [[Research-Context]].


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


# Simulation Engine

## Engine components

The current engine directory contains:

```text
src/engine/
├── Contract.ts
├── GameEngine.ts
├── ObservationEncoder.ts
├── Physics.ts
├── Rules.ts
├── SeededRNG.ts
└── Vector.ts
```

The engine is responsible for the authoritative match state and simulation transitions. citehttps://github.com/natnakem-cyb/GMN-Football-3/tree/main/src/engine

## GameEngine

`GameEngine.ts` is the central orchestration layer.

Conceptually:

```text
GameEngine
 ├── world / match state
 ├── players
 ├── ball
 ├── physics
 ├── actions
 ├── possession
 ├── rules
 ├── scenarios
 ├── observations
 └── RNG
```

As the engine grows, keep `GameEngine` as an orchestrator rather than allowing all football logic to accumulate in one file.

A future decomposition can isolate:

```text
PlayerSystem
BallSystem
PhysicsSystem
PossessionSystem
ActionSystem
RuleSystem
MatchSystem
EventSystem
```

without changing the public simulation contract.

## Physics

`Physics.ts` contains movement and interaction mechanics.

The simulation is designed for a fixed, repeatable update loop so that the same action sequence can be replayed deterministically.

## Rules

`Rules.ts` owns match-level rules and state transitions.

Rules should remain separate from rendering so both browser and headless execution use exactly the same logic.

## Observation encoder

`ObservationEncoder.ts` converts authoritative simulation state into the RL observation vector.

The public observation contract is exactly 115 floats. citehttps://github.com/natnakem-cyb/GMN-Football-3

## Seeded randomness

`SeededRNG.ts` provides deterministic seeded randomness based on Mulberry32.

Randomized mechanics should consume the engine RNG rather than calling unseeded global randomness.

This is essential for:

- regression testing
- checkpoint evaluation
- replay
- training reproducibility
- bug reproduction

## Engine rule

A change to simulation logic is a change to the RL environment.

Any modification to:

- physics
- possession
- tackle probability
- ball deflection
- player movement
- scoring
- scenario setup

should therefore be accompanied by environment validation.

# Gymnasium and PPO

## Overview

The Python RL environment is implemented in:

```text
training/gmn_gym.py
```

The bridge is:

```text
training/bridge_server.ts
```

The learning algorithm is:

```text
Stable-Baselines3 PPO
```

The public repository documents the sequence:

```text
npm run bridge
python3 training/test_env.py
python3 training/test_e2e_determinism.py
python3 training/train_ppo.py 1000
```

citehttps://github.com/natnakem-cyb/GMN-Football-3

## RL process

```text
PPO
 │
 │ action ∈ {0 ... 18}
 ▼
GMNFootballEnv.step()
 │
 ▼
HTTP request
 │
 ▼
Node bridge
 │
 ▼
GameEngine.step()
 │
 ▼
ObservationEncoder
 │
 ▼
HTTP response
 │
 ▼
Gymnasium observation
```

## Environment spaces

Current contract:

```python
observation_space = Box(
    -5.0,
     5.0,
    shape=(115,),
    dtype=np.float32
)

action_space = Discrete(19)
```

The Python wrapper validates dimensions instead of silently changing the observation shape. citehttps://github.com/natnakem-cyb/GMN-Football-3

## Bridge architecture

The bridge should remain a thin adapter.

It should not contain:

- duplicate football physics
- duplicate possession rules
- duplicate scenario logic

Those belong to the TypeScript simulation.

## Why PPO first?

PPO provides a strong baseline because it is:

- well supported by SB3
- comparatively simple to configure
- compatible with discrete actions
- useful for validating the environment before introducing MARL complexity

## Important limitation

The current HTTP bridge is materially slower than the raw engine. The repository reports approximately:

```text
raw TypeScript engine: ~33,000 steps/sec
Python ↔ Node bridge: ~350–500 steps/sec
```

citehttps://github.com/natnakem-cyb/GMN-Football-3

This is currently an optimization target, not a reason to redesign the simulation boundary.



---

**GMN-Football-3** — browser-native football simulation and reinforcement-learning research platform.

Repository: https://github.com/natnakem-cyb/GMN-Football-3

License: Apache-2.0

