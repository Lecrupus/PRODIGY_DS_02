# Titanic EDA – Prodigy Infotech Task 2

This repository contains the Exploratory Data Analysis (EDA) for the Titanic dataset, as part of my internship task at **Prodigy Infotech** under the **Data Science** domain.

## Task Description

> **Perform data cleaning and exploratory data analysis (EDA) on a dataset of your choice, such as the Titanic dataset from Kaggle. Explore the relationships between variables and identify patterns and trends in the data.**

Dataset used: [Titanic - Machine Learning from Disaster (Kaggle)](https://www.kaggle.com/c/titanic/data)

---

## Files

- `train.csv`: Main dataset used for EDA.
- `DS_02_main.ipynb`: Jupyter Notebook with full analysis.

---

## Data Cleaning

- Dropped `Cabin` due to 77% missing values.
- Filled missing `Age` with median.
- Filled missing `Embarked` with mode (`S`).
- Ensured no null values remained.

---

## Exploratory Data Analysis

### Univariate Analysis
- Countplots for categorical features like `Sex`, `Pclass`, `Embarked`, and `Survived`.
- Histograms and KDEs for numerical features like `Age` and `Fare`.

### Bivariate Analysis
- Survival rates compared across:
  - **Gender:** Females had significantly higher survival.
  - **Class:** 1st class passengers had better survival chances.
  - **Embarked:** Port `C` had the highest survival rate.
- Boxplots & KDEs for `Age` and `Fare` vs `Survived`.

### Correlation Heatmap
- Analyzed relationships between numerical variables.
- `Fare` showed a positive correlation with survival.
- `Pclass` showed a negative correlation with survival.

---

## Key Insights

- **Gender** was the strongest predictor of survival – women were prioritized.
- **Higher class (1st)** meant better chances of survival.
- **Younger passengers**, especially children, had higher survival rates.
- **Higher fares** → better survival, likely due to access to lifeboats.

---

## Requirements

```bash
pip install pandas matplotlib seaborn
