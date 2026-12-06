# Cost-Sensitive Comparison of Class-Imbalance Methods for Fraud Detection

This repository contains the development work for a final-year project investigating how class-imbalance handling methods affect fraud detection when evaluated using both classification metrics and financial cost.

## Datasets

The project uses two labelled datasets:

- **ULB Credit Card Fraud Detection:** [Kaggle dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- **IEEE-CIS Fraud Detection:** [Kaggle competition data](https://www.kaggle.com/competitions/ieee-fraud-detection/data)

Download the datasets from Kaggle and place the ZIP files in `data/raw/`:

- `creditcard.csv.zip`
- `ieee-fraud-detection.zip`

The dataset files and processed data are excluded from Git and are not stored in this repository.

## Planned comparison

The project plans to compare class-imbalance handling approaches, including resampling and cost-sensitive learning. Methods and evaluation choices will be documented as the implementation progresses.

## Current progress

- Dataset intake and initial profiling completed.
- Stratified training and test splits created and saved locally.
- Initial ULB feature scaling started.
- IEEE-CIS categorical-feature handling remains under review.

## Repository structure

```text
data/
  raw/          Dataset ZIP files (local; not committed)
  processed/    Split files and processed data (local; not committed)
notebooks/
  01_dataset_intake_and_preprocessing.ipynb
```

## Reproducibility

The saved train/test splits use stratified sampling with random seed `42`. The split files are stored locally under `data/processed/` and are not included in the repository.
