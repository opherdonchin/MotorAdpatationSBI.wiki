| | |
|---|---|
| **Kind** | code |
| **Status** | needs-review |
| **Covers** | `src/motor_sbi/experiments.py` |
| **As of** | `ea6ad74` |

*One of the descriptions of the one-state Model (simulating and storing Experiments). How they fit together: [[Guide-one-state-model]].*

## What it does

The first piece of the framework: it makes, saves and loads Experiments for any Model.

- **`simulate_experiment(rng, model, prior, schedule_generator, schedule_design, n_sittings, n_sittings_per_schedule=1)`** gives each Sitting its own parameter values (from the Model's Prior Sampler), a Schedule (from the Schedule Generator) and its Observations (from the Model's Simulator). It returns the Sittings and, separately, their Ground Truth.
  - By default every Sitting has its own Schedule.
  - With `n_sittings_per_schedule=k`, a new Schedule is drawn only every `k` Sittings, so successive groups of `k` Sittings share one. Each Sitting still has its own parameter values.
- **`save_experiment`** writes an Experiment to a folder; **`load_sittings`** and **`load_ground_truth`** read it back.

## How and why

- **It knows no Model.** It uses only the names every Model module provides ([decision 0006](https://github.com/opherdonchin/MotorAdpatationSBI/blob/a9c7f3d/docs/decisions/0006-models-tasks-and-designs.md)), and the Schedule Generator is handed to it as an argument. A test runs it on a made-up one-parameter Model.
- **Sittings that share a Schedule,** [L121-L130](https://github.com/opherdonchin/MotorAdpatationSBI/blob/ea6ad74/src/motor_sbi/experiments.py#L121-L130). Sittings on one Schedule have the same length, so they stack into one array without padding. That is how the posterior network is trained (32 Sittings per Schedule) and tested (10 per Schedule): [[Code-one-state-posterior]], and *Sittings of different lengths* in [[Concept-summary-networks]].
- **Three random streams,** [L121](https://github.com/opherdonchin/MotorAdpatationSBI/blob/ea6ad74/src/motor_sbi/experiments.py#L121): parameters, Schedules and the Simulator's noise each get their own, so changing the Schedule Design does not change the parameter draws.
- **Ground Truth apart.** A Sitting holds only Conditions and Observations. The parameter values and hidden states go into a separate list, and on disk into a separate file, so that an Analysis cannot see them by accident.
- **On disk,** [docstring, L7-L49](https://github.com/opherdonchin/MotorAdpatationSBI/blob/ea6ad74/src/motor_sbi/experiments.py#L7-L49): a folder with three files.
  - `sittings.npz` is one long table with a row per Trial.
  - `ground_truth.npz` holds the parameter values per Sitting and the hidden states per Trial, in the same row order.
  - `record.json` says what produced it, including seed and commit.

  The format is provisional, and only this module reads or writes it.

## How it fits the larger project

It produces every simulated Sitting: the batches BayesFlow trains on, which are used once and not saved, and the saved Simulated Experiments that Engines are tested on (step C3 of [issue #12](https://github.com/opherdonchin/MotorAdpatationSBI/issues/12)). It uses [[Code-one-state-model]] and [[Code-visuomotor-adaptation-designs]] only through their names. Terms: [[Concept-vocabulary]].

## Invariants and pitfalls

- **Only this module touches the files.** If notebooks start reading `sittings.npz` directly, the format can no longer change freely.
- **Row order ties the two files together:** hidden states in `ground_truth.npz` are in exactly the row order of `sittings.npz`.
- **Analyses read Sittings only.** `load_ground_truth` is for Checks.
- **`n_sittings_per_schedule` must divide `n_sittings`;** otherwise the function raises. With the default of 1 the random draws are exactly what they were before the argument existed.
- **Sittings that share a Schedule hold the same arrays, not copies.** Changing one Sitting's Schedule array in place changes it for the whole group.
- **Size:** about 12 MB of Sittings per 1,000 Sittings, and as much again for Ground Truth. Large training sets may need another route ([issue #23](https://github.com/opherdonchin/MotorAdpatationSBI/issues/23)).
