# Nail Disease Prediction

Automated classification of nail conditions (**Healthy**, **Onychomycosis**, and **Psoriasis**) using image feature extraction and supervised machine learning models (**KNN** and **XGBoost**).

## Dataset Overview

- **Source:** Nail Disease Image Classification Dataset (Kaggle)
- **Total Unique Images:** 1,459 (after removing exact duplicates)
  - **Healthy:** 310 images
  - **Onychomycosis:** 716 images
  - **Psoriasis:** 433 images
- **Train / Test Split:** 80% Training (1,167) / 20% Testing (292)

### Sample Classes

![Sample Nail Disease Classes](images/sample_classes.jpeg)

## Model Performance

Both models were evaluated across 50 hyperparameter configurations using 5-fold cross-validation, then tested on the held-out test set.

| Metric    | KNN    | XGBoost |
|-----------|--------|---------|
| Accuracy  | 0.8938 | 0.9041  |
| Precision | 0.9052 | 0.9062  |
| Recall    | 0.8839 | 0.9016  |
| F1-score  | 0.8935 | 0.9034  |

**Best Performing Model:** XGBoost (90.41% test accuracy)

### Test Performance Comparison

![KNN vs XGBoost Test Performance](images/test_performance_comparison.jpeg)

### Cross-Validation Accuracy (50 Executions)

![Cross-Validation Accuracy over 50 Executions](images/cv_accuracy_50_runs.jpeg)

### Confusion Matrices

| KNN Confusion Matrix | XGBoost Confusion Matrix |
| :---: | :---: |
| ![KNN Confusion Matrix](images/knn_confusion_matrix.jpeg) | ![XGBoost Confusion Matrix](images/xgboost_confusion_matrix.jpeg) |

## Repository Structure

- `nail_disease_prediction.ipynb` — Main project notebook
- `images/` — Result visualizations and sample class previews
