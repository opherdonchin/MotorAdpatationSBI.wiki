| | |
|---|---|
| **Kind** | concept |
| **Status** | draft |

The two-state Model of adaptation as this project writes it: what it is, how it relates to the one-state Model, how its parameters are represented, and how its Prior keeps the two states apart. The choices are recorded in [decision 0008](https://github.com/opherdonchin/MotorAdpatationSBI/blob/model/two-state-decision/docs/decisions/0008-two-state-model.md) ([pull request #29](https://github.com/opherdonchin/MotorAdpatationSBI/pull/29), under review; this page follows it and will change with it).

## The idea

The plan for a movement is the sum of two parts. Both learn from the same error. One learns quickly and forgets quickly (fast); the other learns slowly and forgets slowly (slow):

```math
x^f_{t+1} = A_f\, x^f_t - B_f\, v_t\, e_t + \eta^f_t, \qquad
x^s_{t+1} = A_s\, x^s_t - B_s\, v_t\, e_t + \eta^s_t
```

```math
y_t = x^f_t + x^s_t + \varepsilon_t, \qquad e_t = y_t + p_t
```

This is the model of Smith, Ghazizadeh and Shadmehr (2006) with planning and execution noise, in the form of Hulst et al. (2020). Everything that is not new is as in the one-state Model ([[Code-one-state-model]]): the sign of the error, the vision flag $, the execution noise feeding back into the plan, the units, the Task and the Schedule Design.

| Symbol | In code | Meaning |
|---|---|---|
| ^f_t$, ^s_t$ | `x_fast`, `x_slow` | the fast and slow parts of the plan (hidden) |
| $, $ | `Af`, `As` | retention of each state, with $ below $ |
| $, $ | `Bf`, `Bs` | adaptation rate of each state, with $ above $ |
| $\sigma_\eta$ | `s_eta` | planning noise: one standard deviation, a separate draw for each state |
| $\sigma_\varepsilon$ | `s_epsilon` | execution noise |

What the two states buy, compared with one: the movement can change quickly and still hold on to something for a long time. The clearest sign is spontaneous recovery. After a long adaptation and a short reversal the movement is back near zero, but only because the fast state has been pushed the other way; the slow state still holds the first adaptation. Take vision away and the fast state decays within a few Trials, so the movement drifts back toward the first adaptation.

## It is not a generalization of the one-state Model

One might expect to get the one-state Model back by switching one state off. That does not work here, because the planning noise is shared: each state receives its own noise draw of standard deviation $\sigma_\eta$ on every Trial whatever its rates are, so a state can stop learning but cannot disappear.

Two cases come close.

- **The nearest one-state behaviour.** Let $ become very small. The slow state then ignores the error and is only its own noise, decaying by $. If $ is well below 1 it stays small. It is then extra noise in the plan and little else changes: the Model behaves like a one-state Model with the fast state's rates and more noise than $\sigma_\eta$ alone. The match is close and not exact, because that extra noise is correlated from Trial to Trial (its variance is $\sigma_\eta^2/(1-A_s^2)$).
- **An exact link, at the edge of the domain.** If the two retentions are equal,  = A_s = A$, adding the two state equations gives a single plan  = x^f_t + x^s_t$ that follows the one-state Model with adaptation rate  + B_s$ and planning noise $\sqrt 2\,\sigma_\eta$. This is used as a Check of the Simulator, because it is exact: the two Simulators must agree.

The Prior below puts almost no weight near either case. So a two-state posterior network is not expected to reproduce one-state results, and Sittings simulated from the one-state Model lie outside what it was trained on.

## How the parameters are represented

The same six parameters appear in three forms, and it matters which one a number refers to.

| Form | The six quantities | Used for |
|---|---|---|
| **Bounded** | $, $, $, $ between 0 and 1; $\sigma_\eta$, $\sigma_\varepsilon$ positive | the equations, the Simulator, stating what we believe, reporting results |
| **Logit** | $\mathrm{logit}(A_f)$, $\mathrm{logit}(A_s)$, $\mathrm{logit}(B_f)$, $\mathrm{logit}(B_s)$ | an intermediate step: translating ranges |
| **Unbounded, ordered** | $\mathrm{logit}(A_f)$, $\log d_A$, $\mathrm{logit}(B_f)$, $\log d_B$, $\log\sigma_\varepsilon$, $\log(\sigma_\eta/\sigma_\varepsilon)$ | the Prior Sampler and the posterior network |

$\mathrm{logit}(r) = \log\big(r/(1-r)\big)$ stretches the interval from 0 to 1 over the whole line: 0.5 goes to 0, 0.9 to 2.2, 0.99 to 4.6, 0.999 to 6.9. Retentions close to 1, which are crowded together in bounded form, are spread out on the logit scale.

The differences are what keeps the states in order:

```math
\mathrm{logit}(A_s) = \mathrm{logit}(A_f) + d_A, \qquad
\mathrm{logit}(B_s) = \mathrm{logit}(B_f) - d_B, \qquad d_A, d_B > 0
```

Because $ and $ are positive, the slow state always retains more and learns less than the fast one, whatever values the six unbounded numbers take. Nothing has to be rejected or cut off. This is the parameterization the lab found best for fitting in PyMC. It also matters for a posterior network: without an ordering, "fast" and "slow" could swap names and every posterior would have two mirror-image modes.

### From a range we believe to a Prior

Ranges are stated for the bounded rates, because those are what one has experience of. They are then translated in the open.

1. **State the range** of each rate as a central 95% interval: $ 0.70 to 0.90; $ 0.95 to 0.999; $ 0.10 to 0.35; $ 0.001 to 0.05.
2. **Take logits of the two ends.** A normal distribution on the logit scale with that central 95% interval has its mean halfway between them and standard deviation equal to their distance divided by  \times 1.96$. For $: logits 0.85 and 2.20, so mean 1.52 and standard deviation 0.34.
3. **Turn the slow rates into differences.** The difference gets the mean and variance that make fast-plus-difference come out with the slow rate's mean and variance from step 2. For retention: mean .93 - 1.52 = 3.40$, variance .01^2 - 0.34^2 = 0.95^2$. To be positive, the difference is log-normal with that mean and variance.

The last step is not exact, since a normal plus a log-normal is not quite normal. The slow rates come out at 0.964 to 0.9992 for $ (asked for: 0.95 to 0.999) and 0.0008 to 0.039 for $ (asked for: 0.001 to 0.05). The full tables are in the decision record.

## Overlap between the states

Ordering alone does not make a state "slow". A Prior could satisfy $ below $ with  = 0.94$ and  = 0.95$: two states that behave almost alike. Then the data cannot say how the learning is divided between them, and the posterior is stretched along the directions that trade one state against the other. That kind of degeneracy is hard to recognise later, when it shows up as poor recovery or odd calibration.

So the Prior is made responsible for keeping the states apart, in two ways.

- **The ranges do not overlap.** The highest fast retention (0.90) is below the lowest slow one (0.95), and the lowest fast adaptation rate (0.10) is above the highest slow one (0.05).
- **The differences are bounded away from zero.** Under the resulting Prior the slow time constant (hmtBc1/\log A_s$) is 6 to 240 times the fast one (central 95%), and less than twice the fast one in about one draw in four million.

The first draft of the Prior stated ranges for the differences instead of for the slow rates. It allowed a slow time constant as short as 6 Trials and a fast one as long as 20; in simulated Sittings the two states were often indistinguishable even with the true states drawn. That is what the non-overlapping ranges remove.

Some trade-off remains and is expected: the slow retention and the split of learning between the states are only weakly separated by an ordinary Sitting. Reversals and no-vision Blocks after a perturbation are where the two states come apart.

## Why we need it

It is the second Model the posterior approach is tried on ([issue #28](https://github.com/opherdonchin/MotorAdpatationSBI/issues/28)): more parameters than the one-state Model, two hidden states that add up to one movement, and known trade-offs. The question there is feasibility, not a validated answer.

## Where it appears

- [[Code-one-state-model]]: the Model it extends.
- [[Code-visuomotor-adaptation-designs]]: the Task and Schedule Generator, shared.
- [[Guide-one-state-model]]: how the one-state pieces fit together; the two-state Model has the same pieces.
- A code page for `src/models/two_state.py` comes after [pull request #30](https://github.com/opherdonchin/MotorAdpatationSBI/pull/30) is merged.

## Sources

- Smith, Ghazizadeh and Shadmehr (2006), PLoS Biology, [doi:10.1371/journal.pbio.0040179](https://doi.org/10.1371/journal.pbio.0040179).
- Hulst et al. (2020), bioRxiv, [doi:10.1101/2020.07.03.185959](https://doi.org/10.1101/2020.07.03.185959), and its model code, [thomashulst/paper-slowlearning](https://github.com/thomashulst/paper-slowlearning).
- [Decision 0008](https://github.com/opherdonchin/MotorAdpatationSBI/blob/model/two-state-decision/docs/decisions/0008-two-state-model.md) and [decision 0005](https://github.com/opherdonchin/MotorAdpatationSBI/blob/main/docs/decisions/0005-one-state-model-published-form.md).
