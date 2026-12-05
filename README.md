# The Impact of Residual Dust Extinction on the Cosmic Distance Ladder and the Hubble Constant: A Sensitivity Analysis of the SH0ES Cepheid Calibration

## Overview

This project investigates the sensitivity of the SH0ES 2022 Cepheid-based cosmic distance ladder to residual Wesenheit extinction and its potential impact on the Hubble constant ($H_0$).

## Research Question

To what extent can residual extinction-related offsets in Cepheid Wesenheit magnitudes affect the calibration of the cosmic distance ladder and the inferred value of $H_0$?

## Methodology

- Reanalysis of the published SH0ES 2022 distance-ladder dataset.
- Generalized Least Squares (GLS) fitting of the complete 46-parameter model.
- Application of controlled residual Wesenheit offsets ($\Delta W$) to 2,150 Cepheid observations in 37 Type Ia supernova host galaxies.
- Host-galaxy distance sensitivity analysis.
- Comparison with the Planck 2018 base-$\Lambda$CDM reference.
- Gaussian nuisance-parameter analysis.

## Data Sources

The analysis uses the SH0ES 2022 companion dataset provided by Högås and Mörtsell (2025).

[SH0ES 2022 Dataset – GitHub](https://github.com/marcushogas/Cepheid-Distance-Ladder-Data/tree/main/SH0ES2022)

## Repository Structure

- `SH0ES_Cepheid_Distance_Ladder_Extinction_Sensitivity_Analysis.ipynb` – Main research notebook.
- `results/` – Exported numerical results (CSV).
- `figures/` – Generated visualizations (PNG).
- `docs/` – Research documentation.

## Reproducibility

Run the notebook from top to bottom using Google Colab or a Python environment with NumPy, Pandas, SciPy, and Matplotlib. The covariance matrix requires approximately 94 MB of storage, in addition to sufficient memory for processing.

## Scientific Scope

The injected $\Delta W$ values represent hypothetical residual offsets after the Wesenheit correction, not direct measurements of dust extinction. This study is a controlled sensitivity analysis and does not establish dust extinction as the cause of the Hubble tension.

## References

- Högås, M., & Mörtsell, E. (2025). *Reassessing the Cepheid-based distance ladder: implications for the Hubble constant*. MNRAS, 538, 883–906. https://doi.org/10.1093/mnras/staf308
- Riess, A. G., et al. (2022). *A comprehensive measurement of the local value of the Hubble constant*. ApJL, 934, L7. https://doi.org/10.3847/2041-8213/ac5c5b
- Planck Collaboration. (2020). *Planck 2018 results. VI. Cosmological parameters*. A&A, 641, A6. https://doi.org/10.1051/0004-6361/201833910
