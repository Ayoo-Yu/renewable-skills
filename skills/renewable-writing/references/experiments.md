# Experiments Writing Guide for Renewable Energy Papers

## Goal

Convince reviewers with complete evidence on effectiveness, causality, and practical value.

## Three Core Questions

1. **Is the method better than strong baselines?** — Compare against recent baselines, report standard metrics, keep protocol fair.
2. **Which modules make the gain?** — Ablation studies for each key module, report delta to full model.
3. **How far does it generalize?** — Test on harder settings (ramp events, extreme weather, different terrains).

## Experiment Section Structure

```
\section{Experiments}
\subsection{Datasets and Experimental Setup}
\subsection{Baselines}
\subsection{Main Results}
\subsection{Ablation Studies}
\subsection{[Optional] Case Study / Visualization}
\subsection{[Optional] Sensitivity Analysis}
\subsection{[Optional] Computational Efficiency}
```

## Datasets and Setup

| Item | What to include |
|------|----------------|
| Wind farm(s) | Location, capacity, turbine count, terrain |
| Time period | Train/val/test split dates |
| Resolution | 10-min, 15-min, hourly |
| Features | SCADA, NWP, meteorological |
| Preprocessing | Missing data, outliers, normalization |
| Metrics | RMSE, MAE, CRPS, R^2 (define each) |

Common public datasets: WIND Toolkit (NREL), European Wind Atlas, Kaggle Wind Power.

Common metrics:

```
RMSE = sqrt(mean((y - y_hat)^2))
MAE  = mean(|y - y_hat|)
MAPE = mean(|y - y_hat| / |y|) * 100
R^2  = 1 - SS_res / SS_tot
CRPS = [probabilistic forecasting metric]
```

## Baselines Selection

| Category | Examples |
|----------|----------|
| Persistence | Persistence, naive seasonal |
| Statistical | ARIMA, ETS, VAR |
| ML | SVR, Random Forest, XGBoost, LightGBM |
| Deep (generic) | LSTM, GRU, TCN |
| Deep (advanced) | Transformer, Informer, Autoformer, PatchTST |
| Domain-specific | Recent RE/AE/IEEE TSTE papers |

Rule: Include at least 1-2 methods from the last 2 years in RE, Applied Energy, or IEEE TSTE.

## Main Results Table Format

```
Table X: Forecasting performance on [Dataset].

| Method          | Horizon | RMSE (MW) ↓ | MAE (MW) ↓ | R^2 ↑   |
|-----------------|---------|-------------|------------|---------|
| Persistence     | 1h      | X.XX        | X.XX       | 0.XXX   |
| LSTM            | 1h      | X.XX        | X.XX       | 0.XXX   |
| Transformer     | 1h      | X.XX        | X.XX       | 0.XXX   |
| **Ours**        | 1h      | **X.XX**    | **X.XX**   | **0.XXX**|
```

Rules: caption above table, booktabs style, bold best, metric direction in headers, consistent decimals.

## Ablation Study Design

```
Table Y: Ablation study on [Dataset], 24h horizon.

| Variant                     | RMSE (MW) | MAE (MW) | Delta |
|-----------------------------|-----------|----------|-------|
| Full model                  | X.XX      | X.XX     | -     |
| w/o [Module 1]              | X.XX      | X.XX     | +X.X% |
| Replace [Module] with [Alt] | X.XX      | X.XX     | +X.X% |
```

What to ablate: each proposed module, key design choices, input feature groups, hyperparameters.

## Visualization

Include at least:
1. Forecast vs. actual time-series (good + challenging cases)
2. Error distribution plot
3. Scatter plot with confidence intervals
4. Attention/feature map (if applicable)
5. Ramp event analysis (critical for RE)

## Rigor Checklist

1. Are baselines recent and relevant?
2. Are metrics standard for this task?
3. Is ablation tied to every design claim?
4. Do numbers support Abstract/Introduction claims?
5. Are evaluation limitations stated?
6. Is the data split reproducible?
7. Is computational cost reported?
