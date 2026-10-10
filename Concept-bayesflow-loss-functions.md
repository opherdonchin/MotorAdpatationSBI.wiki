| | |
|---|---|
| **Kind** | concept |
| **Status** | draft |

What BayesFlow actually minimizes when it trains a posterior network, for each kind of inference network it offers. It follows [[Concept-amortized-inference]], which states the principle with one loss; this page says which loss each network really uses and why they lead to the same place. Described from the source of BayesFlow 2.0.14, the pinned version.

## The idea

Every inference network is given the summary $s$ of a Sitting and must represent a distribution $q(\theta \mid s)$ over the parameters. They differ in *how* they represent a distribution, and the loss follows from that. In every case the training pairs are the same (parameter values from the Prior, a Sitting simulated with them), and in every case the loss is smallest, on average, when $q$ is the true posterior. The summary network is trained by the same loss, through $s$.

### Coupling flow: the log probability itself

A coupling flow (a "normalizing flow") is an invertible function that turns the parameters into a standard normal variable. Because it is invertible, the probability it gives to any $\theta$ can be computed exactly, so the loss is simply

```math
-\log q(\theta \mid s)
```

the one written on [[Concept-amortized-inference]]. Sampling is one pass through the network. The price is that the network must be built from special invertible pieces, which limits its flexibility.

### Flow matching: a velocity (what we use)

Flow matching represents the distribution by a *motion*. Imagine a cloud of points drawn from a standard normal, each moving for one unit of time, so that at the end the cloud has the shape of the posterior. The network $u$ gives the velocity of a point: where it is, at what time, and for which Sitting.

Training needs no simulation of the motion. For each training pair, draw a noise point $z$ from the standard normal and a time $t$ between 0 and 1, place a point on the straight line from the noise to the true parameters, and ask the network for the velocity of that line:

```math
x_t = (1 - t)\, z + t\, \theta, \qquad \text{loss} = \left\lVert u(x_t,\ t,\ s) - (\theta - z) \right\rVert^2
```

Many straight lines pass through the same point at the same time, and the network can only give one answer there, so the best it can do is their average. The result that makes the method work (Lipman et al., 2023) is that moving the noise cloud with that *average* velocity carries it exactly onto the posterior.

Two consequences we will meet:

- **The loss is a squared error, not a log probability.** Its value says little by itself: it does not go to zero for a perfect network (the lines really do cross), and it cannot be compared with the loss of a coupling flow. What can be read from it is whether it has stopped falling and whether the validation loss follows the training loss.
- **Sampling costs many passes.** Drawing from the posterior means following the motion from time 0 to 1 by solving a differential equation, which takes many evaluations of the network for every draw. This is why the Checks take minutes although one evaluation takes a fraction of a millisecond.

(In BayesFlow, parameters are moved to unbounded scales and standardized before any of this, and $t$ is drawn somewhat more often near 0 than near 1.)

### Diffusion model: the noise

A diffusion model also moves a noise cloud onto the posterior, along a curved, noisy path instead of straight lines. Training adds a random amount of noise to the true parameters and asks the network to say what noise was added; the loss is the squared error of that guess. It is the same family as flow matching, with the same two consequences, and is recommended when there are very many parameters.

### Consistency model: the end point directly

A consistency model is trained to jump from any point along the path straight to its end, so sampling takes one or a few passes instead of many. Its loss compares the network's answers at two nearby points of the same path, which should agree. Faster to sample from, somewhat less accurate.

### Scoring rules: a few numbers instead of a distribution

If only a summary of the posterior is wanted (its mean, some quantiles, a normal approximation), a network can output that directly, trained with a loss whose minimum is at the wanted quantity: squared error for the mean, the "pinball" loss for a quantile. Much cheaper, and it gives no samples.

### Side by side

| Inference network | The network outputs | Loss | Passes to draw a sample |
|---|---|---|---|
| Coupling flow | an invertible map to a normal | $-\log q(\theta \mid s)$, exact | 1 |
| **Flow matching** | a velocity | squared error of the velocity | many |
| Diffusion model | the noise that was added | squared error of the noise | many |
| Consistency model | the end of the path | disagreement between nearby points | 1 to a few |
| Scoring rule | means, quantiles, ... | the rule that the quantity minimizes | none (no samples) |

## Why we need it

We use flow matching, BayesFlow's recommended default. Knowing its loss explains two things in the notebook of step C3b that would otherwise be puzzling: the loss levels off well above zero, and drawing posterior samples for the test Sittings is the slowest part after training.

It also matters for the next step. A *likelihood ratio* network (step C3c) is trained with yet another loss, a classification loss; that will get its own page.

## Where it appears

- The principle these losses share: [[Concept-amortized-inference]].
- The other network, which reads the Sitting: [[Concept-summary-networks]].
- The posterior network: step C3b (not yet written).

## Sources

- BayesFlow 2.0.14 source: `bayesflow/networks/inference/` (`flow_matching/flow_matching.py`, `coupling/coupling_flow.py`, `diffusion/diffusion_model.py`, `consistency/`, `scoring/`).
- Lipman et al. (2023), "Flow matching for generative modeling", ICLR.
- Dinh, Sohl-Dickstein and Bengio (2017), "Density estimation using Real NVP", ICLR (coupling flows).
- Song et al. (2021), "Score-based generative modeling through stochastic differential equations", ICLR (diffusion).
- Song et al. (2023), "Consistency models", ICML.
- Gneiting and Raftery (2007), "Strictly proper scoring rules, prediction, and estimation", JASA.
