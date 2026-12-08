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

IEEE-CIS was selected because it provides more fraud examples and a broader set of transaction-related features for comparing class-imbalance methods. Its missing values, categorical fields, and partially available identity table add preprocessing work, which is being handled and documented carefully.

The ULB dataset was considered during selection and will not be used for preprocessing or model experiments.

## Dataset source and files

IEEE-CIS was released for the [Kaggle IEEE-CIS Fraud Detection competition](https://www.kaggle.com/c/ieee-fraud-detection/data).

The project’s initial profiling used:

- `train_transaction.csv`: 590,540 transactions and 394 columns, including `TransactionID` and the `isFraud` target.
- `train_identity.csv`: identity and device information for 144,233 transactions. The identity table is present in the archive but is not currently included in the modeling data; whether to join it remains a preprocessing decision.

Download the IEEE-CIS archive and place it at `data/raw/ieee-fraud-detection.zip`. Raw dataset files are excluded from Git and are not stored in this repository.

## Progress

- Reviewed and compared the ULB and IEEE-CIS datasets, then selected IEEE-CIS for the project.
- Profiled the IEEE-CIS transaction table, including class balance, missing values, feature types and categorical fields.
- Created stratified 80/20 train/test ID splits using random seed 42: 472,432 training rows and 118,108 test rows, with no ID overlap.
- Reviewed numeric-coded category fields. The modeling data currently has 372 numeric and 20 categorical features.
- The training split has 55 features with more than 80% missing values and 2 with more than 90% missing values.
- Defined fold-specific preprocessing: median imputation with missingness indicators for numeric features; a missing-category marker and one-hot encoding for categorical features; and grouping categories seen fewer than 10 times.
- Checked preprocessing on the first cross-validation fold. It was fitted on 377,945 training rows and applied to 94,487 validation rows. Both outputs had 4,841 finite features.
- Recorded the environment and dataset archive details in `requirements.txt` and `docs/setup_and_dataset_record.md`.

The IEEE-CIS training target contains 569,877 non-fraud transactions and 20,663 fraud transactions. The saved train/test ID files preserve the stratified split and can be used to recreate the partitions from the original transaction table.

## Planned work

1. Review the feature set, identity-table decision and preprocessing choices with the supervisor.
2. Finalize preprocessing based on the review, fitting all steps on training data only.
3. Establish a baseline model and evaluation procedure.
4. Compare selected class-imbalance methods using the same data split and evaluation approach.
5. Evaluate results with suitable fraud-detection metrics and Total Business Cost.
6. Document the cost assumptions, limitations and results.

## Repository structure

```text
data/
  raw/          # Downloaded source files; excluded from Git
  processed/    # Generated split files and processed data; excluded from Git
docs/
  setup_and_dataset_record.md
notebooks/
  01_dataset_intake_and_preprocessing.ipynb
  02_model_training_and_comparison.ipynb
requirements.txt
```

## Getting started

1. Clone or download this repository.
2. Create and activate a Python environment, then install the listed packages:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   python -m pip install -r requirements.txt
   ```

3. Download the IEEE-CIS archive from Kaggle and place it at `data/raw/ieee-fraud-detection.zip`.
4. Run `notebooks/01_dataset_intake_and_preprocessing.ipynb` to inspect the data and create the saved train/test ID files.
5. Run `notebooks/02_model_training_and_comparison.ipynb` for the fold-specific preprocessing workflow.

The raw dataset and generated processed files are not included in the repository. See `docs/setup_and_dataset_record.md` for the recorded environment, archive details and setup-check results.
