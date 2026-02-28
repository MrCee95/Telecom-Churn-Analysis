
# 📡 Telecom Customer Churn Prediction & Analysis

## 📌 Project Overview

In the highly competitive telecommunications industry, customer acquisition costs are significantly higher than retention costs. This project leverages **Machine Learning** to predict which customers are likely to leave the network (churn) based on their usage patterns, contract details, and service interactions.

By identifying "High-Risk" segments, this model allows for proactive retention strategies, such as targeted loyalty offers and service optimizations.

---

## 🚀 Key Features

* **Predictive Classification:** Implemented supervised learning models to classify customers as "Churn" or "Not Churn."
* **Feature Engineering:** Created significant predictors from raw data, including **Tenure groups**, **Velocity of usage**, and **Service bundles**.
* **Imbalanced Data Handling:** Utilized techniques like **SMOTE** or class weighting to handle the typical imbalance in churn datasets (where "No Churn" is the majority).
* **Threshold Optimization:** Tuned the model's decision threshold to prioritize **Recall**, ensuring the company captures as many potential churners as possible.

---

## 🛠️ Tech Stack

* **Language:** Python
* **Libraries:** `Scikit-learn`, `Pandas`, `Numpy`, `XGBoost/RandomForest`
* **Visualization:** `Tableau`, `Seaborn`, `Matplotlib`
* **Environment:** Jupyter Notebook / VS Code

---

## 📊 Business Insights & Findings

During the Exploratory Data Analysis (EDA) and Model Interpretation, the following drivers were identified:

1. **Contract Type:** Customers on Month-to-Month contracts are **4x more likely** to churn than those on 2-year contracts.
2. **Fiber Optic Issues:** Users with Fiber Optic service showed higher churn rates, indicating a potential technical or pricing pain point in that segment.
3. **Payment Method:** Electronic check users exhibited higher volatility compared to those on automatic credit card billing.

---

## 📂 Repository Structure

```text
├── data/               # Raw and Cleaned Datasets
├── notebooks/          # EDA, Feature Engineering, and Model Training
├── visuals/            # Exported charts and Dashboard screenshots
├── model/              # Saved model pickles (.pkl)
└── README.md           # Project documentation

```

---

## 💡 Recommendation for Strategy

Based on the **Feature Importance** output, I recommend:

* Migrating month-to-month users to long-term contracts via a "first-month discount" on 1-year plans.
* Proactive "Technical Health Checks" for customers with Fiber Optic services who have opened more than two support tickets in 60 days.

---

## 👤 Author

**Collins Attobrah Mensah** *Data Scientist & Analytical Strategist* [LinkedIn](https://linkedin.com/in/collins-attobrah-mensah) | [Tableau Profile](https://public.tableau.com/app/profile/collins.attobrah.mensah)

---
