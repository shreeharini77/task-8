# Bank Marketing Subscription Prediction using Decision Tree

## About the Project
This project is done as part of **AI & ML Internship – Task 8**.  
The aim of this task is to predict whether a customer will subscribe to a bank product or not using a **Decision Tree Classifier**.

## Dataset
- Bank Marketing Dataset
- Source: UCI / Kaggle
- File used: `bank.csv`
- Target column: `y` (yes / no)

## Objective
To understand how Decision Tree works and how it can be used for classification problems in a simple and interpretable way.

## Steps Performed
1. Loaded the bank marketing dataset
2. Checked the important features related to customer subscription
3. Handled missing and unknown values
4. Converted categorical data into numerical form using One Hot Encoding
5. Split the dataset into training and testing sets
6. Trained a Decision Tree model with limited `max_depth` to avoid overfitting
7. Compared training accuracy and testing accuracy
8. Evaluated the model using classification report
9. Visualized the Decision Tree to understand decision rules

## Model Used
- Decision Tree Classifier
- `max_depth` was set to control overfitting

## Results
- The model was able to predict customer subscription with good accuracy
- Training and testing accuracy were compared to check overfitting
- The decision tree visualization helped in understanding how decisions are made

## Key Decision Rules (Example)
- Customers with higher balance are more likely to subscribe
- Customers with housing or personal loans are less likely to subscribe
- Older customers show higher chances of subscription

## Tools and Libraries Used
- Python
- Pandas
- Scikit-learn
- Matplotlib

## Conclusion
This task helped me understand how Decision Trees work, how overfitting can be controlled using max depth, and how to interpret model decisions using tree visualization.
