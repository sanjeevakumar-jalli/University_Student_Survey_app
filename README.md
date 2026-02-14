
# World University Student Survey – Gender Prediction  
**Machine Learning Classification Project**

---

## Problem Statement

The objective of this project is to build and evaluate multiple machine learning classification models on a real-world dataset.
The task involves:
•	Selecting a suitable classification dataset
•	Implementing multiple classification algorithms
•	Evaluating each model using standard performance metrics
•	Comparing the models to understand their relative strengths and weaknesses
•	Preparing the solution for deployment using Streamlit
In this assignment the goal is to predict the gender of a student based on demographic, academic and institutional factors collected through a global university student survey.
 

---

## Dataset Description

| Attribute | Details |
|---------|--------|
| Dataset Name | World University Student Survey Dataset |
| Source | Kaggle |
| Number of Instances | 1000 |
| Number of Features | 15 |

---

## Dataset Features

- student_id  
- student_name  
- age  
- gender *(Target Variable)*  
- country  
- university  
- program_level  
- field_of_study  
- year_of_study  
- tuition_usd  
- scholarship  
- online_classes  
- campus_facilities_rating  
- teaching_quality_rating  
- overall_satisfaction  

---

## Target Variable

- **Gender** (Categorical Classification)

---

## Data Preprocessing

- Categorical features encoded using **Label Encoding**
- Feature scaling using **StandardScaler**
- Dataset split into:
  - 80% Training
  - 20% Testing

---

## Machine Learning Models Implemented

1. Logistic Regression  
2. Decision Tree Classifier  
3. K-Nearest Neighbors (KNN)  
4. Naive Bayes (Gaussian)  
5. Random Forest (Ensemble Model)  
6. XGBoost (Ensemble Model)  

---

## Evaluation Metrics

- Accuracy  
- AUC (Area Under Curve)  
- Precision  
- Recall  
- F1 Score  
- Matthews Correlation Coefficient (MCC)  

---

## Model Comparison Results

| Model | Accuracy | AUC | Precision | Recall | F1 Score | MCC |
|------|---------|-----|-----------|-------|----------|-----|
| Logistic Regression | 0.275 | 0.4523 | 0.2718 | 0.275 | 0.2718 | -0.0969 |
| Decision Tree | 0.340 | 0.5039 | 0.3411 | 0.340 | 0.3393 | 0.0087 |
| KNN | 0.290 | 0.4763 | 0.2935 | 0.290 | 0.2826 | -0.0624 |
| Naive Bayes | 0.300 | 0.4554 | 0.3007 | 0.300 | 0.2991 | -0.0571 |
| Random Forest | 0.285 | 0.4682 | 0.2836 | 0.285 | 0.2832 | -0.0805 |
| XGBoost | 0.305 | 0.4918 | 0.3066 | 0.305 | 0.3047 | -0.0477 |

---

## Model Performance Observations

- **Logistic Regression**: Performed poorly with low accuracy and negative MCC, indicating weak linear separability for predicting gender
- **Decision Tree**: Achieved the highest accuracy and AUC among all models, showing better capability in capturing non-linear relationships  
- **KNN**: Performance was moderate but inconsistent, possibly affected by feature scaling and class overlap 
- **Naive Bayes**: Assumptions of feature independence limited its effectiveness on this dataset 
- **Random Forest**: Did not significantly outperform simpler models, suggesting limited predictive power of available features 
- **XGBoost**: Showed relatively stable performance and handled feature interactions better than most models, though overall accuracy remained low 

---

