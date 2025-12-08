📌 Breast Cancer Classification Using SVM

This project builds a machine learning model to classify breast cancer as Benign (1) or Malignant (0) using the Breast Cancer Wisconsin dataset.
The model uses Support Vector Machine (SVM) with feature scaling and GridSearchCV to find the best hyperparameters.

🚀 Project Features

Loads breast cancer dataset from sklearn.datasets
Preprocesses and scales features manually
Trains an SVM classification model
Performs hyperparameter tuning using GridSearchCV
Evaluates model accuracy with:
Confusion Matrix
Classification Report
Visualizes model performance using seaborn heatmaps

📂 Dataset

The dataset is included in Scikit-Learn:
sklearn.datasets.load_breast_cancer()

It contains:
569 samples
30 numerical features

Target:
0 = malignant
1 = benign

🧠 Tech Stack

Python
NumPy
Pandas
Scikit-Learn
Matplotlib
Seaborn

📘 Model Workflow

Load dataset
Convert to Pandas DataFrame
Split into train/test sets
Scale features
Train SVM model
Tune parameters with GridSearchCV
Evaluate and visualize results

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
