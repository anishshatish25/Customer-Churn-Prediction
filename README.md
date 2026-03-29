# Customer Churn Prediction

## Objective
The main objective of this project is to predict whether a customer will churn or not based on different features such as age, tenure, usage, and spending behavior.

## Dataset
The dataset used in this project contains the following features:
- Age
- Gender
- Tenure
- Usage Frequency
- Support Calls
- Payment Delay
- Subscription Type
- Contract Length
- Total Spend
- Last Interaction
- Churn (Target Variable)

## Steps Performed
1. Loaded the dataset using pandas
2. Cleaned the data by removing missing values
3. Converted categorical data into numerical format using encoding
4. Split the dataset into training and testing sets
5. Trained two machine learning models:
   - Logistic Regression
   - Decision Tree
6. Evaluated the models using accuracy score
7. Implemented a simple rule-based logic for churn prediction
8. Compared all approaches and visualized the results

## Models Used
- Logistic Regression
- Decision Tree Classifier

## Results
The Logistic Regression model performed better compared to the Decision Tree model in terms of accuracy.  
The rule-based approach was simple but less accurate compared to machine learning models.

## Conclusion
From this project, it is clear that machine learning models provide better performance for churn prediction compared to simple rule-based methods. Logistic Regression was found to be the most reliable model for this dataset.

## Tools & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn