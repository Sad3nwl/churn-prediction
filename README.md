# Customer Churn Prediction Using Machine Learning and Deep Learning

Course project – **Applications of Machine and Deep Learning (1), 0135445**
Faculty of Science & Information Technology, Al-Zaytoonah University of Jordan

## Overview
Customer churn means a customer stops using a company's service. This project predicts whether a telecom customer will churn, using the **IBM Telco Customer Churn** dataset, and compares three classical machine-learning models with an Artificial Neural Network (ANN).

- **Task:** binary classification (`Churn`: Yes / No)
- **Data:** 7,043 customers, 21 columns, ~26.5% churn (imbalanced)
- **Models:** Logistic Regression, Decision Tree, Random Forest, ANN (Keras)
- **Metrics:** accuracy, precision, recall, F1-score, confusion matrix, ROC-AUC

## Repository structure
```
├── data/
│   ├── WA_Fn-UseC_-Telco-Customer-Churn.csv   # raw dataset (Kaggle)
│   └── telco_prepared.csv                      # output of Phase 1 (cleaned + encoded)
├── notebooks/
│   ├── Phase1_Dataset_Preparation.ipynb
│   ├── Phase2_Model_Development.ipynb
│   └── Phase3_Evaluation_and_Comparison.ipynb
├── requirements.txt
└── README.md
```

## Project phases
| Phase | Notebook | Content |
|---|---|---|
| 1 | `Phase1_Dataset_Preparation` | Dataset description, cleaning (missing values, duplicates, inconsistent categories), encoding, scaling, EDA, key churn drivers. Produces `telco_prepared.csv`. |
| 2 | `Phase2_Model_Development` | Stratified 80/20 split, scaling (fit on train only), Logistic Regression, Decision Tree, Random Forest (tuned with 5-fold CV), initial ANN, preliminary results. |
| 3 | `Phase3_Evaluation_and_Comparison` | Full evaluation, confusion matrices, ROC curves, ML vs ANN comparison, best-model selection, conclusion. |

Run the notebooks in order: Phase 1 → Phase 2 → Phase 3.

## Key results (test set, 1,409 customers)
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| **Random Forest** | **0.761** | **0.534** | 0.781 | **0.634** | **0.845** |
| ANN | 0.751 | 0.520 | 0.789 | 0.627 | 0.841 |
| Decision Tree | 0.747 | 0.516 | 0.781 | 0.621 | 0.834 |
| Logistic Regression | 0.738 | 0.504 | 0.786 | 0.614 | 0.842 |

Random Forest is the best overall model, but the differences between models are small (about 1–2 F1 points on a single split).

**Main churn drivers:** short tenure, month-to-month contracts, fiber-optic internet, electronic-check payment, and no tech-support / online-security add-ons.

## How to run
**Google Colab:** open a notebook from GitHub (File → Open notebook → GitHub), and upload the required CSV when asked
(Phase 1 needs the raw CSV; Phase 2 and 3 need `telco_prepared.csv`).

**Locally:**
```bash
git clone https://github.com/<username>/churn-prediction.git
cd churn-prediction
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/
```
Random seeds are fixed (`SEED = 42`), so results are reproducible.

## Team
| Student | ID | Responsibility |
|---|---|---|
| Sadeen Abdelalrahman | 202311425 | Phase 1 – data preparation and EDA |
| Maram Elian | 202312294 | Phase 2 – machine learning and ANN models |
| Haton Jehad | 202312158 | Phase 3 – evaluation, comparison, final report |

## Dataset
IBM Telco Customer Churn – https://www.kaggle.com/datasets/blastchar/telco-customer-churn
