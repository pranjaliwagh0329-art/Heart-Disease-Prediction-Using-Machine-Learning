# Heart-Disease-Prediction-Using-Machine-Learning
📌 Project Overview

This project focuses on predicting the presence of heart disease using Machine Learning techniques. The notebook performs a complete end-to-end data science workflow including:

Data Loading & Merging
Data Cleaning
Exploratory Data Analysis (EDA)
Data Preprocessing
Model Building
Model Evaluation
Feature Importance Analysis
Best Model Selection

The goal of this project is to build an accurate classification model that can help identify whether a patient is likely to have heart disease based on clinical features.

🧠 Problem Statement

Cardiovascular diseases (CVDs) are among the leading causes of death worldwide. Early prediction of heart disease can help doctors and healthcare professionals make timely medical decisions.

This project uses patient medical data and applies Machine Learning classification algorithms to predict the likelihood of heart disease.
Dataset Information

The dataset consists of two CSV files:

File Name	Description
values.csv	Contains patient clinical features (input variables)
labels.csv	Contains target labels (heart_disease_present)

The datasets are merged using the patient_id column.

📊 Features Used

The project uses several medical and clinical attributes including:

Age
Sex
Chest Pain Type
Resting Blood Pressure
Serum Cholesterol
Fasting Blood Sugar
Resting ECG Results
Maximum Heart Rate Achieved
Exercise-Induced Angina
ST Depression (oldpeak)
Slope of Peak Exercise ST Segment
Number of Major Vessels
Thalassemia Type

Target Variable:

heart_disease_present
0 → No Heart Disease
1 → Heart Disease Present

Technologies & Libraries Used
Programming Language
Python
Libraries
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Warnings

Project Workflow
1️⃣ Import Libraries

The required Python libraries for data manipulation, visualization, and machine learning are imported.

2️⃣ Load & Merge Dataset
Reads values.csv and labels.csv
Merges them using patient_id
Displays dataset shape and preview
3️⃣ Dataset Inspection

Performed:

Dataset shape analysis
Data types inspection
Missing value analysis
Statistical summary
Duplicate value checking
4️⃣ Data Cleaning

Data cleaning includes:

Handling missing values
Removing duplicates
Validating data consistency
5️⃣ Exploratory Data Analysis (EDA)

EDA is performed to understand:

Target class distribution
Numerical feature distributions
Correlation between variables
Relationship between features and target variable
Visualizations Used
Count Plots
Histograms
Heatmaps
Boxplots
ROC Curves
Confusion Matrices
🔄 Data Preprocessing

The preprocessing pipeline includes:

Label Encoding

Categorical variables are converted into numerical format using LabelEncoder.

Train-Test Split

The dataset is split into:

Training Set
Testing Set
Feature Scaling

Numerical features are standardized using StandardScaler.

🤖 Machine Learning Models Used

The project trains and evaluates four classification algorithms:

Model	Description
Logistic Regression	Linear classification model
Decision Tree Classifier	Tree-based classification model
Random Forest Classifier	Ensemble learning method
Gradient Boosting Classifier	Boosting-based ensemble model
📏 Evaluation Metrics

Models are evaluated using:

Accuracy Score
Classification Report
Confusion Matrix
ROC-AUC Score
ROC Curve
🏆 Best Model Selection

The notebook automatically compares model performance and selects the best-performing model based on:

Accuracy
ROC-AUC Score
📌 Feature Importance Analysis

Feature importance analysis is performed using the Random Forest model to identify the most influential medical features affecting heart disease prediction.

📷 Sample Output

The project generates:

Confusion Matrix Visualization
ROC Curve Visualization
Feature Importance Graphs
Model Comparison Table

Future Improvements

Possible future enhancements:

Hyperparameter tuning
Cross-validation
Deployment using Flask or Streamlit
Real-time prediction system
Deep Learning implementation
Model explainability using SHAP
Conclusion

This project demonstrates how Machine Learning can be effectively used in the healthcare domain to predict the likelihood of heart disease based on patient medical data. By performing data preprocessing, exploratory data analysis, feature engineering, and model evaluation, multiple classification algorithms were compared to identify the best-performing model.

The results show that ensemble learning techniques such as Random Forest and Gradient Boosting can provide strong predictive performance for medical diagnosis tasks. The project also highlights the importance of proper data preparation and evaluation metrics in building reliable Machine Learning systems.

Overall, this project serves as a complete end-to-end Machine Learning workflow and provides valuable insights into predictive healthcare analytics.

🎯 Learning Outcomes

Through this project, you can learn:

End-to-end Machine Learning workflow
Data preprocessing techniques
Exploratory Data Analysis
Classification algorithms
Model evaluation techniques
Feature importance analysis
