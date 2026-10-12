# MotorAdpatationSBI — understanding map

This wiki records what Opher understands about the project. Claude drafts pages; Opher
edits them. A page is `understood` only when Opher says so.

- **[[Status board|Status-board]]** — every page by status, and which code has changed
  since its page was written.
- How the map works (page kinds, statuses, who writes):
  [docs/process.md, *Understanding map*](https://github.com/opherdonchin/MotorAdpatationSBI/blob/main/docs/process.md#understanding-map).

## Guides

Reading paths through the pages.

- [[Guide-one-state-model]] — the descriptions of the one-state Model, how they relate, and a reading order.

## Process

How we work and how the tooling works. None yet.

## Code

- [[Code-environment]] — the pixi environment and its smoke tests.
- [[Code-process-scripts]] — the two scripts and three hooks behind the working process.
- [[Code-one-state-model]] — the one-state Model: its parameters, Prior Sampler and Simulator.
- [[Code-visuomotor-adaptation-designs]] — the visuomotor adaptation Task and its Schedule Generator.
- [[Code-experiments]] — simulating, saving and loading Experiments for any Model.
- [[Code-one-state-posterior]] — the finalized notebook that trains and checks the first Inference Engine, step by step.

## Concepts

- [[Concept-vocabulary]] — the project's terms in plain words.
- [[Concept-two-state-model]] — the two-state Model: why it does not contain the one-state Model, how its parameters are represented, how its Prior keeps the states apart.
- [[Concept-amortized-inference]] — what a BayesFlow posterior network is trained to do, and how it is checked.
- [[Concept-summary-networks]] — how the transformer and recurrent summary networks read a Sitting, and what choosing one decides.
- [[Concept-bayesflow-loss-functions]] — what each BayesFlow inference network minimizes; why flow matching's loss is not a log probability.
- [[Concept-gru]] — the gated recurrent unit: a recurrence whose retention is computed from the data.
- [[Concept-flow-matching]] — how the inference network produces posterior draws, in terms of distributions and compared with MCMC; what its loss does and does not say.
- [[Concept-bayesflow-make-simulator]] — how BayesFlow asks our code for batches of Sittings, and the shapes it gets back.

## Resources

Background sources. None yet (see
[issue #2](https://github.com/opherdonchin/MotorAdpatationSBI/issues/2)).
