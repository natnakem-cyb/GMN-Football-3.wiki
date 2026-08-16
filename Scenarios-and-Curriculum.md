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
