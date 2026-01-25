## Air Quality Prediction Using Machine Learning

This project focuses on building an end-to-end machine learning pipeline to predict **NO₂ (Nitrogen Dioxide) concentration** using real-world environmental sensor data from the **UCI Air Quality Dataset**.

The goal of the project is to demonstrate a complete data science workflow, starting from raw data cleaning to model training, evaluation, and deployment through a simple interactive application.


## Dataset

- **Source:** UCI Machine Learning Repository – Air Quality Dataset  
- **Description:** Hourly averaged responses from chemical sensors deployed in an Italian city  
- **Key Characteristics:**
  - Time-series data
  - Sensor noise and drift
  - Missing values coded as `-200`
  - Multiple pollutant measurements (CO, NO₂, NOx, etc.)


## Project Workflow

### 1. Data Cleaning
- Loaded raw CSV data with custom separators and decimal formats
- Removed empty and invalid columns
- Converted special missing value markers (`-200`) to `NaN`
- Parsed and validated datetime information
- Converted sensor readings to numeric format
- Created basic time-based features (hour, day of week, month)

### 2. Exploratory Data Analysis (EDA)
- Visualized NO₂ concentration trends over time
- Analyzed the distribution of the target variable
- Examined missing value patterns
- Identified features correlated with NO₂ levels

### 3. Modeling and Hyperparameter Tuning
- Used a **time-based train/test split** to avoid data leakage
- Built a preprocessing and modeling pipeline using:
  - Median imputation for missing values
  - Feature scaling
  - Random Forest Regressor
- Tuned hyperparameters using **GridSearchCV with TimeSeriesSplit**
- Evaluated performance using:
  - Mean Absolute Error (MAE)
  - Root Mean Squared Error (RMSE)
  - R² Score

### 4. Deployment
- Saved trained model and feature metadata
- Built a simple **Streamlit web application** to test predictions interactively

---

## Model Performance

The final tuned model achieved:
- **MAE:** ~25  
- **RMSE:** ~34  
- **R²:** ~0.59  

Given the noisy nature of real-world air quality sensor data, these results indicate that the model captures meaningful patterns while maintaining proper evaluation practices.


