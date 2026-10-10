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

Flow matching represents the distribution by a *motion*. Draws are made by starting from random noise points and moving them for one unit of time; the network gives the velocity at each place and time, for a given Sitting. With the right velocity, the cloud of noise points ends with the shape of the posterior. Training asks the network to match the velocities of straight lines from noise points to true parameter values:

```math
x_t = (1 - t)\, z + t\, \theta, \qquad \text{loss} = \left\lVert u(x_t,\ t,\ s) - (\theta - z) \right\rVert^2
```

What these velocities are, why matching single lines teaches the right average, and what the loss value does and does not say about the quality of the draws has its own page: **[[Concept-flow-matching]]**. Two consequences to carry from it:

- **The loss is a squared error, not a log probability.** It does not go to zero for a perfect network, and its level is not a grade of the posterior. What can be read from it is whether it has stopped falling.
- **Sampling costs many passes**, because drawing means following the motion step by step.

### Diffusion model: the noise

A diffusion model is the same idea with a different journey. Read [[Concept-flow-matching]] first; only the differences are given here.

- **The scaffolding.** Instead of straight lines from noise to $\theta$, take a true $\theta$ and blend it with noise: $x_t = \alpha_t\, \theta + \sigma_t\, z$, with little noise at one end of the time axis and nothing but noise at the other. (Flow matching is the case $\alpha_t = t$, $\sigma_t = 1 - t$.)
- **What the network outputs.** Given the blend $x_t$, the noise level and the summary $s$, the network guesses the noise $z$ that was mixed in. The loss is the squared error of that guess, $\lVert \hat z(x_t, t, s) - z \rVert^2$.
- **Why that is enough.** Many combinations of $\theta$ and $z$ give the same blend, so, exactly as with the crossing lines, the best possible single answer is the *average* noise at that place. Knowing the average noise at every place and noise level is the same as knowing which way to nudge a point to make it look more like a posterior draw. Sampling starts from pure noise and applies those nudges step by step, from the noisy end to the clean end.
- **What the loss means.** As for flow matching: a floor that no network can remove (blends that could have come from many different noises) plus the network's error; only the sum is seen.

(BayesFlow's diffusion model can be asked for the noise or for one of several equivalent quantities; its default is a particular mix of the noise and $\theta$. They carry the same information.)

It has the same two consequences as flow matching and is recommended when there are very many parameters.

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
- Flow matching in full: [[Concept-flow-matching]].
- The posterior network: [one_state_posterior.ipynb](https://github.com/opherdonchin/MotorAdpatationSBI/blob/sbi/one-state-posterior/notebooks/one_state_posterior.ipynb).

## Sources

- BayesFlow 2.0.14 source: `bayesflow/networks/inference/` (`flow_matching/flow_matching.py`, `coupling/coupling_flow.py`, `diffusion/diffusion_model.py`, `consistency/`, `scoring/`).
- Lipman et al. (2023), "Flow matching for generative modeling", ICLR.
- Dinh, Sohl-Dickstein and Bengio (2017), "Density estimation using Real NVP", ICLR (coupling flows).
- Song et al. (2021), "Score-based generative modeling through stochastic differential equations", ICLR (diffusion).
- Song et al. (2023), "Consistency models", ICML.
- Gneiting and Raftery (2007), "Strictly proper scoring rules, prediction, and estimation", JASA.
