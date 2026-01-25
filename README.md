# Crash Early-Warning with Calibrated Ensemble Learning

This repository provides the **data, code, and summary outputs** used in the study:

**“Explainable Ensemble Learning for Predicting Stock Market Crises: Calibration, Threshold Optimization, and Robustness Analysis.”**

The goal of this project is to develop an **interpretable, calibrated machine-learning framework** for detecting stock market crashes as **rare-event early-warning signals**, rather than short-term trading predictions.

---

## Repository Contents

```
├── dataset.zip
├── scripts.zip
├── summary_results.zip
└── README.md
```

### `dataset.zip`

Contains all datasets required to reproduce the empirical analysis:

* Daily OHLCV price data
* Crash labels based on peak-to-trough drawdowns
* Engineered technical and volatility indicators

The data cover equity indices and large, liquid stocks across multiple market regimes, including crisis periods.

---

### `scripts.zip`

Contains all Python scripts used in the study:

* Feature engineering and preprocessing
* Model training and evaluation
* Probability threshold calibration
* SHAP-based interpretability analysis
* Variance decomposition (blockwise pseudo-R²)
* Robustness and stress-testing experiments
* Streamlit applications (`*.py`) for interactive analysis

All scripts are written in Python and can be run independently.

---

### `summary_results.zip`

Contains CSV files with all reported outputs:

* Model performance metrics
* Threshold calibration results
* Lead-time statistics
* Robustness and perturbation tests
* Segmented performance by market type and size

These files correspond directly to the tables and figures in the paper.

---

## Reproducibility

* All results in the manuscript can be reproduced using the data in `dataset.zip` and the scripts in `scripts.zip`.
* Random seeds and model settings are fixed where applicable.
* The analysis relies exclusively on price- and volatility-derived indicators to ensure data availability and comparability.

---

## Requirements

The code is implemented in **Python 3.x** and uses standard libraries such as:

* numpy
* pandas
* scikit-learn
* xgboost / lightgbm
* shap
* matplotlib
* streamlit

Exact versions can be inferred from the scripts.

---

## Scope and Intended Use

This framework is designed as a **crash early-warning and risk-monitoring system**.
It is **not intended** for short-horizon trading strategies or buy–sell signal generation.

---

## Citation

If you use this repository, please cite:

> Suprihadi, E., Danila, N., Ali, Z., & Ananta, G. P. (2026). Explainable Ensemble Learning for Predicting Stock Market Crises: Calibration, Threshold Optimization, and Robustness Analysis. Information, 17(2), 114. https://doi.org/10.3390/info17020114.

---

## Disclaimer

This repository is provided for **research and educational purposes only** and does not constitute financial or investment advice.

---
