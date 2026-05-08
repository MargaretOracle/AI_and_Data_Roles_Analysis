# AI & Data Science Job Market Analysis (2020-2026)

## Problem Statement

The tech job market has evolved rapidly with the rise of AI and data roles. However, understanding **which roles command the highest salaries**, **which skills provide the best ROI**, and **what factors truly influence compensation** remains complex due to confounding variables like experience level, company size, education and hiring urgency.

This analysis aims to answer:
- Which job titles have the highest salary potential?
- Do skills like Python, SQL, ML and Cloud actually translate to higher pay?
- Does education (Master's/PhD) matter after controlling for other factors?
- How do experience level, years of experience, company size, country and remote type affect salary?

---

##  Dataset Overview

- **Source:** Kaggle - "AI and Data Science Job Market Dataset 2020-2026"
- **Size:** 10,345 observations | 19 variables
- **Key Roles Analyzed:** AI Engineer, ML Engineer, Data Scientist, Data Analyst, Data Engineer, Business Analyst
- **Time Period:** 2020 - 2026

---

##  What We Did

| Step | Description |
|------|-------------|
| **1. EDA** | Explored data structure, missing values, distributions and summary statistics |
| **2. Correlation Analysis** | Examined linear relationships between numerical variables and salary |
| **3. OLS Regression** | Built a multivariate linear regression model with 32 predictors to isolate the true impact of each factor |
| **4. Visualization** | Used histograms, box plots, bar charts, heatmaps and KDE plots for intuitive insights |

---

##  Key Findings

###  What Significantly Increases Salary

| Factor | Impact |
|--------|--------|
| Senior (vs Entry) | **+$49,910** |
| Mid-level (vs Entry) | **+$25,030** |
| MNC (vs Enterprise) | **+$19,830** |
| ML Skill | **+$13,200** |
| Cloud Skill | **+$9,792** |
| High Urgency (vs Low/Medium) | **+$5,700** |

###  What Does NOT Significantly Affect Salary

- Years of experience (continuous)
- Python & SQL skills
- Industry type
- Country location
- Master's or PhD degree
- Remote work status

### Insights

> **AI/ML Engineers earn ~$40k more than Data Scientists and Analysts** at the top end.

> **Education beyond Bachelor's shows slight significant salary premium** after controlling for job title and experience.

> **Experience Level matters, but continuous Years of Experience does not** — being "Senior" matters more than simply having more years.

---

## Tools Used

| Tool | Purpose |
|------|---------|
| **Pandas** | Data manipulation & EDA |
| **NumPy** | Numerical operations |
| **Statsmodels** | OLS Regression Analysis |
| **Seaborn** | Statistical visualizations |
| **Matplotlib** | Custom plotting |

---

## How to Run

### 1. Download the Notebook
Download `AI&Data_Roles_Analysis.ipynb` from this repository.

### 2. Kaggle API Authentication (First Cell)

The first cell handles Kaggle authentication. To run it successfully, you'll need:

- **Kaggle account** (sign up at [kaggle.com](https://www.kaggle.com))
- **API key** from your Kaggle settings (Create New API Token)

**What the code does:**
- Creates a `.kaggle` folder in your home directory
- Prompts for your Kaggle username and API key
- Saves credentials in `kaggle.json`
- Authenticates with Kaggle API

### 3. Install Dependencies
```bash
pip install pandas, numpy, matplotlib, seaborn ,statsmodels, kagglehub
```
---
## Conclusion

> **Salary is primarily driven by experience level, job title, company size and specific skills (ML & Cloud).** General skills (Python/SQL), advanced degrees, industry, country and remote status show slight or no significant impact after controlling for other factors.

**R² = 0.942** — The model explains 94.2
% of salary variation, indicating excellent predictive power.

---

