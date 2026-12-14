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
