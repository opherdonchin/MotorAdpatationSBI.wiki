| | |
|---|---|
| **Kind** | concept |
| **Status** | draft |

How BayesFlow gets simulated Sittings from our code: what `bf.make_simulator` wraps, who calls the result and when, and what the arrays it returns look like. Only what we use; this is not the full interface. Described from the source of BayesFlow 2.0.14, the pinned version.

## The idea

**What BayesFlow means by a simulator.** An object with one method that matters:

```python
batch = simulator.sample(n)
```

It returns `n` simulated cases as a dict of NumPy arrays, in which the first axis of every array has length `n`: row `i` of every array belongs to case `i`. For us a case is one Sitting together with the parameter values that produced it.

**What `make_simulator` does.** It turns a plain function of ours into such an object:

```python
simulator = bf.make_simulator(sample_batch, is_batched=True)
```

Nothing is simulated at this point. With `is_batched=True`, the wrapper is as thin as can be: `simulator.sample(n)` calls `sample_batch((n,))` and hands back whatever it returns, unchanged and unchecked. (The argument arrives as a tuple, `(n,)`, a "batch shape", which is why our function begins with `n = batch_shape[0]`.)

### What our function returns

For `n` Sittings on a Schedule of `T` Trials:

| Key | Shape | Type | Row `i` is |
|---|---|---|---|
| `p` | `(n, T)` | float32 | the perturbation on each Trial (the same in every row: one Schedule) |
| `v` | `(n, T)` | float32 | the vision flag on each Trial (the same in every row) |
| `y` | `(n, T)` | float32 | the movements of Sitting `i` |
| `A`, `B`, `sigma_eta`, `sigma_epsilon` | `(n, 1)` each | float32 | the parameter value that produced Sitting `i` |

`T` is whatever the Schedule drawn for that call happens to have, so it differs from call to call. Within one call it is the same for all rows; that is what lets the Sittings be one array (see [[Concept-summary-networks]], *Sittings of different lengths*).

The names are ours. BayesFlow attaches no meaning to them; the adapter, defined next to the networks, says which keys go to which network.

### Who calls it, and when

| Caller | Call | When | What for |
|---|---|---|---|
| we, in the notebook | `simulator.sample(300)` | once, before training | the validation batch |
| BayesFlow, inside `workflow.fit_online(...)` | `simulator.sample(32)` | once for every training step: 300 times per epoch, 30,000 times in all | a fresh training batch |

In training, each batch goes straight from the simulator through the adapter to the networks and is then thrown away. Nothing is kept, so no Sitting is used twice.

The test Experiment does not go through the simulator object at all: it is made by calling our `simulate_experiment` directly, saved, and loaded again like any Experiment.

### Three things that are easy to get wrong

- **The function is given no random generator.** BayesFlow calls it with the batch shape and nothing else. Ours therefore uses a generator stream defined in the notebook (`rng_batches`), and every call advances it. The order of calls matters for reproducibility: the validation batch is drawn first, then the training batches.
- **Nothing is checked.** If the function returned arrays of the wrong shape or type, the error would appear later, inside the adapter or a network, and would be harder to read.
- **`n` is BayesFlow's choice, not ours.** The function must honour whatever `n` it is asked for (32 in training, 300 for validation).

### Forms of `make_simulator` we do not use

- **`is_batched=False`** (the default): BayesFlow calls the function `n` times, once per case, and stacks the results. Each Sitting would then get its own Schedule and length, and the stacking would fail.
- **A list of functions**, typically a prior and an observation model, where each function's outputs are passed by name to the next. This is BayesFlow's usual style. Why we give it one function instead is the next section.

### Prior and Simulator: separate in the Model, joined before BayesFlow

Two different things are true, at two levels.

**In our code the Prior Sampler and the Simulator are separate functions.** A Model module provides `sample_prior(rng, size, prior)`, which draws parameter values, and `simulate_sitting(rng, theta, schedule)`, which turns one set of parameter values and one Schedule into a Sitting ([decision 0006](https://github.com/opherdonchin/MotorAdpatationSBI/blob/main/docs/decisions/0006-models-tasks-and-designs.md); [[Code-one-state-model]]). They are separate because the Simulator has to work with parameter values from anywhere: a different Prior, fixed values in a test, or draws from a posterior when we come to simulate what a fitted Model predicts.

**BayesFlow is given the two already joined, as one function.** `sample_batch` calls `simulate_experiment` ([[Code-experiments]]), which calls the Prior Sampler, the Schedule Generator and the Simulator in turn. We could have handed BayesFlow the two functions as a list. We did not, for two reasons:

- **The Schedule comes in between, and BayesFlow's list has no place for it.** A Sitting needs parameter values *and* a Schedule, and the Schedule must be drawn once and shared by all the Sittings of a batch. In the list form BayesFlow decides how the functions are called for a batch; doing it ourselves in one function is what lets us say "one Schedule, `n` parameter draws, `n` Sittings".
- **One route for all simulated data.** The test Experiment is made by `simulate_experiment` too. Training batches and test Sittings therefore come from the same code, with the same Prior, Schedule Design and Simulator, and cannot drift apart.

Nothing is lost by this for a posterior network: BayesFlow never needs the Prior on its own, only pairs of parameter values and Sittings.

## Why we need it

It is the one point where BayesFlow's training loop meets our Simulator. The shapes in the table above are the contract between the two: the adapter and the networks are built to them.

## Where it appears

- The notebook [one_state_posterior.ipynb](https://github.com/opherdonchin/MotorAdpatationSBI/blob/main/notebooks/one_state_posterior.ipynb), step 1 (`#[sample-batch]`, `#[make-simulator]`) and step 4 (`#[fit]`).
- The function underneath: `simulate_experiment`, [[Code-experiments]].
- What reads the arrays: [[Concept-summary-networks]].

## Sources

- BayesFlow 2.0.14 source: `bayesflow/simulators/make_simulator.py`, `simulators/lambda_simulator.py`, `datasets/online_dataset.py`.
