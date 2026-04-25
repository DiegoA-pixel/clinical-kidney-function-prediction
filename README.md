# Kidney Function Regression - Creatinine Prediction

## Project Overview

This project focuses on predicting **creatinine levels**, an important biomarker of kidney function, using clinical and physiological data.

The workflow follows a real-world data science pipeline:
- Data extraction and inspection using SQL
- Data cleaning and preprocessing with Pandas
- Exploratory Data Analysis (EDA) and visualization
- Feature engineering
- Machine Learning model training and evaluation
- Model comparison and interpretation

The goal is to evaluate how well different models can predict creatinine levels and to understand the relationships between key clinical variables.

---

## Dataset

The dataset used in this project is publicly available on Kaggle:

https://www.kaggle.com/datasets/miadul/kidney-function-health-dataset

It contains 5,000 records with features such as:
- Creatinine
- Blood Urea Nitrogen (BUN)
- Glomerular Filtration Rate (GFR)
- Urine Output
- Age
- Diabetes
- Hypertension
- Protein in Urine
- Water Intake
- Medication type

---

## Technologies Used

- Python
- SQLite (SQL queries)
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

## Project Structure

```
├── kidney_function_regression_creatinine_prediction.ipynb
├── requirements.txt
├── README.md
└── kidney_dataset.csv (download from Kaggle)
```

---

## Workflow

### 1. Data Loading (SQL)
- Dataset loaded into a SQLite database
- Initial inspection using SQL queries:
  - Schema analysis
  - Row count
  - Missing values
  - Basic statistics

### 2. Data Cleaning (Pandas)
- Checked for duplicates
- Verified data types
- Handled categorical variables (Medication)

### 3. Exploratory Data Analysis (EDA)
- Distribution of creatinine levels (right-skewed)
- Relationship between GFR and creatinine (inverse correlation)
- Correlation matrix to identify relationships between variables

### 4. Feature Engineering
- One-hot encoding applied to the `Medication` column

### 5. Model Training
Two regression models were implemented:
- Linear Regression (baseline model)
- Random Forest Regressor (non-linear model)

### 6. Model Evaluation
Metrics used:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R-squared (R²)

---

## Results

### Linear Regression
- MAE: 0.14  
- MSE: 0.078  
- R²: 0.98  

### Random Forest
- Similar performance to Linear Regression

### Key Insight
The Linear Regression model performed almost as well as the Random Forest model, indicating that the relationships in the dataset are largely linear.

---

## Visualizations

- Distribution of creatinine levels
- GFR vs Creatinine scatter plot
- Correlation matrix
- Actual vs Predicted plots for both models

---

## Conclusion

This project demonstrates that:
- Clinical variables can effectively predict kidney function indicators
- Strong linear relationships exist in the dataset (especially GFR vs creatinine)
- Simpler models like Linear Regression can perform as well as more complex models

It also showcases essential data science skills:
- SQL + Python integration
- Data cleaning and preprocessing
- Exploratory data analysis
- Machine learning modeling
- Model evaluation and comparison

---

## How to Run

1. Clone the repository
2. Install dependencies:
```
pip install -r requirements.txt
```
3. Download the dataset from Kaggle
4. Place the dataset in the project folder
5. Run the Jupyter Notebook:
```
jupyter notebook
```

---

## Author

Diego Arevalo
