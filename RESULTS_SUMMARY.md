# Results Summary

## Dataset audit

| Item | Result |
|---|---:|
| Original records | 22,750 |
| Columns | 9 |
| Rows with a known `Burn Rate` used for supervised learning | 21,626 |
| Rows excluded because `Burn Rate` is missing | 1,124 |
| Missing `Resource Allocation` values in the original workbook | 1,381 (6.07%) |
| Missing `Mental Fatigue Score` values in the original workbook | 2,117 (9.31%) |
| Exact duplicate rows | 0 |
| `Date of Joining` coverage | 1 January 2008 – 31 December 2008 |

## Model comparison

Five-fold cross-validation was performed on the training partition. Mean CV RMSE:

| Model | Mean CV RMSE |
|---|---:|
| Mean baseline | 0.1990 |
| Ridge regression | 0.0715 |
| Random Forest | 0.0641 |
| Histogram Gradient Boosting | **0.0610** |

The tuned Histogram Gradient Boosting model was selected.

## Held-out test performance

The held-out test set contains 4,326 records.

| Metric | Result |
|---|---:|
| MAE | **0.0471** |
| RMSE | **0.0600** |
| R² | **0.9055** |
| Mean-baseline MAE | 0.1574 |

Best tuning parameters: `max_leaf_nodes=31`, `max_iter=150`, `learning_rate=0.06`, `l2_regularization=1`.

## Strongest predictive signals

Permutation importance (increase in test MAE when a feature is shuffled) ranked the signals as follows:

1. Mental Fatigue Score — 0.11524
2. Resource Allocation — 0.03236
3. Designation — 0.00766
4. WFH Setup Available — 0.00103
5. Gender — 0.00017

The remaining month and company-type features contributed very little to this fitted model. These are predictive associations within this dataset, not evidence that a feature causes burnout.

## Limitations

- The joining dates are limited to calendar year 2008, so temporal coverage is narrow and may not represent current workplaces.
- Rows without a target label cannot be used for supervised regression and were excluded rather than assigned synthetic labels.
- The results use one random train/test split; external validation on recent, representative data is required before operational use.
- The model should support wellbeing interventions, never punishment, ranking or automated employment decisions.
