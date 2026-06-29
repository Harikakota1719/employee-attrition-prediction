# Employee Attrition Prediction using Machine Learning

## 📌 Project Overview

Employee attrition is one of the biggest challenges faced by organizations. This project uses Machine Learning to predict whether an employee is likely to leave the company based on factors such as job role, salary, work-life balance, overtime, and years at the company.

The project follows a complete Machine Learning workflow, including data preprocessing, exploratory data analysis (EDA), model building, evaluation, feature importance analysis, and business recommendations.

---

## 🎯 Objectives

- Predict employee attrition using Machine Learning.
- Analyze factors contributing to employee turnover.
- Compare multiple classification models.
- Provide actionable HR insights through data analysis.

---

## 📂 Dataset

**Dataset:** IBM HR Analytics Employee Attrition Dataset

- Total Employees: **1470**
- Target Variable: **Attrition (Yes/No)**

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📊 Machine Learning Workflow

### 1. Data Loading
- Loaded dataset using Pandas
- Explored rows, columns, and data types

### 2. Data Preprocessing
- Checked missing values
- Removed unnecessary columns
- One-Hot Encoding
- Feature Scaling using StandardScaler
- Train-Test Split (80:20)

### 3. Exploratory Data Analysis (EDA)
- Attrition by Department
- Monthly Income vs Attrition
- Work-Life Balance Analysis
- Department-wise Attrition Trends

### 4. Machine Learning Models

- Logistic Regression
- Random Forest Classifier
- Gradient Boosting Classifier

### 5. Model Evaluation

Models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score

---

## 📈 Model Performance

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|--------|---------:|----------:|--------:|---------:|---------:|
| Logistic Regression | 75.51% | 35.63% | 65.96% | 46.27% | 80.35% |
| Random Forest | 83.67% | 44.44% | 8.51% | 14.29% | 75.47% |
| Gradient Boosting | 85.03% | 58.82% | 21.28% | 31.25% | 79.41% |

---

## 🏆 Best Model

**Logistic Regression** was selected as the best model because:

- Highest Recall (**65.96%**)
- Highest ROC-AUC (**80.35%**)
- More effective in identifying employees who are likely to leave.

Since employee attrition is an imbalanced classification problem, Recall and ROC-AUC are more informative than Accuracy alone.

---

## 📊 Visualizations

The project includes:

- Attrition by Department
- Monthly Income vs Attrition
- Confusion Matrix
- Feature Importance
- ROC Curve

---

## 💼 Business Insights

- Employees with lower monthly income are more likely to leave.
- Certain departments experience higher attrition rates.
- Work-life balance influences employee retention.
- Logistic Regression performs best for identifying employees at risk of leaving.
- Feature importance analysis identifies the most influential factors affecting attrition.

---

## 💡 HR Recommendations

- Improve employee retention in high-attrition departments.
- Review compensation for employees with lower salaries.
- Enhance work-life balance initiatives.
- Use predictive analytics to identify employees at risk and intervene early.

---

## 📁 Project Structure

```
EmployeeAttrition_Harika/
│
├── Employee_Attrition_Prediction.ipynb
├── WA_Fn-UseC_-HR-Employee-Attrition.csv
├── summary.docx
├── README.md
└── charts/
    ├── attrition_department.png
    ├── monthly_income.png
    ├── confusion_matrix.png
    ├── feature_importance.png
    └── roc_curve.png
```

---

## 🚀 Future Improvements

- Hyperparameter tuning
- Cross-validation
- XGBoost and LightGBM models
- Deployment using Streamlit or Flask
- Real-time employee attrition prediction

---

## 👩‍💻 Author

**Harika Kota**

- GitHub: https://github.com/Harikakota1719
- LinkedIn: *(Add your LinkedIn profile link here)*

---

⭐ If you found this project useful, consider giving it a star on GitHub!
