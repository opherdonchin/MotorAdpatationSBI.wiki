| | |
|---|---|
| **Kind** | concept |
| **Status** | draft |

This page summarizes the project's vocabulary in plain words. The authoritative
definitions are in [docs/glossary.md](https://github.com/opherdonchin/MotorAdpatationSBI/blob/main/docs/glossary.md);
if this page and the glossary disagree, the glossary wins and the disagreement is worth
a conversation.

## The idea

We separate three kinds of thing.

**What happened (data).** A subject sits down for one session: that is a **Sitting**.
Each movement is a **Trial**. What the experimenter set before a Trial (the perturbation,
whether the cursor was visible) is its **Condition**, and the Conditions of a whole
Sitting are its **Schedule**. **Blocks** are convenient groupings of Trials; they help
design and describe Schedules but are not part of them. A set of Schedules and the
Sittings done on them is an **Experiment**, either **Actual** (people) or **Simulated**
(code). A Simulated Experiment also has a **Ground Truth**: the parameter values and
hidden states that produced it, kept apart so that analyses cannot peek.

**What we believe (Definitions).** A **Model** says how movements arise from a Schedule
given parameters. A **Prior** says which parameter values we consider plausible, for a
particular use. A **Schedule Design** is the rule for making Schedules. An **Inference
Method** is a way to get from Sittings back to parameters. These are mathematics: they
cannot be run, so they cannot be checked directly.

**What we run (Runnables).** Each Definition is made concrete by code with stated inputs
and outputs: a **Simulator** and a **Likelihood Function** for a Model, a **Prior
Sampler** for a Prior, a **Schedule Generator** for a Schedule Design, and an **Inference
Engine** for an Inference Method. One Definition can have several Runnables (two
parameterizations of a PyMC model are two Inference Engines of one method). Only
Runnables can be **Checked**: compared with a result obtained independently of them.

An **Analysis** is running an Inference Engine on an Experiment.

Capitalized words are technical terms; lower case is ordinary language.

## The picture

The workflow of a Simulated Experiment, read from top to bottom. The Runnables are the spine.

| Colour and shape | Kind | Meaning |
|---|---|---|
| orange, rounded | Definition | what we believe: mathematics, cannot be run |
| blue, box | Runnable | what we run: code, can be Checked |
| green, slanted | Data | what goes in and comes out |
| purple, hexagon | Check | a comparison with an independent result |

Thick arrows are the workflow: data into a Runnable, data out. Dashed arrows say which
Definition a Runnable makes runnable. In an Actual Experiment the top half is replaced
by people: the Sittings arrive without a Simulator and without a Ground Truth. The Check
shown compares the posterior with the Ground Truth; a Check can also compare any
Runnable's output with an independent calculation.


```mermaid
flowchart TB
    Prior(["Prior"]):::definition
    SD(["Schedule Design"]):::definition
    PS["Prior Sampler"]:::runnable
    SG["Schedule Generator"]:::runnable
    Theta[/"parameter values"/]:::data
    Sched[/"Schedule"/]:::data
    Model(["Model"]):::definition
    Sim["Simulator"]:::runnable
    GT[/"Ground Truth"/]:::data
    Exp[/"Experiment: Schedules and Sittings"/]:::data
    IM(["Inference Method"]):::definition
    LF["Likelihood Function"]:::runnable
    IE["Inference Engine"]:::runnable
    Post[/"posterior"/]:::data
    Check{{"Check"}}:::check

    Prior -.-> PS
    SD -.-> SG
    PS ==> Theta
    SG ==> Sched
    Theta ==> Sim
    Sched ==> Sim
    Model -.-> Sim
    Model -.-> LF
    Sim ==> Exp
    Sim --> GT
    IM -.-> IE
    LF -->|"used by exact Engines"| IE
    Exp ==>|"Analysis"| IE
    IE ==> Post
    Post --> Check
    GT --> Check

    classDef definition fill:#fde9c8,stroke:#b26a00,color:#3d2600
    classDef runnable fill:#cfe3ff,stroke:#1f5fbf,color:#0b2a5c,stroke-width:2px
    classDef data fill:#d9f2d9,stroke:#2e7d32,color:#123d14
    classDef check fill:#f3d6f5,stroke:#7b1fa2,color:#3a0f4d
```


## Why we need it

The words *model*, *experiment*, *study* and *analysis* were being used loosely, and that
hid real distinctions: between a model and the priors used with it, between the rules for
schedules and a particular schedule, between a method and a specific runnable version of
it. Only runnable things can be checked, so being clear about what is a Runnable says
what our Checks are about.

## Where it appears

- How the repository is laid out (`data/actual`, `data/simulated`, `outputs/`):
  [AGENTS.md](https://github.com/opherdonchin/MotorAdpatationSBI/blob/main/AGENTS.md),
  *Where things live*.
- The one-state Model and the work done with it:
  [docs/models/one_state.md](https://github.com/opherdonchin/MotorAdpatationSBI/blob/main/docs/models/one_state.md).

## Sources

Agreed in chat on 2026-10-03 and merged in PR #19.
