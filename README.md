# Fraud Detection App

An end-to-end machine learning project that detects fraudulent financial transactions using a dataset of 6.3 million records, with an interactive Streamlit web app for real-time prediction.

## Overview

Financial fraud is rare (0.13% of transactions) but costly. This project builds a classification pipeline to identify fraudulent TRANSFER and CASH_OUT transactions based on account balance patterns.

## Key Findings

- Only TRANSFER and CASH_OUT transaction types contain fraud
- Fraud pattern: sender balance drops to 0, receiver balance stays 0 (money mule)
- Dataset is highly imbalanced: 6,354,407 legitimate vs 8,213 fraudulent transactions

## Tech Stack

- **Python** — pandas, numpy, scikit-learn, matplotlib, seaborn
- **Machine Learning** — Logistic Regression with StandardScaler + OneHotEncoder pipeline
- **Deployment** — Streamlit web app
- **Model Persistence** — joblib (.pkl)

## Project Structure
├── analysis_model.ipynb # EDA and model training
├── fraud_detection.py # Streamlit app
├── fraud_detection_pipeline.pkl # Saved model
└── README.md

## How to Run
```bash
pip install streamlit pandas scikit-learn joblib
streamlit run fraud_detection.py