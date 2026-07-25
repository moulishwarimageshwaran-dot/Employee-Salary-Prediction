💼 Employee Salary Prediction SystemAn end-to-end machine learning pipeline built to predict employee salaries based on organizational structure, positions, and engineered productivity metrics. This repository covers everything from structural data validation to final model serialization for production deployment.# Employee-Salary-Prediction
### 💼 Employee Salary Prediction System

An end-to-end machine learning pipeline built to predict employee salaries based on organizational structure, positions, and engineered productivity metrics. This repository covers everything from structural data validation to final model serialization for production deployment. 

### 📌 Project Overview & Pipeline

This project implements a complete machine learning lifecycle to solve a regression task: estimating a professional's salary based on categorical roles and computational features. 

The core architecture follows five main phases: 

1. **Exploratory Data Analysis (EDA)**: Structural data sanity assessments.
2. **Categorical Encoding**: Quantifying text-based organizational identifiers.
3. **Feature Engineering**: Creating temporal productivity coefficients.
4. **Model Training & Benchmarking**: Comparative analysis of linear vs. ensemble estimators.
5. **Model Serialization**: Saving artifacts into robust production packages.

### 🛠️ Detailed Implementation Lifecycle

### 1. Exploratory Data Analysis (EDA)

Initial structural analysis focuses on mapping out the data schema and validating foundational statistics: 

* **Structural Checks**: Utilizing df.head(), df.info(), and df.describe() to map target distributions and discover missing values.
* **Feature Schema**: Reviewing baseline feature boundaries, data types, and checking for initial target variable correlations.

### 2. Categorical Encoding

To prepare the dataset for algorithmic consumption, text variables must be mapped to deterministic numerical layouts: 

* **LabelEncoder Routine**: Applied to non-ordinal variables including **Department** and **Designation**.
* Ensures categorical states are transformed cleanly into numeric labels without breaking downstream model mathematical limits.

### 3. Feature Engineering

Enriching the dataset with derived features to help model variants capture performance signals over time: 

* **Projects_per_Year Metric**: Calculated by evaluating historical project delivery velocities relative to career timelines.
* **Career Metrics Mapping**: Assembles highly descriptive interaction features combining structural seniority with real-time operational output.

### 4. Model Training & Evaluation

Multiple regression algorithms were evaluated using standardized evaluation frameworks (such as Mean Absolute Error and Root Mean Squared Error): 

* **Linear Regression**: Establishes a highly explainable parametric baseline.
* **Random Forest Regressor**: Captures non-linear feature split limits.
* **Gradient Boosting**: Optimized boosting sequence used to refine edge-case residuals.

### 5. Model Deployment Pipeline

Moving components safely from research notebooks to local storage for microservice exposure: 

* **Model Serialization**: Leverages joblib to compress and export the best-performing trained estimator.
* **Column Mapping Pipeline**: Serializes internal encoding dictionaries and feature sequences alongside the binary file to ensure input data schemas stay uniform during live API requests.

### 📂 Repository Structure

text

├── data/                  # Raw and engineered datasets
├── notebooks/             # Jupyter notebooks containing EDA and modeling steps
├── models/                # Serialized production binaries (.joblib)
├── src/
│   ├── preprocess.py      # Label Encoding and feature engineering pipelines
│   ├── train.py           # Automated model training and evaluation script
│   └── inference.py       # Production loading logic using joblib
├── requirements.txt       # Project python dependencies
└── README.md              # Project documentation

Use code with caution.

### 🚀 Getting Started

### 1. Prerequisites

Ensure you have Python 3.8+ installed. Install the necessary libraries: 

bash

pip install -r requirements.txt

Use code with caution.

### 2. Running Training & Evaluation

To run the automated preprocessing and evaluate your regression models: 

bash

python src/train.py

Use code with caution.
├── data/                  # Raw and engineered datasets
├── notebooks/             # Jupyter notebooks containing EDA and modeling steps
├── models/                # Serialized production binaries (.joblib)
├── src/
│   ├── preprocess.py      # Label Encoding and feature engineering pipelines
│   ├── train.py           # Automated model training and evaluation script
│   └── inference.py       # Production loading logic using joblib
├── requirements.txt       # Project python dependencies
└── README.md              # Project documentation
