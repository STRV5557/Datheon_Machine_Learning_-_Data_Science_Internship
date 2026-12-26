# Customer Churn Prediction

Internship Task 3: predict telecom customer churn (7,043 customers, 26.5% churned).

## Steps
1. Convert TotalCharges to numeric (11 blanks, all tenure 0, set to 0)
2. One-hot encode categorical features
3. 80/20 stratified split, SMOTE inside the pipeline
4. Random Forest and XGBoost tuned with 5-fold GridSearchCV on ROC-AUC
5. ROC curves, confusion matrices, top 10 feature importances

## Results (test set)
| Model | ROC-AUC | Churn precision | Churn recall |
|---|---|---|---|
| Random Forest | 0.838 | 0.57 | 0.61 |
| XGBoost | 0.848 | 0.62 | 0.62 |

## Run
    pip install -r requirements.txt
    jupyter notebook churn_prediction.ipynb
