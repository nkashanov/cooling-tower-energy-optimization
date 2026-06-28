# Publishing Notes

Do not upload this project by dragging the whole local folder into GitHub in the browser.

The repository contains private local files that must not be published:

- `data/raw/*.csv`
- `data/processed/*.csv`
- `reports/experiments/*_predictions.csv`
- `reports/offline_evaluation/offline_policy_simulation.csv`
- `reports/offline_evaluation/offline_temperature_impact.csv`
- `.venv/`
- `tmp/`
- trained models and scaler files

Use Git so `.gitignore` is applied:

```bash
git init
git add .
git status
```

Before committing, check that private files are not staged. The staged files should include code, notebooks, README files, aggregate result tables, and plots, but not source operational archives or reconstructed time-series CSV files.

Recommended extra check:

```bash
git status --short
```

If any private CSV from `data/raw`, `data/processed`, long prediction outputs, or simulation outputs appears in the staged list, unstage it before committing.
