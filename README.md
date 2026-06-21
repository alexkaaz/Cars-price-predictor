**Car Price Prediction**

Predicting the market price of used cars based on classified ads data.

**About the Project**

This project is a complete machine learning pipeline for estimating the value of used cars in Kazakhstan.
The main goal is to build a model that predicts the market price of a car based on its characteristics (brand, year, mileage, specifications, etc.) with minimal error.
Key value of this project lies not only in the model's accuracy but also in the transparency of each stage — from raw data to a ready-to-use predictor function.

**Model Accuracy:**

The model achieves MAPE ≈ 28% on the test set, meaning an average prediction error of about 1.4 million tenge (a ~60% improvement over the baseline linear model).

**Tech Stack**
- Language:	Python
- Data Analysis:	Pandas, NumPy, Matplotlib
- ML Models:	Scikit-learn (Linear Regression), CatBoost
- Optimization:	Optuna
- Interpretability:	SHAP

**Solution Architecture**

The project follows a classic Data Science pipeline broken down into six key stages:

**1. Data Loading & Exploratory Data Analysis (EDA)**

- Exploring data structure, feature types, and missing values
- Visualizing price trends and brand depreciation curves

**2. Feature Engineering**

- Dropping non-informative columns (description, VIN, url, etc.)
- Creating derived features: age (car age), mileage/age (usage intensity), fuel_type
- Smart missing value imputation using average mileage/age ratio

**3. Modeling**

- Baseline: Linear Regression (for performance comparison)
- Main Model: CatBoost Regressor — chosen due to the large number of categorical features and ability to handle non-linear relationships

**4. Hyperparameter Tuning**

- Using Optuna for automatic search of optimal parameters
- Tuning iterations, depth, and learning_rate
- Optimized for MSE (Mean Squared Error)

**5. Interpretability**

- SHAP analysis (beeswarm plot) to understand feature importance
- Revealing what truly drives car prices (e.g., age and mileage)

**6. Predictor Function**

- A predictor() function that loads the saved model
- Can predict prices for new cars from a CSV file
