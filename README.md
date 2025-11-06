# 📊 Exploratory Data Analysis on Employee Attrition

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![EDA](https://img.shields.io/badge/Exploratory%20Data%20Analysis-Project-green)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-yellow)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-blue)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Charts-orange)

---

## 🧠 Project Overview
Employee attrition is a major concern for organizations due to its impact on productivity, recruitment costs, and morale.  
This project performs a **comprehensive Exploratory Data Analysis (EDA)** on an HR dataset to uncover **key factors influencing employee attrition** and identify data-driven strategies to improve employee retention and performance.

The analysis spans from **data cleaning and feature engineering** to **univariate and bivariate exploration**, using Python libraries such as **Pandas, NumPy, Matplotlib, and Seaborn**.  
Through this study, we examine how factors like **age, salary, overtime, tenure, and work environment** contribute to employee turnover.

---

## 🛠️ Tech Stack
| Category | Tools / Libraries |
|-----------|------------------|
| Language | Python |
| Data Handling | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Notebook | Jupyter / Google Colab |
| Version Control | Git & GitHub |

---

## 🎯 Objectives
- Understand the distribution and structure of employee data  
- Identify top factors contributing to attrition  
- Explore correlations among HR metrics and performance ratings  
- Provide actionable recommendations to improve retention  

---

## 🧩 Business Use Case
HR leaders can use these insights to:
- Reduce employee turnover through targeted interventions  
- Improve engagement among high-risk employee segments  
- Align compensation, workload, and satisfaction strategies  

---

## ⚙️ Steps Performed
### 1. **Data Retrieval**
- Imported and explored the dataset using Pandas  
- Checked datatypes, shape, and missing values  

### 2. **Data Preprocessing**
- Removed duplicates and handled missing values  
- Detected and treated outliers in income and distance variables  
- Encoded categorical variables for numerical analysis  

### 3. **Feature Engineering**
- Created new variables:  
  - `Tenure_Years` → Years at company  
  - `AgeGroup` → Binned age ranges  
  - `IncomeBin` → Quantile-based income levels  

### 4. **Exploratory Data Analysis**
- **Univariate Analysis:** Histograms and distributions for key features  
- **Bivariate Analysis:** Attrition rates by job role, department, age, income, overtime  
- **Correlation Analysis:** Heatmap of numeric features vs. `Attrition_Flag` and `PerformanceRating`

### 5. **Insights & Recommendations**
- Highlighted high-risk employee groups  
- Proposed retention and engagement strategies  

---

## 📈 Key Insights
- Attrition is **highest among employees aged 25–35** and those with **<3 years of tenure**.  
- **Overtime** and **low monthly income** show the strongest correlation with attrition.  
- Employees in **Sales and HR** roles experience higher turnover compared to R&D.  
- **Job involvement** and **environment satisfaction** are critical retention drivers.  
- Higher tenure and income correlate positively with **Performance Ratings**.

---

## 💡 Recommendations
1. **Enhance work-life balance** to reduce overtime-driven attrition.  
2. **Reassess compensation** for low-income employees to improve satisfaction.  
3. **Develop early-tenure engagement programs** for employees with <3 years.  
4. **Invest in environment satisfaction initiatives** to strengthen morale.  
5. **Monitor Sales & HR departments** for retention risk indicators.

---

## 📘 Learnings
- Built a complete EDA workflow from raw data to insights.  
- Strengthened data storytelling with visual analytics.  
- Identified actionable business levers through HR metrics analysis.  
