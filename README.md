# Customer Churn Prediction Using Machine Learning

An end-to-end machine learning project that analyzes customer behaviour and predicts customer churn using Python and Scikit-learn.

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)](https://www.python.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange?logo=scikitlearn)](https://scikit-learn.org/)
[![Google Colab](https://img.shields.io/badge/Google-Colab-yellow?logo=googlecolab)](https://colab.research.google.com/)

[**Open Notebook in Google Colab**](https://colab.research.google.com/github/dakshinsubhesh/Customer-Churn-Prediction/blob/main/Customer_Churn_Analysis.ipynb)

---

## Project Overview

Customer churn occurs when customers stop using a company's products or services. Predicting churn helps businesses identify customers who may leave and develop effective customer retention strategies.

This project develops a machine learning pipeline using the IBM Telco Customer Churn dataset. It covers data cleaning, exploratory data analysis, feature preprocessing, model training, evaluation, feature importance analysis and customer churn prediction.

## Objectives

- Analyze customer churn patterns.
- Clean and preprocess customer data.
- Perform Exploratory Data Analysis (EDA).
- Train and compare machine learning models.
- Identify important features influencing churn.
- Predict whether a customer is likely to churn.
- Derive business insights from model results.

## Dataset

**IBM Telco Customer Churn Dataset**

Source: [Kaggle – Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

- Total records: 7,043 customers
- Total columns: 21
- Target variable: `Churn`
- Prediction classes: `Yes` and `No`

The dataset contains customer demographics, subscribed services, contract details, billing information and churn status.

## Technologies Used

- **Programming Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Development Environment:** Google Colab

## Project Workflow

1. Dataset loading and understanding
2. Data cleaning and preprocessing
3. Exploratory Data Analysis
4. Feature selection and encoding
5. Train-test splitting
6. Machine learning model training
7. Model evaluation and comparison
8. Feature importance analysis
9. Customer churn prediction
10. Business insights and recommendations

## Machine Learning Models

Two classification algorithms were implemented:

1. Random Forest Classifier
2. Gradient Boosting Classifier

Both models were trained and evaluated using the same training and testing split.

## Model Performance Comparison

| Evaluation Metric | Random Forest | Gradient Boosting |
|---|---:|---:|
| Accuracy | 77.36% | **80.27%** |
| Precision | 56.12% | **66.55%** |
| Recall | **67.38%** | 51.60% |
| F1-Score | **61.24%** | 58.13% |
| ROC-AUC | 83.45% | **84.34%** |

### Final Model Selection

**Random Forest Classifier** was selected as the final model.

Although Gradient Boosting achieved higher accuracy and ROC-AUC, Random Forest achieved better recall and F1-score for the churn class.

The selection prioritizes identifying a larger proportion of customers who actually churn.

## Feature Importance Analysis

The feature importance analysis identified the following top influential features:

| Rank | Feature | Importance |
|---:|---|---:|
| 1 | Customer Tenure | 12.54% |
| 2 | Total Charges | 11.49% |
| 3 | Month-to-month Contract | 9.82% |
| 4 | Monthly Charges | 9.11% |
| 5 | Two-year Contract | 5.31% |

Other influential features include online security, technical support, internet service and payment method.

These values represent the model's feature importance scores and do not establish causal relationships.

## Key Insights

- Customer tenure was the most influential feature in the model.
- Total charges and monthly charges also contributed significantly to predictions.
- Month-to-month contract customers showed a higher churn rate.
- Customers without online security and technical support showed notable churn patterns.
- Customers with longer-term contracts generally demonstrated lower churn rates in the dataset.

## Customer Churn Prediction Testing

The selected Random Forest model was tested using five unseen records from the test dataset.

| Evaluation | Result |
|---|---:|
| Total Sample Records | 5 |
| Correct Predictions | 5 |
| Sample Accuracy | 100% |

The model also generated churn probabilities for individual customer records.

**Note:** The 100% accuracy applies only to these five sampled records. The overall test-set accuracy of the Random Forest model is 77.36%.

## Business Recommendations

Based on the exploratory analysis and model findings:

- Introduce onboarding support and special offers for new customers.
- Encourage suitable long-term contract options.
- Review pricing plans and customer charges.
- Improve online security and technical support adoption.
- Monitor customers with potentially higher churn risk.
- Develop targeted customer retention strategies.

## Project Structure

Customer-Churn-Prediction/
├── Customer_Churn_Analysis.ipynb
├── README.md
├── requirements.txt
├── reports/
│   └── Model_Evaluation_Report.md
└── visualizations/
    ├── churn_distribution.png
    ├── churn_by_contract.png
    ├── model_performance_comparison.png
    └── random_forest_feature_importance.png

## 📊 Project Visualizations

### 1. Customer Churn Distribution
![Churn Distribution](visualizations/churn_distribution.png)

### 2. Churn by Contract Type
![Churn by Contract](visualizations/churn_by_contract.png)

### 3. Model Performance Comparison
![Model Performance Comparison](visualizations/model_performance_comparison.png)

### 4. Random Forest Feature Importance
![Random Forest Feature Importance](visualizations/random_forest_feature_importance.png)

## How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/dakshinsubhesh/Customer-Churn-Prediction.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Customer-Churn-Prediction
   ```

3. Install the required dependencies (optional when using Google Colab, as most libraries are pre-installed):

   ```bash
   pip install -r requirements.txt
   ```

4. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn).

5. Open [Google Colab](https://colab.research.google.com/).

6. Select **File → Upload notebook** and upload `Customer_Churn_Analysis.ipynb`.

7. Upload the downloaded dataset to the Colab environment and update the file path if required.

8. Execute the notebook cells sequentially.

## Limitations and Future Improvements

### Limitations

- The project uses a single customer churn dataset.
- The dataset may not represent all business environments.
- The Random Forest model still misses some actual churn customers.
- Feature importance indicates predictive contribution, not causation.

### Future Improvements

- Hyperparameter tuning
- Cross-validation
- Experimentation with advanced algorithms such as XGBoost
- Churn probability threshold optimization
- Interactive prediction dashboard using Streamlit or FastAPI
- Model deployment for real-world use

## Author

**Dakshin Subhesh V S**

B.E. Computer Science and Engineering

GitHub: [@dakshinsubhesh](https://github.com/dakshinsubhesh)

---

*Developed as an end-to-end machine learning project to explore customer behaviour, predictive analytics and practical applications of machine learning.*
