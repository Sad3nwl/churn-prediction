# Customer Churn Prediction Using Machine Learning and Deep Learning

A course project developed for **Applications of Machine and Deep Learning (1) – 0135445** at **Al-Zaytoonah University of Jordan**.

The project uses the IBM Telco Customer Churn dataset to explore customer behavior, prepare data, and build machine learning and deep learning models that predict whether a telecom customer is likely to leave the service.

## Project Overview

- **Problem type:** Binary classification
- **Dataset:** IBM Telco Customer Churn
- **Original dataset size:** 7,043 customers × 21 columns
- **Target:** `Churn` — `0` = No Churn, `1` = Churn
- **Class distribution:** 5,174 customers stayed (73.46%); 1,869 churned (26.54%)
- **Workflow:** Data understanding and preparation → model development → final evaluation and comparison

## Dataset

The dataset contains customer demographics, account information, subscribed services, billing details, and the churn label.

Source: [IBM Telco Customer Churn – Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

## Project Phases

### Phase 1 — Dataset Preparation and EDA

**Notebook:** [Phase1_Dataset_Preparation_.ipynb](.Phase1_sadeen/Phase1_Dataset_Preparation_.ipynb)

Completed by **Sadeen Abdelalrahman**.

Key work:
- Inspected the dataset structure, data types, descriptive statistics, and target distribution.
- Converted `TotalCharges` to numeric and identified 11 blank values that were hidden as text. Since these belonged to customers with zero tenure, they were filled with 0.
- Checked for duplicate records and duplicate customer IDs; none were found.
- Standardized service categories (such as `No internet service` and `No phone service`), converted `SeniorCitizen` to a consistent Yes/No representation, and removed the identifier `customerID`.
- Encoded binary and categorical variables using mapping and one-hot encoding.
- Examined churn patterns and feature correlations.
- Removed `gender` and `PhoneService` because their correlations with churn were close to zero.
- Saved the prepared, encoded dataset for the modelling phase.

**Prepared dataset:** [telco_prepared.csv](.Phase1_sadeen/telco_prepared.csv)

Final prepared data: **7,043 rows × 22 columns** (21 input features and the target), with no missing values. The saved dataset is not globally scaled; scaling is fitted on the training data in Phase 2 to avoid data leakage.

#### Key EDA findings

| Feature / group | Observed churn pattern |
|---|---|
| Contract | Month-to-month: 42.7%; one-year: 11.3%; two-year: 2.8% |
| Internet service | Fiber optic: 41.9% |
| Payment method | Electronic check: 45.3% |
| Tech support | No tech support: 31.2%; with support: 15.2% |
| Online security | No online security: 31.3%; with security: 14.6% |
| Senior citizen | Senior citizens: 41.7%; others: 23.6% |

Customers who churned had a lower average tenure (18.0 months) than customers who stayed (37.6 months), and higher average monthly charges (74.44 vs. 61.27).

### Phase 2 — Model Development

**Notebook:** [Phase2_Model_Development.ipynb](.Phase2_maram/Phase2_Model_Development.ipynb)

Completed by **Maram Ellain**.

The prepared dataset was divided using a stratified 80/20 split with `random_state=42`, producing **5,634 training records** and **1,409 test records**. The class distribution was preserved across both subsets.

Four models were developed:
1. Logistic Regression
2. Decision Tree
3. Random Forest
4. Artificial Neural Network (ANN) using TensorFlow/Keras

The numerical features were standardized for Logistic Regression and ANN. The scaler was fitted only on the training set and then applied to the test set. Tree-based models used the original unscaled features. Balanced class weights were used to address the target imbalance.

The ANN uses three hidden Dense layers (64, 32, and 16 units), ReLU activations, Dropout (0.3), and a sigmoid output layer. It was trained with Adam and binary cross-entropy, with early stopping.

#### Model Results

All results below are from the same held-out test set (1,409 customers). Precision, recall, and F1-score refer to the positive class (**Churn = 1**).

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 73.74% | 50.34% | **78.34%** | 61.30% | 84.17% |
| Decision Tree | 74.73% | 51.59% | 78.07% | 62.13% | 83.35% |
| Random Forest | **76.79%** | **54.79%** | 71.93% | **62.20%** | **84.36%** |
| ANN | 74.95% | 51.98% | 73.80% | 60.99% | 83.33% |

**Current Phase 2 observation:** Random Forest achieved the highest accuracy, precision, F1-score, and ROC-AUC among the four models. Logistic Regression achieved the highest recall for churn customers. The final model selection and broader discussion are reserved for Phase 3.

#### Phase 2 outputs

- [Model comparison CSV](.Phase2_maram/results/model_comparison.csv)
- [Evaluation figures](.Phase2_maram/results/figures/)
  - Confusion matrices for Logistic Regression, Decision Tree, Random Forest, and ANN
  - ANN training accuracy and validation accuracy
  - ANN training loss and validation loss

### Phase 3 — Final Evaluation and Comparison

**Status:** Planned / not yet documented in this repository.

This phase will consolidate the model evaluation, compare the approaches, justify the final model selection, and complete the project report and presentation. The Phase 2 results above are preliminary model-development results and should not be confused with a completed Phase 3 submission.

## Repository Structure

```text
churn-prediction/
├── .Phase1_sadeen/
│   ├── Phase1_Dataset_Preparation_.ipynb
│   ├── WA_Fn-UseC_-Telco-Customer-Churn.csv
│   └── telco_prepared.csv
├── .Phase2_maram/
│   ├── Phase2_Model_Development.ipynb
│   ├── README.md
│   └── results/
│       ├── model_comparison.csv
│       └── figures/
│           ├── logistic_regression_confusion_matrix.png
│           ├── decision_tree_confusion_matrix.png
│           ├── random_forest_confusion_matrix.png
│           ├── ann_confusion_matrix.png
│           ├── ann_training_accuracy.png
│           └── ann_training_loss.png
└── README.md
```

## Technologies

- **Language:** Python
- **Data processing:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Deep Learning:** TensorFlow / Keras
- **Development platforms:** Kaggle Notebooks

## Team

| Student | Student ID | Contribution |
|---|---:|---|
| Sadeen Abdelalrahman | 202311425 | Phase 1 — Dataset preparation and exploratory data analysis |
| Maram Ellain | 202312294 | Phase 2 — Machine learning and ANN model development |
| Haton Jehad | 202312158 | Phase 3 — Final evaluation, comparison, and project report |

## Reproducibility

The modelling workflow uses `random_state=42` for the train-test split and model configurations where applicable. The scaler is fitted on training data only, preventing test-set information from leaking into model training.

---

*This repository documents the completed Phase 1 and Phase 2 work. Phase 3 will add the final consolidated evaluation and submission materials.*
