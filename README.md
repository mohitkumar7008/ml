📌 Heart Disease Prediction using Logistic Regression
📖 Overview

This project predicts the likelihood of a person developing Coronary Heart Disease (CHD) within 10 years using machine learning.
The model is built using Logistic Regression and trained on the Framingham dataset.

🎯 Objective

To build a classification model that can:

Analyze patient health data
Predict whether a person is at risk of CHD (0 = No, 1 = Yes)
📂 Dataset
Dataset: Framingham Heart Study Dataset
Target Variable: TenYearCHD
Features used:
age
Sex_male
cigsPerDay
totChol
sysBP
glucose
⚙️ Technologies Used
Python 🐍
Pandas & NumPy (Data Processing)
Scikit-learn (ML Model)
Matplotlib & Seaborn (Visualization)
🔄 Workflow
1️⃣ Data Preprocessing
Removed unnecessary column (education)
Renamed male → Sex_male
Removed missing values
Feature scaling using StandardScaler
2️⃣ Data Splitting
Train-Test Split: 70% training / 30% testing
3️⃣ Model Training
Algorithm: Logistic Regression
Trained on selected health features
4️⃣ Evaluation
Accuracy Score
Confusion Matrix
Classification Report (Precision, Recall, F1-score)
📊 Visualization
Count plot of CHD cases
Confusion matrix heatmap for performance analysis
📈 Results
The model predicts whether a patient is at risk of CHD.
Performance is evaluated using accuracy and classification metrics.
