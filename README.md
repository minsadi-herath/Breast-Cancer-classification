📌 Breast Cancer Classification Using SVM

This project builds a Machine Learning model to classify breast cancer as Benign (1) or Malignant (0) using the Breast Cancer Wisconsin Dataset from Scikit-Learn.
The model uses Support Vector Machine (SVM) with feature scaling and GridSearchCV.

🚀 Features

Load dataset

Preprocess & scale features

Train SVM classifier

Tune hyperparameters

Predict and evaluate model

Plot confusion matrix

Display classification report

📂 Dataset

The dataset is included in Scikit-Learn:

sklearn.datasets.load_breast_cancer()

It contains:

569 samples

30 features

Binary target:

0 = malignant

1 = benign

🧠 Tech Stack

Python

NumPy

Pandas

Scikit-Learn

Seaborn

Matplotlib

📘 Model Workflow

Load dataset

Create DataFrame

Split into training/testing sets

Scale training and testing data

Train SVM model

Hyperparameter tuning

Evaluate the model


🟦 Option 1 — Simple Architecture Diagram

(SVM workflow)
Input → Scaling → SVM Model → Prediction → Evaluation

┌─────────┐      ┌────────────┐      ┌──────────────┐      ┌─────────────┐
│ Dataset │ ───► │ Preprocess │ ───► │  SVM Model    │ ───► │ Prediction  │
│ (30 features) │ │ (Scaling)  │      │ (Training)    │      │ (Benign/    │
│               │ │            │      │               │      │  Malignant) │
└─────────┘      └────────────┘      └──────────────┘      └─────────────┘
                            │
                            ▼
                    ┌─────────────────┐
                    │ Model Tuning     │
                    │ (GridSearchCV)   │
                    └─────────────────┘

🏁 Results

High accuracy SVM model

Reduced false positives and false negatives

Best hyperparameters found via GridSearchCV



