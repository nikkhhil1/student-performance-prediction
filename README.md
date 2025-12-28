🎓 Student Performance Prediction using Machine Learning
📌 Project Overview

This project focuses on predicting a student’s final academic grade using machine learning regression techniques. By analyzing academic and behavioral features such as study time, past failures, absences, and previous grades, the model helps in identifying students who may need academic support.

The project follows a complete machine learning lifecycle, including data preprocessing, exploratory data analysis, model training, evaluation, hyperparameter tuning, and final model selection.

🎯 Objectives

Analyze student academic data

Identify key factors influencing final grades

Build and compare regression models

Optimize model performance

Predict final grades accurately

🗂️ Dataset Description

The dataset contains student academic and behavioral attributes.

Key Features Used

studytime – Weekly study time

failures – Number of past failures

absences – Number of absences

G1 – First period grade

G2 – Second period grade

Target Variable

FinalGrade – Continuous numeric value representing final performance

🔍 Exploratory Data Analysis (EDA)

EDA was performed to understand data distribution and relationships between variables.

Key Insights

Previous grades (G1, G2) have a strong positive correlation with final grade

Absences and failures negatively impact performance

Study time has a moderate positive effect

⚙️ Data Preprocessing

The following preprocessing steps were applied:

Handling missing values

Selecting relevant features

Feature scaling using StandardScaler

Train–test split (80% training, 20% testing)

🤖 Models Implemented

Since the target variable is continuous, regression models were used:

Linear Regression

Decision Tree Regressor

Random Forest Regressor

📊 Model Evaluation

Models were evaluated using standard regression metrics:

Mean Absolute Error (MAE)

Root Mean Squared Error (RMSE)

R² Score

Best Model

Random Forest Regressor

Achieved the highest R² score and lowest error after hyperparameter tuning

🔧 Model Optimization

Hyperparameter tuning was performed using GridSearchCV to improve model performance and reduce overfitting.

🏁 Final Outcome

The tuned Random Forest Regressor was selected as the final model

Predictions closely matched actual final grades

The model demonstrates strong predictive capability

🛠️ Technologies Used

Python

NumPy

Pandas

Scikit-learn

Matplotlib
