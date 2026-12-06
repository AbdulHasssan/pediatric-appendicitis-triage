# Pediatric Appendicitis Surgical Triage Model

Predicting whether pediatric appendicitis patients need surgery or conservative treatment, using supervised machine learning in R.

Two-person course project (Statistical Learning, University of Manitoba, April 2026).

## Problem
Missing a patient who needs surgery is far more costly than an unnecessary referral, so the goal was a model that catches surgical cases reliably, not just one with high overall accuracy.

## Data
Regensburg Pediatric Appendicitis dataset: clinical and ultrasound records with heavy missing data. The data is not included in this repo.

## Method
- Exploratory analysis: profiled missingness, distributions and class balance
- Cleaning: k-nearest-neighbour imputation and categorical encoding
- Models: Random Forest, Gradient Boosting, XGBoost
- Evaluation on a held-out test set (547 patients) with confusion matrices, ROC curves and AUC
- Model selection prioritized **sensitivity** over raw accuracy to minimize missed surgeries

## Results
| Model | Accuracy | Sensitivity | Specificity | AUC |
|---|---|---|---|---|
| XGBoost (selected) | 94.1% | 90.9% | 96.3% | 0.974 |

Compared with Random Forest, XGBoost:
- cut the misclassification rate 44% (10.4% to 5.9%)
- reduced missed surgical cases from 29 to 20 (31% fewer)
- reduced unnecessary-surgery predictions from 28 to 12 (57% fewer)

## Files
- `Appendicitis Project.Rmd`: data preparation, models and evaluation
- `report.pdf`: full written report
- `figures/`: ROC curves and confusion matrices

