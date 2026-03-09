### Student Dropout Risk Prediction

This project explores early detection of student dropout using classification models. The objective is to identify at-risk students based on academic and behavioral features.

#### Dataset

This project uses the **Student Dropout Prediction Dataset** from Kaggle:

https://www.kaggle.com/datasets/meharshanali/student-dropout-prediction-dataset

The dataset contains 10,000 student records with demographic, academic, and behavioral features. The target variable is binary (Dropout: 0 = retained, 1 = dropped out).
#### Approach

* Data cleaning and missing value handling
* Exploratory data analysis (EDA)
* Logistic Regression and Decision Tree models
* Class imbalance handling using class weighting
* Model evaluation using Accuracy, Precision, Recall, F1-score, and ROC-AUC

#### Key Findings

* GPA is the strongest predictor of dropout.
* Stress level and attendance significantly impact dropout probability.
* Class-weight balancing improved recall from 40% to 76%.