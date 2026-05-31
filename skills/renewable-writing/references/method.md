# Method Writing Guide for Renewable Energy Papers

## Goal

Write the Method section clearly: answer design questions, draw a pipeline sketch, then write step by step.

## Pre-Writing Questions

Before writing Method, answer:

1. What modules exist in the method?
2. For each module: workflow, why needed, why it works.

## Method Writing Steps

1. Draw the pipeline figure sketch.
2. Map subsections from the sketch.
3. For each subsection, plan: motivation, module design, technical advantages.
4. Write module design first, then add motivation and advantages.

## Three Elements of a Pipeline Module

### 1) Module Design
- Describe data/network/representation details.
- Describe forward process: input -> steps -> output.

### 2) Motivation
- Why this module is needed (problem-driven).

### 3) Technical Advantages
- Why this module beats alternatives. Tie to measurable behavior.

## Typical Wind Energy Method Architecture

```
\section{Proposed Method}
\subsection{Problem Formulation}
  % Define forecasting task, input/output, notation
\subsection{[Module 1: e.g., Feature Encoding]}
  % Motivation, design, advantage
\subsection{[Module 2: e.g., Temporal Modeling]}
  % Motivation, design, advantage
\subsection{[Module 3: e.g., Spatial / Wake Effect Modeling]}
  % Motivation, design, advantage
\subsection{[Module 4: e.g., Prediction Head / Uncertainty]}
  % Motivation, design, advantage
\subsection{Loss Function and Training}
\subsection{Implementation Details}
```

## Problem Formulation Template

```
Given historical wind power observations {p_{t-T+1}, ..., p_t},
meteorological forecasts {w_{t+1}, ..., w_{t+H}}, and optional
SCADA features {x_{t-T+1}, ..., x_t}, the goal is to predict
future wind power {p_hat_{t+1}, ..., p_hat_{t+H}} over horizon H.
```

## Module Design Writing Template

```
To address [challenge], we propose [module]. Given [input],
we first [step 1] to obtain [intermediate]. Then we [step 2]
to capture [capability]. This produces [output]. Formally,
[equation] where [definitions].
```

## Loss Function Patterns

- **Deterministic**: MSE, MAE, Huber loss
- **Probabilistic**: Pinball/quantile loss, CRPS, negative log-likelihood
- **Multi-task**: L = L_forecast + lambda * L_auxiliary

## Implementation Details Checklist

| Item | Typical content |
|------|----------------|
| Framework | PyTorch / TensorFlow |
| Optimizer | Adam, AdamW |
| Learning rate | 1e-3 to 1e-4 with scheduler |
| Batch size | 32-256 |
| Training epochs | 100-500 with early stopping |
| Hardware | GPU model, training time |
| Data split | train/val/test ratios |
| Normalization | min-max or z-score per turbine |
| Horizon | 1h, 6h, 24h, 48h |
| Input window | sliding window size |

## Quality Checklist

1. Can a reader reconstruct the method from description alone?
2. Is motivation for each module stated before its design?
3. Are all symbols defined at first use?
4. Are equations numbered and consistent?
5. Is there a clear mapping between method claims and experiments?
