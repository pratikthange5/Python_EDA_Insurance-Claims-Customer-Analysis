# 🛡️ Insurance Claims & Customer Analysis using Python

An end-to-end Exploratory Data Analysis (EDA) of insurance claims, policies, and customer data using Python.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![Status](https://img.shields.io/badge/Project-EDA-green)

---

## 📌 Project Overview

This project analyzes insurance claims and customer data to understand claim patterns, customer characteristics, policy performance, and settlement trends. Three related datasets are cleaned, integrated, and explored through univariate, bivariate, and multivariate analysis to generate meaningful business insights.

---

## 🎯 Objectives

- Understand insurance claim patterns
- Analyze claim amounts across different policy types
- Study customer demographics and claim behavior
- Examine claim approval, pending, and rejection trends
- Analyze claim settlement duration
- Identify missing values, inconsistencies, and outliers
- Generate meaningful business insights

---

## 📂 Datasets

The project uses three Excel datasets:

| File | Description |
|------|-------------|
| `Claims.xlsx` | Claim records including claim amounts, status, and settlement details |
| `Policies.xlsx` | Policy information including policy type and premium |
| `Customers.xlsx` | Customer demographic and location details |

---

## 🛠️ Technologies Used

- **Python**
- **Pandas** – data loading, cleaning, and integration
- **NumPy** – numerical operations
- **Matplotlib** – data visualization
- **Seaborn** – statistical visualization
- **Jupyter Notebook** – interactive analysis environment

---

## 🔄 Project Workflow

1. **Data Loading and Understanding**
2. **Data Cleaning and Preprocessing**
3. **Data Integration using Pandas**
4. **Univariate Analysis**
5. **Bivariate Analysis**
6. **Basic Multivariate Analysis**
7. **Outlier Detection and Analysis**
8. **Data Visualization**
9. **Business Insights**

---

## 🔍 Key Findings

- ✅ Approved claims represent the largest claim-status category.
- 💰 Life insurance has the highest average claim amount.
- 🏥 Health insurance has the highest claim volume.
- 👴 The 61–75 age group has the highest average claim amount.
- 🌆 Mumbai has the highest claim volume, while Bangalore has the highest average claim amount.
- ⏱️ Approved claims have an average recorded settlement duration of approximately 24 days.
- 📈 Premium and claim amount have a weak positive correlation of **0.31**.
- ⚠️ Unusual financial records were identified and retained for further investigation.

---

## 🚀 How to Run

1. **Clone the repository**
   ```bash
   git clone <your-repository-url>
   cd <your-repository-folder>
   ```

2. **Install the required libraries**
   ```bash
   pip install pandas numpy matplotlib seaborn openpyxl jupyter
   ```

3. **Place the datasets** (`Claims.xlsx`, `Policies.xlsx`, `Customers.xlsx`) in the project folder.

4. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

5. Open the project notebook and run all cells.

> `openpyxl` is required for Pandas to read `.xlsx` files.

---

## 📁 Repository Structure

```
├── Claims.xlsx
├── Policies.xlsx
├── Customers.xlsx
├── Insurance_Claims_Analysis.ipynb
└── README.md
```

*(Update the notebook filename to match your actual file.)*

---

## ✅ Conclusion

This project demonstrates how Python can be used to clean, integrate, analyze, and visualize insurance data. The analysis provides useful insights into claim trends, customer behavior, policy performance, and data quality.

---

## 🏷️ Project Type

End-to-End Exploratory Data Analysis (EDA)

---

## 👤 Author

**Pratik**
B.Sc. Data Science Graduate | Aspiring Data Analyst
