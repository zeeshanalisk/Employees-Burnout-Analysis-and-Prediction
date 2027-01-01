# Employee Burnout Analysis and Prediction

**Programme:** VOIS for Tech · AICTE–TIRTC AI/ML · DIY Project 4  
**Prepared by:** Zeeshan Ali Sheikh  
**Submission pack:** December 2026

## Project objective

Build a supervised regression model that estimates the supplied dataset's `Burn Rate` target on a continuous 0–1 scale, identify the most useful predictive signals, and translate the findings into supportive workplace recommendations. The project follows the supplied Employee Burnout Analysis and Prediction brief and uses the programme-provided workbook.

## Package contents

- `Employee_Burnout_Analysis.ipynb` — main Jupyter notebook; run from the first cell to the last.
- `Employee_Burnout_Analysis_Presentation.pptx` — final presentation based on the supplied VOIS/TIRTC template.
- `data/Workforce Wellness Analytics.xlsx` — the supplied dataset copy used by the notebook.
- `outputs/` — evaluation metrics, cross-validation results, permutation-importance table, fitted model pipeline, and charts used in the presentation.
- `requirements.txt` — Python packages needed to run the notebook.
- `SUBMISSION_CHECKLIST.md` — final portal and repository actions.
- `RESULTS_SUMMARY.md` — concise numerical results and interpretation.

## Run the notebook

1. Install Python 3.10 or newer.
2. Open a terminal in this project folder.
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Start Jupyter:

   ```bash
   jupyter lab
   ```

5. Open `Employee_Burnout_Analysis.ipynb` and run all cells from top to bottom.

The notebook looks for the workbook in `data/Workforce Wellness Analytics.xlsx` first. It creates or updates the `outputs/` folder as it runs.

## Modelling approach

- Remove the unique `Employee ID` from the predictors.
- Use cyclical month features derived from `Date of Joining`; the raw date is not passed to the model.
- Exclude rows with missing `Burn Rate`, because supervised learning requires a known target.
- Impute missing numeric predictors with the median and categorical predictors with the most frequent value.
- Scale numeric features and one-hot encode categorical features.
- Keep imputation, scaling and encoding inside the scikit-learn pipeline so each cross-validation fold learns preprocessing only from its own training partition.
- Compare a mean baseline, Ridge regression, Random Forest and Histogram Gradient Boosting with five-fold cross-validation.
- Tune the best model using `RandomizedSearchCV`, then evaluate once on the held-out test set.
- Use permutation importance to describe predictive contribution, not causation.

## Reproducibility and repository publication

The analysis uses a fixed random seed (`42`) for the train/test split, cross-validation and randomized search. The notebook saves the fitted pipeline and result files under `outputs/`.

**Repository URL:** add the actual public GitHub repository URL after creating and publishing the repository. Do not replace this with an invented URL. Before publishing the workbook, check the programme's data-sharing terms; do not place employee-level data in a public repository unless its public redistribution is explicitly permitted. The notebook can be kept reproducible by placing the authorised workbook copy in the expected `data/` folder.

## Responsible use

This model is an exploratory support tool for aggregate workplace wellbeing analysis. Predictions must not be used to punish, rank, screen, dismiss, or make automated employment decisions about individuals. The observed feature relationships are not causal findings.
