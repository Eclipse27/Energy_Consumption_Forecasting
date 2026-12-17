<h1 align="center">⚡ Energy Consumption Forecasting in Smart Homes</h1>

<p align="center">
  <b>An end-to-end ML pipeline that predicts household appliance energy use, from raw readings to business dashboards.</b><br/>
  <sub>Published as <i>“Energy Consumption Forecasting in Smart Homes: A Scalable Machine Learning Approach”</i>, IDCIoT 2026</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/XGBoost-0B6E99" alt="XGBoost" />
  <img src="https://img.shields.io/badge/TensorFlow%20(LSTM)-FF6F00?logo=tensorflow&logoColor=white" alt="TensorFlow" />
  <img src="https://img.shields.io/badge/Apache%20Spark-E25A1C?logo=apachespark&logoColor=white" alt="Spark" />
  <img src="https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/paper-IDCIoT%202026-7cf5c8" alt="IDCIoT 2026" />
</p>

<p align="center">
  <img src="forecasting_patterns.png" alt="Forecasting patterns: actual vs predicted consumption over time" width="900" />
</p>

---

## At a glance

| | |
|---|---|
| **Data** | 100,000 readings from 500 smart homes: appliance, energy (kWh), date and time, outdoor temperature, season, household size |
| **Features** | Date, cyclical (sin/cos), temperature, appliance, household, lag and rolling-average features, narrowed to **32 key predictors** |
| **Models** | Random Forest, XGBoost, SVR and LSTM, compared on a time-ordered 80 / 20 split |
| **Best result** | **Random Forest: MAE 0.4319 kWh**, RMSE 0.5135 kWh, R² 0.765 |
| **Output** | SQLite analytics layer, an interactive business dashboard and an operational monitoring view, plus Grafana-ready exports |

## Results

| Model | MAE (kWh) | RMSE (kWh) | R² | Training time |
|---|---:|---:|---:|---:|
| **Random Forest** | **0.4319** | **0.5135** | **0.7648** | 20.8 s |
| XGBoost | 0.4324 | 0.5141 | 0.7643 | 1.3 s |
| SVR (trained on 10,000 samples) | 0.4423 | 0.5447 | 0.7354 | 82.6 s |

An LSTM on sequences of past readings is also trained in `04_ML_Model_Training.ipynb`.

XGBoost lands within 0.001 kWh of Random Forest while training about 16× faster, which makes it the practical choice when the model has to be retrained often.

<p align="center">
  <img src="fast_ml_results.png" alt="Model comparison: error metrics for each model" width="49%" />
  <img src="feature_importance.png" alt="Feature importance from the Random Forest" width="49%" />
</p>

## How it works

```
raw readings (100k rows, 8 columns)
   │  02  Preprocessing      clean, encode, build date / cyclical / lag / rolling / interaction features
   ▼
engineered dataset (59 columns)
   │  03  EDA                households, appliances, correlations, seasonal patterns
   │  04  Model training     32 key features → RF · XGBoost · SVR · LSTM, time-ordered split
   │  05  Spark              the same pipeline on PySpark, for data that outgrows one machine
   ▼
predictions + metrics
   │  06  Dashboards         SQLite → business dashboard (HTML) + operational monitoring + Grafana exports
   ▼
energy_business_dashboard.html · operational_monitoring_dashboard.png
```

Two choices that mattered:

- **Time-ordered split.** Rows are sorted by time before splitting, so the model is always tested on readings that come *after* the ones it learned from. A random split would leak the future into training and make the scores look better than they are.
- **Scale only what needs it.** Cyclical features already sit in −1…1 and binary flags in 0…1, so only the six lag and rolling-average features are standardised.

## Exploration

<p align="center">
  <img src="household_analysis.png" alt="Household analysis" width="49%" />
  <img src="appliance_analysis.png" alt="Appliance analysis" width="49%" />
</p>
<p align="center">
  <img src="correlation_analysis.png" alt="Correlation analysis" width="49%" />
  <img src="operational_monitoring_dashboard.png" alt="Operational monitoring dashboard" width="49%" />
</p>

## Run it

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy xgboost tensorflow plotly pyspark
jupyter notebook
```

Put `smart_home_energy_consumption_large.csv` in the repository folder, then run the notebooks in order: `02` → `03` → `04` → `05` → `06`. Open `energy_business_dashboard.html` in a browser for the interactive dashboard.

| Notebook | What it does |
|---|---|
| `02_Preprocessing.ipynb` | Loading, cleaning and feature engineering |
| `03_EDA_Analysis.ipynb` | Exploratory analysis and the figures above |
| `04_ML_Model_Training.ipynb` | Random Forest, XGBoost, SVR and LSTM, with metrics |
| `05_Spark_Big_Data_Implementation.ipynb` | PySpark version of the pipeline |
| `06_Dashboard_Creation.ipynb` | SQLite database, dashboards and Grafana exports |

## Publication

**Energy Consumption Forecasting in Smart Homes: A Scalable Machine Learning Approach.** Co-authored by Rajat Pandey. 4th International Conference on Intelligent Data Communication Technologies and IoT (IDCIoT 2026).

---

<p align="center"><sub>Made by <a href="https://github.com/Eclipse27">Rajat Pandey</a> · <a href="https://portfolio-xi-liart-19.vercel.app">portfolio</a></sub></p>
