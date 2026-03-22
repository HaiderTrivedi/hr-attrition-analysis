# HR Attrition Analysis

![Python](https://img.shields.io/badge/Python-3.9+-blue)
![Pandas](https://img.shields.io/badge/Pandas-2.1-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

## Business Problem
A company wants to understand why employees are leaving and which 
groups are most at risk. This analysis identifies the key drivers 
of attrition and provides actionable recommendations to reduce turnover.

## Key Results
| Metric | Value |
|---|---|
| Employees analysed | 1,470 |
| Overall attrition rate | 16.1% |
| Highest risk department | Sales |
| Highest risk age group | 18-25 |
| Avg income — left | $4,787/month |
| Avg income — stayed | $6,832/month |
| Estimated attrition cost | $6.8M - $27.3M/year |

## Visualizations

### Attrition by Department
![Department](reports/attrition_by_department.png)

### Income vs Attrition
![Income](reports/income_vs_attrition.png)

### Attrition by Years at Company
![Tenure](reports/attrition_by_tenure.png)

## Tech Stack
`Python` `Pandas` `NumPy` `Matplotlib` `Seaborn` `Jupyter`

## Key Insights
1. **Sales department has highest attrition** — high pressure environment drives turnover
2. **Lower paid employees leave more** — $2,045/month income gap between leavers and stayers
3. **Year 1 is most dangerous** — 37% of new employees leave in their first year
4. **After 10 years attrition drops to near zero** — long tenured employees are extremely loyal

## Business Recommendations
1. Review salaries below $5,000/month immediately
2. Invest in structured year 1 onboarding programme
3. Focus retention efforts on Sales department
4. Assign mentors to all new hires for first 12 months

## How to Run
\```bash
git clone https://github.com/YOUR_USERNAME/hr-attrition-analysis
cd hr-attrition-analysis
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
\```

## Dataset
[IBM HR Analytics Dataset](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)