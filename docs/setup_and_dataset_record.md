# Setup and dataset record

## Environment
- Python: 3.13.5
- Core packages: see `requirements.txt`
- Project workflow: Jupyter notebooks in `notebooks/`

## Dataset source and archive
- Source: Kaggle IEEE-CIS Fraud Detection competition
- Archive: `data/raw/ieee-fraud-detection.zip`
- Archive size: 123,856,947 bytes (about 118 MiB)
- SHA-256: `4cc646da09d0a9b265983ffed775b1f9ee15af5266586df610e04d6adae0b829`
- Archive contains the train/test transaction and identity CSVs plus `sample_submission.csv`.
- The archive does not provide a separate version identifier; the SHA-256 records the exact local copy.

## Storage and compute notes
- The compressed archive is about 118 MiB; its CSV contents total about 1.26 GiB uncompressed.
- Initial profiling reads the transaction file in chunks.
- Full model preparation expands categorical fields; the verified first-fold output was sparse-compatible and had 4,841 features. Available memory should be checked before full runs.

## Setup check
- Read a five-row preview from `train_transaction.csv`: passed (5 rows, 394 columns).
- Loaded the saved train/test ID files: passed (472,432 train; 118,108 test).
- Confirmed the split covers 590,540 IDs with zero overlap: passed.
