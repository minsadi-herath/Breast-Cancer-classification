# 🩺 Breast Cancer Classification Using SVM

This project builds a Support Vector Machine (SVM) model to classify breast cancer tumors as **Benign (1)** or **Malignant (0)** using the Breast Cancer Wisconsin dataset from Scikit-Learn.

---

## 📂 Dataset

This project uses the built-in dataset from Scikit-Learn:

```python
from sklearn.datasets import load_breast_cancer
```

---

# 📂 Dataset Details

- **569 samples**  
- **30 numerical features**  
- **Target classes:**  
  - `0` → Malignant  
  - `1` → Benign  

---

## 🧠 Tech Stack

- Python  
- NumPy  
- Pandas  
- Scikit-Learn  
- Matplotlib  
- Seaborn  

---

## 🚀 Features

- Load dataset  
- Preprocess & scale features  
- Train SVM classifier  
- Hyperparameter tuning with GridSearchCV  
- Predict and evaluate model  
- Plot confusion matrix  
- Display classification report  

---

## 🔄 Model Workflow

1. Load dataset  
2. Convert to pandas DataFrame  
3. Split into train/test sets  
4. Apply StandardScaler  
5. Train SVM  
6. Tune hyperparameters with GridSearchCV  
7. Evaluate model  

---

## 🟦 Architecture Diagram (Simple)
```

┌───────────────┐      ┌────────────────┐      ┌─────────────┐      ┌────────────────┐
│   Dataset      │ ───► │   Preprocess   │ ───► │   SVM Model │ ───► │   Prediction    │
│ (30 features)  │      │  (Scaling)     │      │  (Training) │      │ (Benign/Malign.)│
└───────────────┘      └────────────────┘      └─────────────┘      └────────────────┘
                                 │
                                 ▼
                        ┌────────────────────┐
                        │   Model Tuning     │
                        │   (GridSearchCV)   │
                        └────────────────────┘

```
---

## 📊 Results

- Achieved high accuracy using SVM  
- Balanced prediction with reduced false positives/negatives  
- Best hyperparameters selected using GridSearchCV  
- Confusion matrix and classification report included  

---







