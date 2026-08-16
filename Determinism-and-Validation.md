# Determinism and Validation

## Why determinism matters

RL environments are difficult to debug because randomness can obscure the difference between:

- a policy change
- an environment change
- a seed change
- an accidental reset difference

GMN-Football-3 therefore treats determinism as a first-class contract.

## Seed propagation

`SeededRNG.ts` provides seeded pseudo-randomness to the simulation.

The intended invariant is:

```text
same seed
+
same action sequence
+
same environment version
=
same trajectory
```

The repository describes this as bitwise-identical state/observation trajectories. citehttps://github.com/natnakem-cyb/GMN-Football-3

## Reset semantics

A reset should represent the actual initial state.

The current hardening work explicitly separates reset from an unintended physics advance.

Therefore:

```text
reset()
```

must not behave like:

```text
reset()
step(no-op)
```

## Validation layers

### TypeScript

- scenario validation
- determinism tests
- observation/action audits
- engine benchmarks
- scenario playability

### Python

- Gymnasium compliance
- end-to-end determinism
- RL validation suite
- checkpoint evaluation
- bridge benchmark

The current training directory exposes these utilities directly. citehttps://github.com/natnakem-cyb/GMN-Football-3/tree/main/training

## Observation audit

The project has an observation/action audit intended to detect:

- wrong dimensions
- unexpected ranges
- NaN/Inf
- invalid action IDs

A valid environment is more important than a fast environment.

## Recommended regression sequence

Before merging a simulation change:

```text
npm run lint
    ↓
npm run test:scenarios
    ↓
npm run test:determinism
    ↓
npm run test:audit
    ↓
python3 training/test_env.py
    ↓
python3 training/test_e2e_determinism.py
```

Then run a short PPO smoke test.