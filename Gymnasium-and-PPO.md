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
