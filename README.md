# Employee Burnout Analysis and Prediction

<p align="center">
  <strong>VOIS for Tech · AICTE–TIRTC AI/ML · DIY Project 4</strong><br>
  <em>Supervised machine learning for workforce wellbeing analytics</em>
</p>

<p align="center">
  <img alt="Python 3.10+" src="https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white">
  <img alt="Jupyter Notebook" src="https://img.shields.io/badge/Notebook-Jupyter-orange?logo=jupyter&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/ML-scikit--learn-F7931E?logo=scikitlearn&logoColor=white">
  <img alt="Project type" src="https://img.shields.io/badge/Task-Regression-success">
</p>

**Author:** Zeeshan Ali Sheikh  
**Project:** Employee Burnout Analysis and Prediction  
**Target:** `Burn Rate` (continuous value from 0 to 1)

---

## Overview

Employee burnout can affect wellbeing, work experience and organisational outcomes. This project uses the programme-provided workforce dataset to build a supervised machine-learning regression model that estimates an employee record's **Burn Rate** on a continuous 0–1 scale.

The project covers the complete workflow: data inspection, cleaning, exploratory data analysis (EDA), preprocessing, model comparison, hyperparameter tuning, test-set evaluation and feature-importance analysis. It concludes with practical, support-oriented workplace recommendations.

> **Responsible-use principle:** This is an exploratory analytics project. Predictions should be used only to help identify where additional support may be useful. They must not be used to punish, rank, screen, dismiss or make automated employment decisions about individuals.

## Key results

The selected model was a tuned **Histogram Gradient Boosting Regressor**.

| Hold-out test metric | Result | Interpretation |
|---|---:|---|
| **MAE** | **0.0471** | Average absolute prediction error |
| **RMSE** | **0.0600** | Error measure that penalises larger misses more strongly |
| **R²** | **0.9055** | Proportion of test-target variation explained by the fitted model |

### Model comparison

Models were compared using five-fold cross-validation on the training partition. The table shows mean cross-validation RMSE; lower is better.

| Model | Mean CV RMSE |
|---|---:|
| Mean baseline | 0.1990 |
| Ridge Regression | 0.0715 |
| Random Forest Regressor | 0.0641 |
| **Histogram Gradient Boosting Regressor** | **0.0610** |

The selected model was tuned with `RandomizedSearchCV` and then evaluated on a separate hold-out test set. See [`RESULTS_SUMMARY.md`](RESULTS_SUMMARY.md) for the dataset audit, full metrics, feature-importance ranking and limitations.

## Dataset

The supplied workbook contains **22,750 records and 9 columns**.

| Field | Description |
|---|---|
| `Employee ID` | Unique record identifier; excluded from model features |
| `Date of Joining` | Joining date; converted into cyclical month features |
| `Gender` | Male or Female |
| `Company Type` | Service or Product |
| `WFH Setup Available` | Whether a work-from-home setup is available |
| `Designation` | Job level, from 0 to 5 |
| `Resource Allocation` | Work-allocation score, from 1 to 10 |
| `Mental Fatigue Score` | Mental-fatigue score, from 0 to 10 |
| `Burn Rate` | Continuous regression target, from 0 to 1 |

### Data-quality handling

- Rows with a missing `Burn Rate` target are excluded from supervised training rather than being assigned fabricated labels.
- Missing numeric predictors are imputed using the median; missing categorical predictors use the most frequent value.
- `Employee ID` is removed because it is an identifier, not a meaningful predictive feature.
- `Date of Joining` is represented through sine/cosine month features. The source dates cover **1 January 2008 to 31 December 2008**; these features therefore represent joining-month seasonality, not employee tenure.
- Preprocessing is kept inside the scikit-learn pipeline to reduce data leakage during cross-validation and model fitting.

## Exploratory data analysis

The notebook generates charts to inspect the target distribution, its relationship with mental fatigue, workload patterns and average Burn Rate by WFH availability.

### Burn Rate and mental fatigue

![Burn Rate distribution and mental fatigue relationship](outputs/eda_target_and_fatigue.png)

### Workload and WFH patterns

![Burn Rate across resource allocation and WFH setup](outputs/eda_workload_and_wfh.png)

The observed differences are descriptive associations in this dataset. They do not establish that any individual factor causes burnout.

## Modelling workflow

1. **Load and inspect** the supplied Excel workbook and review data types, missing values, duplicates and target range.
2. **Clean and prepare** the data by removing the identifier, engineering cyclical joining-month features and excluding rows without a target.
3. **Explore** the target and predictor relationships with charts and summary statistics.
4. **Split** the labelled records into training and test partitions (80% / 20%) using a fixed random seed.
5. **Preprocess** numeric and categorical features using a `ColumnTransformer`:
   - Numeric: median imputation and standard scaling.
   - Categorical: most-frequent imputation and one-hot encoding.
6. **Compare** a mean baseline, Ridge Regression, Random Forest and Histogram Gradient Boosting using five-fold cross-validation.
7. **Tune** the best-performing candidate with `RandomizedSearchCV`.
8. **Evaluate** once on the held-out test set using MAE, RMSE and R².
9. **Interpret** predictive signals with permutation importance.
10. **Recommend** practical, supportive workplace actions while documenting limitations and responsible-use safeguards.

### Hold-out model diagnostics

![Actual versus predicted Burn Rate and prediction residuals](outputs/test_actual_vs_predicted.png)

### Predictive feature importance

![Permutation feature importance](outputs/permutation_feature_importance.png)

Permutation importance measures how much the model's test error changes when a feature is shuffled. It describes the contribution of a feature to this fitted model; it is **not** a causal explanation.

## Main predictive signals

The leading signals identified by permutation importance were:

| Rank | Feature | Increase in test MAE when shuffled |
|---:|---|---:|
| 1 | Mental Fatigue Score | 0.11524 |
| 2 | Resource Allocation | 0.03236 |
| 3 | Designation | 0.00766 |
| 4 | WFH Setup Available | 0.00103 |
| 5 | Gender | 0.00017 |

The largest measured predictive contribution came from `Mental Fatigue Score`, followed by `Resource Allocation`. These results are specific to the supplied dataset and modelling setup; they should not be interpreted as causal effects or as a basis for judging an individual employee.

## Recommendations

1. **Offer supportive check-ins:** Where aggregate fatigue indicators are elevated, provide confidential check-ins and access to appropriate wellbeing or employee-assistance resources.
2. **Review workload distribution:** Examine team-level allocation, staffing, deadlines and recovery time rather than treating an individual allocation score as a performance judgement.
3. **Consider flexible-work needs:** Explore employee preferences and role requirements. The observed WFH difference does not prove that remote work alone prevents burnout.
4. **Create a feedback loop:** Monitor whether support initiatives are helpful and reassess them using appropriately governed, representative data.

## Repository structure

```text
Employee-Burnout-Analysis-and-Prediction/
│
├── Employee_Burnout_Analysis.ipynb          # Complete analysis notebook
├── README.md                                # Project documentation
├── RESULTS_SUMMARY.md                       # Detailed metrics and dataset audit
├── requirements.txt                         # Python dependencies
│
├── data/
│   └── Workforce Wellness Analytics.xlsx   # Programme-provided dataset
│
└── outputs/
    ├── cross_validation_comparison.csv
    ├── model_metrics.json
    ├── permutation_feature_importance.csv
    ├── permutation_feature_importance.png
    ├── test_actual_vs_predicted.png
    ├── eda_target_and_fatigue.png
    ├── eda_workload_and_wfh.png
    └── employee_burnout_regression_pipeline.joblib
```

The notebook creates or updates the `outputs/` directory when it runs. Generated metrics, charts and the fitted model are saved there.

## Getting started

### Requirements

- Python **3.10 or newer**
- pip
- JupyterLab

### 1. Clone the repository

```bash
git clone <YOUR-REPOSITORY-URL>
cd Employee-Burnout-Analysis-and-Prediction
```

Replace `<YOUR-REPOSITORY-URL>` with the URL of your published GitHub repository.

### 2. Create and activate a virtual environment (recommended)

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Confirm the dataset location

Place the authorised workbook at:

```text
data/Workforce Wellness Analytics.xlsx
```

The notebook also checks for the workbook beside the notebook and for the original programme workbook filename. If the workbook is not found, the notebook displays an error explaining where to place it.

### 5. Run the notebook

```bash
jupyter lab
```

Open `Employee_Burnout_Analysis.ipynb` and run all cells from top to bottom. The notebook writes the evaluation results, charts, permutation-importance table and fitted model to `outputs/`.

## Reproducibility

- Random seed: `42` for the train/test split, cross-validation and randomized search.
- Data split: 80% training / 20% hold-out test.
- Model comparison: five-fold cross-validation on the training partition.
- Hyperparameter tuning: `RandomizedSearchCV` with three-fold cross-validation.
- Preprocessing: fitted within scikit-learn pipelines to keep transformations within the appropriate training folds.

The reported results are tied to the supplied workbook, software environment, selected features and fixed split. Re-running with different library versions or data may produce small differences.

## Limitations and responsible use

- **Historical coverage:** all joining dates in the supplied workbook fall within 2008. The dataset may not represent current workforce conditions or modern work arrangements.
- **Missing labels:** records without `Burn Rate` cannot be used for supervised regression and are excluded from model fitting.
- **Observational data:** correlations and feature importance do not demonstrate causation.
- **Generalisation:** a random hold-out test is not a substitute for external validation on recent, representative data.
- **Human oversight:** predictions must never be used to punish, rank, screen, dismiss or automatically make employment decisions about individuals.
- **Privacy and data governance:** handle employee-related data carefully and follow applicable consent, retention, access and security requirements.

This project is an educational decision-support prototype, not a validated occupational-health assessment or a production HR decision system.

## Tools and technologies

- **Python** — project programming language
- **Jupyter Notebook / JupyterLab** — analysis and documentation
- **Pandas, NumPy** — data handling and numerical operations
- **Matplotlib** — visualisation
- **scikit-learn** — preprocessing, regression, cross-validation, tuning and evaluation
- **Joblib** — saving the fitted model pipeline

---

