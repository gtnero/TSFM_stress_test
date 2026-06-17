# AI Forecasting Notebooks

This repository contains **Google Colab notebooks** designed to reproduce stress tests and forecasting experiments on retail demand and observability metrics. All notebooks are self-contained and intended to be run end-to-end on Google Colab.

## Execution Order

The notebooks should be run in the following order:

1. **[`notebooks/Retail_Benchmark.ipynb`](notebooks/Retail_Benchmark.ipynb)** — Multivariate forecasting experiments on the [Kaggle Tabular Playground Series - Sep 2022](https://www.kaggle.com/competitions/tabular-playground-series-sep-2022/data) dataset. Includes statistical baselines and Chronos-2 forecasts.

2. **[`notebooks/TimesFM_2_5_Retail_Benchmark.ipynb`](notebooks/TimesFM_2_5_Retail_Benchmark.ipynb)** — Multivariate forecasting experiments on the same [Kaggle Tabular Playground Series - Sep 2022](https://www.kaggle.com/competitions/tabular-playground-series-sep-2022/data) dataset using the foundation model TimesFM 2.5.

3. **[`notebooks/Chronos2_Retail_ColdForecast.ipynb`](notebooks/Chronos2_Retail_ColdForecast.ipynb)** — Cold-start problem experiments. Simulates cold-start scenarios over the same [Kaggle Tabular Playground Series - Sep 2022](https://www.kaggle.com/competitions/tabular-playground-series-sep-2022/data) dataset, evaluating how Chronos-2 handles limited historical context with and without cross-learning.

4. **[`notebooks/Observability_Data_BOOM.ipynb`](notebooks/Observability_Data_BOOM.ipynb)** — Experiments on rare and challenging forecasting regimes using the BOOM (Benchmark of Observability Metrics) dataset.

## Repository Structure

```
.
├── README.md
├── .gitignore
├── notebooks/
│   ├── Retail_Benchmark.ipynb
│   ├── TimesFM_2_5_Retail_Benchmark.ipynb
│   ├── Chronos2_Retail_ColdForecast.ipynb
│   └── Observability_Data_BOOM.ipynb
└── datasets/
    └── data-tabular-playground/
        ├── train.csv.zip
        └── test.csv.zip
```

## Notebooks Overview

### 1) notebooks/Chronos2_Retail_ColdForecast.ipynb
Main objective:
- Evaluate Chronos-2 on retail sales forecasting with and without cross-learning.

What it includes:
- Kaggle Tabular Playground Series Sep 2022 retail dataset preprocessing.
- Calendar and holiday feature engineering (`day_of_week`, `month`, `holiday_name`, `is_holiday`).
- Cold-start simulation by truncating history of one target series.
- Experiments under four settings:
  - Univariate + covariates
  - Univariate without covariates
  - Multivariate (cross-learning) + covariates
  - Multivariate (cross-learning) without covariates
- Runtime tracking per experiment (`forecast_seconds`, `total_seconds`) and consolidated timing summary.

### 2) notebooks/TimesFM_2_5_Retail_Benchmark.ipynb
Main objective:
- Benchmark TimesFM 2.5 on the same retail dataset and compare setup variants.

What it includes:
- TimesFM installation from source and editable mode usage.
- Notes to re-enable external regressor support (`xreg`) in TimesFM 2.5.
- Retail preprocessing pipeline similar to the Chronos notebook.
- Benchmark sections with plots and forecasting metric evaluation.

Important note:
- This notebook contains Colab-specific path and install steps (for example `/content/timesfm`).

### 3) notebooks/Retail_Benchmark.ipynb
Main objective:
- Broad benchmark notebook for retail forecasting models.

What it includes:
- Chronos-2 and StatsForecast-related setup.
- Retail data ingestion and feature engineering.
- Multiple evaluation blocks and visual comparison outputs.

### 4) notebooks/Observability_Data_BOOM.ipynb
Main objective:
- Benchmark forecasting models on the BOOM (Benchmark of Observability Metrics) dataset.

What it includes:
- BOOM dataset context (Datadog observability metrics).
- Environment and dependency setup for `uni2ts`/Moirai and baseline statistical models.
- Intermittent demand benchmarking models (Croston variants, IMAPA).
- Comparison sections between statistical baselines and foundation-model style approaches.

Important note:
- The notebook is heavily Colab-oriented and includes environment reset and reinstall steps.

## Data Sources

- Retail data:
  - Kaggle Tabular Playground Series Sep 2022
  - https://www.kaggle.com/competitions/tabular-playground-series-sep-2022/data
- Observability data:
  - BOOM dataset on Hugging Face
  - https://huggingface.co/datasets/Datadog/BOOM

## Typical Python Dependencies

The notebooks reference these libraries (depending on the notebook):

- `pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`
- `torch`
- `chronos-forecasting`
- `statsforecast`, `utilsforecast`
- `holidays`
- `transformers`, `datasets`, `huggingface_hub`
- `uni2ts` (Moirai/Moirai2)
- `tqdm`

## Recommended Execution Order

See the **Execution Order** section at the top of this file.

## Reproducibility Notes

- Several installation cells are designed for Google Colab and may need adaptation for local environments.
- Some notebooks include duplicate or alternative install sections; run only the branch that matches your environment.
- To compare runtime fairly, use the same hardware backend (CPU/GPU) across runs.
- Keep random seeds fixed when adding new experiments.
