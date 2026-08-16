# Observation and Action Contracts

## Contract versions

The current public contract is:

```text
GMN_ENV_VERSION          = 3.0.0
OBSERVATION_SCHEMA       = simple115_v2
OBSERVATION_DIM          = 115
ACTION_SCHEMA            = grf19_v1
ACTION_SPACE_SIZE        = 19
```

These constants are centralized in `Contract.ts`. citehttps://github.com/natnakem-cyb/GMN-Football-3

## Observation layout

The 115-float vector is organized as follows:

| Offset | Length | Meaning |
|---|---:|---|
| `0..21` | 22 | Left-team player positions |
| `22..43` | 22 | Left-team player velocities |
| `44..65` | 22 | Right-team player positions |
| `66..87` | 22 | Right-team player velocities |
| `88..90` | 3 | Ball position |
| `91..93` | 3 | Ball velocity |
| `94..96` | 3 | Possession one-hot |
| `97..107` | 11 | Active controlled player |
| `108..114` | 7 | Match mode |

Unused roster slots are padded according to the current encoder. citehttps://github.com/natnakem-cyb/GMN-Football-3

## Action space

The environment currently exposes `Discrete(19)`:

| ID | Action |
|---:|---|
| 0 | `action_idle` |
| 1 | `action_left` |
| 2 | `action_top_left` |
| 3 | `action_top` |
| 4 | `action_top_right` |
| 5 | `action_right` |
| 6 | `action_bottom_right` |
| 7 | `action_bottom` |
| 8 | `action_bottom_left` |
| 9 | `action_long_pass` |
| 10 | `action_high_pass` |
| 11 | `action_short_pass` |
| 12 | `action_shot` |
| 13 | `action_sprint` |
| 14 | `action_release_direction` |
| 15 | `action_release_sprint` |
| 16 | `action_sliding` |
| 17 | `action_dribble` |
| 18 | `action_release_dribble` |

The action set intentionally follows the canonical GRF-style semantic structure while remaining native to GMN's engine. citehttps://github.com/natnakem-cyb/GMN-Football-3

## Contract invariants

The training system should reject:

```text
observation.shape != (115,)
action < 0
action >= 19
NaN observations
unexpected reset state
```

Silent padding or silent action remapping should not be allowed.

## Versioning policy

When observation semantics change:

1. increment the observation schema version;
2. update the TypeScript encoder;
3. update Python validation;
4. rerun the observation audit;
5. invalidate incompatible trained checkpoints.

The same principle applies to the action contract.
