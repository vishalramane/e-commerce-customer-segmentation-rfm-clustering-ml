![GitHub repo size](https://img.shields.io/github/repo-size/vishalramane/e-commerce-customer-segmentation-rfm-clustering-ml)
![GitHub last commit](https://img.shields.io/github/last-commit/vishalramane/e-commerce-customer-segmentation-rfm-clustering-ml)
![GitHub stars](https://img.shields.io/github/stars/vishalramane/e-commerce-customer-segmentation-rfm-clustering-ml?style=social)


# 🛒 E-commerce Customer Segmentation & Prediction

## 📌 Overview
This project analyzes e-commerce transaction data to understand customer behavior, segment customers, and predict their future value using machine learning.
It demonstrates a complete end-to-end data analytics workflow.

---

# 📑 Table of Contents

- [🎯 Business Objective](#-business-objective)
- [📊 Dataset](#-dataset)
- [🧹 Data Cleaning](#-data-cleaning)
- [📈 Exploratory Data Analysis](#-exploratory-data-analysis)
- [🧮 RFM Analysis](#-rfm-analysis)
- [🧬 Clustering](#-clustering)
- [🤖 Machine Learning](#-machine-learning)
- [📊 Dashboards](#-dashboards)
- [🚀 Business Impact](#-business-impact)
- [🛠 Tech Stack](#-tech-stack)
- [📌 Future Enhancements](#-future-enhancements)
- [👤 Author](#-author)

 --- 

## 🎯 Business Objective
- Segment customers based on purchasing behavior
- Identify high-value and at-risk customers
- Enable targeted marketing
- Visualize insights for stakeholders
- Predict customer value using Machine Learning

---

## 📊 Dataset
- 541,909 transactions
- ~4,300 customers
- Time period: 2010–2011
---

## 🧹 Data Cleaning
- Removed missing Customer IDs
- Removed negative quantities (returns)
- Removed zero-price transactions
- Removed duplicates
- Cleaned text fields
- Created features: Total Amount, Year, Month
---

## 📈 Exploratory Data Analysis
- Revenue trends over time
- Country-wise revenue distribution
- Top-selling products
- Customer purchase behavior
---

## 🧮 RFM Analysis
Customers segmented using:
- Recency
- Frequency
- Monetary value

Segments:
- High Value
- Loyal
- Potential
- At Risk
- Low Value
---

## 🧬 Clustering
Algorithms tested:
- K-Means
- Hierarchical
- DBSCAN
  
Final selection:
👉 K-Means (K=5)

---

## 🤖 Machine Learning
Models used:
- Logistic Regression
- Decision Tree
- Random Forest
- SVM
  
Best Model:
👉 Random Forest 
- High accuracy
- Balanced precision and recall
- Strong interpretability
---

## 📊 Dashboards
Power BI dashboards include:


| Executive Sales | Product Analysis |
|-----------------|------------------|
| ![1](images/1_Executive_Sales_Dashboard.png) | ![2](images/2_Product_and_Order_Analysis.png) |

| RFM Segmentation | Strategy Insights |
|------------------|------------------|
| ![3](images/3_Customer_Segmentation_RFM_Analysis.png) | ![4](images/4_Actions_and_Strategy.png) |
---

## 🚀 Business Impact
- Targeted marketing strategies
- Improved retention planning
- Customer value prediction
- Data-driven decision-making
---

## 🛠 Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-025E8C?style=for-the-badge&logo=amazon-dynamodb&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Power BI](https://img.shields.io/badge/PowerBI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
  
---
## 📌 Future Enhancements
- Customer Lifetime Value prediction
- Churn prediction
- Recommendation system
- Real-time dashboard refresh

---

## 👤 Author
Vishal Ramane

Data Analyst

Email ID : vishalramane.work@gmail.com

LinkedIn : https://www.linkedin.com/in/vishal-ramane