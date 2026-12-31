<p align="center">
  <img src="./assets/hero.svg" alt="Customer Churn Prediction banner" width="100%" />
</p>

<p align="center">
  A team machine-learning and deep-learning project that analyzes telecom customer behavior and predicts whether a customer is likely to leave the service.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-Data%20Science-9b2730?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Scikit--learn-Machine%20Learning-9b2730?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn" />
  <img src="https://img.shields.io/badge/TensorFlow-Deep%20Learning-9b2730?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow" />
  <img src="https://img.shields.io/badge/Classification-Binary-9b2730?style=for-the-badge" alt="Binary classification" />
</p>

## Project Overview

Developed for **Applications of Machine and Deep Learning (1) – 0135445** at **Al-Zaytoonah University of Jordan**, this project uses the IBM Telco Customer Churn dataset to explore customer behavior, prepare data, and develop models that predict customer churn.

- **Problem type:** Binary classification
- **Dataset:** IBM Telco Customer Churn
- **Original dataset:** 7,043 customers and 21 columns
- **Target:** `Churn` — `0` = No Churn, `1` = Churn
- **Class distribution:** 5,174 stayed (73.46%); 1,869 churned (26.54%)

Dataset source: [IBM Telco Customer Churn – Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn).

## Project Workflow

The project is organized into three collaborative phases.

### Phase 1 — Dataset Preparation & EDA

**Completed by Sadeen Abdelalrahman**

Notebook: [Phase 1 notebook](.Phase1_sadeen/Phase1_Dataset_Preparation_.ipynb)

- Inspected dataset structure, data types, descriptive statistics, and churn distribution.
- Converted `TotalCharges` to numeric and handled 11 blank values by replacing them with 0 (these records had zero tenure).
- Checked missing values and duplicates.
- Standardized service categories and encoded categorical features.
- Removed the customer identifier and selected low-correlation features as documented in the notebook.
- Explored churn patterns and feature correlations.
- Saved the prepared dataset.

**Output:** [Prepared dataset](.Phase1_sadeen/telco_prepared.csv) — 7,043 rows × 22 columns, including 21 input features and the target, with no missing values.

#### Selected EDA findings

- Month-to-month contracts: approximately 42.7% churn.
- One-year contracts: approximately 11.3%; two-year contracts: approximately 2.8%.
- Fiber-optic customers: approximately 41.9% churn.
- Electronic-check customers: approximately 45.3% churn.
- Average tenure: 18.0 months for churned customers versus 37.6 months for customers who stayed.

These are observed associations in the dataset, not evidence of causation.

### Phase 2 — Model Development

**Completed by Maram Ellain**

Notebook: [Phase 2 notebook](.Phase2_maram/Phase2_Model_Development.ipynb)

Four models were trained and evaluated:

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. Artificial Neural Network (ANN) using TensorFlow/Keras

The data was split using a stratified 80/20 train-test split with `random_state=42`: 5,634 training records and 1,409 test records. StandardScaler was used for Logistic Regression and ANN, fitted on training data only. Tree-based models used unscaled features. Balanced class weights were applied.

The ANN uses Dense layers with 64, 32, and 16 units, ReLU activations, Dropout (0.3), and a sigmoid output layer. It was trained with Adam, binary cross-entropy, and early stopping.

#### Model Performance

All models were evaluated on the same held-out test set. Precision, recall, and F1-score below refer to the positive class (`Churn = 1`).

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 73.74% | 50.34% | **78.34%** | 61.30% | 84.17% |
| Decision Tree | 74.73% | 51.59% | 78.07% | 62.13% | 83.35% |
| Random Forest | **76.79%** | **54.79%** | 71.93% | **62.20%** | **84.36%** |
| ANN | 74.95% | 51.98% | 73.80% | 60.99% | 83.33% |

Random Forest achieved the highest accuracy, precision, F1-score, and ROC-AUC in these Phase 2 results. Logistic Regression achieved the highest recall for churn customers.

#### Evaluation Outputs

- [Model comparison CSV](.Phase2_maram/results/model_comparison.csv)
- Confusion matrices for all four models are stored in [.Phase2_maram/results/figures](.Phase2_maram/results/figures).
- ANN training accuracy and loss plots are also included in that folder.

### Phase 3 — Final Evaluation & Comparison

**Status: Not yet documented as completed.**

The repository includes a Phase 3 evaluation file, but this README does not present Phase 3 as finalized. The consolidated model discussion, final selection, and report should be added once that phase is completed and reviewed.

## Libraries & Technologies

<p align="center">
  <img src="./assets/libraries.svg" alt="Libraries and technologies used in the churn prediction project" width="100%" />
</p>

| Library / Tool | Purpose |
|---|---|
| **Python** | Main programming language |
| **Pandas** | Data loading, cleaning, and manipulation |
| **NumPy** | Numerical operations |
| **Matplotlib** | Data visualization and training/evaluation plots |
| **Seaborn** | Exploratory data visualization |
| **Scikit-learn** | Preprocessing, train-test split, classification models, and evaluation metrics |
| **TensorFlow / Keras** | Building and training the Artificial Neural Network |
| **Jupyter Notebook / Kaggle** | Development and experimentation environment |

## Repository Structure

```text
churn-prediction/
├── assets/
│   ├── hero.svg
│   └── libraries.svg
├── .Phase1_sadeen/
│   ├── Phase1_Dataset_Preparation_.ipynb
│   ├── WA_Fn-UseC_-Telco-Customer-Churn.csv
│   ├── telco_prepared.csv
│   └── README.md
├── .Phase2_maram/
│   ├── Phase2_Model_Development.ipynb
│   ├── README.md
│   └── results/
│       ├── model_comparison.csv
│       └── figures/
├── phase3-evaluation-and-comparisonHaton.
└── README.md
```

## Team

| Student | Contribution |
|---|---|
| **Sadeen Abdelalrahman** | Phase 1 — Dataset preparation and exploratory data analysis |
| **Maram Ellain** | Phase 2 — Machine learning and ANN model development |
| **Haton Jehad** | Phase 3 — Final evaluation, comparison, and project report |

## Reproducibility

The Phase 2 workflow uses a stratified train-test split with `random_state=42`. Scaling is fitted on the training data only to prevent information from the test set leaking into model training.

---

<p align="center">Team project · Al-Zaytoonah University of Jordan</p>
