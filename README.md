# Telco-Customer-Churn-Prediction

A deep learning project that predicts customer churn in a telecom dataset using an Artificial Neural Network (ANN).

Objective: Identify at-risk customers based on features like tenure, monthly charges, contract type, and service usage — enabling targeted retention strategies.

Approach:

Data preprocessing — handle missing values, encode categorical features, normalize inputs, and address class imbalance (churn is a minority class).
Model — a multi-layer feedforward ANN (dense layers with ReLU activations, sigmoid output for binary classification).
Training — Adam optimizer, binary cross-entropy loss, early stopping to prevent overfitting.
Evaluation — precision, recall, F1-score, and ROC-AUC (accuracy alone is misleading on imbalanced data).

## Dataset

| Feature | Type | Description |
|---|---|---|
| tenure | Numerical | Months as customer (0–72) |
| monthlyCharges | Numerical | Current monthly bill ($) |
| totalCharges | Numerical | Lifetime charges ($) |
| contract | Categorical | Month-to-month / One year / Two year |
| paymentMethod | Categorical | Electronic / Mailed / Bank / Credit card |
| internetService | Categorical | DSL / Fiber optic / No |
| phoneService | Categorical | Yes / No |
| multipleLines | Categorical | Yes / No |
| onlineSecurity | Categorical | Yes / No |
| onlineBackup | Categorical | Yes / No |
| deviceProtection | Categorical | Yes / No |
| techSupport | Categorical | Yes / No |
| streamingTV | Categorical | Yes / No |
| streamingMovies | Categorical | Yes / No |
| seniorCitizen | Binary | 0 / 1 |
| gender | Categorical | Male / Female |
| partner | Categorical | Yes / No |
| dependents | Categorical | Yes / No |
| **Churn** | **Target** | Yes / No (~27% churn rate) |

## Project Structure
   
