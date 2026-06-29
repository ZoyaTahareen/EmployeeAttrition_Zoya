# 🏢 Employee Attrition Prediction using Machine Learning

[![Python 3.12](https://img.shields.io/badge/Python-3.12-blue.svg)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-orange.svg)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Library-Pandas-brightgreen.svg)](https://pandas.pydata.org/)
[![Seaborn](https://img.shields.io/badge/Visualization-Seaborn-blueviolet.svg)](https://seaborn.pydata.org/)

This project builds a Machine Learning system to predict whether an employee is likely to leave the company based on factors like job satisfaction, salary, work-life balance, years at the company, and performance ratings. 

## 🎯 Problem Statement
Every company loses employees — but losing the wrong employees at the wrong time costs the business heavily in hiring, training, and lost productivity. HR departments at large companies spend millions trying to figure out who is likely to leave and why — before it happens. This is called Employee Attrition Prediction, and it is one of the most widely used real-world applications of data science in the corporate world today.

This project delivers:
1. A clean, preprocessed pipeline for HR analytics data.
2. An Exploratory Data Analysis (EDA) of the primary drivers of attrition.
3. A comparison of 3 Machine Learning models (Logistic Regression, Random Forest, and Gradient Boosting) to identify the best predictor.
4. Non-technical, executive insights and policy recommendations for an HR Director.

---

## 📊 Exploratory Data Analysis (EDA) & Key Insights

The dataset is highly **imbalanced**, with **16.1% of employees having left** (237 out of 1,470) and **83.9% having stayed** (1,233).

<div align="center">
  <img src="charts/chart1_attrition_by_dept_role.png" alt="Attrition by Department and Job Role" width="90%"/>
</div>

### 🔑 Key Business Takeaways:
1. **The Sales Representative Crisis:** Sales Representatives have a staggering **39.8% attrition rate** — nearly 2.5× the company average. This is the single highest-risk role in the organization.
2. **Overtime Burnout:** Working overtime is the single strongest predictor of employee exits. Employees working overtime show a dramatically higher probability of leaving compared to their peers.
3. **The Compensation Gap:** Employees who left earned an average monthly income of **₹4,787**, compared to **₹6,833** for those who stayed — a gap of **₹2,046/month** (representing a ~30% pay discrepancy).
4. **The Onboarding Window:** Attrition peaks in the first year of tenure (**34.5%**), indicating that onboarding experience is a critical retention window.

<div align="center">
  <img src="charts/chart2_income_boxplot.png" alt="Monthly Income Distribution" width="70%"/>
</div>

---

## 🤖 Model Comparison & Performance

To handle the 84:16 class imbalance, we trained the models using class-balancing parameters (`class_weight='balanced'`) and evaluated them using **Precision, Recall, F1-Score, and ROC-AUC** (not just simple Accuracy).

| Model | Test Accuracy | Precision | Recall | F1-Score | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Logistic Regression (Best)** | **74.83%** | **34.12%** | **61.70%** | **43.94%** | **79.86%** |
| **Random Forest** | 81.97% | 41.67% | 31.91% | 36.14% | 76.99% |
| **Gradient Boosting** | 83.33% | 45.00% | 19.15% | 26.87% | 79.31% |

### 🏆 Why Logistic Regression?
* **High Recall (61.70%):** Logistic Regression correctly identified 61.7% of all employees who actually left (capturing the high-risk group), whereas Gradient Boosting missed 80% of them (Recall of only 19.15%).
* **Best ROC-AUC (0.7986):** It showed the strongest ability to distinguish between employees who stay and those who leave.
* **Explainability:** Logistic Regression coefficients translate directly into risk factors, making it easy to explain to an HR team.

<div align="center">
  <img src="charts/chart5_roc_curve_comparison.png" alt="ROC Curve Comparison" width="70%"/>
</div>

---

## 🔑 Top Drivers of Employee Exits (Feature Importance)

The top 10 factors that drive employee attrition in our best-performing model are:

<div align="center">
  <img src="charts/chart4_feature_importance.png" alt="Feature Importance" width="80%"/>
</div>

1. **Job Role (Laboratory Technician & Sales Representative):** These roles show severe risk, indicating operational stress or lack of clear growth tracks.
2. **Overtime Work (`OverTime_Yes`):** Unsustainable work hours are a massive exit signal.
3. **Frequent Business Travel:** Frequent travel disrupts work-life balance and drives exits.
4. **Low Job Level & Low Tenure:** Employees in junior levels with few working years are highly vulnerable.

---

## 📋 Strategic HR Recommendations

1. **Mandatory Overtime Audit & Stay Interviews:** 
   Implement an automated flag for any employee working >10 hours of overtime per week for 3+ consecutive months. Assign a retention counselor for a "stay interview" to redistribute workload before they resign. **Target: Reduce chronic overtime by 30% within 6 months.**
   
2. **Onboarding Peer-Mentorship for Sales Representatives:** 
   Assign every new Sales Representative a peer buddy. Mandate manager 1-on-1s monthly for the first 6 months, and conduct a 90-day pulse survey to catch dissatisfaction early.

3. **Career Track Clarification for Laboratory Technicians:** 
   Provide transparent and visible professional growth tracks and certification opportunities to prevent career stagnation in technical roles.

---

## ⚠️ Model Limitations
* **Correlations vs. Causation:** The model flags employees who share attributes with historical exits, but it cannot guarantee they intend to leave.
* **Unharnessable Context:** The model cannot capture qualitative variables like a toxic supervisor, personal life changes, competing job offers, or team dynamic issues.
* **Ethical Use:** This model must be used as a **support tool to offer help**, not a surveillance or policing mechanism.

---

## 📁 Repository Structure
```
├── analysis.ipynb                  # Executed Jupyter Notebook showing code, outputs, and embedded charts
├── HR_Attrition.csv                # Dataset (IBM HR Analytics)
├── summary.docx                    # Professional 1-page executive summary for the HR Director
├── README.md                       # Comprehensive markdown documentation with embedded charts
└── charts/                         # Folder containing high-resolution visualization plots (PNGs)
    ├── chart1_attrition_by_dept_role.png
    ├── chart2_income_boxplot.png
    ├── chart3_confusion_matrix.png
    ├── chart4_feature_importance.png
    ├── chart5_roc_curve_comparison.png
    └── chart6_wlb_tenure_attrition.png
```

---

## 🛠️ How to Setup and Run
1. Clone the repository:
   ```bash
   git clone https://github.com/ZoyaTahareen/EmployeeAttrition_Zoya.git
   cd EmployeeAttrition_Zoya
   ```
2. Set up a virtual environment and install dependencies:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Run the Jupyter Notebook:
   ```bash
   jupyter notebook analysis.ipynb
   ```

---
*Created by **Zoya Tahareen** | People Analytics Intern | June 2026*
