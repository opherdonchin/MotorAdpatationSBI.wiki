| | |
|---|---|
| **Kind** | code |
| **Status** | needs-review |
| **Covers** | `src/models/one_state.py` |
| **As of** | `042f451` |

*What `y` is (the error) follows [pull request #35](https://github.com/opherdonchin/MotorAdpatationSBI/pull/35), which is not merged yet. The links and the commit above move to `main` when it is.*

*Set to `needs-review` by Claude on 2026-10-12: Opher had confirmed this page, and two bullets under* How and why *and one under* Invariants and pitfalls *have changed since.*

*One of the descriptions of the one-state Model (the Prior Sampler and the Simulator). How they fit together: [[Guide-one-state-model]].*

## What it does

An implementation of [the one-state Model of visuomotor adaptation](https://github.com/opherdonchin/MotorAdpatationSBI/blob/042f451/docs/models/one_state.md) (van der Vliet et al. 2018; [decision 0005](https://github.com/opherdonchin/MotorAdpatationSBI/blob/042f451/docs/decisions/0005-one-state-model-published-form.md)) as code.

- **`TASK`** is the Task the Model is written for, the visuomotor adaptation Task: Schedules hold `p` and `v`, and Sittings add `y`.
- **`PARAMETERS`** lists `A`, `B`, `sigma_eta` and `sigma_epsilon`. This is the order of the columns of a parameter vector `theta`.
- **`sample_prior(rng, size, prior)`** (the Prior Sampler) draws `size` parameter vectors from the Prior whose constants are in the dict `prior`.
- **`simulate_sitting(rng, theta, schedule, size=())`** (the Simulator) runs the Model forward over a Schedule. It returns the Observations (`{"y": ...}`) and, separately, the Ground Truth (the parameter values and the hidden plans `x`). With `size`, many Sittings sharing `theta` and the Schedule are simulated at once.

## How and why

- **The recursion,** [L98-L107](https://github.com/opherdonchin/MotorAdpatationSBI/blob/042f451/src/models/one_state.py#L98-L107), is the Model's equations, Trial by Trial. The first plan is drawn with the planning noise. On each Trial:
  - the error `y` is the plan plus the perturbation plus execution noise (so the movement is `y - p`);
  - the next plan keeps a fraction `A` of this one, corrects a fraction `B` of the error when the cursor is visible (`v = 1`), and adds planning noise.

  The error on each Trial is recorded as the Observation `y`, and the plan for the Ground Truth.
- **The Prior,** [L146-L168](https://github.com/opherdonchin/MotorAdpatationSBI/blob/042f451/src/models/one_state.py#L146-L168): four independent normals on unbounded scales, pushed through `expit` (for `A`, `B`) and `exp` (for the noises). The planning noise is the execution noise times a ratio, so its Prior comes through that ratio.
- **Why whole Sittings:** each Model simulates a whole Sitting so that it can vectorize as suits it ([decision 0006](https://github.com/opherdonchin/MotorAdpatationSBI/blob/042f451/docs/decisions/0006-models-tasks-and-designs.md)).

## How it fits the larger project

The Simulator and Prior Sampler produce the Simulated Experiments on which BayesFlow will be trained (step C3 of [issue #12](https://github.com/opherdonchin/MotorAdpatationSBI/issues/12)). The Schedules come from [[Code-visuomotor-adaptation-designs]]. The Model's equations and the Checks that confirm the Simulator are on the [model page](https://github.com/opherdonchin/MotorAdpatationSBI/blob/042f451/docs/models/one_state.md). Terms: [[Concept-vocabulary]].

## Invariants and pitfalls

- **`PARAMETERS` is the only place parameter order is defined.** `sample_prior` returns columns in that order and `simulate_sitting` unpacks `theta` in it.
- **Ground Truth stays apart from the Sitting.** Analyses must never be given it; only Checks.
- **`y` is the error, not the movement.** The learning term is `B y`, the same in every Model. The movement is `y - p`. (Until 2026-10-12 `y` was the movement; Sittings and Inference Engines saved before then are in the old convention.)
- **Sign convention:** the error is the movement plus the perturbation, so a learner moves towards `-p`, not `+p`, and the error goes towards 0 (not all the way: forgetting leaves `(1 - A) p / (1 - A + B)`).
- **Schedules must have exactly the Task's Conditions** (`p`, `v`). Anything else is rejected rather than ignored.
