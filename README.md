# Telco-Customer-Churn-Prediction

A deep learning project that predicts customer churn in a telecom dataset using an Artificial Neural Network (ANN).

Objective: Identify at-risk customers based on features like tenure, monthly charges, contract type, and service usage — enabling targeted retention strategies.

Approach:

Data preprocessing — handle missing values, encode categorical features, normalize inputs, and address class imbalance (churn is a minority class).
Model — a multi-layer feedforward ANN (dense layers with ReLU activations, sigmoid output for binary classification).
Training — Adam optimizer, binary cross-entropy loss, early stopping to prevent overfitting.
Evaluation — precision, recall, F1-score, and ROC-AUC (accuracy alone is misleading on imbalanced data).
