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
