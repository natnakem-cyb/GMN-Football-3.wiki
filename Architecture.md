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
