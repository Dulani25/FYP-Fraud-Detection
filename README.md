# Cost-Sensitive Fraud Detection

A final-year project comparing class-imbalance methods for fraud detection, with a focus on **Total Business Cost**.

## Project scope

The project uses the **IEEE-CIS Fraud Detection** dataset. The ULB Credit Card Fraud dataset was reviewed during dataset selection but is out of scope for the experiments.

The work will compare selected methods for handling class imbalance using a consistent evaluation process. Results will be assessed with fraud-detection metrics and Total Business Cost. The cost assumptions will be documented and justified as part of the project.

## Dataset selection

Two candidate datasets were reviewed:

| Dataset | Transactions | Fraud cases | Initial observations |
|---|---:|---:|---|
| ULB Credit Card Fraud | 284,807 | 492 (about 0.17%) | 31 columns; no missing values found in the initial profile; most features are anonymized PCA components |
| IEEE-CIS | 590,540 | 20,663 (about 3.50%) | 394 columns in the transaction table; substantial missingness and categorical fields; identity data is available for only part of the transactions |

IEEE-CIS was selected because it provides more fraud examples and a broader set of transaction-related features for comparing class-imbalance methods. Its missing values, categorical fields, and partially available identity table add preprocessing work, which will be handled and documented carefully.

The ULB dataset is retained only as a candidate considered during selection. It will not be used for preprocessing or model experiments.

## Dataset source and files

IEEE-CIS was released for the [Kaggle IEEE-CIS Fraud Detection competition](https://www.kaggle.com/c/ieee-fraud-detection/data).

The project’s initial profiling used:

- `train_transaction.csv`: 590,540 transactions and 394 columns, including `TransactionID` and the `isFraud` target.
- `train_identity.csv`: identity and device information for 144,233 transactions. This file is not currently included in the modeling data; whether to join it will be decided as part of the project’s preprocessing design.

Download the dataset from Kaggle and place the downloaded files under `data/raw/`. Raw dataset files are excluded from Git and are not stored in this repository.

## Progress

- Reviewed and compared the ULB and IEEE-CIS datasets.
- Selected IEEE-CIS as the project dataset.
- Profiled the IEEE-CIS transaction table, including class balance, missing values, and categorical columns.
- Created stratified 80/20 train/test ID splits using random seed 42.
- Began reviewing possible numeric-coded category columns and their preprocessing implications.
- Feature preprocessing, imbalance-method experiments, and cost-sensitive evaluation remain to be completed.

The IEEE-CIS training target contains 569,877 non-fraud transactions and 20,663 fraud transactions. The prepared train/test ID files preserve the stratified split and can be used to recreate the partitions from the original transaction table.

## Planned work

1. Finalize the IEEE-CIS feature set and decide whether to include the partially available identity data.
2. Design leakage-safe handling for missing values, categorical features, and numeric-coded categories. Fit preprocessing steps using training data only.
3. Establish a baseline model and evaluation procedure.
4. Compare selected class-imbalance methods using the same data split and evaluation approach.
5. Evaluate results with suitable fraud-detection metrics and Total Business Cost.
6. Document the cost assumptions, limitations, and results.

## Repository structure

```text
data/
  raw/          # Downloaded source files; excluded from Git
  processed/    # Generated split files and processed data; excluded from Git
notebooks/
  01_dataset_intake_and_preprocessing.ipynb
  02_model_training_and_comparison.ipynb
```

## Getting started

1. Clone or download this repository.
2. Download the IEEE-CIS files from Kaggle.
3. Place the downloaded files in `data/raw/`.
4. Open `notebooks/01_dataset_intake_and_preprocessing.ipynb` in JupyterLab and follow the notebook cells.
5. Open `notebooks/02_model_training_and_comparison.ipynb` and follow its modeling workflow.

The raw dataset and generated processed files are not included in the repository. A local Python environment with the notebook’s required packages is needed to run the analysis.
