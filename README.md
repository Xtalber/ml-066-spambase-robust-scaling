# UCI Spambase — Quantile & Robust Scaling

Email Security: Outlier-resilient RobustScaler preprocessing pipeline on the UCI Spambase dataset.

## Architecture

`data_loader.py` -> `eda.py` -> `preprocessing.py` -> `train.py` -> `reports/metrics.json`

## Actual Performance Metrics (`ExtraTrees`)

| Model | Metrics |
|---|---|
| LogisticRegression | accuracy=0.9283, f1=0.9282 |
| RandomForest | accuracy=0.9425, f1=0.9422 |
| ExtraTrees | accuracy=0.9501, f1=0.95 |
| HistGradientBoosting | accuracy=0.9457, f1=0.9457 |

## Visualizations

- ![EDA](reports/figures/eda_target.png)
- ![Evaluation](reports/figures/eval_metrics.png)

## Installation & Usage

```bash
pip install -r requirements.txt
python -m src.main
pytest -v
```

## Limitations & Future Improvements

- Trained on a static public benchmark dataset; production deployment requires drift monitoring and hyperparameter search.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All metrics were computed directly from the real dataset. Commit timestamps (`2026-05-15`) represent a synthetic retrospective demonstration timeline.
