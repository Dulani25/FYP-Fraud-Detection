# Cost-Sensitive Fraud Detection

This project studies how class-imbalance methods affect credit card fraud detection, with a focus on **Total Business Cost**. The project uses the ULB credit card fraud dataset only.

## Dataset

The dataset contains European card transactions from September 2013. The `Class` column is the target: `1` indicates fraud and `0` indicates a legitimate transaction. The data is highly imbalanced.

Download the dataset from Kaggle and place the ZIP file in `data/raw/`. Raw data is excluded from Git.

## Project progress

- Inspected the dataset structure, class balance, and missing values.
- Created a stratified 80/20 train-test split using random seed 42.
- Separated the target from the features.
- Applied initial standard scaling, fit on the training data and applied to the test data.
- Further preprocessing and model comparisons are still in progress.

## Planned work

Compare selected class-imbalance approaches using the same training and test split. Evaluate fraud detection with appropriate classification metrics and Total Business Cost. Keep the test set separate from training and model selection.

## Repository structure

```text
data/
  raw/          # Downloaded dataset files; excluded from Git
  processed/    # Generated data files; excluded from Git
notebooks/      # Analysis and preprocessing notebooks
```

## Notebook

Start with `notebooks/01_dataset_intake_and_preprocessing.ipynb` for the dataset review and preprocessing work.
