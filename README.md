# 🌌 Pulsar Glitch Statistical Analysis and Bayesian Validation

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Research-Computational%20Astrophysics-142B4A?style=for-the-badge](https://img.shields.io/badge/Research-Computational%20Astrophysics-142B4A?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Language-Python-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Language-Python-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Statistics-Bayesian%20Inference-6A5ACD?style=for-the-badge](https://img.shields.io/badge/Statistics-Bayesian%20Inference-6A5ACD?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Status-In%20Development-16A085?style=for-the-badge](https://img.shields.io/badge/Status-In%20Development-16A085?style=for-the-badge)" />
\</p>

\<p align="center">
&#x20; \<b>Statistical modelling · Neutron stars · Pulsar glitches · Bayesian inference\</b>
\</p>

A Python-based computational framework for investigating pulsar glitch-size distributions, waiting-time distributions, correlations with pulsar rotational properties, and the statistical evidence for multiple glitching regimes.

---

## 🔭 1. Project Overview

Pulsar glitches are sudden increases in the rotational frequency of neutron stars. Their statistical properties provide an important means of investigating neutron-star interiors, particularly the dynamics of superfluid components and the transfer of angular momentum within the star.

This project develops and applies computational and statistical methods to investigate the distributions of pulsar glitch sizes and waiting times, their relationships with pulsar properties, and the possibility of multiple underlying glitching regimes.

The analysis combines descriptive statistics, parametric distribution fitting, model comparison, non-parametric statistical tests, correlation analysis, and Bayesian inference using Python.

The project is based on research conducted for the MSc in Astrophysics at the University of Nigeria, Nsukka.

## 🎯 2. Research Objectives

- Investigate the statistical distributions of fractional glitch sizes and waiting times between successive glitches.
- Evaluate single-component statistical distributions and compare them with mixture models.
- Test for evidence of bimodality and other departures from unimodal distributions.
- Investigate relationships between individual glitch sizes and pulsar rotational properties.
- Examine relationships between glitch activity and pulsar rotational properties.
- Investigate correlations between glitch sizes and waiting times.
- Apply Bayesian inference to estimate uncertainty in the glitch-size–waiting-time correlation coefficient.
- Characterise the pulsar population using the period–period derivative (P–Ṗ) diagram.

## 🗂️ 3. Data Sources and Preparation

The analysis uses two principal astronomical data sources.

### 3.1 Jodrell Bank Observatory (JBO) Glitch Catalogue

The JBO glitch catalogue provides recorded pulsar glitch events, including:

- Glitch epochs.
- Fractional rotational-frequency changes, Δν/ν.
- Other recorded glitch parameters where available.

### 3.2 ATNF Pulsar Catalogue

The ATNF Pulsar Catalogue provides pulsar-level properties, including:

- Rotational period (P).
- Period derivative (Ṗ).
- Surface magnetic field strength (Bₛ).
- Characteristic age (τc).

### 3.3 Data Preparation

Glitch measurements are associated with their corresponding pulsars using pulsar identifiers. The resulting dataset combines individual glitch measurements with the relevant pulsar-level properties.

The catalogues are continuously updated. Consequently, the complete catalogue datasets are not bundled with this repository. Instead, the repository documents the required data sources, expected input structure, and preparation procedures to support reproducibility.

Users should record the catalogue versions or access dates used in their analyses.

## 📊 4. Statistical and Computational Methods

### 4.1 Descriptive and Non-parametric Distribution Analysis

The initial investigation of glitch sizes and waiting times uses:

- Descriptive statistical analysis.
- Kernel Density Estimation (KDE) to examine underlying distribution shapes.
- Cumulative Distribution Functions (CDFs) to investigate the cumulative behaviour of the measurements.

These methods provide an initial assessment of the distributions before parametric modelling.

### 4.2 Single-component Distribution Fitting

Individual parametric distributions are fitted separately to the relevant glitch measurements.

The distributions considered include:

- Gaussian (normal) distribution.
- Log-normal distribution.
- Power-law distribution.
- Exponential distribution.

The fitted models are used to investigate how well different statistical distributions describe the observed glitch sizes and waiting times.

### 4.3 Mixture Models

Mixture models are introduced as additional candidates during model comparison, following the initial single-component distribution fitting.

The mixture models considered include:

- Double Gaussian mixture.
- Double log-normal mixture.
- Gaussian–lognormal mixture.

These models allow the investigation of distributions that may contain more than one underlying component. Their performance is compared with single-component alternatives using the Bayesian Information Criterion.

### 4.4 Model Selection and Statistical Tests

Bayesian statistics was used to support the comparison of the unimodal and bimodal distribution models. Model fitting and BIC evaluation were implemented using the LMFIT Python package.

**Bayesian Information Criterion (BIC)**

The BIC provides a criterion for comparing statistical models while accounting for model complexity. It is calculated as:

[
\mathrm{BIC}=k\ln(n)-2\ln(L)
]

where:

- (k) is the number of parameters estimated by the model.
- (n) is the number of observations.
- (L) is the maximised likelihood function for the selected model.
- (\ln) denotes the natural logarithm.

Lower BIC values indicate a more favourable balance between model fit and complexity.

The criterion is applied to compare both single-component and mixture models. The formulation follows Anantharaman and Bhattacharya (2025).

**Kolmogorov–Smirnov (KS) Test**

The KS test is used to evaluate the agreement between empirical distributions and fitted theoretical distributions.

**Hartigan's Dip Test**

Hartigan's Dip Test is used to investigate deviations from unimodality and assess evidence for multimodal distributions. It is implemented using the `scipy.stats` Python package.

### 4.5 Glitch Activity Parameter

The glitch activity parameter is calculated using a qualitatively modified expression that avoids overestimation, following Montoli et al. (2021), Antonelli et al. (2023), and Eya and Iyida (2024):

[
A_g \approx
\frac{N_g-1}{N_g(t\_{N_g}-t_1)}
\sum\_{i=1}^{N_g}\frac{\Delta\nu_i}{\nu}
]

where:

- (N_g) is the total number of recorded glitches for a pulsar.
- (t\_{N_g}) is the epoch of the last recorded glitch.
- (t_1) is the epoch of the first recorded glitch.
- (\Delta\nu_i/\nu) is the fractional frequency change associated with the (i)-th glitch.

This formulation estimates glitch activity over the interval between the first and last recorded glitches, accounting for the number of intervals between successive events.

### 4.6 Correlation Analysis

Correlation analysis investigates relationships between glitch properties and pulsar rotational characteristics.

**A. Individual glitch size and pulsar properties**

Individual fractional glitch sizes are investigated against:

- Rotational period (P).
- Surface magnetic field strength (Bₛ).
- Characteristic age (τc).

Each individual glitch measurement is associated with the corresponding pulsar-level property. Glitch sizes are not averaged per pulsar for this analysis.

Spearman rank correlation is used to investigate monotonic associations.

**B. Glitch activity and pulsar properties**

The calculated glitch activity parameter is investigated against:

- Rotational period (P).
- Surface magnetic field strength (Bₛ).
- Characteristic age (τc).

Spearman rank correlation is used to investigate monotonic associations between these pulsar-level quantities.

**C. Glitch size and waiting time**

The relationship between individual glitch sizes and waiting times between successive glitches is investigated using both:

- Pearson correlation coefficient ((r)), which measures linear association.
- Spearman rank correlation coefficient ((\rho)), which measures monotonic association.

Both coefficients are used to examine the direction and consistency of the relationship.

For each pulsar, the signs of the Pearson and Spearman coefficients are compared. Their sign agreement is then examined across the sample of nine pulsars.

Following Fuentes et al. (2019), the cumulative probability of obtaining the same sign in at least (n) pulsars out of the total sample, (n_t=9), is evaluated:

P(n\mid n_t)+P(n+1\mid n_t)+\cdots+P(n_t\mid n_t)
]

Equivalently,

\sum\_{k=n}^{n_t}P(k\mid n_t)
]

This provides a measure of how unlikely the observed level of sign agreement would be under the assumed probability model.

*Note: The binomial null probability and independence assumptions used in this calculation will be verified against the original analysis.*

### 4.7 Bayesian Inference and MCMC Analysis

Bayesian inference was used specifically for the glitch-size–waiting-time correlation analysis to estimate the uncertainty associated with the correlation coefficient, rather than relying exclusively on point estimates.

The analysis was implemented using the PyMC Python package, which performs Markov Chain Monte Carlo (MCMC) sampling to estimate posterior distributions.

Bayes' theorem describes the relationship between the prior, likelihood, evidence, and posterior distributions:

[
P(\theta\mid D)=
\frac{P(D\mid\theta)P(\theta)}{P(D)}
]

where:

- (\theta) represents the parameter of interest, such as the correlation coefficient (r).
- (D) represents the observed data.
- (P(\theta\mid D)) is the posterior distribution.
- (P(D\mid\theta)) is the likelihood.
- (P(\theta)) is the prior distribution.
- (P(D)) is the evidence or marginal likelihood.

The evidence is obtained by integrating over all possible parameter values:

[
P(D)=\int P(D\mid\theta)P(\theta),d\theta
]

The posterior distribution provides an updated assessment of the parameter after considering the observed data.

The MCMC posterior samples are used to calculate:

- **Posterior mean:** The average estimated value of the correlation coefficient given the observed data.
- **Posterior standard deviation:** A measure of the spread and uncertainty of the posterior distribution.
- **Highest Density Intervals (HDIs):** Credible intervals identifying a region containing a specified proportion of the posterior probability at the highest density.

The posterior estimates and HDIs are compared with the observed correlation coefficients to assess the strength and uncertainty of the inferred relationship.

The Bayesian formulation follows van de Schoot et al. (2021).

### 4.8 Pulsar Population Characterisation: P–Ṗ Diagram

The period–period derivative diagram is used to visualise the distribution of pulsars in rotational parameter space.

The diagram uses:

- Rotational period (P).
- Period derivative (Ṗ).

It can also include reference lines associated with characteristic age and surface magnetic field strength.

The characteristic age is conventionally estimated as:

[
\tau_c=\frac{P}{2\dot P}
]

The surface magnetic field strength is conventionally approximated by:

[
B_s\approx3.2\times10^{19}\sqrt{P\dot P}\ \mathrm{G}
]

These expressions assume conventional magnetic-dipole spin-down.

The P–Ṗ diagram provides population-level context for the pulsars investigated in the glitch analysis. It is a separate visualisation and does not represent a glitch-size versus period-derivative correlation.

## 🛠️ 5. Computational Tools

The project uses Python and scientific computing libraries.

\<p>   \<img src="[https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=flat-square\&logo=python\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white](https://img.shields.io/badge/NumPy-013243?style=flat-square\&logo=numpy\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square\&logo=scipy\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white](https://img.shields.io/badge/Pandas-150458?style=flat-square\&logo=pandas\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Matplotlib-11557C?style=flat-square](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)" />   \<img src="[https://img.shields.io/badge/PyMC-FF6F61?style=flat-square](https://img.shields.io/badge/PyMC-FF6F61?style=flat-square)" />   \<img src="[https://img.shields.io/badge/LMFIT-4B8BBE?style=flat-square](https://img.shields.io/badge/LMFIT-4B8BBE?style=flat-square)" /> \</p>

| Tool         | Application                                      |
| ------------ | ------------------------------------------------ |
| Python       | Core programming language                        |
| NumPy        | Numerical computations                           |
| Pandas       | Data handling and preparation                    |
| SciPy        | Statistical analysis and distribution fitting    |
| Matplotlib   | Scientific visualisation                         |
| LMFIT        | Parametric model fitting and model comparison    |
| PyMC         | Bayesian statistical modelling and MCMC sampling |
| Scikit-learn | Supporting statistical and computational tools   |

## 🗃️ 6. Repository Structure

The repository is intended to develop into a modular and reproducible computational framework.

A proposed structure is:

```text
Pulsar-Glitch-Bayesian-Validation/
│
├── README.md
├── requirements.txt
│
├── data/
│   └── README.md
│
├── src/
│   ├── data_preparation.py
│   ├── activity_parameter.py
│   ├── distribution_fitting.py
│   ├── mixture_models.py
│   ├── model_selection.py
│   ├── statistical_tests.py
│   ├── correlation_analysis.py
│   ├── bayesian_analysis.py
│   ├── pulsar_population.py
│   └── visualisation.py
│
├── notebooks/
│
├── results/
│   └── figures/
│
└── tests/
```

This is the intended modular organisation. Individual modules will be added as the existing analysis script is reviewed and reorganised.

## 🔁 7. Reproducibility and Data Availability

The repository aims to support transparent and reproducible statistical analysis.

To reproduce the analysis, users should:

1. Obtain the required glitch measurements from the JBO Glitch Catalogue.
2. Obtain pulsar rotational properties from the ATNF Pulsar Catalogue.
3. Record the catalogue versions or access dates.
4. Prepare and cross-match the datasets using pulsar identifiers.
5. Arrange the data in the documented input format.
6. Run the relevant analysis modules or notebooks.

The repository does not distribute complete copies of the external catalogues. This avoids relying on static versions of datasets that are periodically updated.

## 🚀 8. Scope and Future Development

The repository will progressively be developed into a modular research framework for pulsar glitch statistics.

Planned improvements include:

- Separating the analysis into reusable Python modules.
- Improving input validation and data preparation.
- Adding clear examples and documentation for each statistical method.
- Providing reproducible figures and analysis outputs.
- Expanding Bayesian modelling and posterior diagnostics.
- Adding automated tests for key calculations and statistical functions.

Future methodological extensions may also investigate approaches that explicitly account for the fact that multiple glitches from the same pulsar share the same pulsar-level properties.

## 📚 9. References

- Anantharaman and Bhattacharya (2025).
- Antonelli et al. (2023).
- Eya and Iyida (2024).
- Fuentes et al. (2019).
- Montoli et al. (2021).
- van de Schoot et al. (2021).

Full bibliographic details and additional references will be included as the repository documentation is finalised.

## 👨‍🔬 10. Author

**Inyama Chiminsa Mulambya**

MSc Astrophysics
University of Nigeria, Nsukka

Research interests: Neutron stars, pulsar glitches, Bayesian inference, computational astrophysics, and statistical modelling.

**GitHub:** [Inyama-Mulambya](https://github.com/Inyama-Mulambya)

---

\<p align="center">
&#x20; \<i>Exploring neutron-star interiors through statistical inference and computational astrophysics.\</i>
&#x20; \<br/>
&#x20; \<b>Beyond Horizons. 🌌\</b>
\</p>
