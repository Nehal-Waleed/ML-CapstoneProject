# Credit Risk Prediction – Machine Learning Capstone Project

Predicting whether a borrower will default on a loan.

## Dataset
32,581 loan records (12 columns) from Kaggle. Target: `loan_status` (0 = no default, 1 = default).

## Workflow
1. Exploratory data analysis: missing values, duplicates, class balance and outliers.
2. Cleaning: removed duplicates and invalid ages, filled missing values with the median.
3. Encoding categorical features and an 80/20 train-test split.
4. Training and evaluating a Random Forest classifier.
5. Threshold tuning and model comparison with LazyPredict.

## Results (Random Forest, test set)

| Threshold | Precision | Recall | F1-score |
|---|---|---|---|
| Default (0.5) | 96.9% | 72.5% | 82.9% |
| 0.4 | 89.5% | 75.1% | 81.7% |

Accuracy at the default threshold: **93.5%**

## Tools
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, LazyPredict

## How to run
1. Open `ML_Project code.ipynb` in Google Colab.
2. Upload `kaggle ml project dataset.zip` to Google Drive.
3. Update the dataset path in the second cell, then run all cells.
