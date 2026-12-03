# Titanic Survival Data Analysis (EDA)

Exploratory data analysis of Titanic passenger data to find factors that affected survival.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn

## Dataset
891 passengers, 15 columns (loaded from Seaborn)

## What I did
- Cleaned data: filled missing age (median) and embarked (mode), removed duplicate records
- Univariate analysis: survival, gender, class, port, age and fare distributions
- Bivariate analysis: survival vs gender, class, age, fare and embarkation port

## Key Insights
- Female passengers had a 74% survival rate vs 22% for males
- First class passengers had a 63% survival rate vs 26% for third class
- Passengers who boarded at Cherbourg (C) had the highest survival rate (58%)

## Files
- `Titanic_EDA.ipynb` – full analysis
