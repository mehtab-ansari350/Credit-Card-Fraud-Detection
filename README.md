# Credit Card Fraud Detection

## Project Overview

Credit card fraud detection is one of the most important applications of machine learning in the financial sector. With the rapid growth of online transactions, fraudulent activities have also increased significantly. This project aims to build a machine learning model capable of detecting fraudulent credit card transactions.

This project uses Decision Tree and Random Forest algorithms to classify transactions as fraudulent or genuine.

---

## Problem Statement

A credit card is a small thin plastic card that incorporates information about the person such as a picture or signature and the person's name on it to charge purchases and services to his linked account. Charges are debited regularly.

With the rapid growth in credit card transactions, fraud cases are increasing drastically. Therefore, detecting fraudulent transactions using machine learning techniques becomes extremely important.

---

## Project Objectives

* Load and explore the dataset
* Perform missing value analysis
* Analyze fraud vs genuine transactions
* Visualize transaction distribution
* Normalize transaction amount
* Split dataset into training and testing sets
* Train Decision Tree model
* Train Random Forest model
* Compare model performance
* Evaluate using confusion matrix and classification report

---

## Dataset Information

The dataset contains credit card transactions made by European cardholders.

### Features

* Time : Time elapsed between transactions
* V1 - V28 : PCA transformed features
* Amount : Transaction amount
* Class : Target variable

### Target Variable

* 0 → Genuine Transaction
* 1 → Fraudulent Transaction

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## Project Workflow

### 1. Import Libraries

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

### 2. Load Dataset

Dataset loaded using pandas.

### 3. Data Exploration

* Dataset shape
* Dataset info
* Statistical summary

### 4. Missing Value Analysis

Checked for missing values and cleaned dataset.

### 5. Fraud vs Genuine Analysis

Calculated number of:

* Genuine transactions
* Fraud transactions
* Fraud percentage

### 6. Data Visualization

Bar chart used to visualize fraud vs genuine transactions.

### 7. Feature Scaling

StandardScaler used to normalize Amount column.

### 8. Train Test Split

Dataset split using 70:30 ratio.

Stratified sampling used due to imbalanced dataset.

### 9. Model Training

Two models were trained:

* Decision Tree Classifier
* Random Forest Classifier

### 10. Model Evaluation

Evaluation metrics used:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix

---

## Model Performance

### Decision Tree Confusion Matrix

[[3482, 3],
[5, 10]]

### Random Forest Confusion Matrix

[[3485, 0],
[5, 10]]

---

## Performance Comparison

| Model         | Accuracy | Precision | Recall | Performance |
| ------------- | -------- | --------- | ------ | ----------- |
| Decision Tree | High     | Good      | Good   | Good        |
| Random Forest | Higher   | Excellent | Good   | Best        |

---

## Final Result

Random Forest performed better than Decision Tree model.

Reasons:

* Higher accuracy
* Better precision
* No false positives
* More stable performance

---

## Conclusion

This project successfully implemented a credit card fraud detection system using machine learning techniques. Random Forest classifier achieved the best performance in detecting fraudulent transactions.

The model can help financial institutions detect fraudulent activities and reduce financial loss.

---

## Future Improvements

* Apply SMOTE for imbalance handling
* Use advanced models like XGBoost
* Deploy model using Streamlit
* Hyperparameter tuning

---

## Author
Mehtab Ansari
Data Science Project
Credit Card Fraud Detection

---

## License

This project is for educational purposes only.
