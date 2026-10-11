| | |
|---|---|
| **Kind** | code |
| **Status** | understood |
| **Covers** | `src/motor_sbi/experiments.py` |
| **As of** | `a9c7f3d` |

## What it does

The first piece of the framework: it makes, saves and loads Experiments for any Model.

- **`simulate_experiment(rng, model, prior, schedule_generator, schedule_design, n_sittings)`** gives each Sitting its own parameter values (from the Model's Prior Sampler), its own Schedule (from the Schedule Generator) and its movements (from the Model's Simulator). It returns the Sittings and, separately, their Ground Truth.
- **`save_experiment`** writes an Experiment to a folder; **`load_sittings`** and **`load_ground_truth`** read it back.

## How and why

- **It knows no Model.** It uses only the names every Model module provides ([decision 0006](https://github.com/opherdonchin/MotorAdpatationSBI/blob/a9c7f3d/docs/decisions/0006-models-tasks-and-designs.md)), and the Schedule Generator is handed to it as an argument. A test runs it on a made-up one-parameter Model.
- **Three random streams,** [L98-L106](https://github.com/opherdonchin/MotorAdpatationSBI/blob/a9c7f3d/src/motor_sbi/experiments.py#L98-L106): parameters, Schedules and movements each get their own, so changing the Schedule Design does not change the parameter draws.
- **Ground Truth apart.** A Sitting holds only Conditions and Observations. The parameter values and hidden states go into a separate list, and on disk into a separate file, so that an Analysis cannot see them by accident.
- **On disk,** [docstring, L7-L49](https://github.com/opherdonchin/MotorAdpatationSBI/blob/a9c7f3d/src/motor_sbi/experiments.py#L7-L49): a folder with three files.
  - `sittings.npz` is one long table with a row per Trial.
  - `ground_truth.npz` holds the parameter values per Sitting and the hidden states per Trial, in the same row order.
  - `record.json` says what produced it, including seed and commit.

  The format is provisional, and only this module reads or writes it.

## How it fits the larger project

It produces the Simulated Experiments BayesFlow trains on (step C3 of [issue #12](https://github.com/opherdonchin/MotorAdpatationSBI/issues/12)). It uses [[Code-one-state-model]] and [[Code-visuomotor-adaptation-designs]] only through their names. Terms: [[Concept-vocabulary]].

## Invariants and pitfalls

- **Only this module touches the files.** If notebooks start reading `sittings.npz` directly, the format can no longer change freely.
- **Row order ties the two files together:** hidden states in `ground_truth.npz` are in exactly the row order of `sittings.npz`.
- **Analyses read Sittings only.** `load_ground_truth` is for Checks.
- **Size:** about 12 MB of Sittings per 1,000 Sittings, and as much again for Ground Truth. Large training sets may need another route ([issue #23](https://github.com/opherdonchin/MotorAdpatationSBI/issues/23)).
