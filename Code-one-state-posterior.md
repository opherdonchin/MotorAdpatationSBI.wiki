| | |
|---|---|
| **Kind** | code |
| **Status** | draft |
| **Covers** | `notebooks/one_state_posterior.ipynb` |
| **As of** | `eb5e66b` |

*What `y` is (the error) follows [pull request #35](https://github.com/opherdonchin/MotorAdpatationSBI/pull/35), which is not merged yet. The links and the commit above move to `main` when it is.*

*One of the descriptions of the one-state Model (the notebook that uses the other three). How they fit together: [[Guide-one-state-model]].*

## What it does

The finalized notebook [one_state_posterior.ipynb](https://github.com/opherdonchin/MotorAdpatationSBI/blob/eb5e66b/notebooks/one_state_posterior.ipynb) trains and checks our first Inference Engine, `posterior_random_blocks`: a BayesFlow posterior network that takes one Sitting of the one-state Model, at its full length, and gives draws from the posterior of `(A, B, sigma_eta, sigma_epsilon)`.

It runs top to bottom in about 1.3 hours on an 8 GB graphics card, nearly all of it training. It is organized as nine steps, each of which says what it takes, does and gives.

| Step | Cells | Takes | Gives |
|---|---|---|---|
| 1. Simulate batches | `#[sample-batch]`, `#[make-simulator]` | Prior, Schedule Design | a simulator BayesFlow can call; the validation batch |
| 2. Route the arrays | `#[adapter]` | a batch | `summary_variables` (n, T, 3) and `inference_variables` (n, 4) |
| 3. Build the Engine | `#[workflow]` | simulator, adapter | two untrained networks in a workflow |
| 4. Train | `#[fit]`, `#[save-record]` | the workflow | the trained Engine on disk, its loss history and record |
| 5. Check 1 | `#[check-training]` | loss history | has training converged? |
| 6. Test Experiment | `#[simulate-test]`, `#[load-test]` | Prior, Schedule Design | a saved Simulated Experiment: 30 Schedules, 10 Sittings each |
| 7. Draw | `#[sample-test]` | Engine, test Sittings | 1,000 posterior draws per Sitting |
| 8. Checks 2 to 4 | `#[check-diagnostics]`, `#[check-offset]`, `#[check-length]` | draws, true values | calibration, recovery, contraction; offset and coverage; by Sitting length |
| 9. Use | `#[example]` | Engine, one Sitting | the joint posterior for that Sitting |

The result, in the notebook's `#[results]` and on the [model page](https://github.com/opherdonchin/MotorAdpatationSBI/blob/eb5e66b/docs/models/one_state.md): all four parameters are recovered well and calibration passes, narrowly for `B`.

## How and why

- **One Schedule per batch, so nothing is padded.** `sample_batch` asks [[Code-experiments]] for `n` Sittings on a single Schedule and stacks them into arrays of shape (n, T). T differs from batch to batch. Why not padding: *Sittings of different lengths* in [[Concept-summary-networks]]. How BayesFlow calls the function: [[Concept-bayesflow-make-simulator]].
- **Training Schedules are cut to a multiple of 25 Trials.** JAX compiles the training step again for every new array shape, which takes about 4.5 seconds against 0.12 for a step. Cutting limits the number of distinct lengths. Test Schedules are not cut.
- **Training Sittings are simulated as needed and never saved.** Every training step gets a fresh batch (`fit_online`), 960,000 Sittings in all, none used twice. This is why there is no overfitting to look for.
- **The adapter** names what goes where. `p`, `v` and `y` become one array for the summary network. The parameters become one array for the inference network, after `A` and `B` are moved from (0, 1) and the two noises from (0, ∞) to unbounded scales. BayesFlow undoes these moves when it returns draws.
- **The two networks** are BayesFlow's at their base size: a `TimeSeriesNetwork` giving 12 summary numbers ([[Concept-summary-networks]]) and a flow-matching network ([[Concept-flow-matching]]). The choice is [decision 0007](https://github.com/opherdonchin/MotorAdpatationSBI/blob/eb5e66b/docs/decisions/0007-summary-network-for-sittings.md).
- **The test Experiment goes by way of the disk.** It is simulated, saved, and loaded again the way an Actual Experiment would be, so the Engine sees only Sittings, and only the Checks read the true values.
- **Each Check says what was seen.** After the output of each Check, and of the example, a cell headed *What we saw* (`[saw-training]`, `[saw-diagnostics]`, `[saw-offset]`, `[saw-length]`, `[saw-example]`) says where to look in the output, what the run showed, and the verdict. These cells are written by hand for one run and must be rewritten when the notebook is run again.
- **The Checks** are BayesFlow's default diagnostics, plus one small table of our own (`#[check-offset]`) that says how large a calibration failure is and in which direction.

## How it fits the larger project

It is step C3b of [issue #12](https://github.com/opherdonchin/MotorAdpatationSBI/issues/12): the first evidence that the round trip from simulated Sittings to parameters works for our simplest Model. It does not show that the posteriors are *correct*; that needs an exact reference (stage 2 of the same issue). It uses [[Code-one-state-model]], [[Code-visuomotor-adaptation-designs]] and [[Code-experiments]]. Background: [[Concept-amortized-inference]]. Terms: [[Concept-vocabulary]].

## Invariants and pitfalls

- **The text states numbers from one run.** `#[results]` and the model page quote this run's outputs. Rerunning the notebook changes them slightly (see below), and the text must be rewritten with it.
- **Runs with the same seed differ.** Training on a graphics card is not reproducible bit for bit. Three runs gave Log Gamma for `B` of -3.2, 1.5 and 0.5: one narrow failure of calibration and two passes. A single verdict near the edge of the band is not settled.
- **The order of the random draws matters.** `sample_batch` uses the notebook's `rng_batches` stream, which BayesFlow does not know about. The validation batch is drawn first, then the training batches. The test Experiment has its own stream, so it is the same however long training runs.
- **The Sittings are not rescaled before the summary network.** Only the parameters are standardized (`standardize="inference_variables"`). This works because errors and perturbations are already of order 1 in our units; a Task in other units would need a look.
- **`TimeSeriesNetwork` ignores a padding mask without saying so.** If batches are ever padded, the padding will be read as data.
- **Running the notebook overwrites the saved Engine** in `outputs/one_state/engines/posterior_random_blocks/`.
- **The validation batch is on one Schedule,** so the level of the validation loss need not match the training loss; only its trend is meaningful.
