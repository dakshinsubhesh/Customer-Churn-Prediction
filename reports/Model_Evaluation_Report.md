# Model Evaluation Report

## 1. Introduction

This report presents the evaluation and comparison of two machine learning classification models developed for customer churn prediction using the IBM Telco Customer Churn dataset.

The models evaluated are:
- Random Forest Classifier
- Gradient Boosting Classifier

## 2. Dataset Splitting

The dataset was divided into training and testing sets.

- Training data: 80% (5,634 records)
- Testing data: 20% (1,409 records)
- Random state: 42
- Stratification: Applied to maintain class distribution.

## 3. Model Performance Comparison

| Metric | Random Forest | Gradient Boosting |
|---|---:|---:|
| Accuracy | 77.36% | 80.27% |
| Precision | 56.12% | 66.55% |
| Recall | 67.38% | 51.60% |
| F1-Score | 61.24% | 58.13% |
| ROC-AUC | 83.45% | 84.34% |

## 4. Model Analysis

### Random Forest

- Accuracy: 77.36%
- Precision: 56.12%
- Recall: 67.38%
- F1-Score: 61.24%
- ROC-AUC: 83.45%

Random Forest achieved higher recall and F1-score for the churn class, making it useful when identifying potential churn customers is a priority.

### Gradient Boosting

- Accuracy: 80.27%
- Precision: 66.55%
- Recall: 51.60%
- F1-Score: 58.13%
- ROC-AUC: 84.34%

Gradient Boosting achieved higher accuracy, precision and ROC-AUC compared with Random Forest.

## 5. Final Model Selection

Random Forest was selected as the final model because it achieved better recall and F1-score for the churn class.

This selection prioritizes identifying a greater proportion of customers who actually churn.

## 6. Feature Importance

The most influential features identified in the Random Forest feature importance analysis were:

1. Tenure
2. Total Charges
3. Month-to-month Contract
4. Monthly Charges
5. Two-year Contract
6. Online Security
7. Technical Support
8. Internet Service
9. Payment Method

These features contributed to the model's predictions but do not necessarily represent causal relationships.

## 7. Prediction Testing

The selected Random Forest model was tested using five unseen records from the test dataset.

- Total records tested: 5
- Correct predictions: 5
- Sample accuracy: 100%

Note: This small sample result does not represent the overall model performance. The full test-set accuracy is 77.36%.

## 8. Conclusion

Both models demonstrated the ability to predict customer churn using customer information.

Random Forest was selected based on its higher churn recall and F1-score, while Gradient Boosting performed better in overall accuracy, precision and ROC-AUC.

The results show how machine learning can support customer churn analysis and help businesses develop customer retention strategies.
