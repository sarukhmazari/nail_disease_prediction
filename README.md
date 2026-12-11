# Nail Disease Prediction

Machine Learning classification project comparing **K-Nearest Neighbors (KNN)** and **XGBoost** on nail disease images across three classes: `healthy`, `onychomycosis`, and `psoriasis`.

## Dataset & Preprocessing

- **Source:** Kaggle (`josephrasanjana/nail-disease-image-classification-dataset`)
- **Total unique images used (after MD5 deduplication):** `1,459`
  - `healthy`: `310`
  - `onychomycosis`: `716`
  - `psoriasis`: `433`
- **Train / Test Split:** `80%` train (`1,167` samples) / `20%` test (`292` samples), stratified (`random_state=42`)
- **Feature Extraction (`2,276` features):**
  - **HOG (Histogram of Oriented Gradients)** on grayscale images (`orientations=9`, `pixels_per_cell=(8, 8)`, `cells_per_block=(2, 2)`)
  - **3D RGB Color Histogram** (`8x8x8` bins, normalized and flattened)

### Sample Dataset Images

![Sample Nail Disease Images](WhatsApp%20Image%202026-12-09%20at%209.37.14%20AM.jpeg)

## Experiments & Results

Both models were tuned using `ParameterSampler` over `50` random hyperparameter executions with 5-fold cross-validation (`cv=5`).

### Test Set Performance

| Metric    | KNN    | XGBoost |
|-----------|--------|---------|
| Accuracy  | 0.8938 | 0.9041  |
| Precision | 0.9052 | 0.9062  |
| Recall    | 0.8839 | 0.9016  |
| F1-score  | 0.8935 | 0.9034  |

**Better performer on test accuracy:** `XGBoost`

### Test Performance Comparison

![KNN vs XGBoost Test Performance](WhatsApp%20Image%202026-12-09%20at%209.38.37%20AM.jpeg)

### Cross-Validation Accuracy over 50 Executions

![Accuracy over 50 Executions](WhatsApp%20Image%202026-12-09%20at%209.38.57%20AM.jpeg)

### Confusion Matrices

#### KNN Confusion Matrix

![KNN Confusion Matrix](WhatsApp%20Image%202026-12-09%20at%209.37.45%20AM.jpeg)

#### XGBoost Confusion Matrix

![XGBoost Confusion Matrix](WhatsApp%20Image%202026-12-09%20at%209.39.20%20AM.jpeg)

## Files

- `Machine_Learning_Asssignment_3 (1).ipynb` — Full Jupyter notebook with data loading, feature extraction, hyperparameter search, evaluation, and plots.
- `WhatsApp Image 2026-12-09 at *.jpeg` — Result and sample images from the notebook runs.
