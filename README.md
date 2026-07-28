# Credit Risk Analysis Using Machine Learning 📊

## Overview
An end-to-end machine learning pipeline that predicts credit default risk for loan applicants. Built to demonstrate practical application of data science and ML techniques on real-world financial data.

This project processes over **100,000+ loan records**, applies feature engineering and model evaluation techniques, and achieves **85% prediction accuracy** using classification algorithms.

---

## 🎯 Problem Statement
Financial institutions need reliable methods to assess whether a loan applicant is likely to default. This project builds a predictive model that analyzes applicant features and historical loan data to classify credit risk.

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Language | Python 3 |
| Data Processing | pandas, NumPy |
| Machine Learning | scikit-learn |
| Visualization | Matplotlib |
| Environment | Jupyter Notebook |

---

## 📁 Project Structure

```
Academic-Project/
│
├── data/                  # Dataset files
├── notebooks/             # Jupyter notebooks
│   └── credit_risk.ipynb  # Main analysis notebook
├── src/                   # Source scripts
│   ├── preprocessing.py   # Data cleaning and feature engineering
│   ├── model.py           # Model training and evaluation
│   └── visualize.py       # Visualization utilities
├── requirements.txt       # Dependencies
└── README.md
```

---

## 🔄 Pipeline

1. **Data Ingestion** — Load and inspect 100,000+ loan records
2. **Data Preprocessing** — Handle missing values, encode categorical variables, normalize features
3. **Feature Engineering** — Select and engineer features most predictive of default risk
4. **Model Training** — Train multiple classification models including Logistic Regression, Decision Tree, and Random Forest
5. **Model Evaluation** — Evaluate using accuracy, precision, recall, F1-score, and ROC-AUC
6. **Visualization** — Plot feature importance, confusion matrix, and ROC curves

---

## 📈 Results

| Metric | Score |
|---|---|
| Accuracy | 85% |
| Evaluation Method | Cross-validation |
| Best Model | Random Forest Classifier |

---

## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/Saidhushaik/Academic-Project.git
cd Academic-Project

# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook notebooks/credit_risk.ipynb
```

---

## 📚 Key Learnings

- Applied end-to-end ML pipeline from raw data to production-ready model
- Handled class imbalance in financial datasets
- Performed hyperparameter tuning using cross-validation
- Communicated model results through clear data visualizations

---

## 👤 Author

**Saidhu Hussen Basha Shaik**
- GitHub: [@Saidhushaik](https://github.com/Saidhushaik)
- Email: hussenb.shaik@gmail.com
