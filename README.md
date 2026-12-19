# Stress test of entry-level AI employment shocks and the fiscal support ratio

Code and manuscript files for the article

> Emre Cimen. *A stress test of entry-level employment shocks from generative AI and the fiscal support ratio in 26 ageing EU countries.* 

The notebook computes what an employment shock at labour market entry would imply for the ratio of taxes to public transfers in 26 EU countries, and compares it with the effect of demographic change under ten population projections. The model is a linear, static cohort accounting model. Its results are conditional statements, not forecasts.

## Files

| File | Content |
|---|---|
| `Stress_Testing_Entry-Level_AI_Employment_Shocks.ipynb` | Notebook: data, model, grid, robustness checks, independent recomputation |

## Data

Place these files next to the notebook before running it:

| File | Source |
|---|---|
| `ENTA_esa.zip`, `ENTA_nta.zip`, `ENTA_units.csv` | European National Transfer Accounts V.2.0.1, https://doi.org/10.5281/zenodo.24141615 |
| a file with `proj_25np` in its name | Eurostat, EUROPOP2025, population on 1 January by age, sex and type of projection |
| a file with `proj_25nanmig` in its name | Eurostat, EUROPOP2025, assumptions for net migration by age, sex and type of projection |
| `eurostat_lfsa_egais.csv` | Eurostat, EU Labour Force Survey, table `lfsa_egais` |
| `eurostat_lfsa_egai2d.csv` | Eurostat, EU Labour Force Survey, table `lfsa_egai2d` |

EUROPOP2025 metadata: https://ec.europa.eu/eurostat/cache/metadata/en/proj_25n_esms.htm

The notebook downloads the remaining inputs itself:

- UN World Population Prospects 2024, from the R package `wpp2024`: https://github.com/PPgp/wpp2024
- Occupational exposure scores of Eloundou et al. (2024): https://github.com/openai/GPTs-are-GPTs
- SOC to ISCO-08 crosswalk: https://github.com/eworx-org/iscoCrosswalks

## How to run

1. Put the data files listed above in the folder of the notebook.
2. Run `Stress_Testing_Entry-Level_AI_Employment_Shocks.ipynb` from top to bottom. It writes its results to the folder `results_grid`.

The notebook tests its own results before reporting them and recomputes the central quantities with separately written code (`independent_check.csv`).

## Contact

Emre Cimen, Eskisehir Technical University, ecimen@eskisehir.edu.tr
