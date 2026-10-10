| | |
|---|---|
| **Kind** | concept |
| **Status** | understood |

Background for step C3b of [issue #12](https://github.com/opherdonchin/MotorAdpatationSBI/issues/12): what a BayesFlow posterior network is, what it is trained to do, and how we will know whether to believe it. Terms as in [[Concept-vocabulary]].

## The idea

**The usual way.** To get the posterior of a Model's parameters for one Sitting, we write the likelihood and run a sampler (MCMC) on that Sitting. Every new Sitting means running the sampler again, and we need a likelihood we can compute.

**The amortized way.** We train a neural network once, on simulated Sittings, to do the whole job: *Sitting in, posterior draws out*. Afterwards, the posterior for any new Sitting takes a fraction of a second, and no likelihood is ever written down. The cost of inference is paid up front, in training, and then spread ("amortized") over every Sitting we analyse later.

**What the network sees in training.** Each training example is a pair made by the Simulator:

1. parameter values $\theta$ drawn from the Prior;
2. a Sitting simulated with those values on a Schedule from the Schedule Design.

The network is shown the Sitting and asked to produce a probability distribution over $\theta$. It is rewarded when that distribution puts high probability on the $\theta$ that actually produced the Sitting. Over many pairs, the best it can do is to output the true posterior $p(\theta \mid \text{Sitting})$: no other answer scores better on average. That is the whole principle. It is a consequence of the scoring rule, not of anything specific to neural networks.

**Two networks in a row.**

- The **summary network** reads the Sitting, Trial by Trial (the perturbation, the vision flag and the movement on each), and compresses it into a short vector of numbers: learned summary statistics. This is what lets Sittings of different lengths be handled by one network. Nobody tells it which statistics to compute; it learns the ones that help predict the parameters. For our Model we would expect it to discover things like how fast the movement follows a perturbation, how variable it is, and how correlated successive movements are.
- The **inference network** takes that summary vector and turns it into a distribution over the parameters, from which we can draw as many posterior samples as we like.

**In symbols.** With $s = h_\psi(\text{Sitting})$ the summary and $q_\phi(\theta \mid s)$ the distribution the inference network outputs, training adjusts $\phi$ and $\psi$ to make

```math
\mathbb{E}_{\theta \sim \text{Prior},\ \text{Sitting} \sim \text{Simulator}(\theta)} \left[ -\log q_\phi\left(\theta \mid h_\psi(\text{Sitting})\right) \right]
```

as small as possible.

**The loss we use.** That formula is the loss of one kind of inference network, the coupling flow. We use BayesFlow's default, **flow matching**, which minimizes a [[different loss function|Concept-bayesflow-loss-functions]]: a squared error on a velocity, not a log probability. It has the same optimum, the true posterior, so everything above still holds. Two practical differences follow: the loss does not approach zero even for a perfect network, and drawing posterior samples takes many passes through the network.

## What it does and does not promise

- **It is an approximation.** A network that is too small, trained too briefly, or on too few simulations gives a posterior that is too wide, too narrow or shifted. Nothing in training tells us which.
- **It only knows the world it was trained on.** The posterior it gives is for *our* Prior and for Sittings like those of *our* Schedule Design. Outside that range (a parameter value the Prior makes very unlikely, a Schedule unlike any it saw) its answers are not to be trusted.
- **It cannot be better than the data.** If a Sitting does not determine a parameter, the right answer is a wide posterior, close to the Prior. A good network reproduces that; it does not sharpen it.

## How we check it

Because everything is simulated, we know the true parameter values of every test Sitting (its Ground Truth), so the network can be checked directly, with BayesFlow's own tools:

- **Recovery.** For held-out simulated Sittings, plot the posterior's centre against the true value. Points near the diagonal mean the parameter is recovered; a flat cloud means the data (or the network) say little about it.
- **Calibration.** Over many test Sittings, the true value should fall inside the network's 50% interval half the time, inside its 90% interval nine times in ten, and so on. This is simulation-based calibration, the Check that the stated uncertainty is honest. Of the two, calibration matters more: a narrow but miscalibrated posterior is worse than a wide, honest one.
- **Contraction.** How much narrower the posterior is than the Prior: the direct measure of how much a Sitting tells us about each parameter.

These Checks tell us the network is self-consistent. They do not tell us it equals the exact posterior for a given Sitting; that needs an independent calculation, which is stage 2 of issue #12.

## Why we need it

The project's aim is inference for Models whose likelihood cannot be written down (COIN-class). Amortized inference needs only a Simulator. The one-state Model is the test case precisely because its likelihood *can* be written down, so the learned answer can later be compared with the exact one.

## Where it appears

- Simulated Experiments for training: [[Code-experiments]].
- The Simulator and Prior: [[Code-one-state-model]]; the Schedules: [[Code-visuomotor-adaptation-designs]].
- How the summary network reads a Sitting: [[Concept-summary-networks]]; what the inference network minimizes: [[Concept-bayesflow-loss-functions]].
- The posterior network itself: [one_state_posterior.ipynb](https://github.com/opherdonchin/MotorAdpatationSBI/blob/sbi/one-state-posterior/notebooks/one_state_posterior.ipynb) ([pull request #24](https://github.com/opherdonchin/MotorAdpatationSBI/pull/24), not yet merged).

## Sources

- Radev et al. (2020), "BayesFlow: Learning complex stochastic models with invertible neural networks", IEEE TNNLS.
- Talts et al. (2018), "Validating Bayesian inference algorithms with simulation-based calibration", arXiv:1804.06788.
- BayesFlow documentation: https://bayesflow.org
