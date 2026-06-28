# Reports

This directory contains experiment summaries, plots, and offline evaluation artifacts.

Some files are safe to publish as aggregate results, while long prediction and simulation CSV files are ignored because they reconstruct operational time series.

## Structure

```text
reports/
├── experiments/
└── offline_evaluation/
```

## `reports/experiments`

Contains intermediate experiment outputs from `02_lstm_training.ipynb`.

Publishable aggregate files:

| File | Description |
|---|---|
| `experiment_results.csv` | Main experiment metrics |
| `experiment_results_with_delta.csv` | Experiment metrics including delta_T model |
| `delta_experiment_result.csv` | Delta_T experiment metrics |
| `delta_error_summary.csv` | Delta_T error summary |
| `delta_transition_regimes.csv` | Delta_T transition regime analysis |
| `level_vs_delta_regimes.csv` | Level LSTM vs delta_T LSTM comparison |

Ignored files:

```text
reports/experiments/*_predictions.csv
```

These files contain timestamped predictions and are treated as derived operational time series.

## `reports/offline_evaluation`

Contains final aggregate tables and plots from `03_offline_evaluation.ipynb`.

Publishable summary files include:

| File | Description |
|---|---|
| `offline_metric_table.csv` | Final model metric table |
| `offline_regime_analysis.csv` | Error analysis by operating regime |
| `offline_policy_summary.csv` | Conservative policy simulation summary |
| `offline_economic_effect_summary.csv` | Scenario economic estimate |
| `offline_temperature_impact_summary.csv` | Temperature impact proxy summary |
| `*.png` | Figures used in the README |

Ignored files:

```text
reports/offline_evaluation/offline_policy_simulation.csv
reports/offline_evaluation/offline_temperature_impact.csv
```

These files contain long timestamped simulation outputs and are treated as derived operational time series.
