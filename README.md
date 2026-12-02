# Customer Churn Prediction with an ANN

An end-to-end TensorFlow/Keras workflow for classifying customer churn. It compares several small neural-network configurations, selects a decision threshold on validation data, and evaluates the selected model on a held-out test set.

## Privacy

The original dataset contains real customer-level records, so it is intentionally excluded from this repository. The previously trained model and preprocessing files are also excluded because they were derived from that data. Do not add these files to version control without an appropriate privacy review and authorization.

To run the notebook, place an authorized local copy of `cleaned_customer_churn.csv` beside the notebook. The `.gitignore` excludes matching dataset files and the existing model artifacts.

## Run locally

Use Python 3.10 or later. From the project directory:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter notebook customer_churn_ann.ipynb
```

Run the notebook cells from top to bottom. If the local dataset is missing, the notebook stops with instructions instead of looking for a machine-specific path.

## Workflow

1. Check data quality, remove duplicate rows, and encode the churn target.
2. Exclude customer identifiers from features; split the data before fitting preprocessing.
3. Impute and scale numeric columns and one-hot encode categorical columns.
4. Compare ANN configurations using validation ROC-AUC and early stopping.
5. Select a classification threshold using validation data and report test-set metrics.

The source dataset is small. Results should be treated as exploratory and should not be used for customer decisions without appropriate data-governance review and validation on representative data.
