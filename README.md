# Data Science Tool Mastery (Task 4)

Data Analyst Internship – Yuva Intern | Manasi Laxmikant Hulke

Six notebooks, one per core data science tool, each applied to a real public dataset and producing a portfolio piece.

| # | Notebook | Tool | Portfolio piece |
|---|----------|------|-----------------|
| 1 | `01_numpy_mastery.ipynb` | NumPy | Vectorisation benchmark (93x faster than loops), least-squares fit, simulation |
| 2 | `02_pandas_mastery.ipynb` | Pandas | Diamond pricing analysis revealing Simpson's paradox |
| 3 | `03_sql_mastery.ipynb` | SQL (SQLite) | Restaurant report with JOINs, CTEs, CASE and window functions |
| 4 | `04_visualisation_mastery.ipynb` | Matplotlib & Seaborn | 6-panel Palmer Penguins dashboard |
| 5 | `05_scikit_learn_mastery.ipynb` | Scikit-learn | Species classifier (98.8% test accuracy) and diamond price model (R² 0.98) |
| 6 | `06_excel_automation.ipynb` | openpyxl | Automated Excel report with live formulas and a native chart |

![Dashboard](outputs/penguins_dashboard.png)

## Data
`data/` holds the penguins, tips and diamonds datasets from [mwaskom/seaborn-data](https://github.com/mwaskom/seaborn-data).

## Run
```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook
```
