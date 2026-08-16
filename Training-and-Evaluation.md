# Training and Evaluation

## Training scripts

The repository currently includes:

```text
training/train_ppo.py
training/train_stage2_ppo.py
training/eval_checkpoint.py
```

along with validation and benchmark scripts. citehttps://github.com/natnakem-cyb/GMN-Football-3/tree/main/training

## Training hierarchy

### Stage 1

Train a policy on a controlled football scenario.

Primary purpose:

- prove the environment is learnable
- establish a baseline checkpoint
- validate reward behavior

### Stage 2

Use a more difficult scenario or objective to test transfer and continued learning.

The repository provides dedicated Stage-2 audit, baseline, training, and validation tooling.

## Evaluation protocol

Do not evaluate a checkpoint from training reward alone.

Use:

```text
Random baseline
      ↓
Scripted baseline
      ↓
PPO checkpoint
      ↓
PPO checkpoint after additional training
```

Compare:

- success rate
- mean reward
- goals
- shots
- possession
- episode length
- ball progression
- turnovers

## Checkpoint evaluation

`eval_checkpoint.py` should be used to evaluate saved models independently of the training loop.

This separation is important because training metrics can be optimistic when measured on states seen repeatedly during optimization.

## Reproducibility

Every reported training result should record:

- environment version
- observation schema version
- action schema version
- random seed
- scenario
- total timesteps
- PPO hyperparameters
- checkpoint path
- evaluation seed(s)

## Scientific claim policy

Use precise language:

**Validated:**

> “The Gymnasium environment passes validation.”

**Demonstrated:**

> “The PPO agent achieved X% success over N evaluation episodes.”

Avoid:

> “The agent learned football.”

unless the evaluation directly supports that claim.
