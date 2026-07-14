# 🩺 Diabetes Prediction using K-Nearest Neighbors (KNN)

A Machine Learning project that predicts whether a patient is likely to have diabetes using the **Pima Indians Diabetes Dataset**. The project performs data preprocessing, feature scaling, model training, evaluation, and visualization to analyze the performance of the K-Nearest Neighbors (KNN) algorithm.

---

## 📌 Problem Statement

Diabetes is one of the most common chronic diseases worldwide. Early prediction can help healthcare professionals take preventive measures.

The objective of this project is to build a binary classification model that predicts whether a patient has diabetes based on medical attributes.

---

## 📂 Dataset

**Dataset:** Pima Indians Diabetes Database

Kaggle Dataset:
https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database

The dataset contains **768 patient records** with **8 medical features**.

### Features

| Feature | Description |
|----------|-------------|
| Pregnancies | Number of pregnancies |
| Glucose | Plasma glucose concentration |
| BloodPressure | Diastolic blood pressure |
| SkinThickness | Triceps skin fold thickness |
| Insulin | 2-Hour serum insulin |
| BMI | Body Mass Index |
| DiabetesPedigreeFunction | Diabetes pedigree function |
| Age | Age of the patient |
| Outcome | Target variable (0 = No Diabetes, 1 = Diabetes) |

---

## 🚀 Workflow

1. Load Dataset
2. Data Exploration
3. Data Cleaning
4. Feature Scaling using StandardScaler
5. Train-Test Split
6. KNN Model Training
7. Hyperparameter Tuning (Choosing Optimal K)
8. Model Evaluation
9. Confusion Matrix
10. Classification Report

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

---

## 📊 Exploratory Data Analysis

Performed:

- Dataset Summary
- Statistical Description
- Missing Value Check
- Duplicate Check
- Class Distribution Visualization

---

## ⚙️ Data Preprocessing

- Feature Scaling using **StandardScaler**
- Train-Test Split (70% Train / 30% Test)

---

## 🤖 Machine Learning Algorithm

### K-Nearest Neighbors (KNN)

Hyperparameter tuning was performed by training models with different values of **K (1–14)** and comparing training and testing accuracy.

A visualization was created to identify the optimal K value.

---

## 📈 Model Evaluation

Evaluation Metrics:

- Accuracy
- Confusion Matrix
- Precision
- Recall
- F1 Score

---

## 📊 Results

| Model | Accuracy |
|--------|---------:|
| K-Nearest Neighbors (KNN) | **72.29%** |

---

## 📁 Project Structure

```
Diabetes-Prediction-KNN/
│
├── Diabetes_Prediction.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

---

## ⚡ Installation

Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Diabetes-Prediction-KNN.git
```

Move into the project directory

```bash
cd Diabetes-Prediction-KNN
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run

Open the notebook

```bash
jupyter notebook
```

or

```bash
jupyter lab
```

Run all cells.

---

## 📈 Future Enhancements

### Classical Machine Learning

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- Support Vector Machine (SVM)
- Naive Bayes
- AdaBoost
- Gradient Boosting
- XGBoost
- LightGBM
- CatBoost

Compare all models using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC

---

### Model Optimization

- GridSearchCV
- RandomizedSearchCV
- Cross Validation
- Stratified K-Fold Cross Validation

---
