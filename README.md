Academic Burnout Prediction & Student Well-Being Analysis

Project Overview
This project analyzes student data to predict academic burnout and explore factors affecting student well-being. The dataset includes demographics, academic performance, lifestyle habits, and behavioral patterns. Using this information, we apply both supervised and unsupervised machine learning techniques to gain insights and build predictive models.

Objectives
Predict Academic Burnout – Build models to classify whether a student is experiencing burnout.
Explore Key Factors – Investigate how study hours, sleep, screen time, physical activity, and submission patterns influence burnout.
Compare Models – Evaluate the performance of different supervised and unsupervised models.
Data Visualization – Conduct Exploratory Data Analysis (EDA) to uncover patterns and correlations.

Technologies & Libraries
Programming Language: Python 3.x
Libraries: pandas, numpy, matplotlib, seaborn, scikit-learn

Machine Learning Models:
Supervised: Logistic Regression, Random Forest Classifier
Unsupervised: K-Means Clustering, Hierarchical Clustering

Data Preprocessing
Column Cleaning: Standardized column names.
Handling Missing Values: Filled missing data with appropriate strategies.
Ordinal Encoding: Converted categorical columns like study_hours, sleep_hours, screen_time, physical_activity, attendance, revision_frequency, last_day_submission into numeric values.
Target Encoding: Converted burnout levels to numeric labels.
One-Hot Encoding: Applied to remaining categorical features.
Feature Scaling: StandardScaler applied for models sensitive to feature magnitude.

Exploratory Data Analysis (EDA)
Descriptive statistics of numeric features.
Count plots and bar plots for categorical features.
Correlation heatmap for numerical features.
Pairplots for key features against burnout levels.

Machine Learning Models

Supervised Learning:
Logistic Regression: Accuracy, Precision, Recall, F1-Score.
Random Forest Classifier: Accuracy, Precision, Recall, F1-Score.

Unsupervised Learning:
K-Means Clustering: Silhouette Score.
Hierarchical Clustering: Silhouette Score.

Model Comparison Table: Provides a consolidated view of performance metrics across all models.

Results
Random Forest achieved the highest accuracy for burnout prediction.
K-Means and Hierarchical clustering provided insights into student groupings but require further interpretation.
