# Employee Turnover Prediction using Machine Learning

## 📌 Project Overview

Employee turnover is a major challenge for organizations as it affects productivity and increases recruitment costs. This project uses Machine Learning to predict whether an employee is likely to leave the company based on factors such as satisfaction level, number of projects, monthly working hours, salary, and years spent at the company.

The project demonstrates the complete machine learning workflow, including data cleaning, exploratory data analysis (EDA), data preprocessing, model building, evaluation, and feature importance analysis.

---

## 🎯 Objective

Build a machine learning model to predict employee turnover and identify the key factors influencing employee attrition.

---

## 📂 Dataset

The dataset contains information about employees, including:

- Satisfaction Level
- Last Evaluation Score
- Number of Projects
- Average Monthly Hours
- Time Spent at Company
- Work Accident
- Promotion in Last 5 Years
- Department
- Salary
- Employee Turnover (Target Variable)

**Target Variable**

- **0** → Employee Stayed
- **1** → Employee Left

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📊 Project Workflow

### 1. Data Cleaning
- Checked for duplicate records
- Removed duplicate rows
- Verified missing values
- Renamed incorrect column names
- Verified data types

### 2. Exploratory Data Analysis (EDA)
- Employee turnover distribution
- Salary vs Turnover
- Department vs Turnover
- Satisfaction Level Analysis
- Average Monthly Hours Analysis
- Correlation Heatmap

### 3. Data Preprocessing
- Feature and target separation
- Ordinal encoding for Salary
- One-Hot Encoding for Department
- Train-Test Split

### 4. Model Building

The following machine learning models were trained and compared:

- Decision Tree Classifier
- Random Forest Classifier

### 5. Model Evaluation

Models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

### 6. Feature Importance

Random Forest Feature Importance was used to identify the most influential factors contributing to employee turnover.

---

## 📈 Key Findings

- Employee satisfaction is the strongest predictor of employee turnover.
- Employees handling more projects are more likely to leave.
- Employees who have spent more years at the company also show higher turnover risk.
- Salary has relatively less impact compared to employee satisfaction and workload.

---

## 📁 Project Structure

```
Employee-Turnover-Prediction/
│
├── Employee_Turnover_Prediction.ipynb
├── employee_data.csv
├── employee_turnover_model.pkl
├── README.md
```

---

## ▶️ How to Run the Project

1. Clone the repository

```bash
git clone https://github.com/AdityaSharma1325/Employee-Turnover-Prediction.git
```

2. Navigate to the project folder

```bash
cd Employee-Turnover-Prediction
```

3. Open the Jupyter Notebook

```bash
jupyter notebook
```

4. Run all notebook cells.

---

## 📌 Future Improvements

- Hyperparameter Tuning
- Cross Validation
- Streamlit Web Application
- Model Deployment
- SHAP Explainability

---

## 👨‍💻 Author

**Aditya Sharma**

If you found this project useful, feel free to ⭐ the repository.
