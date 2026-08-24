# BCG X Data Science Virtual Experience — Customer Churn Analysis

[![Python](https://img.shields.io/badge/Python-3.9+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4C72B0)](https://seaborn.pydata.org/)
[![Forage](https://img.shields.io/badge/Forage-BCG%20X-00A651)](https://www.theforage.com/simulations/bcg/data-science-ccdz)

A data science project completed as part of the [BCG X Data Science Virtual Experience](https://www.theforage.com/simulations/bcg/data-science-ccdz) on Forage. The goal is to analyze and predict **customer churn** for PowerCo, a gas and electricity utility company, and evaluate whether **price sensitivity** is the main driver.

---

## Business Context

PowerCo is a major energy utility serving Small and Medium Enterprises (SMEs). After the European energy market was deregulated, customers gained the freedom to switch providers — and PowerCo has been losing clients. The hypothesis is that **price changes** may be driving this churn.

**What this project answers:**

- Is price sensitivity really the main reason customers leave?
- Which customer segments are most at risk?
- Can we build a model to predict who will churn?
- Would offering a 20% discount to at-risk customers be profitable?

---

## Repository Structure

```
BCG-X-CustomerChurn/
│
├── Task 2- EDA/
│   ├── BCG_Task_2_EDA_Completed.ipynb       # Completed EDA with clean Seaborn visualizations
│   ├── Task 2 - eda_starter.ipynb           # Original starter notebook from simulation
│   └── Task 2 - Model Answer - EDA (2).ipynb  # Reference model answer
│
├── Task 3- Feature Engineering/             # (Upcoming) Price sensitivity & contract features
├── Task 4- Modelling & Evaluation/          # (Upcoming) Random Forest / churn prediction
├── Task 5- Insights & Recommendations/      # (Upcoming) Executive summary & discount strategy
│
├── client_data.csv          # Customer data — 14,606 rows, 26 columns
├── price_data.csv           # Historical pricing — 193,002 rows, 8 columns
├── Data Description.pdf     # Column descriptions for both datasets
├── LICENSE
└── README.md
```

---

## Datasets

### `client_data.csv` — 14,606 customers

Each row is a single customer. Key columns include:

| Column | What it represents |
|---|---|
| `churn` | **Target** — 1 if the customer left, 0 if they stayed |
| `cons_12m` | Electricity consumed in the past 12 months (kWh) |
| `cons_gas_12m` | Gas consumed in the past 12 months (m³) |
| `net_margin` | Total net margin PowerCo earned from this customer |
| `num_years_antig` | How many years the customer has been with PowerCo |
| `nb_prod_act` | Number of active products the customer subscribes to |
| `has_gas` | Whether the customer also has a gas contract (`t`/`f`) |
| `forecast_price_energy_off_peak` | Forecasted energy price for off-peak hours |
| `channel_sales` | How the customer was acquired (hashed code) |

> Full data dictionary available in [`Data Description.pdf`](Data%20Description.pdf).

### `price_data.csv` — 193,002 records

Monthly energy prices per customer across 2015, with columns for variable and fixed pricing during off-peak, peak, and mid-peak periods.

---

## What Each Task Covers

### Task 1 — Business Understanding
Framed the churn problem as a data science question. Defined the hypothesis that price sensitivity drives churn and outlined what data and models would be needed to test it.

### Task 2 — Exploratory Data Analysis ✅
Performed in [`BCG_Task_2_EDA_Completed.ipynb`](Task%202-%20EDA/BCG_Task_2_EDA_Completed.ipynb):

- Checked data types, missing values, and unique categorical values
- Found that **only ~9.7% of customers churned** (significant class imbalance)
- Visualized churn across customer tenure, product count, and gas contracts
- Compared key financial features (consumption, margins, forecasted prices) by churn status
- Built a correlation heatmap to identify linear relationships with churn

### Task 3 — Feature Engineering
Engineer new features from raw data — price change over time, contract duration, months until renewal, and encoded categorical variables.

### Task 4 — Modelling & Evaluation
Train Random Forest and evaluate using precision, recall, and AUC (not just accuracy, because of class imbalance). Identify the most important churn predictors.

### Task 5 — Insights & Recommendations
Summarize findings for the client. Assess whether a targeted 20% discount offer to high-risk customers would be commercially viable.

---

## Key Findings (from EDA)

| Finding | Detail |
|---|---|
| **Class imbalance** | Only 9.7% of customers churn — models need to account for this |
| **Tenure matters** | Customers with 3–6 years tenure churn the most |
| **Product bundling helps** | Single-product customers churn more than multi-product ones |
| **Price alone isn't enough** | Static price levels don't strongly correlate with churn — price *changes* over time are more telling |

---

## Getting Started

**Requirements:** Python 3.9+, Jupyter Notebook (or VS Code)

```bash
# Clone the repo
git clone https://github.com/<your-username>/BCG-X-CustomerChurn.git
cd BCG-X-CustomerChurn

# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn jupyter

# Open the notebook
jupyter notebook "Task 2- EDA/BCG_Task_2_EDA_Completed.ipynb"
```

---

## License

Licensed under the [MIT License](LICENSE).
