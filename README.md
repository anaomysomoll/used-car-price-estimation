# Used Car Price Estimation

A supervised machine learning project that estimates used car selling prices using Multiple Linear Regression and historical vehicle data.

## Project Overview

This project investigates how vehicle characteristics influence used car prices through exploratory data analysis, data preprocessing, feature engineering, regression modeling, and performance evaluation.

## Dataset

- Source: [CarDekho Dataset on Kaggle](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho)
- Original records: 8,128
- Cleaned records: 6,717
- Original attributes: 13
- Selected input features: 11
- Target variable: Selling price

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Methodology

1. Data collection and exploration
2. Data cleaning and preprocessing
3. Exploratory data analysis
4. Feature engineering and selection
5. Standardization and one-hot encoding
6. Model training using Multiple Linear Regression
7. Model evaluation using an 80:20 train-test split
8. Permutation feature importance analysis

## Model Performance

| Metric | Result |
|---|---:|
| Training R-squared | 0.9024 |
| Testing R-squared | 0.8504 |
| Explained variation on test data | 85.04% |

The model explained approximately 85.04% of the variation in used car selling prices on the test dataset.

## Key Findings

The five most influential features identified through permutation importance were:

1. Car brand
2. Car model
3. Manufacturing year
4. Maximum engine power
5. Engine capacity

## Limitations

- The dataset represents the Indian used car market.
- Linear Regression may produce unrealistic negative prices.
- Accident history and vehicle condition are not included.
- Higher-priced vehicles may have larger prediction errors.

## Future Improvements

- Compare additional regression algorithms.
- Implement cross-validation and hyperparameter tuning.
- Improve feature engineering.
- Develop an interactive price prediction application.

## Getting Started

Download the Car details v3.csv file from the linked Kaggle dataset and place it inside the data directory.

Open Used_Car_Price_Estimation.ipynb in Jupyter Notebook or Google Colab and execute the cells in order.

## Project Presentation

[View Presentation Slides](presentation.pdf)

## Author

Anaomy Somoll
Kanharatana Huot

Computer Science | Management Information Systems

Angelo State University
