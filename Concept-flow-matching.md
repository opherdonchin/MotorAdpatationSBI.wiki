| | |
|---|---|
| **Kind** | concept |
| **Status** | needs-revision |

How our inference network produces draws from the posterior $p(\theta \mid s)$ of the parameters $\theta$ given the summary $s$ of a Sitting, stated in terms of distributions, and compared with Markov chain Monte Carlo (MCMC). It follows [[Concept-amortized-inference]]. The other kinds of inference network are on [[Concept-bayesflow-loss-functions]]. Described from the source of BayesFlow 2.0.14, the pinned version.

## The idea

### 1. The same job as MCMC, done differently

Like MCMC, flow matching does not give a formula for the posterior. It gives **draws** from it. The two differ in how a draw is made.

| | MCMC | Flow matching |
|---|---|---|
| What is iterated | a random transition, $\theta_k \to \theta_{k+1}$ | a deterministic motion, $x(t) \to x(t + dt)$ |
| Where the randomness is | in every step | only in the starting point, $x(0) \sim \mathcal N(0, I)$ |
| Why the draws are right | the posterior is the stationary distribution of the chain | the distribution of $x(t)$ is known at every $t$, and at $t = 1$ it is the posterior |
| How long to run | until converged; unknown in advance | exactly from $t = 0$ to $t = 1$ |
| Draws | correlated; burn-in thrown away | independent; one per starting point |
| What it needs | the likelihood times the Prior, evaluated at every step | a trained network; no likelihood |
| Where the error comes from | a chain that has not converged | a network that has not learned the right velocity |
| Cost for a new Sitting | a new chain | one summary, then the same network |

So the MCMC picture fits in one respect and not in another. It fits in that draws are produced by many small steps of a rule. It does not fit in that there is no chain: no stationary distribution, no accept or reject, no convergence to wait for. A particle is carried from a draw of a standard normal to a draw of the posterior in a fixed time. The nearest MCMC relative is Langevin dynamics; section 7 says how the two are related.

### First, a case where everything can be written down

Take one parameter, and suppose the posterior for this Sitting happens to be normal:

```math
\theta \mid s \sim \mathcal N(m,\ \sigma^2)
```

Here $m$ and $\sigma$ depend on the Sitting, and nobody knows them. We want a rule that turns a standard normal number $z$ into a draw from this posterior. For a normal posterior the rule is obvious: **shift and scale**, $\theta = m + \sigma z$. Flow matching arrives at exactly this rule, by a route that never needs $m$, $\sigma$, or the fact that the posterior is normal. The route has three steps, and the sections below are these three steps in general.

**Step 1: say what distribution a particle should have at each time.** Mix the noise and the parameter, $x_t = (1 - t) z + t \theta$. At $t = 0$ this is $z$; at $t = 1$ it is $\theta$. In between it is normal with

```math
x_t \sim \mathcal N\left(t m,\ w_t^2\right), \qquad w_t^2 = (1 - t)^2 + t^2 \sigma^2
```

So the mean slides from 0 to $m$ and the standard deviation from 1 to $\sigma$.

**Step 2: find the velocity that moves particles so that they keep that distribution.** It is the regression of $\theta - z$ on $x_t$. Everything here is jointly normal, so the regression is a straight line in $x$:

```math
v^{*}(x,\ t) = m + \frac{t \sigma^2 - (1 - t)}{w_t^2}\ (x - t m)
```

**Step 3: follow it.** A particle that starts at $z$ and moves with this velocity is at

```math
x(t) = t m + w_t\ z
```

at time $t$ (differentiate it to check). At $t = 0$ that is $z$. At $t = 1$ it is $m + \sigma z$: shift and scale.

With $m = 2$ and $\sigma = 0.5$:

| Start $z$ | Position at $t = 0.5$ | End, $t = 1$ | $m + \sigma z$ |
|---|---|---|---|
| $-1$ | 0.44 | 1.5 | 1.5 |
| 0 | 1.00 | 2.0 | 2.0 |
| 1 | 1.56 | 2.5 | 2.5 |

A thousand starting points drawn from the standard normal end as a thousand draws from $\mathcal N(2, 0.5^2)$.

**So how does the network do its work?** In this case, three things happen.

1. The summary network computes numbers $s$ from the Sitting that are enough to know $m$ and $\sigma$.
2. The inference network computes the velocity above from $x$, $t$ and $s$. It is never told $m$ or $\sigma$. It is trained by regression: for each simulated pair of a parameter value $\theta$ and its Sitting, pick a random $z$ and $t$, form $x_t$, and ask the network to predict $\theta - z$ from $(x_t, t, s)$. The least-squares answer to that question is the formula of step 2, with the right $m$ and $\sigma$ for every $s$. Nothing else about the posterior is ever supplied.
3. To draw, we start particles at random $z$ and move them by the network's velocity. That applies the shift and the scale.

When the posterior is not normal (skewed, bounded, with dependence between parameters), nothing changes in the procedure. The velocity is then no longer a straight line in $x$, and the map from $z$ to $\theta$ is a nonlinear reshaping in place of a shift and scale. That generality is what the machinery buys: one regression, whatever the posterior's shape.

### 2. A path of distributions from the normal to the posterior

Fix a Sitting, with summary $s$. Define three random variables:

```math
\theta \sim p(\theta \mid s), \qquad z \sim \mathcal N(0, I) \ \text{independent of } \theta, \qquad x_t = (1 - t) z + t \theta \quad (0 \le t \le 1)
```

Let $p_t(x \mid s)$ be the distribution of $x_t$. Then

- $p_0$ is the standard normal (because $x_0 = z$);
- $p_1$ is the posterior (because $x_1 = \theta$);
- in between, $p_t$ is the posterior shrunk by the factor $t$ and blurred by normal noise of standard deviation $1 - t$:

```math
p_t(x \mid s) = \int \mathcal N\left(x ;\ t\theta,\ (1 - t)^2 I\right)\ p(\theta \mid s)\ d\theta
```

This is only a definition. It says what distribution we want at each time; it does not yet say how to move a particle so that it has that distribution.

### 3. The velocity that follows the path

Define the **target velocity** as a conditional expectation:

```math
v^{*}(x,\ t,\ s) = \mathbb{E}\left[\ \theta - z \ \middle|\ x_t = x,\ s\ \right]
```

**The result that makes the method work** (Lipman et al., 2023). Draw $x(0)$ from the standard normal and let it move by

```math
\frac{dx}{dt} = v^{*}(x,\ t,\ s)
```

Then $x(t)$ has distribution $p_t(\cdot \mid s)$ at every $t$. In particular $x(1)$ is a draw from the posterior. (The proof is that $p_t$ and $v^{*}$ together satisfy the continuity equation, $\partial p_t / \partial t + \nabla \cdot (p_t v^{*}) = 0$, which is the statement that probability is carried along by the velocity and neither created nor lost.)

**What $v^{*}$ is, in terms of $\theta$.** Given $x_t = x$ we can solve for $z$, and the expectation becomes

```math
v^{*}(x,\ t,\ s) = \frac{\mathbb{E}\left[\ \theta \mid x_t = x,\ s\ \right] - x}{1 - t}
```

So the velocity at $x$ points from $x$ toward the **expected value of $\theta$ given the summary and given that the particle is at $x$ at time $t$**, at the speed that would get it there by $t = 1$. Two special cases make this concrete:

- At $t = 0$ the particle's position is pure noise and says nothing about $\theta$, so $v^{*} = \mathbb{E}[\theta \mid s] - x$: every particle starts by heading for the posterior mean.
- As $t \to 1$ the position says more and more about which $\theta$ this particle is going to, and the aim sharpens from the posterior mean to a particular value. That is how a single round cloud spreads out into the shape of the posterior, and not onto one point.

This is the answer to "how well is the function from $s$ to $\theta$ doing". There is no function from $s$ to $\theta$. There is a function from $(x, t, s)$ to an estimate of $\mathbb{E}[\theta \mid x_t = x, s]$, and it is right when that estimate is the true conditional expectation at every $x$ and $t$.

### 4. Training is a regression

A conditional expectation is the minimizer of a squared error. So $v^{*}$ is the function $u$ that minimizes

```math
L(u) = \mathbb{E}\left[\ \left\lVert\ u(x_t,\ t,\ s) - (\theta - z)\ \right\rVert^2\ \right]
```

where the expectation is over Sittings, over $\theta \mid s$, over $z$ and over $t$. The network is $u$, and $L$ is its loss.

We can estimate $L$ by Monte Carlo without ever sampling a posterior. The Simulator draws $\theta$ from the Prior and then a Sitting from $\theta$. That pair is a draw from the joint distribution of parameters and Sittings, and a draw from a joint distribution is also a draw of the Sitting followed by a draw of $\theta$ from its posterior given that Sitting. So every simulated pair supplies one draw of $\theta \sim p(\theta \mid s)$ for its own $s$. Each training step:

1. simulate a batch of $(\theta, \text{Sitting})$ pairs and compute each summary $s$;
2. for each, draw $z \sim \mathcal N(0, I)$ and a time $t$, and form $x_t = (1 - t) z + t\theta$;
3. take a gradient step on the average of $\lVert u(x_t, t, s) - (\theta - z) \rVert^2$.

The summary network is trained by the same loss, through $s$.

There are three velocities to keep apart:

| | What it is | Role |
|---|---|---|
| $\theta - z$ | one draw of the quantity whose conditional expectation we want | the regression target, computed for each training pair |
| $v^{*}(x, t, s)$ | its conditional expectation given $x_t = x$ and $s$ | the truth; following it gives exact posterior draws |
| $u(x, t, s)$ | the network's output | the estimate of $v^{*}$ |

### 5. What the loss value means

As in any regression, the squared error splits into the variance of the target around its conditional mean and the squared error of the estimate of that mean:

```math
\underbrace{\mathbb{E}\ \lVert u - (\theta - z) \rVert^2}_{\text{the loss we see}}
= \underbrace{\mathbb{E}\ \lVert (\theta - z) - v^{*} \rVert^2}_{\text{floor: conditional variance of the target}}
+ \underbrace{\mathbb{E}\ \lVert u - v^{*} \rVert^2}_{\text{the network's error}}
```

- **The floor** is the residual variance: how uncertain $\theta$ still is, given the summary and the particle's position. No network can remove it. It is large when the posterior is wide and small when the summary pins $\theta$ down.
- **The network's error** is the part that matters for the quality of the draws.

We see only the sum. That has three consequences.

- **The loss does not go to zero**, and its level is not a grade. In our units (parameters rescaled to standard deviation 1) a summary that says nothing about the parameters gives a floor of about 1.5 (my calculation, for normally distributed parameters). Our run starts at 1.7 and ends at about 0.3.
- **A falling loss can mean two things:** the summary network has learned to extract more about the parameters (the floor drops), or $u$ has moved closer to $v^{*}$ (the error drops). The loss can never be below the floor, so one thing can be read off: a loss of 0.3 is possible only with a summary that says a great deal about the parameters. How the remaining 0.3 divides between floor and error cannot be read off.
- **A flat loss does not say the error is zero.** It says training has stopped improving. That is what the Checks are for: recovery and contraction look at where the draws sit and how tight they are, and calibration asks whether their spread is honest.

### 6. Drawing samples

For a Sitting: compute $s$ once; draw starting points from the standard normal; solve $dx/dt = u(x, t, s)$ numerically from $t = 0$ to $t = 1$ for each. Every small step evaluates the network, so one draw costs many evaluations. Drawing 1,000 samples for each of 300 test Sittings takes minutes.

### 7. The relation to Langevin dynamics

Langevin dynamics is the MCMC method closest to this. It moves a particle by

```math
d\theta = \tfrac{1}{2} \nabla_\theta \log p(\theta \mid s)\ d\tau + dW
```

a drift up the gradient of the log posterior plus fresh noise at every step. Its stationary distribution is the posterior, and one waits for it to converge.

- A **diffusion model** ([[Concept-bayesflow-loss-functions]]) is, loosely, Langevin dynamics with two changes. The gradient is not of the posterior but of each blurred distribution $p_t$ in turn, starting from the most blurred, which is nearly normal and easy to sample. And that gradient is not computed from a likelihood; it is learned by regression, as in section 4. Because the sequence starts from an exact draw of the first distribution and each one is close to the next, no convergence time is needed.
- **Flow matching** removes the noise as well. For any such noisy motion there is a deterministic motion that gives the same distribution at every time, and it is the velocity field of section 3. For normal blurring the two are tied by a formula: the velocity $v^{*}$ is a linear combination of $x$ and the gradient $\nabla_x \log p_t(x \mid s)$.

So the line of descent is: Langevin dynamics, then a ladder of blurred distributions with learned gradients, then the same without noise.

### Details in BayesFlow

- The parameters are first moved to unbounded scales and rescaled to mean 0 and standard deviation 1; $\theta$ above means those rescaled values. Draws are moved back at the end.
- The time $t$ is drawn as $t = w^{1.5}$ with $w$ uniform, so somewhat more often near 0 than near 1.
- The squared distance is averaged over the four parameters, not summed.
- The network $u$ is an ordinary fully connected network (4 layers of 256 units for us) whose inputs are $x$, $t$ and $s$ laid side by side.
- $\theta$ and $z$ are paired at random, as above. (BayesFlow can instead pair them so that paths are shorter, "optimal transport"; that is off by default.)

## Why we need it

Flow matching is the inference network of our first Inference Engine ([decision 0007](https://github.com/opherdonchin/MotorAdpatationSBI/blob/main/docs/decisions/0007-summary-network-for-sittings.md) keeps BayesFlow's default). Reading its training curve, and knowing why a converged loss is still not evidence of a good posterior, both depend on the split in section 5.

## Where it appears

- The other kinds of inference network, side by side: [[Concept-bayesflow-loss-functions]].
- Where $s$ comes from: [[Concept-summary-networks]].
- The notebook that trains and checks it: [one_state_posterior.ipynb](https://github.com/opherdonchin/MotorAdpatationSBI/blob/main/notebooks/one_state_posterior.ipynb), steps 3 to 5.

## Sources

- Lipman, Chen, Ben-Hamu, Nickel and Le (2023), "Flow matching for generative modeling", ICLR.
- Liu, Gong and Liu (2023), "Flow straight and fast: learning to generate and transfer data with rectified flow", ICLR (the straight-line construction).
- Song, Sohl-Dickstein, Kingma, Kumar, Ermon and Poole (2021), "Score-based generative modeling through stochastic differential equations", ICLR (the deterministic motion equivalent to a diffusion).
- BayesFlow 2.0.14 source: `bayesflow/networks/inference/flow_matching/flow_matching.py`.
