# Customer Churn Prediction using Random Forest

## Project Overview
This project focuses on predicting customer churn in the telecommunications industry using a Random Forest Classification algorithm. It identifies customers who are likely to discontinue a service based on their demographic information, service usage, contract details, and billing information.

An interactive web application is developed using **Gradio**, allowing users to enter customer details and receive churn predictions with probability scores.

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Gradio
- Google Colab

## Project Workflow

1. **Data Collection:** Loaded the Telco Customer Churn dataset.
2. **Data Preprocessing:** Removed duplicates, handled missing values, and converted TotalCharges into numeric format.
3. **Categorical Encoding:** Applied One-Hot Encoding to categorical variables.
4. **Data Splitting:** Divided the dataset into 80% training and 20% testing data.
5. **Model Training:** Trained a Random Forest Classifier with 100 estimators and random state 42.
6. **Model Evaluation:** Evaluated performance using accuracy, classification report, confusion matrix, and ROC-AUC score.
7. **Feature Importance:** Identified important features influencing customer churn using Gini impurity-based feature importance.
8. **Prediction:** Developed an inference function to predict churn probability for individual customers.
9. **Web Application:** Built an interactive prediction interface using Gradio.

## Machine Learning Algorithm
**Random Forest Classifier**

- Number of estimators: 100
- Random state: 42
- Classification type: Binary Classification

The model predicts two outcomes:
- 1 – Customer is likely to churn.
- 0 – Customer is likely to stay.

## Interactive Gradio Application

The Gradio interface allows users to:
- Enter customer demographic details.
- Select service and contract information.
- Provide monthly and total charges.
- Predict customer churn.
- View churn probability and prediction results.

## Sample Prediction

**Input:** Customer profile with a month-to-month contract and other service and billing details.

**Output:**
- Prediction: Customer is likely to Churn.
- Churn Probability: 72%

*Note: This is an example prediction from the trained model.*

```

## Internship
**Organization:** Trainlyze  
**Domain:** Machine Learning  
**Task:** Week 3 – Customer Churn Prediction using Random Forest

## Conclusion
This project demonstrates how machine learning can help telecommunications companies identify customers who are likely to leave their services. The interactive Gradio application makes churn prediction simple and accessible through a user-friendly interface.
