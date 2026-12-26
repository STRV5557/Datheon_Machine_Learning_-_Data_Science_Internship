# Iris Multi-Class Classification Pipeline

Internship Task 1: compare Logistic Regression and Decision Tree classifiers on the Iris dataset (150 samples, 4 features, 3 species).

## Steps
1. Load data with Pandas
2. Explore with Seaborn pairplots
3. 80/20 stratified split, then StandardScaler (fitted on training data only)
4. Train Logistic Regression and Decision Tree (max_depth=3)
5. Classification reports, confusion matrix heatmaps, decision boundaries

## Results (30 test samples, macro average)
| Model | Accuracy | Precision | Recall | F1-score |
|---|---|---|---|---|
| Logistic Regression | 0.933 | 0.933 | 0.933 | 0.933 |
| Decision Tree | 0.967 | 0.970 | 0.967 | 0.967 |

The Decision Tree got one more test sample right. With only 30 test samples, this does not show it is the better model in general.

## Run
    pip install -r requirements.txt
    jupyter notebook iris_classification.ipynb
