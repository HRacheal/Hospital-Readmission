# Predicting 30-Day Readmission in Cardiac Patients Using Machine Learning

## Overview
This project develops a machine learning model to predict the risk of 30-day hospital readmission among cardiac patients. The objective is to support clinical decision-making by identifying high-risk patients early, enabling timely intervention and optimized care planning.

## Problem Statement
Hospital readmissions are costly and often preventable. Traditional clinical scoring methods struggle to capture the complex, non-linear relationships between patient demographics, comorbidities, and laboratory results, especially in cardiac care.

## Objective
To build an interpretable machine learning model that predicts 30-day readmission risk with a target performance of **AUC ≥ 0.70**, while ensuring transparency and trust for clinical use.

## Dataset
- **Source:** HDHI Admission data.csv
- **Records:** 15,757 hospital admissions
- **Key Features:**
  - **Demographics:** Age (mean ≈ 61), gender, residence (urban/rural)
  - **Clinical Measures:** Hemoglobin, Glucose, Urea, Creatinine, Ejection Fraction
  - **Comorbidities:** Diabetes (32%), Hypertension (49%), Coronary Artery Disease (67%)
  - **Hospital Stay:** Length of stay (avg ≈ 6 days), ICU stay (avg ≈ 4 days)

## Methodology
### 1. Data Understanding & Exploration
- Assessed data quality, distributions, and feature relationships
- Identified clinically relevant predictors

### 2. Data Preprocessing
- Categorical features encoded using **OneHotEncoder**
- Numerical features standardized using **StandardScaler**
- Implemented preprocessing and modeling using **Scikit-learn Pipelines**

### 3. Model Development
- Ensemble-based machine learning models applied to capture non-linear interactions
- Model selection guided by ROC-AUC performance

### 4. Model Interpretability
- **SHAP (SHapley Additive exPlanations)** used to interpret feature contributions
- Ensured transparency to support clinical trust and adoption

## Results
- The model achieved competitive ROC-AUC performance, meeting the project’s target threshold.
- Key predictors included:
  - Ejection Fraction
  - Length of ICU stay
  - Renal function markers (Creatinine, Urea)
  - Presence of chronic conditions

## Clinical Value
- Enables early identification of high-risk patients
- Supports proactive discharge planning
- Reduces preventable readmissions and healthcare costs
- Demonstrates responsible AI through interpretability

## Future Improvements
- Integration of real-time vital signs (Blood Pressure, Heart Rate)
- Expanded laboratory trends over time
- Medication adherence and discharge compliance data
- Temporal modeling for improved prediction accuracy

## Technologies Used
- **Python (Jupyter Notebook)**
- **Pandas, NumPy**
- **Scikit-learn** (Pipelines, ColumnTransformer)
- **SHAP** for model explainability

## Key Learnings
- Importance of interpretability in healthcare ML
- Benefits of pipeline-based preprocessing
- Trade-offs between model complexity and clinical usability
- Handling large-scale EHR data effectively

## Author
**Hoziyana Rachel**
