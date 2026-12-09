# 🏗️ Building Permit Analysis

## 📌 Project Overview
An end-to-end data science project focused on analyzing and predicting building permit processing times in San Francisco.

## 🎯 Objectives
- Analyze processing times across permit types.
- Identify factors associated with longer processing times.
- Explore historical trends.
- Predict permit processing times using Linear Regression.

## 📊 Dataset
- Source: Kaggle – San Francisco Building Permits
- Records: 198,900
- Features: 43
- Period: 2012–2018

[View Dataset](https://www.kaggle.com/datasets/aparnashastry/building-permit-applications-data)

## 🛠️ Tools & Technologies
- Python
- Pandas & NumPy
- SQLite
- Regular Expressions (Regex)
- Matplotlib & Seaborn
- Scikit-learn
- Google Colab

## 🔍 Project Workflow
1. Data acquisition
2. Data quality audit and cleaning
3. Feature engineering
4. Text processing
5. Exploratory data analysis
6. Data aggregation
7. Time series analysis
8. Predictive modeling
9. Findings and recommendations

## 📈 Model Performance

| Metric | Baseline | Linear Regression |
|---|---:|---:|
| MAE (days) | 38.60 | 25.34 |
| RMSE (days) | 87.06 | 65.03 |

The model reduced mean absolute error by approximately 34.35% compared to the baseline.

## 💡 Key Findings
- New construction permits had the longest average processing time.
- Over-the-counter alterations had the shortest average processing time.
- Linear Regression improved prediction accuracy compared to the baseline.

## 🚀 How to Run
Open the notebook in Google Colab and run all cells. The dataset is downloaded through the notebook.

## 👩‍💻 Author
Lina Alasmari

Master's Student in Data Science  
King Khalid University
