| | |
|---|---|
| **Kind** | concept |
| **Status** | draft |

How our inference network turns a summary $s$ of a Sitting into posterior draws of the parameters $\theta$, what the "velocity" it learns is, and what its loss does and does not say about how good those draws are. It follows [[Concept-amortized-inference]]. The other kinds of inference network are on [[Concept-bayesflow-loss-functions]]. Described from the source of BayesFlow 2.0.14, the pinned version.

## The idea

### 1. What we need is not a function from $s$ to $\theta$

A Sitting does not determine its parameters. For one summary $s$ there is a whole distribution of plausible $\theta$: the posterior. A function $s \to \theta$ could give only one value.

What we need is a way to *draw* from that distribution. The standard trick is a function with a second input that is pure noise:

```math
\theta = g(s,\ z), \qquad z \sim \mathcal N(0, I)
```

One $s$, many different $z$, many different $\theta$. Feed in 1,000 noise points and you get 1,000 draws. The function $g$ is good if, for every $s$, the cloud of draws it produces has the shape of the true posterior $p(\theta \mid s)$. That is the only thing we care about. Everything below is a way to build $g$ and to train it.

### 2. Flow matching builds $g$ as a journey

Flow matching does not learn $g$ in one step. It describes $g$ as a *motion*. A point starts at the noise value $z$ at time 0 and moves for one unit of time. Where it is at time 1 is the draw $\theta$.

What the network learns is the steering rule: the **velocity** $u$, which says in which direction and how fast a point should be moving, given

- where the point is now, $x$;
- what time it is, $t$ (between 0 and 1);
- which Sitting this is for, through its summary $s$.

```math
\frac{dx}{dt} = u(x,\ t,\ s), \qquad x(0) = z, \qquad \theta = x(1)
```

So $g(s, z)$ is "start at $z$ and follow $u(\cdot, \cdot, s)$ for one unit of time". The network is $u$; the function $g$ is what you get by following it.

Picture all 1,000 noise points at once: a round cloud at time 0, which the velocity field stretches, shifts and bends until, at time 1, it has the shape of the posterior for that Sitting. A different Sitting has a different $s$, hence a different velocity field, hence a different final cloud.

### 3. Which velocity field is the right one?

Any field that carries the round cloud onto the posterior would do, and there are many. Flow matching picks one that can be learned from simulations. It is defined by a construction, done in imagination:

1. Take a great many noise points $z$, and equally many true parameter values $\theta$ drawn from the posterior for this Sitting. Pair them at random.
2. Join each pair by a straight line, travelled at constant speed. A point on the line from $z$ to $\theta$ is at $x_t = (1 - t)\, z + t\, \theta$ at time $t$, and its velocity is $\theta - z$ the whole way.
3. These lines cross. Through any place $x$ at any time $t$ pass many lines, coming from different $z$ and going to different $\theta$, each with its own velocity.
4. The **target velocity** at $(x, t)$ is the *average* of the velocities of all the lines passing through there:

```math
v^{*}(x,\ t,\ s) = \mathbb{E}\left[\ \theta - z \ \middle|\ x_t = x,\ s\ \right]
```

The result that makes the method work (Lipman et al., 2023): a cloud that starts as the noise and is moved by this average velocity has, at every time $t$, exactly the same shape as the collection of points on the straight lines at time $t$. At time 1 the points on the lines are the $\theta$'s. So the cloud ends as the posterior.

The individual lines are not the paths the points finally take. Points moved by the average velocity follow curved paths and never cross. The lines are scaffolding for defining $v^{*}$.

So there are three velocities to keep apart:

| | What it is | Who knows it |
|---|---|---|
| $\theta - z$ | the velocity of one straight line | computed in training, for one pair |
| $v^{*}(x, t, s)$ | the average over all lines through $(x, t)$; following it gives the exact posterior | nobody; it is what we want |
| $u(x, t, s)$ | the network's output | the network |

**The network is good to the extent that $u$ is close to $v^{*}$.** If $u = v^{*}$ everywhere, the draws are exact posterior draws. Where $u$ is off, points are steered slightly wrongly and the final cloud is shifted, too wide or too narrow.

### 4. Training: aiming at an average by aiming at its members

We cannot compute $v^{*}$: that would need draws from the posterior for a given Sitting, which is what we are trying to get. But a simulated training pair is exactly one such draw. When the Simulator draws $\theta$ from the Prior and then a Sitting from $\theta$, that $\theta$ *is* a draw from the posterior for that Sitting (this is Bayes' rule read backwards). One pair gives one line.

So each training step, for each Sitting in the batch:

1. compute the summary $s$ of the Sitting;
2. draw one noise point $z$ and one time $t$;
3. put a point on the line: $x_t = (1 - t)\, z + t\, \theta$;
4. ask the network for the velocity there, and penalize its squared distance from this one line's velocity:

```math
\text{loss} = \left\lVert\ u(x_t,\ t,\ s) - (\theta - z)\ \right\rVert^2
```

The network never sees the average $v^{*}$, only single lines. But it must give one answer at each $(x, t, s)$, while over training it meets many lines through nearly the same place. The single answer that makes the squared error smallest against many different targets is their mean. (The same reason a regression line runs through the average $y$ at each $x$, not through any one data point.) So minimizing this loss pulls $u$ toward $v^{*}$.

The summary network is trained by the same loss, through $s$: a summary that tells the lines for different Sittings apart lets $u$ be more accurate.

### 5. What the loss value means

The loss splits into two parts, exactly:

```math
\underbrace{\mathbb{E}\ \lVert u - (\theta - z) \rVert^2}_{\text{the loss we see}}
= \underbrace{\mathbb{E}\ \lVert (\theta - z) - v^{*} \rVert^2}_{\text{floor: how much the lines disagree}}
+ \underbrace{\mathbb{E}\ \lVert u - v^{*} \rVert^2}_{\text{the network's error}}
```

- **The floor** is how much the lines through one place differ from their own average. No network can remove it. It is large when, for a given summary, many different $\theta$ remain plausible (a wide posterior: lines heading to very different places), and small when the summary pins $\theta$ down (all lines through a point head to nearly the same place). It is zero only if the summary determines $\theta$ exactly.
- **The network's error** is the part that matters for the quality of the draws: how far the steering is from the ideal steering, averaged over places, times and Sittings.

We see only the sum. That has three consequences.

- **The loss does not go to zero**, and its level is not a grade. In our units (parameters rescaled to standard deviation 1) a summary that says nothing about the parameters gives a loss of about 1.5 (my calculation, for normally distributed parameters). Our run starts at 1.7 and ends at about 0.3.
- **A falling loss can mean two things:** the summary network has learned to extract more about the parameters (the floor drops), or $u$ has moved closer to $v^{*}$ (the error drops). The loss can never be below the floor, so one thing can be read off: a loss of 0.3 is possible only with a summary that says a great deal about the parameters. The `RecurrentNetwork` that stayed near 1.4 had a summary that said almost nothing. How the remaining 0.3 divides between floor and error cannot be read off.
- **A flat loss does not say the error is zero.** It says training has stopped improving. How large the remaining error is, and what it does to the posterior (shifted? too wide?), the loss cannot say. That is what the Checks are for: recovery and contraction look at where the final cloud sits and how tight it is, and calibration asks whether its width is honest.

### 6. Drawing samples

To draw from the posterior of a Sitting: compute $s$ once; draw noise points; move each along $u$ from time 0 to time 1. Moving means solving the differential equation of section 2 numerically, in small steps, each of which evaluates the network. So one draw costs many evaluations, where a coupling flow costs one. This is why drawing 1,000 samples for each of 300 test Sittings takes minutes.

### Details in BayesFlow

- The parameters are first moved to unbounded scales and rescaled to mean 0 and standard deviation 1; $\theta$ above means those rescaled values. Draws are moved back at the end.
- The time $t$ is drawn as $t = w^{1.5}$ with $w$ uniform, so somewhat more often near 0 than near 1.
- The squared distance is averaged over the four parameters, not summed.
- The network $u$ is an ordinary fully connected network (4 layers of 256 units for us) whose inputs are $x$, $t$ and $s$ laid side by side.

## Why we need it

Flow matching is the inference network of our first Inference Engine ([decision 0007](https://github.com/opherdonchin/MotorAdpatationSBI/blob/sbi/one-state-posterior/docs/decisions/0007-summary-network-for-sittings.md) keeps BayesFlow's default). Reading its training curve, and knowing why a converged loss is still not evidence of a good posterior, both depend on the split in section 5.

## Where it appears

- The other kinds of inference network, side by side: [[Concept-bayesflow-loss-functions]].
- Where $s$ comes from: [[Concept-summary-networks]].
- The notebook that trains and checks it: [one_state_posterior.ipynb](https://github.com/opherdonchin/MotorAdpatationSBI/blob/sbi/one-state-posterior/notebooks/one_state_posterior.ipynb), steps 3 to 5.

## Sources

- Lipman, Chen, Ben-Hamu, Nickel and Le (2023), "Flow matching for generative modeling", ICLR.
- Liu, Gong and Liu (2023), "Flow straight and fast: learning to generate and transfer data with rectified flow", ICLR (the straight-line construction).
- BayesFlow 2.0.14 source: `bayesflow/networks/inference/flow_matching/flow_matching.py`.
