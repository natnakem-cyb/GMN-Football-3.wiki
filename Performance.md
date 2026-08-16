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
