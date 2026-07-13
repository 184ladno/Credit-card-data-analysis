# Credit Card Default Prediction | Risk Analytics

**End-to-End Data Analysis & Machine Learning Project**

A comprehensive analysis of credit card client behavior to predict default probability with visual representation as a web page. This project demonstrates the full data science lifecycle — from business problem understanding to actionable insights and model deployment readiness.
<img width="1882" height="772" alt="image" src="https://github.com/user-attachments/assets/5f89ec36-84bd-4d5f-a4a9-8d3de288b0a9" />
<img width="2000" height="1528" alt="image" src="https://github.com/user-attachments/assets/c25872db-a8cb-42f9-a319-3da979bb51d4" />



## 📋 Project Overview

Credit card defaults represent a major financial risk for banks. This project analyzes client payment behavior, credit utilization, and demographic factors to build a predictive model that helps identify high-risk customers **before** they default.

**Key Business Question**: *Can we predict which customers will default next month based on their payment history and credit usage patterns?*

## 🎯 Key Insights

- **Payment Recency is King**: The most recent payment status (`PAY_1`) is by far the strongest predictor of default.
- **Utilization Pressure**: High credit utilization combined with recent late payments creates a dangerous "perfect storm."
- **Engineered Features Win**: Custom features like `Late_Count` and `Utilization_Ratio` significantly improved model performance over using raw variables.

## 🛠️ Technical Stack

- **Language**: Python
- **Analysis**: Pandas, NumPy, Matplotlib, Seaborn
- **Modeling**: Scikit-learn (Random Forest)
- **Visualization**: Matplotlib, Seaborn
- **Environment**: Jupyter Notebook

## 📊 Key Findings

- Achieved **~82% accuracy** and strong ROC-AUC with Random Forest
- Identified the top 5 most important risk factors
- Developed interpretable features that provide clear business value

- ## 📸 Visualizations Included

- Correlation analysis of features with default risk
- Distribution of payment status and utilization ratios
- Feature importance from the Random Forest model
- Model performance metrics (ROC curve, confusion matrix)
- <img width="2000" height="1528" alt="image" src="https://github.com/user-attachments/assets/04ccdbea-5a19-4e7e-b209-0f402300a127" />


## 🚀 Future Improvements

- Hyperparameter tuning with GridSearchCV
- Testing XGBoost / LightGBM
- Class imbalance handling with SMOTE
- Model deployment as a web app (Streamlit/FastAPI)

## 🏆 What I Learned

- The critical importance of domain-specific feature engineering in financial risk modeling
- How to translate technical results into clear business insights
- Balancing model performance with interpretability (very important in regulated industries like finance)
