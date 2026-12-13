# Advertising Sales Prediction

## Project Overview

This project aims to predict sales based on advertising budgets allocated to TV, radio and newspaper channels using machine learning techniques.

The objective is to explore the relationship between advertising expenditure and sales and demonstrate how predictive analytics can support marketing budget planning.

## Dataset

The dataset contains 200 observations and four numerical variables.

| Feature | Description |
|---|---|
| TV | Television advertising budget |
| Radio | Radio advertising budget |
| Newspaper | Newspaper advertising budget |
| Sales | Target variable representing sales |

## Methodology

- Exploratory Data Analysis (EDA)
- Data Quality Assessment
- Correlation Analysis
- Feature Distribution Analysis
- Regression Model Comparison
- Model Selection and Evaluation
- Sales Prediction
- Model Serialization

## Machine Learning Models

Nine regression algorithms were compared:

- Linear Regression
- Ridge Regression
- Lasso Regression
- ElasticNet
- K-Nearest Neighbors
- Decision Tree
- Extra Tree
- XGBoost
- Gradient Boosting

## Model Performance

Gradient Boosting achieved the best observed performance among the evaluated models.

| Model | R² | RMSE | MAE |
|---|---:|---:|---:|
| Gradient Boosting | 0.9594 | 1.1204 | 0.8301 |
| XGBoost | 0.9530 | 1.2048 | 0.8899 |
| Extra Tree | 0.9059 | 1.7052 | 1.3075 |
| Linear Regression | 0.9059 | 1.7052 | 1.2748 |

## Key Findings

- TV advertising has the strongest positive correlation with sales.
- Radio advertising has a weaker positive relationship with sales.
- Newspaper advertising has a relatively weak correlation with sales.
- Gradient Boosting achieved the lowest prediction errors among the evaluated models.

## Potential Business Applications

- Marketing budget planning
- Advertising campaign analysis
- Sales prediction
- Marketing scenario simulation
- Data-driven decision support

## Streamlit Integration

This project is the third module of the ongoing Applied AI & Data Science Studio portfolio.

An interactive advertising budget simulator is planned as part of the centralized Streamlit application.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Joblib

## Limitations

The dataset contains only 200 observations. The holdout dataset was used for model comparison and selection.

Further independent validation is required before applying the model to real-world business decisions. Correlation does not imply causation.

## References

- [Original Reference Project](https://amanxai.com/2021/05/19/sales-prediction-with-machine-learning/)
- [Advertising Dataset](https://raw.githubusercontent.com/amankharwal/Website-data/master/advertising.csv)

## Author

Murat Çetin
