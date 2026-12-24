# Phase 1 — Dataset Preparation & Exploratory Data Analysis

**Student:** Sadeen Abdelalrahman  
**Student ID:** 202311425  
**Project:** Telco Customer Churn Prediction  
**Course:** Applications of Machine and Deep Learning (1)

## My Contribution

I was responsible for **Phase 1: understanding, cleaning, exploring, and preparing the dataset** for the customer churn prediction project. The goal of this phase was to turn the original Telco Customer Churn data into a reliable, model-ready dataset and identify patterns that may be associated with customer churn.

## Dataset

The project uses the IBM Telco Customer Churn dataset.

- **Original records:** 7,043 customers
- **Original columns:** 21
- **Target variable:** `Churn`
- **Task:** Binary classification
- **Target labels:** `0` = No Churn, `1` = Churn

## Work Completed

### 1. Data Understanding
- Loaded the original CSV dataset using Pandas.
- Inspected the first and last records, dataset dimensions, column names, data types, and summary statistics.
- Reviewed the target variable distribution and checked the dataset for data quality issues.

### 2. Data Cleaning
- Converted `TotalCharges` from text to numeric values.
- Identified 11 blank `TotalCharges` entries; these belonged to customers with zero tenure, so they were replaced with 0.
- Checked for missing values and duplicate records/customer IDs.
- Standardized service-related category values, including *No internet service* and *No phone service*.
- Converted `SeniorCitizen` into a consistent categorical representation.
- Removed `customerID`, as it is an identifier rather than a useful predictive feature.

### 3. Exploratory Data Analysis (EDA)
I explored the relationship between customer attributes and churn using summary statistics and visualizations.

Some notable patterns observed:
- Customers with month-to-month contracts had a substantially higher churn rate (about **42.7%**) than customers with one-year (about **11.3%**) or two-year contracts (about **2.8%**).
- Fiber-optic customers showed a churn rate of about **41.9%**.
- Customers using electronic-check payments showed a churn rate of about **45.3%**.
- Customers without online security or tech support showed higher churn rates than customers who had these services.
- Churned customers had a lower average tenure (**18.0 months**) than customers who stayed (**37.6 months**).

These findings are exploratory associations, not proof that any single feature causes churn.

### 4. Feature Preparation
- Encoded binary categorical variables into numeric values.
- Applied one-hot encoding to multi-category features.
- Examined feature correlations with the target.
- Removed `gender` and `PhoneService` from the prepared feature set because their observed correlations with churn were close to zero.
- Kept the target column `Churn` separate from the input features conceptually, while saving it in the prepared dataset for the next phase.

## Final Prepared Dataset

The output of my phase is:

**[`telco_prepared.csv`](telco_prepared.csv)**

| Property | Result |
|---|---:|
| Rows | 7,043 |
| Columns | 22 |
| Input features | 21 |
| Target column | 1 (`Churn`) |
| Missing values | 0 |

The prepared dataset contains encoded features and the churn target. It is saved without applying global feature scaling. In Phase 2, scaling is fitted on the training subset only, which helps prevent data leakage into the test set.

## Files in This Folder

| File | Description |
|---|---|
| `Phase1_Dataset_Preparation_.ipynb` | Notebook containing the data inspection, cleaning, EDA, encoding, and preparation workflow |
| `WA_Fn-UseC_-Telco-Customer-Churn.csv` | Original dataset used in this phase |
| `telco_prepared.csv` | Cleaned and encoded dataset produced for model development |

## Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Kaggle

## Handoff to Phase 2

The prepared dataset was used by the next project phase for model development. It provides **7,043 customer records and 21 input features**, with no missing values, ready for a stratified train-test split and model training.

---

*This README documents my individual contribution to Phase 1 of the team project.*
