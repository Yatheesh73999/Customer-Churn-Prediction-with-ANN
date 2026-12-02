# Customer Churn Prediction with an ANN

An end-to-end TensorFlow/Keras workflow for classifying customer churn. It compares several small neural-network configurations, selects a decision threshold on validation data, and evaluates the selected model on a held-out test set.

## Dataset

The repository includes `cleaned_customer_churn.csv`, a synthetic dataset confirmed by the project owner. It contains 180 rows and 13 columns, including a customer identifier, demographic and account attributes, and the `Churn` target. The notebook removes the identifier from model features.

The trained model and preprocessing artifacts remain excluded; run the notebook to reproduce the workflow.

## Run locally

Use Python 3.10 or later. From the project directory:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter notebook customer_churn_ann.ipynb
```

Run the notebook cells from top to bottom. It reads `cleaned_customer_churn.csv` from the repository root.

## Workflow

1. Check data quality, remove duplicate rows, and encode the churn target.
2. Exclude customer identifiers from features; split the data before fitting preprocessing.
3. Impute and scale numeric columns and one-hot encode categorical columns.
4. Compare ANN configurations using validation ROC-AUC and early stopping.
5. Select a classification threshold using validation data and report test-set metrics.

The synthetic dataset is small and cannot establish real-world performance. Results are exploratory and should not be used for customer decisions without validation on representative data and appropriate governance.
