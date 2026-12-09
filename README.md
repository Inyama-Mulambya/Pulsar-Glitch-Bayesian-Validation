# Pulsar Glitch Statistical Analysis and Bayesian Distribution Modelling

A research code repository accompanying an MSc study of pulsar glitch sizes and the waiting times between successive glitches. The analysis combines pulsar glitch observations from the Jodrell Bank Observatory (JBO) glitch catalogue with spin parameters from the ATNF Pulsar Catalogue.

## Research overview

The study investigates the statistical behaviour of pulsar glitch sizes and inter-glitch waiting times, with particular attention to the distributional properties of frequently glitching pulsars and possible relationships between glitch behaviour and pulsar spin properties.

The working dataset used in the notebooks contains 706 glitches from 239 pulsars. A focused sample of nine pulsars with at least ten recorded glitches was used for several individual-pulsar distribution analyses.

## Analysis included

### 1. Glitch-size and waiting-time distributions

The distribution-analysis notebook includes individual-pulsar glitch-size and waiting-time samples; ensemble distributions; histograms and kernel-density visualisations; candidate distribution fitting (normal, lognormal, exponential and power-law); likelihood-based model comparison and Bayesian Information Criterion (BIC) calculations; selected Kolmogorov–Smirnov goodness-of-fit tests; and Hartigan's Dip Test and exploratory mixture-model comparisons for investigating bimodality.

### 2. Bayesian distribution modelling

PyMC is used for Markov chain Monte Carlo (MCMC) inference on individual-pulsar glitch-size and waiting-time distributions. The notebook includes posterior summaries, trace and posterior plots, and posterior-predictive checks.

**Important distinction:** the Bayesian models in the research notebook model glitch-size and waiting-time distributions separately. They do not constitute a Bayesian regression or Bayesian correlation model between glitch size and waiting time.

### 3. Correlations, catalogue properties and glitch activity

The catalogue-analysis notebook includes cross-matching glitching pulsars with ATNF catalogue properties; selected comparisons of glitch size with pulsar spin parameters; a Vela (J0835−4510) glitch-size versus subsequent waiting-time analysis using Pearson correlation; calculation of the modified glitch activity parameter,

\[
A_g \simeq \frac{N_g-1}{N_g(t_{N_g}-t_1)}
\sum_{i=1}^{N_g}\frac{\Delta\nu_i}{\nu};
\]

a comparison of glitch activity with surface magnetic field using Spearman rank correlation; a P–Pdot diagram; and catalogue tables.

The notebooks are the preserved working analysis. Some correlations and follow-up analyses described in the wider thesis are not fully represented in the supplied code. In particular, characteristic-age comparisons and a complete set of activity-versus-spin-parameter analyses should not be assumed to be reproducible from the current notebooks.

## Repository structure

```text
.
├── README.md
├── requirements.txt
├── data/
│   └── README.md
└── notebooks/
    ├── 01_distribution_and_bayesian_modelling.ipynb
    └── 02_catalogue_correlations_and_activity.ipynb
```

## Data

The catalogue spreadsheets are not included in this repository. Obtain the relevant catalogue data from their original sources and place the working files in `data/` using these filenames:

- `PulsarGlitchData12_24.xlsx`
- `ATNFcatelogue.xlsx`

The notebooks expect to be run with the working directory set to `notebooks/`, and use relative paths to `../data/`.

## Installation

Create and activate a Python environment, then install the dependencies:

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

Open the notebooks with Jupyter:

```bash
jupyter notebook
```

Run the notebooks in numerical order. Some cells are exploratory and may require review or adjustment before they can be rerun from a fresh environment.

## Reproducibility and interpretation notes

- These are research notebooks developed during the MSc project, rather than a production-ready Python package.
- The first notebook contains repeated fitting approaches and exploratory model variants. The final thesis methodology, rather than every experimental cell, determines which results should be interpreted as reported findings.
- The second notebook contains some incomplete plotting and correlation code. In particular, its all-pulsar glitch-size/waiting-time plotting cell is unfinished.
- Some correlation calculations pair multiple glitches from the same pulsar with a single catalogue spin parameter. Such observations are clustered by pulsar and should not be treated as independent measurements without an appropriate statistical treatment.
- The Pearson and Spearman analyses are frequentist correlation analyses. They are separate from the PyMC distribution models.
- The existing `pulsar_analytics_suite.py` file in the earlier repository version is a separate prototype. Its generic Bayesian correlation routine was not the PyMC distribution modelling implemented in the supplied MSc notebook and should not be presented as a result of that thesis analysis.

## Author

**Inyama Chiminsa Mulambya**  
MSc Astrophysics  
Research interests: neutron stars, pulsar glitches, statistical astrophysics and Bayesian inference.
