# Titanic-Survival-Prediction-Logistic-Regression-

This project is a **basic end‑to‑end machine learning pipeline** built on the classic Titanic dataset. It focuses on **cleaning data, encoding features, training a Logistic Regression model, and evaluating accuracy**. Nothing fancy — just fundamentals done (mostly) right.

If you're expecting deep feature engineering or advanced modeling, you won’t find it here. This is a baseline, not a Kaggle‑winning solution.

---

## Project Overview

The goal is to predict whether a passenger survived the Titanic disaster using a small subset of features:

* **Sex** (categorical)
* **Age** (numerical)

Target variable:

* **Survived** (0 = No, 1 = Yes)

Model used:

* **Logistic Regression**

Achieved accuracy:

* **~81% on training data** (after preprocessing)

---

## Dataset

The dataset used is the standard Titanic dataset:

* `train (1).csv`

Important columns:

* `Survived` – Target variable
* `Sex` – Categorical feature
* `Age` – Numerical feature
* `Fare` – Explored but not used in final model
* `Embarked` – Explained but not used

Missing values are **dropped**, not imputed. This is simple, but also lazy — acceptable for learning, not for production.

---

## Workflow

### 1. Data Loading & Inspection

* Load CSV using pandas
* Inspect columns, data types, correlations
* Check missing values

### 2. Data Cleaning

* Drop rows with missing values using `dropna()`

> This reduces data size and can bias results. Fine for practice, weak for real‑world ML.

### 3. Exploratory Data Analysis (EDA)

* Distribution analysis of `Fare`
* Log transformation visualization for skewed data

### 4. Feature Selection

Used features:

```text
Sex, Age
```

Ignored features like `Pclass`, `Fare`, and `Embarked` even though they carry predictive power.

---

## Preprocessing

A **ColumnTransformer** is used:

* `OneHotEncoder` for `Sex`
* `StandardScaler` for `Age`

This ensures:

* No data leakage
* Proper handling of categorical and numerical features

---

## Model Training

* Train‑test split using `train_test_split`
* Model: `LogisticRegression`
* Fit on transformed training data

---

## Evaluation

Metric used:

* **Accuracy Score**

Result:

* ~81% accuracy on training data

No cross‑validation.
No ROC‑AUC.
No confusion matrix.

This is **minimal evaluation**, not robust validation.

---

## Tech Stack

* Python
* pandas
* numpy
* matplotlib
* seaborn
* scikit‑learn

---

## How to Run

1. Clone the repository
2. Install dependencies

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
3. Open the notebook

   ```bash
   jupyter notebook Taitanic.ipynb
   ```
4. Run cells sequentially

---

## Limitations (Read This)

* Drops missing values instead of imputing
* Uses only two features
* No hyperparameter tuning
* No cross‑validation
* Training accuracy reported instead of test accuracy

This is **not production‑ready ML**. It’s a learning exercise.

---

## Next Improvements (If You’re Serious)

* Add `Pclass`, `Fare`, and `Embarked`
* Proper missing value imputation
* Cross‑validation
* Try tree‑based models (Random Forest, XGBoost)
* Evaluate with ROC‑AUC and confusion matrix

---

## Author

Built as a **practice project** to understand preprocessing and model training using scikit‑learn.

If this is part of your portfolio, improve it. As‑is, it’s baseline material — not impressive, but acceptable for fundamentals.
