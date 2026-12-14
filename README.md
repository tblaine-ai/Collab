# Employee Turnover Prediction

This project analyzes employee data to understand **why people leave** and
**predicts who is likely to leave next**, so managers can act early.

Built with Python, pandas, numpy, scikit-learn, matplotlib, seaborn and imbalanced-learn

---

## What It Does

1. **Explores the data** to find what drives turnover (satisfaction, workload, projects, etc.)
2. **Groups employees who left** into 3 clear profiles using clustering
3. **Trains 3 prediction models** and picks the best one
4. **Scores current employees** and puts them into risk zones (Green / Yellow / Orange / Red)

---

## Quick Start

```bash
git clone https://github.com/tblaine-ai/Collab.git
cd Collab
pip install -r requirements.txt
python main.py

## Key Findings
Satisfaction is the #1 driver. Low satisfaction has the strongest link to leaving.

Project load matters. Employees with 3–4 projects stay the most. Those with 2 (underused) or 6–7 (overworked) leave the most.

Satisfaction is split into two groups — very unhappy (~0.1) and very happy (~0.8).

Monthly hours have two peaks — around 150 hours and 250 hours.

## Model Results
We handled class imbalance with SMOTE and compared three models:

Model	CV Accuracy	Precision	Recall	ROC-AUC
Logistic Regression	79.51%	51.00%	74.00%	0.8154
Gradient Boosting	96.30%	92.00%	93.00%	0.9856
Random Forest	98.37%	98.00%	98.00%	0.9945
Winner: Random Forest — 98% precision and recall, ROC-AUC of 0.9945.

Risk Zones for Current Employees
Using the Gradient Boosting model, current employees were sorted into risk zones:

Zone	Probability	Employees	Action
🟢 Safe	< 20%	2,094	Stable — no action
🟡 Low Risk	20–60%	207	Monitor, check engagement
🟠 Medium Risk	60–90%	83	Proactive talks, manager 1-on-1s
🔴 High Risk	> 90%	616	Urgent attention — high chance of leaving
Example Output
<img width="992" height="622" alt="Screenshot 2026-12-14 090606" src="https://github.com/user-attachments/assets/d81a7c33-d290-4d7d-96e4-f5d86073abc8" />







