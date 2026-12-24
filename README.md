# 🔮 Client Anchor

Client Anchor is a machine learning-powered customer churn prediction system designed to help telecom and subscription-based businesses detect customers at risk of leaving before they churn. It combines a preprocessing pipeline, trained classification model, and a user-friendly Streamlit dashboard to deliver risk scores, confidence breakdowns, and retention action suggestions.

---

## Problem Statement

Customer churn is one of the biggest revenue risks in subscription businesses. When customers leave, companies lose:

- recurring monthly revenue
- long-term customer lifetime value
- the cost efficiency of retention compared to acquisition
- strategic growth opportunities tied to loyal customers

In telecom environments, churn is often driven by a combination of price sensitivity, contract terms, service usage, support quality, and customer engagement. The challenge is to identify at-risk customers early, before they leave, so businesses can take proactive retention actions.

Without a predictive system, churn detection is often reactive, manual, and incomplete. Teams may only learn about churn after the customer has already left.

---

## Solution

Client Anchor solves this by using a trained machine learning model to predict whether a customer is likely to churn based on historical account, service, and billing data.

### What the project does

- preprocesses customer data consistently
- engineers meaningful churn-related features
- encodes categorical inputs and scales important numeric values
- trains a churn classification model
- exposes predictions through an interactive web app
- highlights the main risk factors behind the prediction
- recommends retention actions for high-risk accounts

### Core flow

```text
Customer Data
   ↓
Data Cleaning + Feature Engineering
   ↓
Encoding + Scaling
   ↓
Logistic Regression Model
   ↓
Prediction + Risk Explanation
   ↓
Retention Strategy Recommendation
```

---

## Why this matters

This project helps teams:

- identify churn risks early
- prioritize customers for outreach and retention campaigns
- reduce churn-related revenue loss
- understand which attributes contribute most to churn risk
- improve customer lifetime value through targeted actions

---

## Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Imbalanced-learn
- Plotly
- Matplotlib
- Seaborn
- Joblib
- Streamlit

---

## Project Structure

```text
ClientAnchor/
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
├── data/
├── models/
│   ├── best_model_logistic_regression.pkl
│   └── preprocessor.pkl
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_data_preprocesing.ipynb
│   └── 03model_training.ipynb
├── reports/
├── src/
│   └── data_preprocessing.py
└── .ipynb_checkpoints/
```

### Important files

- `app.py` — Streamlit application that loads the model and accepts customer inputs
- `src/data_preprocessing.py` — preprocessing pipeline for missing values, feature engineering, encoding, and scaling
- `models/best_model_logistic_regression.pkl` — trained churn model
- `models/preprocessor.pkl` — trained preprocessor artifact
- `notebooks/*.ipynb` — EDA, preprocessing, and model training notebooks

---

## Model and App Behavior

The app presents a churn prediction interface where a user enters account details such as:

- gender
- senior citizen flag
- partner/dependents status
- tenure
- contract type
- payment method
- monthly and total charges
- internet and telecom service profile

Once submitted, the app:

1. processes the input using the saved preprocessing logic
2. predicts churn probability using the trained model
3. displays whether the customer is low-risk or high-risk
4. shows confidence percentages for staying vs. churning
5. lists likely risk factors
6. suggests retention actions for the customer

The current app reports:

- Best Model: Logistic Regression
- ROC-AUC Score: 0.8458
- Accuracy: 80.41%
- F1-Score: 0.5929

---

## Setup Instructions

### 1) Clone the repository

```bash
git clone https://github.com/19-mohityadav/ClientAnchor.git
cd ClientAnchor
```

### 2) Create a virtual environment

```bash
python -m venv venv
```

Activate it:

Windows:

```bash
venv\Scripts\activate
```

macOS/Linux:

```bash
source venv/bin/activate
```

### 3) Install dependencies

```bash
pip install -r requirements.txt
```

### 4) Verify installation

```bash
python -c "import streamlit, pandas, numpy, sklearn; print('Dependencies OK')"
```

---

## Run the Application

From the project root, start the web app:

```bash
streamlit run app.py
```

Then open the local URL shown in the terminal, typically:

```text
http://localhost:8501
```

---

## How to Use the App

1. Open the app in the browser.
2. Fill in the customer details form.
3. Click the Predict Churn button.
4. Review the churn probability and risk summary.
5. Use the suggested recommendations for outreach or retention campaigns.

The sidebar also includes quick demo profiles:

- High-Risk Profile
- Low-Risk Profile

These are useful for testing the app without manually entering all fields.

---

## Data Preprocessing Pipeline

The preprocessing logic in `src/data_preprocessing.py` performs the following:

- converts `TotalCharges` to numeric and fills missing values
- creates engineered features such as:
  - `tenure_group`
  - `avg_monthly_per_tenure`
  - `num_services`
- maps Yes/No values to binary numeric flags
- encodes categorical values using label encoding
- scales numerical features using `StandardScaler`

This ensures the model sees consistent, trained-format data during production prediction.

---

## Model Training Notes

The notebooks in `notebooks/` cover:

- exploratory data analysis
- preprocessing experiments
- model evaluation
- churn pattern analysis

The project is structured for easy experimentation with multiple models and feature combinations.

---

## Dependencies

The project dependencies are listed in `requirements.txt`:

```text
# Core
pandas
numpy
scipy

# ML
scikit-learn
xgboost
imbalanced-learn

# Visualization
matplotlib
seaborn
plotly

# Utilities
joblib

# App
streamlit
```

---

## Expected Output

When running the app, a prediction result may look like:

- `HIGH RISK` with a churn probability such as 75.3%
- `LOW RISK` with a retention probability such as 86.1%
- a breakdown of the major signals driving the decision
- actionable recommendation messages

---

## Recommended Enhancements

This project is a strong starting point. Future improvements could include:

- batch CSV prediction support
- model versioning and experiment tracking
- SHAP-based explainability
- more advanced models such as XGBoost or Random Forest
- deployment with FastAPI or Flask backend
- monitoring and retraining pipeline for production use
- integration with CRM or customer support tools

---

## License

This repository does not currently include a license file. If you plan to share or distribute it publicly, consider adding an appropriate license such as MIT.

---

## Author

Anurag Singh

GitHub: https://github.com/anuragsingh1204
Repository: https://github.com/anuragsingh1204/ClientAnchor.git

---

## Summary

Client Anchor fills a practical business need: predicting customer churn before it happens. It combines machine learning, data preprocessing, and a clean interactive interface into a project that is usable for real-world retention strategy planning.
