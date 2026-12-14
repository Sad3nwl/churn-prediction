# Phase 2 – Model Development

## Overview

This folder contains the implementation and evaluation of the machine learning and deep learning models developed for the **Telco Customer Churn Prediction** project.

The objective of this phase is to train and evaluate four classification models to predict whether a customer is likely to leave the telecommunications service.

## Dataset

The project uses the IBM Telco Customer Churn dataset after the preprocessing and feature preparation completed in Phase 1.

- **Total records:** 7,043 customers
- **Input features:** 21
- **Target variable:** `Churn`
- **Task:** Binary classification

The target variable is encoded as:
- `0`: No Churn
- `1`: Churn

## Data Preparation

The following steps were performed before model training:

1. Separated the input features (`X`) from the target variable (`y`).
2. Split the dataset into training and testing sets using an 80/20 ratio.
3. Applied stratified sampling to preserve the target class distribution.
4. Used `random_state=42` to ensure reproducibility.
5. Applied `StandardScaler` to the training features and used the fitted scaler to transform the test features.

The resulting dataset sizes were:

| Dataset | Records |
|---|---:|
| Training set | 5,634 |
| Testing set | 1,409 |

**Scaling strategy:**
- Logistic Regression and ANN were trained using scaled features.
- Decision Tree and Random Forest were trained using the original, unscaled features.

## Models Developed

Four classification models were implemented:

### 1. Logistic Regression

- Maximum iterations: 1,000
- Class weighting: `balanced`
- Random state: 42
- Input: Scaled features

### 2. Decision Tree

- Maximum depth: 8
- Minimum samples per leaf: 50
- Class weighting: `balanced`
- Random state: 42
- Input: Original features

### 3. Random Forest

- Number of estimators: 200
- Maximum depth: 10
- Class weighting: `balanced`
- Random state: 42
- Input: Original features

### 4. Artificial Neural Network (ANN)

The ANN was implemented using TensorFlow/Keras with the following architecture:

- Input layer: 21 features
- Hidden layer 1: 64 neurons, ReLU
- Hidden layer 2: 32 neurons, ReLU
- Dropout: 0.3
- Hidden layer 3: 16 neurons, ReLU
- Output layer: 1 neuron, Sigmoid

**Training configuration:**
- Optimizer: Adam
- Loss function: Binary Crossentropy
- Metric: Accuracy
- Batch size: 32
- Maximum epochs: 50
- Class weights: Balanced weights calculated from the training labels
- Early stopping: Monitored validation loss with patience of 5 epochs and restored the best weights.

## Model Evaluation

All four models were evaluated using the same held-out test set.

The evaluation metrics include:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

### Performance Comparison

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 73.74% | 50.34% | 78.34% | 61.30% | 84.17% |
| Decision Tree | 74.73% | 51.59% | 78.07% | 62.13% | 83.35% |
| Random Forest | 76.79% | 54.79% | 71.93% | 62.20% | 84.36% |
| ANN | 74.95% | 51.98% | 73.80% | 60.99% | 83.33% |

These values represent the actual evaluation results obtained from the implemented models.

## Results and Visualizations

The `results/` directory contains the model comparison table and evaluation figures.

### Confusion Matrices

- Logistic Regression: `results/figures/logistic_regression_confusion_matrix.png`
- Decision Tree: `results/figures/decision_tree_confusion_matrix.png`
- Random Forest: `results/figures/random_forest_confusion_matrix.png`
- ANN: `results/figures/ann_confusion_matrix.png`

### ANN Training Curves

- Training and validation accuracy: `results/figures/ann_training_accuracy.png`
- Training and validation loss: `results/figures/ann_training_loss.png`

### Performance Metrics File

`results/model_comparison.csv` contains the evaluation metrics for all four models.

## Project Structure

```text
.Phase2_maram/
│
├── Phase2_Model_Development.ipynb
│
├── results/
│   ├── model_comparison.csv
│   │
│   └── figures/
│       ├── logistic_regression_confusion_matrix.png
│       ├── decision_tree_confusion_matrix.png
│       ├── random_forest_confusion_matrix.png
│       ├── ann_confusion_matrix.png
│       ├── ann_training_accuracy.png
│       └── ann_training_loss.png
│
└── README.md
```

## Implementation Environment

- **Platform:** Kaggle Notebook
- **Programming Language:** Python
- **Machine Learning:** Scikit-learn
- **Deep Learning:** TensorFlow / Keras
- **Data Processing:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn

## Scope of This Phase

This phase focuses on model development, training, and evaluation. The resulting notebook, performance metrics, and visualization files are provided as the implementation outputs for the subsequent project phase.
