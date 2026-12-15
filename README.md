# Credit-Card-Fraud-Detection

## Overview
I built a machine learning model in python to detect fraudulent credit card transactions out of a dataset of about 284,807 transactions with a focus on finding a balance between catching fraudulent activity and false alarms

## Dataset
Kaggle Credit Card Fraud Detection Dataset: https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud/data

## Methods
- Removed duplicate rows
- Split data into training (60%), validation (20%) and test (20%) sets, keeping the same fraud share in each
- Trained logistic regression and random forest models
- Compared models and tuned the decision threshold on the validation set
- Evaluated once on the test set

## Results
Final results using a threshold of 0.3
- Precision: 93%
- Recall: 81%
- I chose the 0.3 threshold for the best balance of caught fraud to false positives, equaling the recall of a 0.1 threshold with about a 20% more accurate precision
- Recall in cases of fraud are more important than creating false alarms because fraud is generally more expensive than a false alarm may be. Patterns may also continue if fraud is not caught, making it easier for fraud to occur again.
- A False alarm can be confirmed simply through a text, though you still do not want to take the cost of annoying too many users which could cause a decline in use

## Limitations
- features are generalized and anonymized, meaning I can't precisely spot out factors making a specific transaction fraudulent
- Data only covers two days of transactions with very little actual fraud
- doesn't show how the model handles future fraud patterns and only relevant for this set of data

## Tools
Python, Jupyter, Scikit-learn, VS Code
