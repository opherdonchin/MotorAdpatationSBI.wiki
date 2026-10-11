| | |
|---|---|
| **Kind** | concept |
| **Status** | draft |

The gated recurrent unit (GRU): the rule by which BayesFlow's recurrent summary networks update their state from one Trial to the next. It fills in the function $f$ of [[Concept-summary-networks]], *Reading in order: the recurrent network*, which says what a recurrence, a state and a pass are.

## The idea

### A recurrence whose retention depends on the data

Our Model carries a plan from Trial to Trial with a fixed retention $A$ and a fixed learning rate $B$:

```math
x_{t+1} = A x_t - B v_t e_t + \eta_t
```

A GRU also carries a state from step to step. The difference is that how much of the old state it keeps is not a constant. It is computed at every step, from the old state and the new input. That computed retention is called a **gate**.

In its simplest form, for a state $h$ and an input $x_t$ (for us, the features of Trial $t$):

```math
h_t = (1 - g_t) \odot h_{t-1} + g_t \odot c_t
```

- $h_{t-1}$ is the old state, a vector (128 numbers for us).
- $c_t$ is a **candidate** new state, computed from the input and the old state.
- $g_t$ is the **update gate**, a vector of numbers between 0 and 1, one per element of the state.
- $\odot$ means element by element.

Each element of the state is a weighted average of its old value and its candidate. Where the gate is near 0, that element is kept as it was, whatever the input. Where it is near 1, it is replaced.

Compare our Model: $1 - g_t$ plays the part of the retention $A$, but there is one for each of the 128 elements, and each changes from Trial to Trial depending on what the network sees. A Kalman filter is a closer comparison still. It updates its estimate by `estimate = old estimate + gain × (new evidence − old estimate)`, which is the same weighted average with the gain in the place of $g_t$; and the Kalman gain, too, changes from Trial to Trial.

### The full rule

There are two gates. With $\sigma$ the logistic function (which gives numbers between 0 and 1) and $W$, $U$, $b$ learned matrices and vectors:

```math
\begin{aligned}
g_t &= \sigma\left(W_g x_t + U_g h_{t-1} + b_g\right) && \text{update gate: how much to replace} \\
r_t &= \sigma\left(W_r x_t + U_r h_{t-1} + b_r\right) && \text{reset gate: how much of the past the candidate may use} \\
c_t &= \tanh\left(W_c x_t + r_t \odot (U_c h_{t-1}) + b_c\right) && \text{candidate} \\
h_t &= (1 - g_t) \odot h_{t-1} + g_t \odot c_t && \text{new state}
\end{aligned}
```

- The **update gate** $g_t$ is the one described above.
- The **reset gate** $r_t$ acts inside the candidate. Where it is near 0, the candidate is computed from the input alone, as if the Sitting began here. Where it is near 1, the candidate also uses the old state.
- The candidate passes through $\tanh$, so every element of the state stays between $-1$ and 1.

Everything in $W$, $U$ and $b$ is learned. Nobody tells the network when to keep and when to replace; training shapes the gates so that what is kept helps predict the parameters.

### Why the gates matter: memory over hundreds of Trials

Without gates the rule would be $h_t = \tanh(W x_t + U h_{t-1} + b)$: the whole state is recomputed at every step. Two things go wrong with that over a long sequence.

- **Forgetting.** Whatever was in the state at Trial 10 has been passed through the same matrix and squashing function hundreds of times by Trial 800. Unless the matrix is tuned very precisely, it has faded or blown up.
- **Nothing to learn from.** Training adjusts the weights according to how the final state depends on each earlier step. That dependence is a product of one factor per step in between, and a product of hundreds of factors is almost always vanishingly small or enormous. Early Trials then have no usable influence on training. This is known as the vanishing gradient problem.

A gate near 0 fixes both for the elements it applies to: the state is copied from step to step unchanged, so its content survives, and the factor in the product is close to 1.

This is why a GRU can, in principle, hold on to something from the first Block of a Sitting until the last. It is not a guarantee, which is why `TimeSeriesNetwork` also reads the Sitting backward and at a quarter of the resolution ([[Concept-summary-networks]]).

### What it is not

- **It is not a probabilistic model.** There is no noise in the rule and nothing is sampled: the same Sitting always gives the same states. It is a deterministic function with a great many adjustable numbers.
- **Its state has no assigned meaning.** The 128 numbers are not a plan, an error or an uncertainty. They are whatever training found useful.
- **It does not know our Model.** Its form resembles a filter's, which is a reason to expect it to suit data like ours, but nothing of the Model's equations is built in.

### Details in BayesFlow and Keras

- BayesFlow uses Keras's `GRU` layer. Keras writes the update the other way round, with the gate multiplying the *old* state, which is the same rule with $g$ renamed $1 - g$.
- One GRU with a state of 128 numbers reading 64 features has about 75,000 learned numbers (my count from the formulas above: three sets of $W$, $U$ and two bias vectors).
- A related and older design, the LSTM, has three gates and a second state vector. BayesFlow's recurrent summary networks use the GRU by default.

## Why we need it

Every recurrent pass in our summary network is a GRU. Knowing that its memory is a learned, data-dependent retention explains both why the network can summarize a Sitting of 1,771 Trials and why that is not guaranteed.

## Where it appears

- The summary network that uses it, and what a pass is: [[Concept-summary-networks]].
- The notebook that trains it: [[Code-one-state-posterior]].
- The Model whose recursion it resembles: [[Code-one-state-model]].

## Sources

- Cho, van Merriënboer, Gulcehre, Bahdanau, Bougares, Schwenk and Bengio (2014), "Learning phrase representations using RNN encoder-decoder for statistical machine translation", EMNLP.
- Hochreiter and Schmidhuber (1997), "Long short-term memory", Neural Computation (the LSTM, and the analysis of why plain recurrences forget).
- Keras documentation, `keras.layers.GRU`.
