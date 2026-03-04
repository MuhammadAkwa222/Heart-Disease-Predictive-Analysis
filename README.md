# Heart Disease Prediction Analysis

## Objective
Build a machine learning model to predict whether a person is at risk of heart disease based on clinical health data (UCI Heart Disease Dataset).

## Key Features
- **Data Cleaning:** Handled duplicates and ensured data integrity.
- **EDA:** Visualized health correlations using Seaborn heatmaps and distribution plots.
- **Modeling:** Implemented Logistic Regression and Decision Tree classifiers.
- **Validation:** Utilized 5-fold Cross-Validation to achieve a stable accuracy of **83.12%**.
- **Metrics:** Evaluated performance using Confusion Matrices and ROC-AUC curves.

## Insights
- Chest Pain Type (**cp**) and Maximum Heart Rate (**thalach**) were identified as the strongest predictors of heart disease risk.
- The model maintains a strong balance between Precision and Recall, which is critical for medical data applications.

## Technologies Used
- **Python**
- **Pandas & NumPy** (Data Manipulation)
- **Matplotlib & Seaborn** (Data Visualization)
- **Scikit-Learn** (Machine Learning)
