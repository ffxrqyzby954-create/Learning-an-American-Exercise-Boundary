# Learning an American Exercise Boundary

**Zhouding Liu** · Preliminary Research Draft — Version 1.0 · December 22, 2026

[Read the paper](Learning_an_American_Exercise_Boundary.pdf) · [LaTeX source](Learning_an_American_Exercise_Boundary.tex)

For an American claim with known Brownian dynamics, one payoff query at a specified state can locate the exercise threshold. Learning a rule before the state is specified can require exponentially many queries.

## Results

The construction uses bounded smooth rewards, with dimension-independent bounds on all derivatives up to any prescribed finite order. The exercise region has a Lipschitz graph. Under a standard Gaussian test distribution the paper proves:

- a sharp order of growth for the number of offline payoff queries needed for constant mean boundary accuracy, even with local derivatives
- an inverse-polynomial regret lower bound for a reusable policy that observes realized rewards along the test path
- an exponential size lower bound for some ReLU boundary approximations, allowing arbitrary depth and real coefficients

## Scope

[D51 in the earlier MathFinLib survey](https://github.com/formal-applied-math/mathfinlib/blob/main/docs/open-problems.md) concerns the computational cost of free boundaries. The result is for a local oracle and a broad smooth reward class. It does not impose a small network description on the input payoff or give a hardness theorem for a single initial option value.

**Keywords** · optimal stopping, oracle complexity, exercise policy, Gaussian approximation, American option.

## Build

Run `latexmk -pdf Learning_an_American_Exercise_Boundary.tex` with a standard LaTeX distribution. The bibliography is embedded.
