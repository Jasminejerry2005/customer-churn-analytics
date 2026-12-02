# Customer Churn Analytics (Python + Power BI)

Predicting which telecom customers are likely to leave, finding out why, and measuring the revenue at risk.

## Business problem
Which customers are likely to churn, what drives it, and how much revenue is at stake?

## Tools used
Python (Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, SciPy), Power BI (DAX measures)

## Approach
1. Cleaned 7,043 customer records (fixed blank TotalCharges values, created a churn flag)
2. Explored churn patterns with charts by contract type, tenure, and monthly charges
3. Ran statistical tests: chi-square (contract vs churn) and Welch's t-test (monthly charges vs churn)
4. Trained and compared three models: Logistic Regression, Random Forest, and Gradient Boosting
5. Identified the top churn drivers with permutation importance
6. Scored every customer with a churn probability, grouped them into Low / Medium / High risk, and built a Power BI dashboard

## Key findings
- Overall churn rate is 26.5% (1,869 of 7,043 customers)
- Month-to-month customers churn the most (above 40%), while two-year contract customers churn the least (under 5%)
- Customers in their first 12 months churn the most (close to 47%), and churn falls steadily as tenure grows
- Chi-square test (contract vs churn): p-value = <<Cell 3 value>>
- t-test (monthly charges vs churn): p-value = <<Cell 3 value>>
- Best model: <<Cell 4 best model name>> with Recall <<value>> and ROC-AUC <<value>>
- Annual revenue lost to churn is about 1.67M (monthly charges of churned customers x 12)
- Retaining just 5% of churners would save about 83,479 per year
- Risk segments: 4,421 low-risk, 1,660 medium-risk, and 962 high-risk customers, which gives the retention team a priority list

## Recommendations
- Offer incentives to move month-to-month customers onto one-year or two-year contracts
- Focus onboarding and retention offers on customers in their first 12 months
- Contact the 962 high-risk customers first

## Dashboard
![Power BI Dashboard](powerbi_dashboard.png)

## Analysis
![EDA charts](churn_eda.png)

![Top churn drivers](churn_drivers.png)

## Files
- `Telco-Customer-Churn.ipynb`: full analysis (cleaning, EDA, statistics, models, drivers)
- `churn_dashboard.pbix`: Power BI dashboard file
- `powerbi_dashboard.png`, `churn_eda.png`, `churn_drivers.png`: result images

## Dataset
Telco Customer Churn dataset (Kaggle). The dataset is not included in this repo.
