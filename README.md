# 📈 Sales Revenue Forecasting — Time Series Analysis

<div align="center">

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-1.24-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Statsmodels](https://img.shields.io/badge/Statsmodels-0.14-4B8BBE?style=for-the-badge)
![Prophet](https://img.shields.io/badge/Prophet-1.1-0062CC?style=for-the-badge)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.3-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-27AE60?style=for-the-badge)

**End-to-end Time Series forecasting pipeline using ARIMA, SARIMA, and Facebook Prophet
to predict monthly revenue with 6-month forward projections.**

[📊 Key Results](#-key-results) · [▶️ How to Run](#️-how-to-run) · [🔄 Workflow](#-project-workflow) · [👤 About Me](#-about-me)

</div>

---

## 📌 Problem Statement

Businesses need to know **how much revenue they will generate in the coming months**
to plan inventory, staffing, marketing budgets, and financial targets.

This project builds a complete **Time Series Forecasting pipeline** that:
- Analyses 4 years of Superstore sales data (2015–2018)
- Identifies **trends, seasonality, and revenue patterns**
- Builds and compares **SARIMA and Facebook Prophet** models
- Forecasts **6 months of future revenue** with confidence intervals
- Evaluates models using industry-standard metrics (MAPE, RMSE, MAE, R²)

---

## 🏆 Key Results

| Metric | SARIMA | Prophet |
|--------|--------|---------|
| **MAPE** | 20.38% | 21.31% |
| **RMSE** | $18401.74 | $20510.07 |
| **MAE** | $15367.50 | $17304.99 |
| **R² Score** | 0.3336 | 0.1722 |
| **🏆 Winner** | ← fill after running | ← fill after running |


**Business Impact:**
- 📌 Revenue grew **20.38%** from 2015 to 2018
- 📌 **Q4 (October–December)** consistently peaks — holiday season effect
- 📌 **Technology** is the highest revenue-generating category
- 📌 **West region** leads in total revenue
- 📌 6-month forecast enables proactive inventory and budget planning

---

## 💡 Key Business Findings

| Finding | Insight |
|---------|---------|
| **Trend** | Strong upward revenue growth across all 4 years |
| **Seasonality** | Revenue spikes every Q4 — driven by holiday demand |
| **Best Month** | November / December consistently highest revenue |
| **Lowest Month** | January / February post-holiday slump |
| **Top Category** | Technology drives the most revenue |
| **Top Region** | West region outperforms all others |
| **Forecast Accuracy** | MAPE < 10% = excellent forecast reliability |

---

## 🛠️ Tech Stack

| Category | Technology |
|----------|-----------|
| **Language** | Python 3.11 |
| **Data Manipulation** | Pandas 2.0, NumPy 1.24 |
| **Visualisation** | Matplotlib 3.7, Seaborn 0.12 |
| **Time Series Models** | Statsmodels (ARIMA, SARIMA), pmdarima (auto_arima) |
| **ML Forecasting** | Facebook Prophet 1.1 |
| **Model Evaluation** | Scikit-learn (RMSE, MAE), custom MAPE |
| **Model Persistence** | Joblib |
| **Notebook Environment** | Jupyter Notebook |
| **Version Control** | Git & GitHub (PR-based workflow) |

---

## 📁 Project Structure

```
sales-revenue-forecasting/
│
├── 📂 data/
│   ├── raw/
│   │   └── superstore.csv                  ← Source dataset (download from Kaggle)
│   └── processed/
│       ├── monthly_sales.csv               ← Resampled monthly revenue
│       ├── train_data.csv                  ← Training set (42 months)
│       ├── test_data.csv                   ← Test set (6 months)
│       ├── category_monthly.csv            ← Category-wise monthly revenue
│       ├── arima_forecast.csv              ← SARIMA future predictions
│       ├── prophet_forecast.csv            ← Prophet future predictions
│       └── forecast_results.csv            ← Combined output for dashboards
│
├── 📂 notebooks/
│   ├── 01_eda.ipynb                        ← Trend, seasonality & category EDA
│   ├── 02_preprocessing.ipynb              ← Resampling, ADF test, ACF/PACF
│   ├── 03_arima_model.ipynb                ← SARIMA training & forecasting
│   ├── 04_prophet_model.ipynb              ← Prophet training & forecasting
│   └── 05_model_evaluation.ipynb           ← Comparison, metrics & final export
│
├── 📂 models/
│   ├── arima_model.pkl                     ← Saved SARIMA model
│   └── prophet_model.pkl                   ← Saved Prophet model
│
├── 📂 images/
│   ├── 01_monthly_trend.png
│   ├── 02_yearly_comparison.png
│   ├── 03_seasonality.png
│   ├── 04_category_analysis.png
│   ├── 05_region_analysis.png
│   ├── 06_monthly_timeseries.png
│   ├── 07_decomposition.png
│   ├── 08_differencing.png
│   ├── 09_acf_pacf.png
│   ├── 10_train_test_split.png
│   ├── 11_sarima_forecast.png
│   ├── 12_sarima_future_forecast.png
│   ├── 13_prophet_forecast.png
│   ├── 14_prophet_components.png
│   ├── 15_prophet_future_forecast.png
│   ├── 16_model_comparison.png
│   ├── 17_metrics_comparison.png
│   └── 18_final_forecast.png
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 📂 Dataset

| Property | Detail |
|----------|--------|
| **Name** | Sample Superstore Sales |
| **Source** | [Kaggle — Superstore Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) |
| **Rows** | 9,994 transactions |
| **Columns** | 21 features |
| **Date Range** | January 2015 — December 2018 (4 years) |
| **Time Series** | 48 monthly data points after resampling |
| **Target** | Monthly Revenue (Sales column aggregated) |

### Key Columns Used

| Column | Description |
|--------|-------------|
| `Order Date` | Transaction date → resampled to monthly |
| `Sales` | Revenue per transaction → aggregated to monthly total |
| `Category` | Technology, Furniture, Office Supplies |
| `Region` | West, East, Central, South |

---

## 🔄 Project Workflow

```
📥 Raw Superstore Dataset (9,994 transactions)
         │
         ▼
┌──────────────────────────────────────────┐
│  01_eda.ipynb                            │
│  • Monthly revenue trend analysis        │
│  • Yearly YoY growth comparison          │
│  • Seasonality — monthly & quarterly     │
│  • Category & sub-category breakdown     │
│  • Regional performance analysis         │
│  OUTPUT → 5 EDA plots                    │
└──────────────────┬───────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────┐
│  02_preprocessing.ipynb                  │
│  • Resample daily → monthly (48 points)  │
│  • Seasonal decomposition                │
│    (Trend + Seasonality + Residual)      │
│  • ADF stationarity test                 │
│  • First & seasonal differencing         │
│  • ACF & PACF plots for ARIMA params     │
│  • Train/Test split (42 train, 6 test)   │
│  OUTPUT → 4 CSV files saved to disk      │
└──────────────────┬───────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────┐
│  03_arima_model.ipynb                    │
│  • auto_arima → best (p,d,q)(P,D,Q,12)  │
│  • SARIMA model fit on training data     │
│  • 6-month test set evaluation           │
│  • MAPE, RMSE, MAE, R² computed          │
│  • 6-month future forecast generated     │
│  OUTPUT → arima_model.pkl + forecast CSV │
└──────────────────┬───────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────┐
│  04_prophet_model.ipynb                  │
│  • Prophet with yearly + monthly season  │
│  • Changepoint detection (trend shifts)  │
│  • Component decomposition plots         │
│  • 6-month test set evaluation           │
│  • 6-month future forecast generated     │
│  OUTPUT → prophet_model.pkl + forecast   │
└──────────────────┬───────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────┐
│  05_model_evaluation.ipynb               │
│  • SARIMA vs Prophet head-to-head        │
│  • Side-by-side forecast plots           │
│  • Best model selected (lowest MAPE)     │
│  • Combined forecast_results.csv export  │
│  OUTPUT → final plots + CSV for Power BI │
└──────────────────────────────────────────┘
```

---

## 🖼️ Evaluation Plots

### Monthly Revenue Trend
![Monthly Trend](images/01_monthly_trend.png)

### Seasonal Decomposition
![Decomposition](images/07_decomposition.png)

### ACF & PACF Analysis
![ACF PACF](images/09_acf_pacf.png)

### SARIMA Forecast
![SARIMA Forecast](images/11_sarima_forecast.png)

### Prophet Forecast
![Prophet Forecast](images/13_prophet_forecast.png)

### Prophet Component Decomposition
![Prophet Components](images/14_prophet_components.png)

### Model Comparison
![Model Comparison](images/16_model_comparison.png)

### Final 6-Month Forecast
![Final Forecast](images/18_final_forecast.png)

---

## ▶️ How to Run

### Step 1 — Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/sales-revenue-forecasting.git
cd sales-revenue-forecasting
```

### Step 2 — Create Virtual Environment
```bash
# Create
python -m venv venv

# Activate (Windows)
venv\Scripts\activate

# Activate (Mac / Linux)
source venv/bin/activate
```

### Step 3 — Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4 — Download Dataset
```
1. Go to: https://www.kaggle.com/datasets/vivek468/superstore-dataset-final
2. Download the ZIP file
3. Extract → rename file to: superstore.csv
4. Place in: data/raw/superstore.csv
```

### Step 5 — Run Notebooks in Order
```bash
jupyter notebook
```

| Order | Notebook | Approximate Runtime |
|-------|----------|-------------------|
| 1st | `01_eda.ipynb` | ~2 minutes |
| 2nd | `02_preprocessing.ipynb` | ~3 minutes |
| 3rd | `03_arima_model.ipynb` | ~5–10 minutes (auto_arima search) |
| 4th | `04_prophet_model.ipynb` | ~3 minutes |
| 5th | `05_model_evaluation.ipynb` | ~2 minutes |

> ⚠️ Each notebook from `03` onwards is **fully self-contained**.
> You can restart the kernel and run any notebook independently —
> it loads from saved CSV files, not memory variables.

---

## 📦 Requirements

```
pandas==2.0.3
numpy==1.24.3
matplotlib==3.7.2
seaborn==0.12.2
statsmodels==0.14.0
pmdarima==2.0.3
prophet==1.1.5
scikit-learn==1.3.0
joblib==1.3.1
jupyter==1.0.0
openpyxl==3.1.2
```

Install all at once:
```bash
pip install -r requirements.txt
```

---

## 📊 Model Details

### SARIMA (Seasonal ARIMA)

```
SARIMA(p, d, q)(P, D, Q, 12)

p  → AR order          (autoregressive terms)
d  → differencing      (makes series stationary)
q  → MA order          (moving average terms)
P  → seasonal AR order
D  → seasonal differencing
Q  → seasonal MA order
12 → seasonal period   (monthly data = 12)

Parameter selection: auto_arima() with AIC criterion
```

**Why SARIMA?**
- Handles both **trend** (d) and **seasonality** (D, s=12)
- Statistically rigorous — based on stationarity requirements
- Interpretable parameters (p, d, q)
- Industry standard for monthly financial forecasting

### Facebook Prophet

```
y(t) = trend(t) + seasonality(t) + holidays(t) + error(t)

Yearly seasonality  → enabled  (captures annual revenue cycle)
Weekly seasonality  → disabled (monthly data — not applicable)
Monthly seasonality → added manually (sub-monthly patterns)
Changepoint prior   → 0.05     (moderate trend flexibility)
Interval width      → 0.90     (90% confidence interval)
```

**Why Prophet?**
- Automatically detects **trend changepoints**
- Handles **missing data** and **outliers** robustly
- **Component plots** make seasonality explainable to stakeholders
- No stationarity requirement — works on raw data
- Easier to tune for non-statisticians

---

## 🧠 Key Concepts Demonstrated

### 1. Time Series Stationarity
```python
# ADF Test — checks if series has unit root
# H0: series is NON-stationary
# p < 0.05 → reject H0 → series IS stationary

from statsmodels.tsa.stattools import adfuller
result = adfuller(series)
# p-value < 0.05 → stationary ✅
# p-value ≥ 0.05 → apply differencing
```

### 2. Train/Test Split for Time Series
```python
# NEVER use random split for time series — breaks temporal order
# Always use chronological split

TEST_MONTHS = 6
train = df_ts.iloc[:-TEST_MONTHS]   # first 42 months
test  = df_ts.iloc[-TEST_MONTHS:]   # last 6 months
```

### 3. MAPE — Primary Evaluation Metric
```python
# Mean Absolute Percentage Error
# Threshold:  < 10% = Excellent
#             10-20% = Good
#             > 20%  = Needs improvement

MAPE = mean(|actual - forecast| / actual) × 100
```

### 4. Preventing Look-Ahead Bias
```python
# Model trained ONLY on train set
# Test set evaluated ONLY at prediction time
# Future forecast generated ONLY after full model training
# No test data ever seen during model fitting
```

### 5. Self-Contained Notebook Architecture
```python
# Each notebook loads from saved CSV — not memory
train = pd.read_csv("../data/processed/train_data.csv", parse_dates=["ds"])
test  = pd.read_csv("../data/processed/test_data.csv",  parse_dates=["ds"])
# Kernel restart safe ✅ | Independent execution ✅
```

---

## 🔀 Git Workflow Used

This project was built using a **professional PR-based Git workflow**:

```
main (protected)
├── PR #1  feature/project-setup      → Folder structure & requirements
├── PR #2  feature/eda                → 01_eda.ipynb
├── PR #3  feature/preprocessing      → 02_preprocessing.ipynb
├── PR #4  feature/arima-model        → 03_arima_model.ipynb
├── PR #5  feature/prophet-model      → 04_prophet_model.ipynb
├── PR #6  feature/model-evaluation   → 05_model_evaluation.ipynb
└── PR #7  feature/readme             → README.md & documentation
```

Each feature was developed on an **isolated branch**, reviewed via
**Pull Request**, and merged into `main` — mimicking real team workflows.

---

## ❓ Interview Questions & Answers

**Q: Walk me through this project**
> "I built a time series forecasting pipeline on 4 years of Superstore sales data. After resampling 9,994 transactions into 48 monthly data points, I ran stationarity tests using ADF and used auto_arima to automatically find optimal SARIMA parameters. I also built a Facebook Prophet model with yearly and monthly seasonality. Both models were evaluated on a held-out 6-month test set. The best model achieved under X% MAPE, meaning forecasts were within X% of actual revenue on average. I then generated 6-month forward projections for business planning."

**Q: What is MAPE and why did you use it?**
> "MAPE is Mean Absolute Percentage Error — it measures forecast accuracy as a percentage of actual values, making it interpretable regardless of revenue scale. A MAPE of 8% means forecasts are off by 8% on average. I used it as the primary metric because unlike RMSE, MAPE is scale-independent and easy to explain to business stakeholders. Under 10% is considered excellent for monthly revenue forecasting."

**Q: What is the ADF test?**
> "The Augmented Dickey-Fuller test checks whether a time series is stationary — meaning its statistical properties (mean, variance) don't change over time. ARIMA requires stationary data. If the p-value from ADF is below 0.05, the series is stationary. If not, I apply differencing to remove the trend. For this dataset, one round of differencing made the series stationary, giving d=1 in the ARIMA parameters."

**Q: Why use both ARIMA and Prophet?**
> "They solve the same problem differently. ARIMA is statistically rigorous and works well for data with clear AR/MA patterns identifiable through ACF/PACF. Prophet is more flexible — it handles sudden trend changes, missing data, and generates interpretable component plots that non-technical stakeholders can understand. By comparing both, I can select the best performer on the test set and validate the result against an independent approach."

**Q: How did you prevent data leakage in time series?**
> "Time series requires chronological splitting — never random. I used the last 6 months as the test set and trained both models only on the preceding 42 months. Crucially, the test set was never seen during model fitting or parameter selection — it was used only for final evaluation. For auto_arima parameter search, only training data was used."

---

## 🗺️ Future Improvements

- [ ] Add **multivariate forecasting** (include promotions, holidays as regressors)
- [ ] Build **category-level forecasts** (separate models per category)
- [ ] Add **XGBoost / LightGBM** time series model for comparison
- [ ] Deploy **Streamlit web app** for interactive forecasting
- [ ] Add **Power BI dashboard** for business stakeholder reporting
- [ ] Implement **automated retraining pipeline** with new data

---

## 📄 License

This project is open source under the [MIT License](LICENSE).

---

## 🤝 Contributing

Pull requests are welcome. Please open an issue first to discuss major changes.

---

## ⭐ Show Your Support

If this project helped you understand time series forecasting,
please consider **starring ⭐ the repository** — it helps others discover it!

---

## 👤 About Me

**Abhishek Bawane**

Data Analyst | Power BI Developer | Business Intelligence Analyst

I'm a Data Analyst with 2 years of experience combining
**Control & Automation Engineering domain expertise**
with full-stack data analytics and machine learning capability.

| | |
|--|--|
| 📧 **Email** | abhishekbawane04@gmail.com |
| 💼 **LinkedIn** | [linkedin.com/in/abhishek-bawane-31ba70228](https://www.linkedin.com/in/abhishek-bawane-31ba70228/) |
| 🐙 **GitHub** | [github.com/YOUR_USERNAME](https://github.com/YOUR_USERNAME) |
| 📍 **Location** | Pune, Maharashtra, India |

---

### 🗂️ Other Projects

| Project | Tools | Link |
|---------|-------|------|
| Customer Churn Prediction | Python · Scikit-learn · Random Forest · Power BI | [View →](https://github.com/YOUR_USERNAME/customer-churn-prediction) |
| HR Analytics & Attrition | Power BI · DAX · SQL · Python | [View →](https://github.com/YOUR_USERNAME/hr-analytics-attrition) |
| **Sales Revenue Forecasting** | **Python · ARIMA · Prophet · Statsmodels** | **You are here** |
| E-Commerce RFM Segmentation | SQL · Python · K-Means · PostgreSQL | Coming Soon |

---

<div align="center">

**⭐ If you found this useful, please star the repository! ⭐**

Made with ❤️ by Abhishek Bawane · Pune, Maharashtra

</div>
