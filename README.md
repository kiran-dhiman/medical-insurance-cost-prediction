# Medical Insurance Cost Prediction

### Machine Learning | Python | Data Analysis | Regression

## Project Overview

This project focuses on predicting individual medical insurance costs using machine learning regression techniques.

The objective is to analyze demographic and lifestyle-related factors that influence medical insurance charges and develop predictive models to estimate insurance costs.

The project includes data exploration, preprocessing, visualization, model development, performance evaluation, and comparison of multiple regression algorithms.

## Objectives

- Analyze factors influencing medical insurance costs.
- Perform exploratory data analysis (EDA).
- Clean and preprocess the dataset.
- Apply machine learning regression algorithms.
- Evaluate and compare model performance.
- Identify the best-performing model for insurance cost prediction.

## Dataset Information

The project uses a medical insurance dataset containing **1,338 records and 7 columns**.

| Feature | Description |
|---|---|
| Age | Age of the individual |
| Sex | Gender |
| BMI | Body Mass Index |
| Children | Number of dependent children |
| Smoker | Smoking status |
| Region | Residential region |
| Charges | Medical insurance cost (target variable) |

## Technologies & Libraries

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. Data Collection and Loading
2. Data Understanding and Exploration
3. Data Cleaning and Preprocessing
4. Exploratory Data Analysis (EDA)
5. Categorical Feature Encoding
6. Feature and Target Separation
7. Train-Test Split (80:20)
8. Machine Learning Model Development
9. Model Evaluation and Comparison
10. Insurance Cost Prediction

## Machine Learning Models

Three regression algorithms were implemented and evaluated:

**1. Linear Regression**
- Used as a baseline regression model.
- Analyzed the relationship between input features and insurance charges.

**2. Decision Tree Regressor**
- Applied to capture nonlinear relationships in the dataset.
- Evaluated its prediction performance on unseen test data.

**3. Random Forest Regressor**
- Used an ensemble learning approach.
- Combined multiple decision trees to improve prediction performance.

## Model Performance & Comparison

The models were evaluated using the R² Score on test data.

| Model | Test R² Score |
|---|---:|
| Linear Regression | 0.7447 |
| Decision Tree Regressor | 0.6857 |
| Random Forest Regressor | 0.8370 |

**Best Performing Model: Random Forest Regressor**

Random Forest achieved the highest test R² score of approximately 83.70% among the three implemented models.

## Key Findings

- Medical insurance charges vary across individual demographic and lifestyle characteristics.
- Exploratory analysis helped identify patterns in the dataset.
- The three regression models showed different prediction performances.
- Random Forest performed better than Linear Regression and Decision Tree on the test dataset.

## Project Structure

```text
medical-insurance-cost-prediction/
│
├── Medical_Insurance_Cost_Prediction_Project_.ipynb
├── insurance.csv
└── README.md
```

## How to Run the Project

**Option 1: Google Colab**

1. Open the project notebook.
2. Click the Open in Colab badge.
3. Upload the `insurance.csv` dataset when required.
4. Run all notebook cells.
5. Explore the analysis, model comparison and predictions.

**Option 2: Local Environment**

1. Clone the repository:

```bash
git clone https://github.com/kiran-dhiman/medical-insurance-cost-prediction.git
```

2. Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

3. Open the Jupyter Notebook and ensure the dataset path is configured correctly.

## Future Improvements

- Hyperparameter tuning for improved model performance.
- Cross-validation for more reliable evaluation.
- Feature importance analysis.
- Development of an interactive prediction interface.
- Deployment as a web application.

## Conclusion

This project provided practical experience in data analysis, data preprocessing, exploratory visualization, and machine learning model development.

By implementing and comparing three regression algorithms, the project demonstrated how machine learning techniques can be applied to estimate medical insurance costs and evaluate predictive performance.

## Author

**Kiran Dhiman**

MSc IT | Data Analytics



---

*This project was developed for academic and learning purposes.*
