# HR Employee Attrition Prediction

A machine learning project that predicts whether an employee is likely to leave the company (**Attrition: Yes/No**) using the IBM HR Analytics Employee Attrition dataset. Multiple classification models are trained and compared to find the best performer.

## 📋 Overview

Employee attrition (turnover) is costly for organizations. This project analyzes HR data — covering demographics, job role, satisfaction levels, income, and work history — to predict which employees are at risk of leaving, helping HR teams take proactive retention action.

## 📊 Dataset

- **Source:** IBM HR Analytics Employee Attrition & Performance dataset (`WA_Fn-UseC_-HR-Employee-Attrition.csv`)
- **Samples:** 1,470 employee records
- **Target:** `Attrition` — `Yes` (employee left) or `No` (employee stayed)
- **Dropped columns:** `EmployeeCount`, `StandardHours`, `Over18`, `EmployeeNumber` (constant or non-predictive)
- **Remaining features:** Age, BusinessTravel, DailyRate, Department, DistanceFromHome, Education, EducationField, EnvironmentSatisfaction, Gender, HourlyRate, JobInvolvement, JobLevel, JobRole, JobSatisfaction, MaritalStatus, MonthlyIncome, MonthlyRate, NumCompaniesWorked, OverTime, PercentSalaryHike, PerformanceRating, RelationshipSatisfaction, StockOptionLevel, TotalWorkingYears, TrainingTimesLastYear, WorkLifeBalance, YearsAtCompany, YearsInCurrentRole, YearsSinceLastPromotion, YearsWithCurrManager

## 🛠️ Tech Stack

- Python 3.x
- pandas / NumPy — data handling
- scikit-learn — preprocessing, models, evaluation metrics
- Matplotlib / Seaborn — visualization (outlier checks, model comparison charts)

## 🤖 Models Compared

| Model                | Library                              |
|-----------------------|---------------------------------------|
| Logistic Regression   | `sklearn.linear_model`               |
| Decision Tree          | `sklearn.tree`                        |
| Random Forest          | `sklearn.ensemble`                    |
| SVM                     | `sklearn.svm`                         |
| KNN                     | `sklearn.neighbors`                   |

Each model is evaluated using **Accuracy, Precision, Recall, and F1-Score**, and results are compared in a summary table and bar chart.

## ⚙️ Installation

```bash
git clone https://github.com/<your-username>/hr-attrition-prediction.git
cd hr-attrition-prediction
pip install -r requirements.txt
```

**requirements.txt**
```
pandas
numpy
scikit-learn
matplotlib
seaborn
```

## 🚀 Usage

1. Place the dataset (`WA_Fn-UseC_-HR-Employee-Attrition.csv`) in the project directory (update the file path in the notebook/script to match your local path).
2. Run the notebook/script cells in order:
   - Load and clean the data (drop irrelevant columns, encode categoricals)
   - Split into train/test sets
   - Train and compare all five models
   - Scale features with `StandardScaler`
   - View outlier boxplots, model comparison chart, and Random Forest feature importances

## 📁 Project Structure

```
hr-attrition-prediction/
├── WA_Fn-UseC_-HR-Employee-Attrition.csv   # Dataset
├── Employee_Attrition.ipynb                 # Main notebook (EDA, models, comparison)
├── requirements.txt
└── README.md
```

## 📈 Results

| Model                | Accuracy | Precision | Recall | F1-Score |
|-----------------------|----------|-----------|--------|----------|
| Logistic Regression    | TBD      | TBD       | TBD    | TBD      |
| Random Forest           | TBD      | TBD       | TBD    | TBD      |
| Decision Tree            | TBD      | TBD       | TBD    | TBD      |
| SVM                        | TBD      | TBD       | TBD    | TBD      |
| KNN                         | TBD      | TBD       | TBD    | TBD      |

*(Fill in after running `results_df.sort_values(by="Accuracy", ascending=False)`.)*

## 🔍 Feature Importance

The notebook also extracts feature importances from the Random Forest model to highlight which factors (e.g. OverTime, MonthlyIncome, Age) most strongly influence attrition.

## ⚠️ Disclaimer

This project is for **educational/academic purposes only**. Predictions are based on historical patterns in the dataset and should not be the sole basis for real HR decisions.

## 👤 Author

**Dnyaneshwari Jogdand**
MCA Student, Zeal Institute of Business Administration, Computer Application and Research, Pune

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
