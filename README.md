# Insurance Cost Analysis & Prediction

## Project Overview
This project performs Exploratory Data Analysis (EDA) and builds regression models to predict annual insurance charges based on demographic and health data.

## Key Objectives
* **Data Cleaning:** Handled missing values and formatted categorical data.
* **EDA:** Identified key drivers of insurance costs (e.g., BMI and Smoker status).
* **Modeling:** Developed Linear and Ridge Regression models.
* **Feature Engineering:** Utilized `PolynomialFeatures` to capture non-linear relationships.

## Results
* **Baseline Pipeline (Polynomial + Linear):** $R^2 = 0.845$
* **Ridge Regression (Degree 2):** $R^2 = 0.783$

## Tech Stack
* Python (Pandas, NumPy)
* Scikit-Learn (Pipeline, PolynomialFeatures, Ridge)
* Matplotlib/Seaborn (Visualization)
