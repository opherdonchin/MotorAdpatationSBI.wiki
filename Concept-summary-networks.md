| | |
|---|---|
| **Kind** | concept |
| **Status** | understood |

Background for step C3b of [issue #12](https://github.com/opherdonchin/MotorAdpatationSBI/issues/12): how BayesFlow's summary networks read a Sitting, how the transformer and the recurrent kinds differ, and what is being decided when we pick one. It follows [[Concept-amortized-inference]]; terms as in [[Concept-vocabulary]]. Described from the source of BayesFlow 2.0.14, the pinned version.

## The idea

**The job.** A Sitting is a table with one row per Trial (the perturbation $p_t$, the vision flag $v_t$ and the movement $y_t$) and anywhere from about 200 to over 2,000 rows. The inference network needs a short vector of fixed size (we use 12 numbers). The summary network turns the one into the other. The choice of summary network is a choice of *how a sequence is read*, and there are two basic ways.

### Reading everything at once: the transformer

`TimeSeriesTransformer` treats the Sitting as a bag of Trials, each tagged with its position.

1. Each Trial becomes a vector: its three numbers, plus a learned encoding of its Trial number (a few sines of the position, with learned frequencies).
2. One extra, empty "summary" row is added at the end.
3. An **attention block** then lets every row look at every other row. For each row, the network computes a weight for every other row (how relevant is that Trial to this one?) and replaces the row by a weighted average of the others, followed by a small network applied to each row. The weights depend on the content of both rows and are learned.
4. After a few such blocks (three, at the size we use), the summary row is read out and reduced to 12 numbers.

What follows from this:

- **Order is not built in.** The network knows that Trial 51 follows Trial 50 only through the position encoding. It has to learn that neighbouring Trials matter.
- **Any two Trials are one step apart.** Relating Trial 10 to Trial 900 is as easy as relating Trial 10 to Trial 11. That is the transformer's strength, for data with long-range structure.
- **The cost grows with the square of the length.** Every block computes a weight for every pair of Trials: about 5 million pairs for a Sitting of 2,266 Trials, for each Sitting in the batch. Doubling the length quadruples memory and time. This is why only 4 full-length Sittings fit on our 8 GB graphics card at once.
- **Padding, if used, is handled exactly.** If Sittings of different lengths are put in one batch, the shorter ones are padded with zeros (see *Sittings of different lengths* below). A mask tells the attention to give padded rows zero weight, so they have no effect at all.

`FusionTransformer` is a transformer whose final read-out is steered by a recurrent pass over the Sitting. It costs the same as a transformer, and more.

### Reading in order: the recurrent network

**What "recurrent" means.** A recurrence is a rule that is applied over and over, each time to its own previous result. Our Model is one: the plan on the next Trial is computed from the plan on this Trial and what happened on it, $x_{t+1} = A x_t - B v_t e_t + \eta_t$. A running average is another: new average = old average, nudged toward the new number. In both, one quantity is carried along and updated at every step, and it is all that is remembered of the past.

A **recurrent network** is a network built that way. It has a **state**: a vector of numbers (128 for us) that it carries from Trial to Trial. It reads the Sitting one Trial at a time, and at each Trial it computes a new state from two things, the old state and that Trial's numbers:

```math
h_t = f(h_{t-1},\ \text{Trial}_t), \qquad h_0 = 0
```

What is recurrent is the state $h$: the output of $f$ at one Trial is an input of $f$ at the next. Three things are worth holding on to.

- **One function, used at every Trial.** $f$ is a small neural network with learned weights, and the *same* weights are used at Trial 1 and at Trial 1,000. That is why the network does not care how long the Sitting is: a longer Sitting just means applying $f$ more times.
- **The state is the network's memory.** At Trial $t$ the network has no access to earlier Trials except through $h_{t-1}$. Anything about the past that will matter later has to be kept in those 128 numbers. Nobody tells the network what to keep; training shapes $f$ so that what is kept helps predict the parameters.
- **A pass** is one run of this from one end of the Sitting to the other. What a pass produces, for our purposes, is the state after the last Trial it read, $h_T$: 128 numbers that summarize the whole Sitting as seen in that order. A *forward* pass reads Trial 1 first and Trial $T$ last. A *backward* pass reads Trial $T$ first and Trial 1 last, and its final state is the one after Trial 1.

BayesFlow's $f$ is a **GRU** ([[gated recurrent unit|Concept-gru]], page not yet written). Its special feature is a set of learned "gates" that decide, at each Trial, how much of the old state to keep and how much to overwrite. The gates are what let it remember something for hundreds of Trials; a plain $f$ tends to lose it much sooner.

What follows from this:

- **Order is built in.** The network cannot see Trial 51 without having passed through Trial 50.
- **It has the shape of our Model, and of a Kalman filter.** Our Model is itself a recursion: the plan on the next Trial depends on the plan and the error on this one. The exact likelihood of a Sitting is computed by a Kalman filter, which is again a recursion: it carries a predicted plan and its uncertainty from Trial to Trial, and adds up how surprising each movement was. A Kalman filter *is* a recurrent network whose $f$ somebody wrote by hand for known parameter values. So everything a Sitting says about the parameters can, in principle, be accumulated in a running state. That is not true of every kind of data, and it is the main reason to expect this kind of network to suit us.
- **The cost grows in proportion to the length.** One update per Trial. Doubling the length doubles memory and time. A batch of 32 full-length Sittings fits easily.
- **Far-apart Trials are far apart.** Whatever the network learns in the first Block has to survive every later update of the state to reach the summary. The gates make that possible but not guaranteed. BayesFlow softens this by reading the Sitting in both directions, so that every Trial is near the end of one pass.

BayesFlow has two recurrent summary networks, and they differ in ways that matter to us.

**`TimeSeriesNetwork`** (convolution, then recurrence). It has two stages.

*Stage 1: convolution.* Two layers, neither of them recurrent. Each slides a window of 3 Trials along the Sitting and computes learned features from what is in the window. After the two layers there is still one position per Trial, but each position now holds 64 features computed from that Trial and its two neighbours on each side (5 Trials). This is where local quantities, such as the change from one movement to the next, can be computed before the recurrent stage sees anything.

*Stage 2: four recurrent passes over those features.* There are four separate GRUs, each with its own weights and its own state of 128 numbers. Each makes one pass:

| Pass | Reads | In which order | Steps for a Sitting of $T$ Trials |
|---|---|---|---|
| 1 | every position | first Trial to last | $T$ |
| 2 | every position | last Trial to first | $T$ |
| 3 | positions in groups of 4 | first group to last | $T/4$ |
| 4 | positions in groups of 4 | last group to first | $T/4$ |

- Passes 1 and 2 are the plain forward and backward readings. Reading in both directions means every Trial is near the end of one of the two passes, so early Trials are not at a disadvantage.
- Passes 3 and 4 are the "skip" readings. First each run of 4 neighbouring positions is combined into a single vector (by one more learned layer), giving a sequence a quarter as long. A GRU reading that shorter sequence takes a quarter of the steps, so what it learned at the start of the Sitting has to survive fewer updates to reach the end.

Each pass ends with a final state of 128 numbers. The four final states are added, and one last layer reduces the sum to the 12 summary numbers. So the summary of a Sitting is made from four end-of-pass states; nothing else leaves the recurrent stage.

**It takes no padding mask.** If given one, it ignores it without complaint. Padded Trials would be read as real Trials on which $p = v = y = 0$. So this network should be given Sittings without padding.

**`RecurrentNetwork`** (recurrence only):

1. Each Trial gets the same learned position encoding as in the transformer.
2. Two GRU layers, one on top of the other, each reading in both directions (a forward and a backward pass, as above). "On top" means the second layer reads, at each Trial, the states the first layer had at that Trial, instead of the Trial's own numbers.
3. The final state is reduced to 12 numbers.

**It does take the padding mask**, and uses it the way recurrent networks properly do: on a padded Trial the state is simply copied, unchanged. The summary of a padded Sitting is then exactly the summary of the Sitting without its padding.

### Side by side

| | Transformer | `TimeSeriesNetwork` | `RecurrentNetwork` |
|---|---|---|---|
| How a Sitting is read | all pairs of Trials | local windows, then in order | in order |
| Is Trial order built in? | no (learned from a position tag) | yes | yes |
| Memory and time | grows with length squared | grows with length | grows with length |
| Padding, if used | exact (mask) | read as data | exact (mask) |
| Full-length Sittings per batch, our computer | 4 | 32 | 32 |
| Time per training step (batch as above) | 58 ms | 169 ms | 333 ms |
| Weak point for us | cost; nothing in it resembles the Model | cannot be padded | did not learn in our test (cause unknown) |

Times are from one-off probes on the demo Experiment, padded to 2,266 Trials. A transformer step handles 4 Sittings and a recurrent step 32, so per Sitting the recurrent networks are faster.

## Sittings of different lengths

A trained summary network of any of these kinds takes a Sitting of any length, as it is: none of its weights depend on the number of Trials. The one restriction comes from training. A training batch is a single array, so the Sittings *within one batch* must have the same length. There are two ways to arrange that.

- **Pad.** Put Sittings of any lengths in a batch and fill the shorter ones with zeros up to the longest. The network must then be kept from reading the zeros as data, with a mask (transformer, `RecurrentNetwork`) or not at all (`TimeSeriesNetwork`). With our Schedule Design nearly two thirds of such an array is padding.
- **One Schedule per batch.** Simulate all the Sittings of a batch on the same Schedule, each with its own parameter values. They have one length, so there is nothing to pad. The next batch has another Schedule and another length. This is how subjects in an Actual Experiment usually are: many people, one Schedule.

We use the second ([decision 0007](https://github.com/opherdonchin/MotorAdpatationSBI/blob/sbi/one-state-posterior/docs/decisions/0007-summary-network-for-sittings.md), proposed). It changes how the Simulator is run, and nothing about the Model, the Prior or the Schedule Design.

One practical wrinkle: the software that runs the network (JAX) prepares it afresh for every new length, which takes a few seconds. So training Schedules are cut to a multiple of 25 Trials, which keeps the number of distinct lengths small.

### How many Sittings in a batch

The number of Sittings in a batch is a separate matter from their length, and much freer.

- **Nothing in the networks depends on it.** No weight and no internal rescaling uses the batch size, so a trained Engine takes one Sitting or a thousand. (We already use three sizes: 32 in training, 300 for the validation loss, 10 at a time for the test Sittings.)
- **In training it need not be the same for every batch,** but BayesFlow's ready-made training loop asks the simulator for one fixed size, and JAX prepares the training step afresh for every new shape, so a new batch size costs the same few seconds as a new length. We keep it fixed at 32, BayesFlow's default.
- **Lower limit:** 1 would run, but each training step would then follow a single Sitting and training would be erratic. Because a batch is one Schedule, the batch size is also the number of Sittings per Schedule in a step.
- **Upper limit:** memory and time, which grow with batch size times Sitting length. 32 Sittings of 2,266 Trials fit on our 8 GB card; I have not looked for the largest that fits. Larger batches give steadier steps but fewer steps, and fewer Schedules, for the same number of simulated Sittings.

Since training Sittings are simulated as needed, any combination can be made: any Schedule we care about, with as many Sittings on it as a batch should hold.

## What is being decided

Three things, which are easy to mistake for one:

1. **How the cost grows with Sitting length.** With a transformer, long Sittings force small batches, or a bigger computer, or shortcuts such as downsampling, which we have ruled out. With a recurrent network, length is nearly free.
2. **What the network is predisposed to find.** A recurrent network is predisposed to quantities that can be accumulated Trial by Trial, which is what our Models' likelihoods are made of. A transformer is predisposed to nothing in particular and must learn the same from data.
3. **How Sittings of different lengths are brought together in training:** by padding, or by giving each batch one Schedule.

None of the three changes the Model, the Prior, the Schedule Design, the inference network or the Checks. What they change is training time, the largest Sitting we can handle, and whether padding can affect a posterior.

**What is not being decided.** Whether the posterior is right. Any of these choices could give a good or a poor posterior; only the Checks (calibration first) say which.

## Building the Model's structure in more deeply

A recurrent summary network uses the Model's structure only weakly: it reads in order, but it still summarizes a whole Sitting in one go, so everything it learns is tied to the range of Sitting lengths and Schedules it was trained on.

The structure can be used more strongly. Because the Model is a recursion, the probability of a whole Sitting is a product of one-Trial terms:

```math
p(y_{1:T} \mid \theta) = \prod_{t=1}^{T} p(y_t \mid y_{1:t-1},\ \theta)
```

and each term depends on the past only through a state of fixed size (for our Model, the Kalman filter's predicted plan and its uncertainty). A network could be trained to give that one-Trial term, instead of a whole-Sitting posterior. Then:

- a Sitting of any length is handled by the same network, applied Trial by Trial, with no padding and nothing to say about length at all;
- every simulated Sitting gives hundreds of training examples (its Trials) instead of one;
- what is learned is a likelihood, which is what hierarchical analyses need (see [issue #23](https://github.com/opherdonchin/MotorAdpatationSBI/issues/23)).

The difficulty is the hidden state. The movements alone are not a recursion: $y_t$ depends on the whole past, through the plan $x_t$ that nobody observes. So the one-Trial network needs a summary of the past as input, and learning that summary is again a recurrent network's job. This is the harder, more interesting problem, and the reason for doing the whole-Sitting posterior first: it is the standard method, and it tells us what the data can identify before we build anything new.

## Why we need it

Step C3b trains the first posterior network, and the summary network decides whether that is practical on full-length Sittings without downsampling. The same choice will come back for every later Model.

## Where it appears

- What happens to the 12 summary numbers next: [[Concept-flow-matching]]. How batches are asked for: [[Concept-bayesflow-make-simulator]].
- The posterior network: the notebook [one_state_posterior.ipynb](https://github.com/opherdonchin/MotorAdpatationSBI/blob/sbi/one-state-posterior/notebooks/one_state_posterior.ipynb) (step C3b, [pull request #24](https://github.com/opherdonchin/MotorAdpatationSBI/pull/24), not yet merged).
- The Sittings it reads: [[Code-experiments]], [[Code-visuomotor-adaptation-designs]].
- The Model whose structure it mirrors: [[Code-one-state-model]].

## Sources

- BayesFlow 2.0.14 source: `bayesflow/networks/summary/transformers/time_series_transformer.py`, `summary/recurrent/time_series_network.py`, `summary/recurrent/recurrent_network.py`.
- Vaswani et al. (2017), "Attention is all you need", NeurIPS (the transformer).
- Cho et al. (2014), "Learning phrase representations using RNN encoder-decoder for statistical machine translation", EMNLP (the GRU).
- Lai et al. (2018), "Modeling long- and short-term temporal patterns with deep neural networks", SIGIR (the design `TimeSeriesNetwork` follows).
- Timing probes: [journal 2026-10-09](https://github.com/opherdonchin/MotorAdpatationSBI/blob/main/docs/journal/2026-10-09.md) and the journal of 2026-10-10.
