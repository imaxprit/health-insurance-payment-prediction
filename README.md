# Health Insurance Payment Prediction

A Machine Learning based web application that predicts estimated health insurance payment using user health and personal information.

## Project Overview

Health Insurance Payment Prediction is a Machine Learning project developed to estimate the expected insurance payment for an individual based on different personal and health-related attributes.

The project uses multiple regression models and selects the best-performing model for prediction. A Streamlit-based web interface is provided so that users can enter their information and get an estimated insurance payment.

## Objectives

- Predict estimated health insurance payment using Machine Learning.
- Perform data preprocessing and feature transformation.
- Train and compare multiple regression models.
- Select the best-performing model.
- Provide an interactive prediction interface using Streamlit.

## Features

- User-friendly Streamlit interface
- Health and personal information input
- Data preprocessing
- Categorical feature encoding
- Feature scaling
- Multiple Machine Learning models
- Insurance payment prediction
- Interactive result display

## Dataset

The dataset contains health and personal attributes used for predicting insurance payment.

### Input Features

- Age
- Gender
- BMI
- Blood Pressure
- Diabetic
- Children
- Smoker

### Target

- Insurance Payment

## Machine Learning Models

The following regression models were trained and evaluated:

- Linear Regression
- Polynomial Regression
- Random Forest
- Support Vector Regression (SVR)
- XGBoost

## Model Evaluation

The models were evaluated using:

- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

### Best Model

Random Forest was selected as the best-performing model.

| Metric | Score |
|---|---:|
| R² | 0.81 |
| MAE | 3885.72 |
| RMSE | 5330.88 |

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Joblib
- Streamlit
- Jupyter Notebook

## Project Structure

```text
Health-Insurance-Payment-Prediction/
│
├── app.py
├── analysis_model.ipynb
├── insurance.csv
├── best_model.pkl
├── scaler.pkl
├── label_encoder_gender.pkl
├── label_encoder_diabetic.pkl
├── label_encoder_smoker.pkl
├── requirements.txt
├── .gitignore
└── README.md