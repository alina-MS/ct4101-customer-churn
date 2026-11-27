# Predicting Customer Churn Using Machine Learning

## Project Overview

This project investigates whether machine learning can predict customer churn in a telecommunications company using customer demographic, service and account information.

The project was completed for the CT4101 Machine Learning Portfolio Project at the University of Galway.

## Dataset

The project uses the IBM Telco Customer Churn dataset, containing 7,043 customer records and 21 columns.

Dataset source: https://github.com/IBM/telco-customer-churn-on-icp4d

The target variable is `Churn`:

- 0 = Customer stayed
- 1 = Customer left

The `customerID` column is excluded from the predictive features.

The dataset is downloaded automatically by the notebook. An internet connection is required.

## Data Preparation

The following preprocessing steps were performed:

- Converted `TotalCharges` into numerical data and identified 11 missing values.
- Checked for duplicate records and examined the target distribution.
- Converted the churn target into binary values.
- Split the dataset into 80% training and 20% testing data using stratified sampling.
- Used median imputation and standardisation for numerical features.
- Used most-frequent imputation and one-hot encoding for categorical features.
- Combined preprocessing and model training into pipelines.

## Machine Learning Models

Four classification models were evaluated:

1. Dummy Classifier (baseline)
2. Logistic Regression
3. Decision Tree
4. Random Forest

Model performance was evaluated using accuracy, precision, recall, F1-score and ROC-AUC.

Five-fold stratified cross-validation was used to compare the learned models on the training data.

GridSearchCV was also used to investigate different regularisation settings for Logistic Regression.

## Model Results

| Model | Accuracy | F1-score | ROC-AUC |
|---|---:|---:|---:|
| Dummy Classifier | 0.7346 | 0.0000 | 0.5000 |
| Logistic Regression | 0.8055 | 0.6040 | 0.8419 |
| Decision Tree | 0.7984 | 0.5989 | 0.8303 |
| Random Forest | 0.8020 | 0.5792 | 0.8389 |
| Tuned Logistic Regression | 0.8006 | 0.5933 | 0.8406 |

Logistic Regression achieved the highest mean cross-validation F1-score among the three initial learned models.

Hyperparameter tuning selected `C = 100`, but the tuned model did not improve the test F1-score.

The initial test results were examined before cross-validation and tuning, so the final test comparison should be interpreted with this limitation in mind.

## Error Analysis and Responsible Machine Learning

The original Logistic Regression model failed to identify 165 of the 374 customers who actually churned in the test dataset.

The project includes confusion matrices, model interpretability analysis, discussion of prediction errors, privacy, fairness, and limitations.

The models are experimental and are not recommended for real-world deployment without further validation.

## Running the Project

1. Download or clone this repository.
2. Install the required Python packages using `pip install -r requirements.txt`.
3. Open `notebooks/customer_churn_final.ipynb` in Google Colab or Jupyter Notebook.
4. Run all cells from top to bottom.
5. The notebook downloads the dataset, performs preprocessing, trains the models and generates the evaluation results and visualisations.

An internet connection is required to download the dataset.
