# Hotel Booking Cancellation Prediction

Predicting whether a hotel booking will be cancelled using the Hotel Booking Demand dataset, comparing a supervised baseline (Logistic Regression), a tuned tree-based model (Decision Tree with GridSearchCV), and an unsupervised guest-segmentation approach (K-Means Clustering).

## Overview

Hotel cancellations create costly uncertainty for revenue management and staffing. This project frames cancellation prediction as a binary classification problem (`is_canceled`: 0 = not cancelled, 1 = cancelled) and additionally explores natural guest segments through clustering.

**Research question:** What factors are most associated with hotel booking cancellations, and can we predict whether a booking will be cancelled?

## My Contribution

> This was a 3-member group project. My individual responsibilities were:
> - Data cleaning and preprocessing (`notebooks/01_data_cleaning.ipynb`)
> - Logistic Regression model: feature selection, encoding, training, and evaluation
> - Report sections covering the cleaning pipeline and the Logistic Regression results

*(Edit the bullet list above to match exactly what you did — see note at the bottom of this file.)*

## Dataset

- Hotel Booking Demand dataset (Kaggle), ~119k reservation records, 32 raw features.
- See [`data/README.md`](data/README.md) for the download link and instructions to reproduce.

## Methodology

**1. Data Cleaning** (`01_data_cleaning.ipynb`)
- Missing value treatment (`children`, `meal`, `country`, `market_segment`, etc.)
- Standardising inconsistent categorical labels and fixing data types
- Removing duplicates and invalid entries (negative/extreme `adr`, zero-guest bookings)
- Feature engineering: `total_stay`, `total_guests`, `is_family`

**2. Modeling** (`02_modeling.ipynb`)
- **Logistic Regression** — one-hot encoding, standardisation, `class_weight='balanced'` to handle class imbalance
- **Decision Tree** — hyperparameter tuning via `GridSearchCV` (5-fold CV)
- **K-Means Clustering** — Elbow method + Silhouette score to select k, PCA for 2D visualisation, post-hoc cancellation-rate analysis per cluster

## Results

| Model | Accuracy | ROC-AUC |
|---|---|---|
| Logistic Regression | 0.7009 | — |
| Decision Tree (tuned) | — | 0.8303 (5-fold CV) |

Key predictors identified: `deposit_type`, `lead_time`, and `previous_cancellations`.

K-Means (k = 4) revealed distinct guest archetypes with varying cancellation tendencies, providing a complementary unsupervised view alongside the supervised models.

## Tech Stack

Python · pandas · NumPy · scikit-learn · matplotlib · seaborn

## How to Run

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

1. Download the dataset (see [`data/README.md`](data/README.md)) and place it in `data/`.
2. Run `notebooks/01_data_cleaning.ipynb` to produce the cleaned dataset.
3. Run `notebooks/02_modeling.ipynb` to train and evaluate all three models.

## Repository Structure

```
.
├── README.md
├── data/
│   └── README.md          # dataset source & reproduction steps (raw CSVs not tracked)
└── notebooks/
    ├── 01_data_cleaning.ipynb
    └── 02_modeling.ipynb
```
