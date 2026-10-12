| | |
|---|---|
| **Kind** | code |
| **Status** | draft |
| **Covers** | `src/designs/visuomotor_adaptation_task.py`, `src/designs/visuomotor_adaptation_experiment.py` |
| **As of** | `042f451` |

*What `y` is (the error) follows [pull request #35](https://github.com/opherdonchin/MotorAdpatationSBI/pull/35), which is not merged yet. The links and the commit above move to `main` when it is.*

*One of the descriptions of the one-state Model (the Task and the Schedule Generator). How they fit together: [[Guide-one-state-model]].*

## What it does

Everything specific to the visuomotor adaptation Task rather than to a Model ([decision 0006](https://github.com/opherdonchin/MotorAdpatationSBI/blob/042f451/docs/decisions/0006-models-tasks-and-designs.md)).

- **The Task's contract,** [visuomotor_adaptation_task.py](https://github.com/opherdonchin/MotorAdpatationSBI/blob/042f451/src/designs/visuomotor_adaptation_task.py): `CONDITION_VARS = ("p", "v")` (perturbation and vision flag on each Trial) and `OBSERVATION_VARS = ("y",)` (the error: where the cursor went relative to the target; the movement angle is `y - p`). A Model written for this Task reads these names. Nothing else is in the file.
- **The experiment design,** [visuomotor_adaptation_experiment.py](https://github.com/opherdonchin/MotorAdpatationSBI/blob/042f451/src/designs/visuomotor_adaptation_experiment.py):
  - the four Trial Types (`TRIAL_TYPES`): baseline, +1, -1, no vision;
  - the Schedule Generator `sample_schedule(rng, schedule_design)`, which draws one Sitting's Schedule from the random-Blocks Schedule Design of [decision 0005](https://github.com/opherdonchin/MotorAdpatationSBI/blob/042f451/docs/decisions/0005-one-state-model-published-form.md).

## How and why

[`sample_schedule`, L83-L103](https://github.com/opherdonchin/MotorAdpatationSBI/blob/042f451/src/designs/visuomotor_adaptation_experiment.py#L83-L103) draws, in order:
1. the number of Blocks;
2. each Block's length;
3. the Sitting's own proportions of the four Trial Types, from a Dirichlet;
4. a Trial Type for each Block after the first, which is always a baseline.

It returns only the per-Trial `p` and `v`. The Blocks belong to the Schedule Design, not to the Schedule.

## How it fits the larger project

The Schedules feed the Simulator of [[Code-one-state-model]], and any later Model of the same Task (two-state, for example) uses the same files. What the generated Schedules look like, and how often a Sitting lacks a Trial Type, is in `notebooks/working/one_state_priors.ipynb`. Terms: [[Concept-vocabulary]].

## Invariants and pitfalls

- **The first Trial Type in `TRIAL_TYPES` must be the baseline:** the generator uses index 0 for the first Block.
- **Every Trial Type must give a value for every name in `CONDITION_VARS`.**
- **The `schedule_design` dict must have exactly its five keys.** Misspelled keys are rejected.
