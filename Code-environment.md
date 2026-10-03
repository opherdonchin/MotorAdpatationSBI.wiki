| | |
|---|---|
| **Kind** | code |
| **Status** | draft |
| **Covers** | `pyproject.toml`, `tests/test_environment.py` |
| **As of** | `042f451` |

## What it does

`pyproject.toml` defines the software environment, and pixi builds it:
`pixi install` creates it from the lockfile, and `pixi run test` checks it.

The environment provides Python 3.12 with JAX on the GPU, Keras (running on JAX),
BayesFlow, PyMC and ArviZ, plus JupyterLab, pytest and ruff. It also installs this
repo's three importable packages, `motor_sbi`, `models` and `designs`, in editable
form, so changes to the code take effect without reinstalling.

`tests/test_environment.py` holds five smoke tests. They check the installation, not
any scientific result:

1. Keras is using the JAX backend.
2. JAX sees the GPU.
3. `motor_sbi`, `models` and `designs` import.
4. A tiny PyMC model recovers a known mean.
5. A tiny BayesFlow model simulates, trains for two epochs and produces finite samples.

## How and why

- **Where packages come from** ([pyproject.toml#L20-L44](https://github.com/opherdonchin/MotorAdpatationSBI/blob/042f451/pyproject.toml#L20-L44)).
  Everything comes from conda-forge except BayesFlow, which only exists on PyPI.
  conda-forge supplies the compiler and linear-algebra libraries PyMC needs. Reasons:
  [decision 0001](https://github.com/opherdonchin/MotorAdpatationSBI/blob/main/docs/decisions/0001-pixi-conda-forge.md).
- **GPU** ([L22-L23](https://github.com/opherdonchin/MotorAdpatationSBI/blob/042f451/pyproject.toml#L22-L23), [L31-L32](https://github.com/opherdonchin/MotorAdpatationSBI/blob/042f451/pyproject.toml#L31-L32)).
  The platform entry declares that CUDA 12 is available, and `jaxlib` is restricted to
  its CUDA builds. Without both, pixi would install a CPU-only JAX.
- **Pins** ([L30-L35](https://github.com/opherdonchin/MotorAdpatationSBI/blob/042f451/pyproject.toml#L30-L35), [L43](https://github.com/opherdonchin/MotorAdpatationSBI/blob/042f451/pyproject.toml#L43)).
  The fast-moving packages are pinned to a minor version, BayesFlow to an exact
  version. `pixi.lock` pins every package exactly; the manifest pins say how far a
  re-lock is allowed to move.
- **Three packages in one install** ([L14-L16](https://github.com/opherdonchin/MotorAdpatationSBI/blob/042f451/pyproject.toml#L14-L16)). The
  framework (`motor_sbi`), the Models (`models`) and the Task and experiment designs
  (`designs`) are kept apart on purpose
  ([decision 0006](https://github.com/opherdonchin/MotorAdpatationSBI/blob/main/docs/decisions/0006-models-tasks-and-designs.md)),
  but notebooks import all three, so all are packages of the one distribution, all
  under `src/`.
- **Naming checked by ruff** ([L61-L70](https://github.com/opherdonchin/MotorAdpatationSBI/blob/042f451/pyproject.toml#L61-L70)). `ruff`
  checks PEP 8 naming, except for the symbols of a Model's equations (`A`, `B`,
  `mu_logit_A`), which are listed by name.
- **Keras backend** ([L46-L47](https://github.com/opherdonchin/MotorAdpatationSBI/blob/042f451/pyproject.toml#L46-L47)). The environment sets
  `KERAS_BACKEND=jax` on activation. Reasons:
  [decision 0003](https://github.com/opherdonchin/MotorAdpatationSBI/blob/main/docs/decisions/0003-keras-jax-backend.md).
- **Seeding in the tests** ([test_environment.py#L64-L76](https://github.com/opherdonchin/MotorAdpatationSBI/blob/042f451/tests/test_environment.py#L65-L77)).
  One root generator is split into separate streams for simulation and for Keras. The
  BayesFlow simulator functions use their stream directly from the enclosing scope,
  because BayesFlow's simulator wrapper takes no `rng` argument.

## How it fits the larger project

Everything else runs inside this environment. It serves the first quick win (BayesFlow
recovering the parameters of a one-state model) and already includes PyMC for the later
hierarchical step. The smoke tests are the first thing to run after any change to
dependencies.

## Invariants and pitfalls

- **Never edit `pixi.lock` by hand.** Change `pyproject.toml`, then re-lock.
- **HSSM cannot simply be added.** BayesFlow 2.0.13 and later need `numpy >= 2.5.1`;
  HSSM 0.5.0 needs `numpy < 2.5`. See
  [issue #4](https://github.com/opherdonchin/MotorAdpatationSBI/issues/4).
- **PyMC sampling after JAX is loaded.** PyMC's default multi-core sampling forks the
  process, which can deadlock once JAX is imported. The test uses `cores=1`
  ([L51](https://github.com/opherdonchin/MotorAdpatationSBI/blob/2c11b3a/tests/test_environment.py#L51)); the setup for notebooks is still to be
  decided.
- **`CouplingFlow` with one parameter does not build.** The test uses `FlowMatching`
  for that reason ([L85-L87](https://github.com/opherdonchin/MotorAdpatationSBI/blob/2c11b3a/tests/test_environment.py#L85-L87)). It is a property
  of coupling flows, not a version problem.
- **The machine needs an NVIDIA GPU with a CUDA 12 capable driver.** On a machine
  without one, `pixi install` fails rather than falling back to CPU.
