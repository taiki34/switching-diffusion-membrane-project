# Switching Diffusion of a Membrane Molecule

Bocconi University course project for Stochastic Processes and Simulation in Natural Sciences (2026/27).

**Author:** Taiki Causton

This project investigates how the persistence of two hidden mobility states affects the movement of a molecule on a membrane. A free molecule diffuses quickly, while a bound molecule moves more slowly. The analysis simulates both regimes, studies their observable effects and evaluates whether previous displacements improve forecasts of the next displacement.

[Main notebook](switching_diffusion_project.ipynb)

## Method

- Model switching between free and bound states with a two-state Markov chain and simulate two-dimensional Brownian increments with state-dependent diffusion coefficients.
- Vary the switching parameter while keeping the stationary proportions fixed (65% free and 35% bound).
- Simulate 400 trajectories of 300 steps per setting, using seed 42.
- Compare state durations, mean squared displacement, lagged displacement distributions and correlations of squared steps.
- Apply a two-state Bayesian filter to observed positions and evaluate one-step-ahead predictive densities on independent simulated paths against a stationary-mixture baseline.

## Results

| Switching parameter | Baseline negative log score | Filter negative log score | Mean improvement | State accuracy |
|---:|---:|---:|---:|---:|
| 0.05 | 3.007 | 2.755 | 0.251 | 96.7% |
| 0.20 | 2.997 | 2.861 | 0.136 | 91.6% |
| 0.60 | 2.994 | 2.968 | 0.026 | 86.9% |

Lower negative log scores indicate better predictions. Slower switching produces longer mobility spells and more persistent squared-step correlations. The mean squared displacement remains approximately the same across settings, but the filter gains more from previous observations when switching is slow. The baseline state accuracy is 65% in every setting.

## Reproduce the analysis

```bash
python -m venv .venv
source .venv/bin/activate
pip install numpy pandas matplotlib jupyterlab
jupyter lab
```

Open `switching_diffusion_project.ipynb` and run the notebook from top to bottom. Trajectories are generated within the notebook and require no external data.

## Limitations

The model uses illustrative parameters, two constant diffusion coefficients and state changes at discrete observation times. Positions are assumed to be observed without measurement error. Both forecasts know the simulation parameters. The reported performance describes simulated paths, and an extension could estimate the parameters using experimental trajectories.
