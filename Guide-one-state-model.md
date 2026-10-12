| | |
|---|---|
| **Kind** | guide |
| **Status** | draft |

The one-state Model is described in several places, each for a different purpose. This page says which is which, how they depend on each other, and in what order to read them.

## The pieces and how they relate

```
decision 0005  ──────────►  docs/models/one_state.md  ◄────────── decision 0006
(why this Model,            (the Model page: equations,           (where code lives:
 Prior, Schedules)           derived properties, results)          designs / models / motor_sbi)
                                      │ describes
          ┌───────────────────────────┼─────────────────────────────┐
          ▼                           ▼                             ▼
 src/designs/                  src/models/one_state.py      src/motor_sbi/experiments.py
 Task + Schedule Generator     Prior Sampler + Simulator    simulate / save / load an Experiment
 Code-visuomotor-              Code-one-state-model         Code-experiments  
   adaptation-designs                 │                             │
          └────── a Schedule ────────►│◄──── calls the Model ───────┘
                                      ▼
                    notebooks/one_state_posterior.ipynb
                    trains and checks the Inference Engine
                    Code-one-state-posterior
```

| Where | What it is | It is the place for | Status in the wiki |
|---|---|---|---|
| [decision 0005](https://github.com/opherdonchin/MotorAdpatationSBI/blob/main/docs/decisions/0005-one-state-model-published-form.md) | a decision record | **why**: the choice of Model, Prior and Schedule Design, and the alternatives | (repo) |
| [decision 0006](https://github.com/opherdonchin/MotorAdpatationSBI/blob/main/docs/decisions/0006-models-tasks-and-designs.md) | a decision record | **why** the code is split into Task, design, Model and framework | (repo) |
| [docs/models/one_state.md](https://github.com/opherdonchin/MotorAdpatationSBI/blob/main/docs/models/one_state.md) | the Model page | **what**: the equations, derived properties, and every result obtained with the Model. The authoritative description | (repo) |
| [[Code-visuomotor-adaptation-designs]] | code page | the Task (what a Schedule and a Sitting hold) and the Schedule Generator | draft |
| [[Code-one-state-model]] | code page | the Prior Sampler and the Simulator | understood |
| [[Code-experiments]] | code page | running the Simulator for many Sittings, and the files of an Experiment | needs-review |
| [[Code-one-state-posterior]] | code page | the finalized notebook, step by step | draft |

How they depend on each other:

- **The decisions come first and do not change** (a change is a new record). The Model page restates their content and is kept up to date with the code; when the two differ, the Model page describes what the code does now and the decision says what was decided then.
- **The Task belongs to the design, not the Model.** `src/designs/` says that a Schedule holds `p` and `v` and a Sitting adds `y`. The Model module names the Task it is written for (`TASK`) and never defines those names itself. A second Model of the same Task (the two-state Model) reuses the designs unchanged.
- **The Model module knows nothing about Experiments.** It draws parameters and simulates Sittings on one Schedule. `motor_sbi/experiments.py` puts Schedule Generator, Prior Sampler and Simulator together, for any Model, and is the only code that reads or writes Experiment files.
- **The notebook uses all three** and adds the networks. Its results are copied to the Model page, which is where to look for them.
- **The wiki pages are never the source.** Each code page restates one module at one commit (`As of`).

## Reading order

1. [[Concept-vocabulary]]: the terms (Task, Schedule, Sitting, Model, Prior, Simulator, Experiment, Inference Engine, Check), with the diagram of the whole workflow.
2. [The Model page](https://github.com/opherdonchin/MotorAdpatationSBI/blob/main/docs/models/one_state.md), section *The Model*: the equations.
3. [[Code-visuomotor-adaptation-designs]], then [[Code-one-state-model]]: a Schedule, then a Sitting simulated on it.
4. [[Code-experiments]]: many Sittings, and how they are stored.
5. [[Concept-amortized-inference]], then [[Code-one-state-posterior]]: the Inference Engine and its Checks. Background for its networks: [[Concept-summary-networks]], [[Concept-gru]], [[Concept-flow-matching]].
6. [The Model page](https://github.com/opherdonchin/MotorAdpatationSBI/blob/main/docs/models/one_state.md), section *Experiments, Inference Engines and Analyses*: the results.

## The two-state Model

It has the same pieces in the same places, with one difference in convention to watch: its recorded `y` is the error, while the one-state Model's `y` is still the movement ([issue #34](https://github.com/opherdonchin/MotorAdpatationSBI/issues/34)). The pieces: [[Concept-two-state-model]] for the ideas, decision 0008, a Model page and a Model module, with the designs and `experiments.py` shared.
