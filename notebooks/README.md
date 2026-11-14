# Machine Learning Notebooks

This folder contains the Jupyter notebooks developed for the CT4101 Machine Learning Portfolio Project.

## Milestone 2 — Data Preparation and Baseline

**Notebook:** `customer_churn_milestone2.ipynb`

This notebook contains:

- Loading and exploring the IBM Telco Customer Churn dataset.
- Checking missing values, duplicate records and numerical outliers.
- Preparing the target variable for machine learning.
- Splitting the dataset into training and testing sets.
- Defining preprocessing pipelines for numerical and categorical features.
- Training a majority-class Dummy Classifier as the baseline model.
- Evaluating the baseline using accuracy, precision, recall, F1-score, ROC-AUC and a confusion matrix.

## Milestone 3 — Model Training and Evaluation

**Notebook:** `customer_churn_milestone3.ipynb`

This notebook builds on Milestone 2 and includes:

- Training three machine learning models: Logistic Regression, Decision Tree and Random Forest.
- Comparing the models against the Dummy Classifier baseline.
- Evaluating model performance using accuracy, precision, recall, F1-score and ROC-AUC.
- Creating confusion matrices and ROC curves.
- Analysing false positives and false negatives.
- Investigating customer characteristics associated with missed churn predictions.
- Performing five-fold stratified cross-validation.
- Tuning Logistic Regression using GridSearchCV.
- Evaluating the tuned model on the held-out test dataset.
- Discussing model performance, limitations and possible future improvements.

Logistic Regression achieved the highest initial test F1-score of 0.6040 and ROC-AUC of 0.8419.

Hyperparameter tuning identified `C = 100` as the best setting based on cross-validation. However, the tuned model achieved a slightly lower test F1-score of 0.5933.

The notebook includes a draft conclusion explaining these findings.

## How to Run

1. Open `customer_churn_milestone2.ipynb` or `customer_churn_milestone3.ipynb` in Google Colab or Jupyter Notebook.
2. Run all cells in order from top to bottom.
3. The notebooks download the dataset automatically from the IBM GitHub repository.

The notebooks require an internet connection and the Python packages listed in the main repository's `requirements.txt` file.

For the complete project description, dataset information and model evaluation results, see the main `README.md` in the repository root.
