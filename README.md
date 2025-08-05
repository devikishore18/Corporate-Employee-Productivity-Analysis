# Corporate-Employee-Productivity-Analysis
This project focuses on analyzing and predicting employee productivity levels using real-world corporate work data and helps organizations maximize employee performance while ensuring work-life balance and operational efficiency by building a classifier that categorizes productivity levels based on various work-related and demographic features.

# Employee Productivity Classification using Work HR Dataset

## 📌 Project Overview

This project aims to help organizations maximize employee performance while ensuring work-life balance and operational efficiency. By leveraging machine learning techniques, we built a classification model that predicts employee productivity levels—categorized as *Low*, *Medium*, or *High*—based on various demographic and work-related factors. This enables data-driven decision-making in human resource management and organizational planning.

## 🎯 Problem Statement

Organizations often face challenges in balancing productivity, employee satisfaction, and operational output. Traditional methods of performance review are time-consuming, subjective, and lack real-time adaptability. The goal of this project is to automate productivity classification using historical employee data, thereby helping HR departments and management to:

- Identify high-performing individuals
- Detect low productivity early
- Strategize remote work policies
- Enhance work-life balance and job satisfaction

## 📊 Dataset Description

The dataset contains employee information across multiple dimensions:

| Feature                      | Description                                   |
|-----------------------------|-----------------------------------------------|
| Employee_ID                 | Unique identifier for each employee           |
| Age                         | Age of the employee                           |
| Department                  | Department to which the employee belongs      |
| Job_Level                   | Employee's job seniority level                |
| Years_at_Company            | Tenure with the organization                  |
| Monthly_Hours_Worked        | Total hours worked in a month                 |
| Remote_Work                 | Type of remote work (Yes/No/Hybrid)           |
| Meetings_per_Week           | Number of weekly meetings attended            |
| Tasks_Completed_Per_Day     | Average number of tasks completed per day     |
| Overtime_Hours_Per_Week     | Hours of overtime per week                    |
| Work_Life_Balance           | Subjective measure (Poor/Average/Good/Excellent) |
| Job_Satisfaction            | Satisfaction score (1–10)                     |
| Productivity_Score          | Raw numeric score used for binning            |
| Annual_Salary               | Yearly salary in currency                     |
| Absences_Per_Year           | Number of leave days taken in a year          |

The **target variable** is `Productivity_Level` (Low, Medium, High), obtained by binning the raw `Productivity_Score`.

## 🔧 Tech Stack

- **Language**: Python
- **Libraries**: Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Imbalanced-learn
- **Modeling**: Logistic Regression, Decision Trees, Random Forest, AdaBoost, Gradient Boosting
- **Evaluation Metrics**: Accuracy, Precision, Recall, F1 Score, Confusion Matrix
- **Hyperparameter Tuning**: GridSearchCV
- **Model Saving**: `joblib`

## 🚀 Project Pipeline

1. **Exploratory Data Analysis (EDA)**  
2. **Univariate and Bivariate Analysis**  
3. **Handling Class Imbalance using SMOTE**  
4. **Feature Engineering and Encoding**  
5. **Feature Selection with F-score**  
6. **Model Building & Evaluation**  
7. **Hyperparameter Tuning**  
8. **Model Saving & Prediction on Unseen Data**  

## ✅ Key Inferences

- **Work-life balance** and **job satisfaction** show significant impact on productivity.
- Remote work types have varying correlations with productivity.
- High absenteeism and low task completion rates are indicators of lower productivity.
- The best classification performance was achieved using **tuned Gradient Boosting Classifier**.

## 📦 End Uses

- **HR Analytics Dashboards**: Integrate predictions for monitoring employee performance.
- **Employee Retention**: Early intervention for low-productivity employees.
- **Workload Optimization**: Adjust meetings and overtime based on productivity classes.
- **Policy Making**: Create hybrid work strategies and wellness initiatives.

## 📝 Conclusion

This project demonstrates how machine learning can be effectively used to classify employee productivity based on operational data, contributing to smarter HR strategies and better workplace outcomes.

---

## **📞 Contact**
For questions, feedback, or collaboration, feel free to reach out:
Email: devikishore18@gmail.com
LinkedIn: https://www.linkedin.com/in/devikishore18/

----
