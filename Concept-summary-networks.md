| | |
|---|---|
| **Kind** | concept |
| **Status** | draft |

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

A recurrent network reads the Sitting one Trial at a time and keeps a running **state**, a vector of 128 numbers:

```math
h_t = f(h_{t-1},\ \text{Trial}_t)
```

The same learned function $f$ is used at every Trial. The summary is made from the state after the last Trial. BayesFlow's $f$ is a GRU, a design with learned "gates" that decide, at each Trial, how much of the old state to keep and how much to overwrite. The gates are what let it remember something for hundreds of Trials.

What follows from this:

- **Order is built in.** The network cannot see Trial 51 without having passed through Trial 50.
- **It has the shape of our Model, and of a Kalman filter.** Our Model is itself a recursion: the plan on the next Trial depends on the plan and the error on this one. The exact likelihood of a Sitting is computed by a Kalman filter, which is again a recursion: it carries a predicted plan and its uncertainty from Trial to Trial, and adds up how surprising each movement was. A Kalman filter *is* a recurrent network whose $f$ somebody wrote by hand for known parameter values. So everything a Sitting says about the parameters can, in principle, be accumulated in a running state. That is not true of every kind of data, and it is the main reason to expect this kind of network to suit us.
- **The cost grows in proportion to the length.** One update per Trial. Doubling the length doubles memory and time. A batch of 32 full-length Sittings fits easily.
- **Far-apart Trials are far apart.** Whatever the network learns in the first Block has to survive every later update to reach the summary. The gates make that possible but not guaranteed. BayesFlow softens this by reading the Sitting in both directions and adding the two results, so that every Trial is near one end.

BayesFlow has two recurrent summary networks, and they differ in ways that matter to us.

**`TimeSeriesNetwork`** (convolution, then recurrence):

1. Two **convolution** layers. Each slides a window of 3 Trials along the Sitting and computes learned features from what is in the window; after two layers, each position holds features of 5 neighbouring Trials. This is where local quantities, such as the change from one movement to the next, can be computed before the recurrent part sees anything. Nothing is skipped: there is still one position per Trial.
2. A GRU reads all positions forwards, and another reads them backwards.
3. A second, "skip" branch: positions are grouped in fours, and another pair of GRUs reads the groups. With a quarter of the steps, this gives old information a shorter way to the end.
4. The four final states are added and reduced to 12 numbers.

**It takes no padding mask.** If given one, it ignores it without complaint. Padded Trials would be read as real Trials on which $p = v = y = 0$. So this network should be given Sittings without padding.

**`RecurrentNetwork`** (recurrence only):

1. Each Trial gets the same learned position encoding as in the transformer.
2. Two GRU layers, one on top of the other, each reading in both directions.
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

- The posterior network: the notebook [one_state_posterior.ipynb](https://github.com/opherdonchin/MotorAdpatationSBI/blob/sbi/one-state-posterior/notebooks/one_state_posterior.ipynb) (step C3b, [pull request #24](https://github.com/opherdonchin/MotorAdpatationSBI/pull/24), not yet merged).
- The Sittings it reads: [[Code-experiments]], [[Code-visuomotor-adaptation-designs]].
- The Model whose structure it mirrors: [[Code-one-state-model]].

## Sources

- BayesFlow 2.0.14 source: `bayesflow/networks/summary/transformers/time_series_transformer.py`, `summary/recurrent/time_series_network.py`, `summary/recurrent/recurrent_network.py`.
- Vaswani et al. (2017), "Attention is all you need", NeurIPS (the transformer).
- Cho et al. (2014), "Learning phrase representations using RNN encoder-decoder for statistical machine translation", EMNLP (the GRU).
- Lai et al. (2018), "Modeling long- and short-term temporal patterns with deep neural networks", SIGIR (the design `TimeSeriesNetwork` follows).
- Timing probes: [journal 2026-10-09](https://github.com/opherdonchin/MotorAdpatationSBI/blob/main/docs/journal/2026-10-09.md) and the journal of 2026-10-10.
