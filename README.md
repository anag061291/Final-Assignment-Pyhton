# Building Energy Consumption Prediction

## Project Overview

This project analyzes building electricity consumption data using Python and machine learning. Four datasets containing property characteristics, electricity meters, monthly consumption records, and building-use information were cleaned, explored, and merged.

The project evaluates the relationships between electricity consumption, cost, gross floor area, and property use type through exploratory analysis and supervised machine learning.

## Project Objectives

- Clean and prepare multiple building-energy datasets
- Analyze electricity consumption and cost patterns
- Identify missing values, inconsistencies, and outliers
- Examine relationships between consumption and building characteristics
- Develop regression models to predict electricity cost and consumption
- Develop a classification model to predict property use type
- Compare model performance using appropriate evaluation metrics

## Data Preparation

The analysis included:

- Filtering records to Electric Grid meters
- Removing records with missing date values
- Checking for duplicate and invalid records
- Converting dates to datetime format
- Converting cost and electricity usage variables to numeric formats
- Standardizing categorical variables
- Merging meter, property, and building-use datasets
- Detecting outliers using Z-scores

After filtering, the meter-entry dataset contained 18,109 electricity-consumption records, while the meter dataset contained 1,728 records.

## Exploratory Data Analysis

The exploratory analysis examined:

- Electricity consumption and cost distributions
- Consumption patterns across properties and use types
- Properties with the highest electricity consumption and cost
- Relationships between electricity usage, cost, and floor area
- Correlations between numerical variables
- Potential outliers in consumption and cost

## Models Developed

### Model 1: Electricity Cost Prediction

A simple linear regression model was developed to predict electricity cost from electricity consumption.

- **R²:** 0.9812
- **RMSE:** 7,333.59

The model explained approximately 98% of the variation in electricity cost.

### Model 2: Electricity Consumption Prediction

A simple linear regression model was used to predict electricity consumption from gross floor area.

- **R²:** 0.1425
- **RMSE:** 571,079.43

The results indicate that gross floor area alone is not sufficient to accurately predict electricity consumption.

### Model 3: Multiple Linear Regression

A multiple linear regression model predicted electricity cost using consumption and gross floor area.

- **R²:** 0.9822
- **RMSE:** 9,655.84

Electricity consumption was the main predictor of cost, while gross floor area provided limited additional predictive value.

### Model 4: Property Use Classification

A logistic regression model classified property use type using electricity consumption and gross floor area.

- **Accuracy:** 0.51

The results suggest that additional variables or more advanced classification methods would be required to improve performance.

## Key Findings

- Electricity consumption is a strong predictor of electricity cost.
- Gross floor area alone has limited ability to predict energy consumption.
- Adding gross floor area produced only a minimal improvement in explained variance for cost prediction.
- Electricity consumption and cost contain several potential outliers.
- Property use type cannot be accurately classified using only electricity consumption and floor area.
- Additional building characteristics would likely improve consumption and classification models.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Machine Learning Techniques

- Simple Linear Regression
- Multiple Linear Regression
- Logistic Regression
- Train-Test Split
- Feature Encoding
- Model Evaluation
- Outlier Detection

## Repository Contents

- `Final assignment V2.ipynb`: Complete Python analysis and model development
- `Predictive model Energy Consumption - Group 4.pdf`: Full project report
- `meter_entries.csv`: Monthly electricity-consumption records
- `meters.csv`: Meter information
- `properties.csv`: Building and property characteristics
- `uses.csv`: Property use types and floor-area information

## Authors

- Liceth Katherine Forero Tusarma
- Ana María Gonzalez Villa
- Raul Alfonso Marroquin Puig

Master of Data Analytics  
University of Niagara Falls
