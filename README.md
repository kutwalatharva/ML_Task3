# Breast Cancer Classification – Feature Engineering and Hyperparameter Tuning

## Project Overview

This project improves a Breast Cancer Classification model through feature engineering and hyperparameter tuning.

The objective is to improve model performance by creating additional features and finding suitable Logistic Regression parameters.

## Dataset

- Dataset: Breast Cancer Wisconsin Diagnostic
- Total Records: 569
- Original Features: 30
- Engineered Features: 3
- Total Features: 33
- Problem Type: Binary Classification

## Feature Engineering

Three additional features were created:

1. Radius to Perimeter Ratio
2. Area to Perimeter Ratio
3. Concavity to Compactness Ratio

## Machine Learning Algorithm

Logistic Regression was used for model training.

## Cross-Validation

5-Fold Cross-Validation was used to evaluate the baseline model and perform hyperparameter tuning.

## Hyperparameter Tuning

GridSearchCV was used to identify the best parameters.

Parameters tuned:

- C: [0.01, 0.1, 1, 10, 100]
- Class Weight: None, Balanced

Recall was selected as the primary tuning metric because identifying malignant cases is important.

## Model Evaluation

The baseline model and improved model were evaluated on the same untouched test dataset.

Evaluation metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

## How to Run

Install dependencies:

```bash
pip install numpy pandas scikit-learn jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `feature_engineering_tuning.ipynb` and execute all cells sequentially.

## Conclusion

Feature engineering and hyperparameter tuning were applied to improve the baseline Logistic Regression model.

The before-and-after performance was compared using multiple evaluation metrics and 5-fold cross-validation.

The actual results are available in the notebook output.

This project is intended for educational purposes and is not designed for medical diagnosis.
