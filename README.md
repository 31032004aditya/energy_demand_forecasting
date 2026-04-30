<<<<<<< HEAD
# Energy Demand Forecasting — Comparative Analysis of Classical, Machine Learning, and Deep Learning Models

> **M.Tech Thesis Project** — IIT (ISM) Dhanbad  
> **Author:** Aditya Kumar (21JE0045)  
> **Supervisor:** [Your Supervisor Name]

---

## 📌 Overview

This repository contains the source code and results for an M.Tech thesis investigating **electricity demand forecasting** for the Victoria (Australia) electricity market. The study benchmarks five forecasting models spanning classical time-series, machine learning, and deep learning paradigms, along with two ensemble strategies that combine their predictions.

### Models Evaluated

| Category | Model | Best Configuration |
|---|---|---|
| Classical | **ARIMA** | ARIMA(1,0,0) |
| Classical | **SARIMA** | SARIMA(1,0,0)×(1,1,1,24) |
| Machine Learning | **Random Forest** | n_estimators=500, max_depth=20 |
| Machine Learning | **XGBoost** | n_estimators=999, max_depth=8, lr=0.05 |
| Deep Learning | **LSTM** | 2-layer, 128 units, seq_len=168 |
| Ensemble | **Simple Ensemble** | Equal-weight average of all 5 models |
| Ensemble | **Weighted Ensemble** | Inverse-RMSE weighted average |

---

## 📂 Repository Structure

```
thesis_model_21JE0045/
├── model/
│   ├── arima-model.ipynb        # ARIMA time-series forecasting
│   ├── sarima-model.ipynb       # SARIMA (seasonal ARIMA) forecasting
│   ├── ml-model.ipynb           # Random Forest & XGBoost (ML models)
│   ├── lstm-model.ipynb         # LSTM deep learning forecasting
│   └── ensemble-model.ipynb     # Ensemble analysis & comparative results
├── images/
│   ├── all_metrics_comparison.png
│   ├── ensemble_weights_pie.png
│   ├── mape_comparison.png
│   ├── r2_comparison.png
│   └── rmse_comparison.png
└── README.md
```

---

## 📊 Dataset

- **Source:** Victoria (Australia) Electricity Demand dataset — hourly aggregated from half-hourly data
- **Training Set:** 2012-01-01 to 2013-12-31 (17,544 samples)
- **Validation Set:** 2014-01-01 to 2014-11-30 (8,016 samples)
- **Test Set:** 2014-12-01 to 2014-12-30 (720 samples)

---

## 📈 Key Results

### Individual Model Performance (Test Set)

| Rank | Model | RMSE | MAE | MAPE (%) | R² |
|:---:|---|:---:|:---:|:---:|:---:|
| 1 | **XGBoost** | 66.68 | 49.83 | 1.17 | 0.9911 |
| 2 | **LSTM** | 93.23 | 68.31 | 1.59 | 0.9826 |
| 3 | **Random Forest** | 93.30 | 68.21 | 1.61 | 0.9826 |
| 4 | **Weighted Ensemble** | 131.54 | 102.22 | 2.48 | 0.9044 |
| 5 | **Simple Ensemble** | 348.47 | 284.95 | 7.13 | 0.5460 |
| 6 | **SARIMA** | 706.18 | 573.00 | 14.34 | 0.0014 |
| 7 | **ARIMA** | 782.95 | 665.42 | 16.96 | −0.2275 |

### Key Findings

- **XGBoost** achieves the best overall performance with an RMSE of **66.68** and R² of **0.9911** on the test set.
- **Machine learning** and **deep learning** models significantly outperform classical ARIMA/SARIMA approaches.
- The **Weighted Ensemble** (inverse-RMSE weighting) substantially outperforms the **Simple Ensemble**, demonstrating the value of performance-based model weighting.
- Classical models (ARIMA, SARIMA) show poor performance on this dataset, with negative or near-zero R² values.

---

## 🛠️ Technologies & Libraries

- **Python 3.x**
- **NumPy** / **Pandas** — Data manipulation & numerical computation
- **Matplotlib** — Visualization
- **Scikit-learn** — Random Forest, evaluation metrics
- **XGBoost** — Gradient boosted trees
- **TensorFlow / Keras** — LSTM deep learning model
- **Statsmodels** — ARIMA & SARIMA
- **Optuna** — Bayesian hyperparameter optimization

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install numpy pandas matplotlib scikit-learn xgboost tensorflow statsmodels optuna
```

### Running the Notebooks

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/thesis_model_21JE0045.git
   cd thesis_model_21JE0045
   ```

2. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

3. Open and run each notebook in the `model/` directory:
   - Start with `arima-model.ipynb` and `sarima-model.ipynb` for classical baselines.
   - Run `ml-model.ipynb` for Random Forest & XGBoost.
   - Run `lstm-model.ipynb` for the deep learning model.
   - Finally, run `ensemble-model.ipynb` for comparative analysis.

> **Note:** All individual models were originally trained on **Kaggle**. The `ensemble-model.ipynb` notebook uses hardcoded metrics extracted from those runs to perform the ensemble analysis.

---

## 📊 Visualizations

The `images/` directory contains the following comparison charts:

| File | Description |
|---|---|
| `rmse_comparison.png` | RMSE comparison across all models (Validation & Test) |
| `mape_comparison.png` | MAPE comparison across all models |
| `r2_comparison.png` | R² score comparison across all models |
| `all_metrics_comparison.png` | Comprehensive multi-metric comparison |
| `ensemble_weights_pie.png` | Weighted ensemble model contribution breakdown |

---

## 📜 License

This project is part of an academic thesis and is intended for educational and research purposes.

---

## 🤝 Acknowledgments

- IIT (ISM) Dhanbad, Department of Computer Science & Engineering
- Victoria (Australia) Electricity Market data providers
=======
# energy_demand_forecasting
>>>>>>> 389da14193159d31254ff8201478828bc57a9324
