# Brain connectivity under uncertainty

How much do the results of a brain-mapping software change when you change its settings, and does a smarter way of sampling those settings give a more stable answer?

This is the analysis code and results of my bachelor's thesis at Universidad Politécnica de Madrid (July 2025). I ran 5,000 simulations in [DSI Studio](https://github.com/frankyeh/DSI-Studio), varying three input settings, and compared two sampling methods: simple random sampling (SRS) and Latin Hypercube Sampling (LHS).

![90% range by output and sampling method](resultados/6_4_incertidumbre/rango_90_relativo_normalizado.png)

## Main results

| Question | Result |
| --- | --- |
| Is LHS less dispersed than SRS? | Yes for the total number of fibers: the 90% interpercentile range is 17% narrower (363k against 438k). For the other outputs the reduction is smaller. |
| Which setting matters most? | The FA threshold. In linear regressions it explains 75% to 85% of the variance in the number of fibers and in mean connectivity. |
| Do two different methods agree on that? | Yes. Partial rank correlation (PRCC) and Random Forest importance both put the FA threshold first. |

## How it was done

- 50 replications of 50 simulations for each sampling method: 2,500 with SRS and 2,500 with LHS
- Python scripts that generate the settings, launch DSI Studio in batches through PowerShell, check that every output exists and collect the metrics
- About 38 hours of computing and 475 GB of output on one personal computer

## What is in this repository

| Folder | Content |
| --- | --- |
| `scripts/` | Statistical analysis: descriptive statistics, regressions, sensitivity, uncertainty, per-connection metrics |
| `resultados/` | Tables (`.csv`) and figures (`.png`) produced by the scripts, numbered by thesis chapter |

Folder and variable names are in Spanish, as in the thesis.

## Limits

- One subject from the Human Connectome Project, so the results describe this software and this brain, not the population.
- The scripts read the summary tables of the simulations, which are not included here. The published tables and figures can be inspected, but the scripts will not run from a fresh copy.

## License

MIT
