# Renormalization and the 2D Ising model

This repository contains notebooks and reports for the renormalization homework on the two-dimensional Ising model. Homework 1 uses single-spin Metropolis updates to study equilibration, autocorrelation, blocking estimates of statistical uncertainty, simulation-length dependence, and finite-volume effects at inverse temperatures including $\beta=0.5$ and $\beta=0.45$. Homework 2 uses Wolff cluster updates to study susceptibility peaks and estimate the critical exponents $\nu$ and $\gamma$ using finite-size scaling.

## AI-assisted development

This work was developed collaboratively by Mihaly Marko Cserpak and OpenAI Codex. Mihaly defined the physical questions, selected the simulation cases, directed the analysis, and reviewed the results. Codex assisted with:

- implementing and reorganizing Python notebook cells;
- distinguishing attempted spin flips from Monte Carlo sweeps;
- diagnosing long-lag autocorrelation artifacts;
- implementing hot/cold equilibration comparisons;
- calculating exponential and integrated autocorrelation times;
- constructing blocking estimates and uncertainty-versus-length studies;
- producing finite-volume and convergence plots; and
- validating the notebook structure and code syntax.

All reported numerical values and plots were produced by executing the simulation code locally. The AI did not supply or fabricate simulation data. Its role was to help write, review, debug, and explain the analysis under the author's direction.

Because local Metropolis simulations near the critical point can have long autocorrelation times, results should be interpreted using the equilibration, autocorrelation, and blocking checks included in the notebook.

## Files

- [Homework 1 notebook](hw_1/hw_1.ipynb) and [report](hw_1/main%20%2813%29.pdf).
- [Homework 2 notebook](hw_2/hw_2.ipynb), including its AI usage statement.
- [Homework 2 report](hw_2/build/main.pdf) and [LaTeX source](hw_2/main.tex), including the AI usage statement and references.
- [Homework 2 figures](hw_2/figures/) and [fitted parameters with uncertainties](hw_2/critical_exponent_fits.json).

Temporary simulation caches, Python environments, and intermediate build files are excluded from version control.
