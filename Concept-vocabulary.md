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

```mermaid
flowchart TB
    subgraph DEF["Definitions: what we believe (mathematics, cannot be run)"]
        direction LR
        Prior
        SD["Schedule Design"]
        Model
        IM["Inference Method"]
    end
    subgraph RUN["Runnables: what we run (code, can be Checked)"]
        direction LR
        PS["Prior Sampler"]
        SG["Schedule Generator"]
        Sim["Simulator"]
        LF["Likelihood Function"]
        IE["Inference Engine"]
    end
    subgraph DATA["Data: what happened"]
        direction LR
        Theta["parameter values"]
        Sched["Schedule"]
        Sit["Sittings"]
        GT["Ground Truth"]
        Exp["Experiment"]
    end
    Prior -.-> PS
    SD -.-> SG
    Model -.-> Sim
    Model -.-> LF
    IM -.-> IE
    PS --> Theta
    SG --> Sched
    Theta --> Sim
    Sched --> Sim
    Sim --> Sit
    Sim --> GT
    Sched --> Exp
    Sit --> Exp
    Exp -->|Analysis| IE
    IE --> Post["posterior"]
    Post --> Check
    GT --> Check
```

Dashed arrows: a Definition is made runnable by a Runnable. Solid arrows: what goes in and
what comes out. The picture shows a Simulated Experiment; in an Actual Experiment the
Sittings come from people, and there is no Ground Truth. Here the Check compares the
posterior with the Ground Truth; a Check can also compare any Runnable's output with an
independent calculation.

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
